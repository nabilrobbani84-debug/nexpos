# Testing & Quality Verification Strategy: NexPOS

## 1. Filosofi Pengujian (Pragmatis & Berdampak Tinggi)

Mengikuti prinsip `ponytail` ("kode non-trivial tanpa pengujian belum selesai"), pengujian dipusatkan pada logika yang paling mahal bila rusak: perhitungan uang Rupiah, akurasi stok di bawah konkurensi, isolasi multi-tenant, hak akses RBAC, sinkronisasi offline-first, dan alur kasir lintas perangkat. Tidak menulis tes tautologis (mis. menguji getter model atau snapshot markup rapuh).

## 2. Piramida & Toolchain Pengujian

| Lapisan | Tool | Database / Lingkungan | Fokus Utama |
|---|---|---|---|
| **Backend Unit** | PHPUnit 11+ | Tanpa DB (pure PHP) | `TransactionCalculator`, pembulatan IDR, perhitungan diskon/PPN/service, kalkulasi proporsional refund |
| **Backend Feature & Integration** | PHPUnit + Laravel Testing | **MySQL 8 test DB** (via `docker-compose.yml`) | Isolasi tenant, RBAC & PIN override, atomisitas transaksi + `lockForUpdate()`, idempotensi, offline sync & konflik |
| **Frontend Unit & Component** | Vitest + React Testing Library + `fake-indexeddb` | jsdom | Format IDR, parser barcode scanner, state keranjang Zustand, antrean outbox Dexie, state UI wajib (Empty/Loading/Error), aksesibilitas keyboard |
| **End-to-End (E2E)** | Playwright | Backend API + Frontend build nyata | Alur kasir penuh (Buka Shift -> Jual -> Offline -> Sync -> Void/Refund -> Tutup Shift), 3 breakpoint responsif, mode terang & gelap |

> **Mengapa PHPUnit memakai MySQL 8 (bukan SQLite in-memory)**: Fitur kunci NexPOS bergantung pada perilaku MySQL 8 InnoDB (`SELECT ... FOR UPDATE`, tipe `BIGINT` & `ENUM`, indeks unik komposit, dan kolasi). Pengujian integrasi pada MySQL 8 mencegah bug produksi yang lolos di SQLite.

## 3. Matriks Kasus Uji Wajib

### 3.1 Backend Unit Tests (`backend/tests/Unit/`)
- **`TransactionCalculatorTest`**:
  - Harga satuan diambil dari katalog server, mengabaikan total klien.
  - Diskon item `%` (basis points) dan nominal `Rp`, pembulatan `round_half_up`.
  - Kombinasi diskon item + diskon order + service charge + PPN eksklusif (`tax_inclusive=false`) vs PPN inklusif (`tax_inclusive=true`).
  - Item campur kena pajak (`is_taxable=true`) dan bebas pajak (`is_taxable=false`).
  - Pembulatan IDR (`none`, `nearest_100`, `nearest_500`, `down_100`).
  - Split payment (QRIS + Tunai) menghasilkan kembalian hanya dari komponen tunai; menolak bila total non-tunai melebihi `grand_total` atau `total_paid < grand_total`.
  - Tidak ada galat floating-point pada nilai besar (mis. transaksi Rp 500.000.000).

### 3.2 Backend Feature Tests (`backend/tests/Feature/`)
- **`TenantIsolationTest`**:
  - User Tenant A mencoba GET/PATCH/DELETE produk, transaksi, shift, pelanggan, laporan, dan header `X-Outlet-Id` milik Tenant B -> wajib `404` atau `403`.
  - User mencoba membuat transaksi menggunakan `product_variant_id` atau `payment_method_id` milik Tenant B -> wajib `422` (validasi tenant-scoped).
- **`RbacAndPinOverrideTest`**:
  - Kasir ditolak mengakses laporan keuangan, manajemen karyawan, dan stock adjustment (`403`).
  - Kasir memberi diskon > batas role tanpa PIN supervisor -> ditolak (`403`); dengan `supervisor_approval_token` sah -> berhasil dan `approved_by_user_id` tercatat di transaksi & `audit_logs`.
  - Token persetujuan supervisor tidak dapat dipakai ulang (single-use) dan kedaluwarsa setelah 60 detik.
  - 5 kali gagal PIN mengunci akun PIN selama 15 menit dan menulis `audit_logs`.
- **`TransactionAndStockTest`**:
  - Membuat transaksi memotong `outlet_stocks` dan menulis `stock_movements(type='sale')` secara atomik.
  - Mengirim ulang request dengan `Idempotency-Key` / `client_uuid` sama mengembalikan transaksi awal tanpa mengurangi stok dua kali.
  - Produk `track_stock=false` tetap bisa dijual walau stok 0; produk `track_stock=true` dengan stok kurang ditolak (`422`) pada transaksi online.
  - Rollback penuh jika salah satu item gagal validasi.
- **`VoidAndRefundTest`**:
  - Void mengembalikan stok jika `restock_items=true`, tidak mengembalikan jika `false`, dan mengubah status ke `voided`.
  - Partial refund menghitung batas maksimal sisa kuantitas per item; permintaan refund melebihi kuantitas terjual ditolak (`422`).
  - Refund tunai otomatis memengaruhi perhitungan `expected_cash` shift aktif.
- **`ShiftReconciliationTest`**:
  - Kasir tidak bisa membuat transaksi tanpa shift `open`.
  - `expected_cash = opening_cash + cash_sales - cash_refunds + cash_in - cash_out`.
  - Tutup shift dengan `actual_cash != expected_cash` mencatat `cash_variance` dan entri `audit_logs`.
- **`OfflineSyncReconciliationTest`**:
  - Batch sync dengan harga cocok `catalog_version` lama (walau harga baru sudah naik) -> tersimpan dengan harga versi tersebut + konflik informasi `price_drift`.
  - Batch sync dengan stok server 0 -> transaksi tetap tersimpan, stok menjadi negatif, dan `sync_conflicts(type='negative_stock')` dibuat.
  - Batch sync dengan payload harga/diskon dimanipulasi klien -> dikarantina ke `sync_conflicts(type='price_or_policy_mismatch')` + `audit_logs(severity='high')`, tidak dibukukan otomatis.
  - Retry batch dengan `Idempotency-Key` sama menghasilkan respons idempoten (`already_synced`).

### 3.3 Frontend Tests (`frontend/src/**/*.test.ts(x)`)
- **Pure logic**: `formatIdr` (positif, nol, negatif), parser input cepat `useBarcodeScanner`, skema validasi Zod form produk/shift/pembayaran.
- **Dexie Outbox (`fake-indexeddb`)**: Menambah transaksi offline, menandai `syncing` -> `synced` / `conflict` / `quarantined`, retry backoff saat `fetch` gagal jaringan, perlindungan agar tidak menghapus outbox saat re-auth.
- **Komponen UI & Aksesibilitas**: Verifikasi state Empty, Loading, dan Error (R-27) pada layar Produk, Riwayat Transaksi, dan POS; navigasi keyboard (`Enter`, `Escape`) pada modal Pembayaran dan pilih Varian; tidak ada dead button.

### 3.4 Playwright E2E Journeys (`frontend/e2e/`)
1. **`pos-shift-lifecycle.spec.ts`**: Login -> Buka Shift -> Pilih produk + varian + diskon dalam batas -> Split payment Tunai & QRIS -> Verifikasi pratinjau struk 58mm/80mm -> Tutup Shift dan cek selisih kas.
2. **`pos-offline-sync.spec.ts`**: Sinkronisasi katalog -> Aktifkan `context.setOffline(true)` -> Reload halaman (verifikasi PWA cache) -> Selesaikan 2 transaksi tunai offline -> Verifikasi badge `Offline · 2 menunggu` -> `context.setOffline(false)` -> Verifikasi sinkronisasi otomatis -> Cek kedua transaksi muncul di Riwayat Transaksi server dan stok berkurang.
3. **`void-refund-supervisor.spec.ts`**: Kasir memproses refund parsial -> Modal PIN Supervisor muncul -> Masukkan PIN Manajer -> Verifikasi status `Sebagian Direfund`, stok kembali, dan muncul di Audit Log.
4. **`responsive-a11y-gate.spec.ts`**: Membuka rute utama pada viewport smartphone (`390x844`), tablet (`820x1180`), dan desktop (`1280x800`) dalam mode terang & gelap; memastikan `scrollWidth <= clientWidth` (nol overflow horizontal, R-03), semua tombol utama berukuran >= 44px, serta nol error di console browser (R-35).

## 4. Perintah Verifikasi & Gerbang CI

Setiap fase dan Pull Request wajib lulus seluruh perintah berikut sebelum dinyatakan selesai:

```bash
# Backend (di folder backend/)
./vendor/bin/pint --test            # Format kode PSR-12 / Laravel style
php artisan test                    # PHPUnit Unit + Feature terhadap MySQL 8 test DB

# Frontend (di folder frontend/)
npx tsc --noEmit                    # TypeScript strict check tanpa error
npm run lint                        # ESLint
npm run test                        # Vitest + React Testing Library
npm run build                       # Vite production + PWA manifest/SW build

# End-to-End (setelah backend + frontend berjalan)
npx playwright test                 # E2E journeys + responsive & console-error checks
```
