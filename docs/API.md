# REST API Contract Specification: NexPOS (`/api/v1`)

## 1. Konvensi Umum

- **Base URL**: `/api/v1` (seluruh endpoint kecuali login & health check mewajibkan autentikasi Sanctum SPA cookie).
- **Header Standar**:
  - `Accept: application/json`
  - `Content-Type: application/json`
  - `X-Outlet-Id: <outlet_id>` (wajib pada semua endpoint operasional per outlet; diverifikasi milik `user.tenant_id` dan pengguna ditugaskan ke outlet tersebut).
  - `Idempotency-Key: <uuid-v7>` (wajib pada semua mutasi finansial: pembuatan transaksi, batch sync offline, refund, void, buka/tutup shift).
- **Format Envelope Respons**:

```json
// Sukses (single / collection dengan paginasi)
{
  "data": { "...": "..." },
  "meta": {
    "current_page": 1,
    "per_page": 25,
    "total": 120,
    "server_time": "2026-12-01T07:30:00.000Z"
  }
}

// Error (4xx / 5xx)
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Stok Es Kopi Susu (Regular) tidak mencukupi (tersisa 2).",
    "details": {
      "items.0.quantity": ["Melebihi stok tersedia di outlet ini."]
    }
  }
}
```

- **Kode Status HTTP**: `200 OK`, `201 Created`, `204 No Content`, `401 Unauthenticated`, `403 Forbidden`, `404 Not Found` (juga dipakai untuk sumber daya tenant lain guna mencegah enumerasi ID), `409 Conflict` (mis. shift sudah tutup, idempotency payload berbeda), `422 Unprocessable Entity`, `429 Too Many Requests`, `500 Internal Server Error`.

## 2. Rumus Perhitungan Finansial Otoritatif Server (`TransactionCalculator`)

Server selalu menghitung ulang transaksi menggunakan **bilangan bulat Rupiah** dengan urutan baku berikut:

1. **Line Gross**: `line_gross = unit_price * quantity` (`unit_price` diambil dari `outlet_product_prices` atau `product_variants.default_price`, bukan dari request klien).
2. **Item Discount**:
   - Jika `percentage`: `item_disc = round_half_up(line_gross * value_bps / 10000)` (dibatasi `max_discount_amount` jika ada).
   - Jika `fixed`: `item_disc = min(value_idr, line_gross)`.
   - `line_net = line_gross - item_disc`.
3. **Subtotal & Order Discount**:
   - `subtotal = sum(line_net)`.
   - `order_disc` dihitung dari `subtotal` (tidak melebihi `subtotal`), divalidasi terhadap `role.max_discount_bps` atau `supervisor_pin` approval.
   - `after_discount = subtotal - order_disc`.
4. **Service Charge** (jika `tenant_settings.service_charge_enabled`):
   - `service_charge = round_half_up(after_discount * service_charge_rate_bps / 10000)`.
5. **Pajak (PPN)** (jika `tenant_settings.tax_enabled`):
   - `taxable_base = sum(line_net proporsional setelah order_disc untuk item is_taxable=true) + service_charge`.
   - Jika `tax_inclusive = false`: `tax_amount = round_half_up(taxable_base * tax_rate_bps / 10000)`; `pre_round_total = after_discount + service_charge + tax_amount`.
   - Jika `tax_inclusive = true`: `tax_amount = round_half_up(taxable_base * tax_rate_bps / (10000 + tax_rate_bps))`; `pre_round_total = after_discount + service_charge`.
6. **Pembulatan IDR**: Berdasarkan `tenant_settings.rounding_mode` (`none`, `nearest_100`, `nearest_500`, `down_100`), menghasilkan `rounding_amount = grand_total - pre_round_total`.
7. **Pembayaran & Kembalian**:
   - `total_paid = sum(payments.amount)` wajib `>= grand_total`.
   - Komponen non-tunai totalnya tidak boleh melebihi `grand_total`.
   - `change_amount = total_paid - grand_total` (seluruh kembalian berasal dari komponen tunai).

## 3. Katalog Endpoint MVP (`/api/v1`)

### 3.1 Auth & Sesi
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| `GET` | `/sanctum/csrf-cookie` | Publik | Inisialisasi CSRF cookie Sanctum SPA |
| `POST` | `/auth/login` | Publik (rate-limit) | Login email & kata sandi -> mengembalikan profil user, role, permissions, daftar outlet |
| `POST` | `/auth/pin-switch` | Auth | Ganti kasir aktif pada perangkat kasir memakai PIN 6 digit (rate-limit per user/outlet) |
| `POST` | `/auth/verify-supervisor-pin` | Auth | Verifikasi PIN supervisor untuk menghasilkan token persetujuan sekali pakai (berlaku 60 detik) untuk void/refund/diskon |
| `GET` | `/auth/me` | Auth | Profil pengguna aktif, tenant, branding, outlet yang diizinkan, dan daftar permission |
| `POST` | `/auth/logout` | Auth | Hapus sesi aktif |

### 3.2 Outlet & Pengaturan Bisnis
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET/POST` | `/outlets` | `outlets.view` / `outlets.manage` | Daftar & buat outlet baru dalam tenant |
| `PATCH/DELETE` | `/outlets/{id}` | `outlets.manage` | Ubah detail/header struk outlet atau nonaktifkan outlet |
| `GET/PATCH` | `/settings` | `settings.manage` | Pengaturan branding (`brand_name`, `brand_logo_url`), PPN, service charge, pembulatan IDR, footer struk |
| `GET/POST/PATCH` | `/payment-methods` | `settings.manage` | Konfigurasi metode pembayaran aktif |

### 3.3 Katalog Produk, Kategori & Varian
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET/POST` | `/categories` | `catalog.view` / `catalog.manage` | Daftar & buat kategori |
| `PATCH/DELETE` | `/categories/{id}` | `catalog.manage` | Ubah/hapus kategori |
| `GET/POST` | `/products` | `catalog.view` / `catalog.manage` | Daftar (filter kategori, cari nama/SKU/barcode, status stok) & buat produk beserta variannya |
| `GET/PATCH/DELETE` | `/products/{id}` | `catalog.view` / `catalog.manage` | Detail, ubah (otomatis menaikkan `catalog_version` & menulis `product_price_histories` bila harga/HPP berubah), soft-delete |
| `PUT` | `/products/{id}/outlet-prices` | `catalog.manage` | Atur override harga & ketersediaan varian per outlet |

### 3.4 Inventori & Penyesuaian Stok
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET` | `/inventory/stocks` | `inventory.view` | Saldo stok per varian di outlet aktif (filter `status=low|out|all`, pencarian SKU/nama) |
| `GET` | `/inventory/movements` | `inventory.view` | Buku besar mutasi stok (filter varian, rentang tanggal, tipe mutasi) |
| `GET/POST` | `/inventory/adjustments` | `inventory.adjust` | Riwayat & buat penyesuaian stok (atomik + audit log) |

### 3.5 Shift & Manajemen Kas
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET` | `/shifts/current` | `pos.sell` | Shift berstatus `open` milik kasir di outlet aktif (atau `null`) |
| `POST` | `/shifts/open` | `pos.sell` | Buka shift baru (`opening_cash`, `client_uuid`) |
| `POST` | `/shifts/{id}/cash-movements` | `pos.sell` | Catat kas masuk / kas keluar petty cash (`type`, `amount`, `reason`, `client_uuid`) |
| `POST` | `/shifts/{id}/close` | `pos.sell` | Tutup shift (`actual_cash`, `closing_notes`) -> hitung `expected_cash` & `cash_variance`, catat audit log jika selisih != 0 |
| `GET` | `/shifts` | `shifts.view` | Riwayat shift & selisih kas per outlet |

### 3.6 POS, Transaksi, Void, Refund & Struk
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `POST` | `/transactions` | `pos.sell` | Buat transaksi online (wajib `Idempotency-Key`, perhitungan 100% di server) |
| `GET` | `/transactions` | `transactions.view` | Daftar riwayat transaksi (filter tanggal, kasir, status, metode bayar, cari nomor struk) |
| `GET` | `/transactions/{id}` | `transactions.view` | Detail transaksi lengkap beserta item, pembayaran, dan daftar refund |
| `POST` | `/transactions/{id}/void` | `pos.void` atau `supervisor_pin` | Void transaksi penuh (`reason`, `restock_items`) |
| `POST` | `/transactions/{id}/refunds` | `pos.refund` atau `supervisor_pin` | Refund penuh atau parsial (`items[]`, `payment_method_id`, `restock_items`, `reason`) |
| `GET` | `/transactions/{id}/receipt` | `transactions.view` | Payload struk terformat (branding, outlet, item, pajak, pembayaran, teks siap salin/WhatsApp) |
| `GET/POST/DELETE` | `/parked-orders` | `pos.sell` | Simpan, muat, atau hapus pesanan yang ditahan di outlet aktif |

### 3.7 Pelanggan, Diskon, Karyawan & Audit
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET/POST/PATCH` | `/customers` | `customers.view` / `customers.manage` | CRUD pelanggan & pencarian cepat di POS |
| `GET` | `/customers/{id}/transactions` | `customers.view` | Riwayat belanja pelanggan |
| `GET/POST/PATCH/DELETE` | `/discounts` | `discounts.manage` | Manajemen diskon & promo aktif |
| `GET/POST/PATCH` | `/employees` | `employees.manage` | CRUD karyawan, penugasan outlet, role, reset PIN |
| `GET` | `/roles` | `employees.manage` | Daftar role, batas diskon, dan daftar permission |
| `GET` | `/audit-logs` | `audit.view` | Daftar log audit terfilter (aksi, aktor, severity, rentang tanggal) |

### 3.8 Offline Sync & Rekonsiliasi
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET` | `/sync/bootstrap` | `pos.sell` | Unduh snapshot penuh katalog outlet aktif, pajak, metode bayar, diskon aktif, shift aktif, dan `catalog_version` |
| `GET` | `/sync/changes?since_version=N` | `pos.sell` | Unduh perubahan delta katalog sejak `catalog_version` N |
| `POST` | `/sync/transactions/batch` | `pos.sell` | Kirim kumpulan transaksi & mutasi kas offline secara idempoten |
| `GET` | `/sync/conflicts` | `sync.conflicts.manage` | Daftar konflik sinkronisasi (`negative_stock`, `price_drift`, `price_or_policy_mismatch`) |
| `POST` | `/sync/conflicts/{id}/resolve` | `sync.conflicts.manage` | Tandai konflik selesai atau putuskan tindak lanjut (mis. approve/reject transaksi karantina dengan audit log) |

### 3.9 Dashboard & Laporan
| Method | Endpoint | Permission | Deskripsi |
|---|---|---|---|
| `GET` | `/dashboard/summary` | `dashboard.view` | Metrik aktual hari ini (omzet bersih, jumlah transaksi, rata-rata struk, perbandingan kemarin, shift aktif, jumlah stok menipis, jumlah konflik sync) |
| `GET` | `/reports/sales` | `reports.sales.view` | Penjualan per periode, per jam, dan produk terlaris |
| `GET` | `/reports/payments` | `reports.sales.view` | Rekap penerimaan per metode pembayaran |
| `GET` | `/reports/financial` | `reports.financial.view` | Laba kotor (penjualan bersih - HPP), total diskon, refund, PPN, service charge |
| `GET` | `/reports/shifts` | `reports.financial.view` | Rekap shift dan total selisih kas |
| `GET` | `/reports/export?type=sales|financial|shifts&format=csv` | `reports.export` | Unduh berkas CSV langsung sesuai filter tanggal & outlet |

## 4. Contoh Kontrak Kritis (Request & Response)

### 4.1 Buat Transaksi Online (`POST /api/v1/transactions`)

Header: `X-Outlet-Id: 3`, `Idempotency-Key: 01937c2a-9e14-7b20-9a10-81c92a4001f1`

```json
// Request (klien TIDAK mengirim harga satuan atau grand_total sebagai kebenaran)
{
  "client_uuid": "01937c2a-9e14-7b20-9a10-81c92a4001f1",
  "shift_id": 48,
  "customer_id": null,
  "items": [
    {
      "product_variant_id": 102,
      "quantity": 2,
      "manual_discount": { "type": "percentage", "value": 500 },
      "notes": "Es sedikit"
    }
  ],
  "order_discount_id": null,
  "manual_order_discount": null,
  "supervisor_approval_token": null,
  "payments": [
    { "payment_method_id": 1, "amount": 50000, "reference_no": null }
  ]
}
```

```json
// Response 201 Created
{
  "data": {
    "id": 9104,
    "client_uuid": "01937c2a-9e14-7b20-9a10-81c92a4001f1",
    "receipt_number": "INV-KMG-20261201-0042",
    "status": "completed",
    "subtotal": 41800,
    "item_discount_total": 2200,
    "order_discount_amount": 0,
    "service_charge_amount": 0,
    "tax_amount": 4598,
    "rounding_amount": 2,
    "grand_total": 46400,
    "total_paid": 50000,
    "change_amount": 3600,
    "transacted_at": "2026-12-01T07:35:12.410Z"
  }
}
```

### 4.2 Batch Sinkronisasi Offline (`POST /api/v1/sync/transactions/batch`)

Header: `X-Outlet-Id: 3`, `Idempotency-Key: 01937c3b-1200-7a11-84c0-209d78122aa0`

```json
// Request
{
  "device_id": "pos-tablet-kmg-01",
  "cash_movements": [],
  "transactions": [
    {
      "client_uuid": "01937c30-0011-7b00-91aa-45e001234567",
      "local_receipt_number": "OFF-KMG-01-0007",
      "shift_client_uuid": "01937b90-8812-7100-8811-123456789abc",
      "catalog_version": 42,
      "offline_created_at": "2026-12-01T06:50:00.000Z",
      "client_computed_grand_total": 46400,
      "items": [
        { "product_variant_id": 102, "quantity": 2, "notes": "Es sedikit" }
      ],
      "payments": [
        { "payment_method_id": 1, "amount": 50000, "reference_no": null }
      ]
    }
  ]
}
```

```json
// Response 200 OK (hasil per item agar kegagalan satu item tidak memblokir item lain)
{
  "data": {
    "batch_id": 19,
    "latest_catalog_version": 43,
    "results": [
      {
        "client_uuid": "01937c30-0011-7b00-91aa-45e001234567",
        "status": "synced_with_conflict",
        "transaction_id": 9105,
        "receipt_number": "INV-KMG-20261201-0043",
        "conflict": {
          "id": 7,
          "type": "negative_stock",
          "message": "Transaksi diterima, stok varian #102 menjadi -1. Tinjau di menu Konflik Sinkronisasi."
        }
      }
    ]
  }
}
```

## 5. Endpoint Terencana Fase 5 (Supply Chain & Inter-Outlet)

- `/api/v1/inventory/opnames` (`GET`, `POST`, `PATCH /{id}/items`, `POST /{id}/complete`)
- `/api/v1/suppliers` (`GET`, `POST`, `PATCH /{id}`, `DELETE /{id}`)
- `/api/v1/purchase-orders` (`GET`, `POST`, `PATCH /{id}`, `POST /{id}/receive`, `POST /{id}/cancel`)
- `/api/v1/stock-transfers` (`GET`, `POST`, `POST /{id}/dispatch`, `POST /{id}/receive`, `POST /{id}/cancel`)
