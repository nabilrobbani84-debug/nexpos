# Security & Tenant Isolation Specification: NexPOS

## 1. Model Ancaman Khusus Aplikasi POS Cloud

Desain keamanan NexPOS menargetkan tujuh ancaman utama operasional kasir dan SaaS multi-tenant:

| Ancaman | Dampak Bisnis | Mitigasi Utama |
|---|---|---|
| **Kebocoran Data Lintas Tenant (IDOR)** | Outlet/bisnis lain membaca omzet, HPP, atau data pelanggan | Isolasi 4 lapis: `TenantContext`, Eloquent Global Scope, `OutletGuard`, dan `Rule::exists` terikat `tenant_id` |
| **Manipulasi Harga / Diskon di Sisi Klien** | Kerugian finansial akibat modifikasi request API atau IndexedDB | `TransactionCalculator` server-authoritative, verifikasi `product_price_histories`, karantina payload offline tidak valid |
| **Kecurangan Internal Kasir (Void/Refund/Skimming)** | Pencurian uang laci melalui pembatalan transaksi diam-diam | Persetujuan PIN Supervisor sekali pakai, tutup shift dengan selisih kas aktual, `audit_logs` immutable |
| **Brute-Force Login & PIN 6 Digit** | Pengambilalihan akun kasir atau Manajer di tablet bersama | Hashing Argon2id, rate limit per IP+akun, penguncian 15 menit setelah 5 gagal PIN |
| **Pencurian Token via XSS** | Pengambilalihan sesi API dari browser kasir | Laravel Sanctum SPA Cookie (`HttpOnly`, `Secure`, `SameSite=Lax`) tanpa menyimpan bearer token di `localStorage` |
| **Pembajakan Sesi pada Tablet Kasir Bersama** | Kasir B memakai sesi Kasir A atau Owner yang lupa logout | Pergantian kasir cepat via PIN, auto-lock layar kasir yang dapat dikonfigurasi, pembersihan IndexedDB saat logout penuh |
| **Replay / Duplikasi Transaksi Offline** | Pemotongan stok ganda atau omzet tercatat dua kali | Indeks unik `UNIQUE(tenant_id, client_uuid)` dan tabel `sync_batches` dengan `Idempotency-Key` |

## 2. Autentikasi & Manajemen Sesi

### 2.1 Laravel Sanctum SPA Cookie Auth
- Frontend PWA dan API disajikan pada root domain yang sama (mis. `app.domain.id` dan `api.domain.id` atau reverse proxy `/api/*`) agar Sanctum SPA Cookie bekerja dengan `HttpOnly`, `Secure` (HTTPS di produksi), `SameSite=Lax`, dan proteksi CSRF otomatis (`/sanctum/csrf-cookie`).
- Tidak ada token rahasia atau hash password/PIN yang disimpan di `localStorage`, `sessionStorage`, atau `IndexedDB`.
- Password dan PIN di-hash dengan **Argon2id** (`PASSWORD_ARGON2ID`).

### 2.2 PIN Kasir & Persetujuan Supervisor
- **Ganti Kasir (`/auth/pin-switch`)**: Memungkinkan pergantian cepat antar staf yang ditugaskan di outlet aktif pada perangkat kasir bersama tanpa mengetik ulang email/password panjang.
- **Supervisor Override (`/auth/verify-supervisor-pin`)**: Saat kasir melakukan Void, Refund, atau diskon melebihi `role.max_discount_bps`, Manajer/Owner memasukkan PIN 6 digit. Server memverifikasi PIN terhadap user berizin pada tenant & outlet yang sama, lalu mengeluarkan token persetujuan sekali pakai (random 32 byte, berlaku 60 detik, terikat pada `outlet_id` dan `action`). Setelah dipakai satu kali, token hangus dan `approved_by_user_id` tercatat di transaksi/refund serta `audit_logs`.
- **Proteksi Brute-Force**:
  - Login email/password: maks 5 percobaan per menit per `(email, IP)` (`HTTP 429`).
  - Verifikasi PIN: maks 5 gagal berturut-turut per user -> akun PIN terkunci 15 menit (`pin_locked_until`) dan mencatat `audit_logs(action='auth.pin_locked', severity='high')`.

### 2.3 Batasan Keamanan Mode Offline (Transparan & Aman)
- Saat browser kehilangan koneksi internet, kasir tetap dapat menggunakan snapshot katalog dan shift aktif lokal di IndexedDB untuk melayani transaksi kasir.
- Ketika koneksi kembali dan sesi cookie ternyata sudah kedaluwarsa (`HTTP 401`), aplikasi menampilkan dialog login ulang **tanpa menghapus outbox IndexedDB** sehingga tidak ada transaksi offline yang hilang; setelah login berhasil sebagai akun dalam tenant & outlet yang sama, sinkronisasi outbox dilanjutkan.
- Saat tombol `Keluar (Logout)` ditekan: jika masih ada antrean outbox `pending`, sistem memperingatkan pengguna untuk menyinkronkan terlebih dahulu sebelum membersihkan data lokal IndexedDB guna mencegah kebocoran data pada perangkat bersama.

## 3. Isolasi Multi-Tenant & Otorisasi (Defense in Depth)

1. **Lapis 1 (Konteks Tenant dari Sesi)**: `ResolveTenantMiddleware` mengambil `tenant_id` murni dari `auth()->user()->tenant_id` dan mengikatkannya pada container request. Parameter `tenant_id` dari body, query string, atau header klien selalu diabaikan.
2. **Lapis 2 (Eloquent Global Scope)**: Trait `BelongsToTenant` memasang `TenantScope` otomatis pada setiap query `SELECT` dan mengisi `tenant_id` otomatis saat `creating`.
3. **Lapis 3 (Validasi Outlet)**: `ResolveOutletMiddleware` memastikan `X-Outlet-Id` benar-benar milik `tenant_id` aktif DAN pengguna terdaftar pada `outlet_user` (atau memiliki role `owner`/`accountant`). Kegagalan mengembalikan `403 Forbidden` atau `404 Not Found`.
4. **Lapis 4 (Validasi Relasi di FormRequest)**: Seluruh validasi foreign key (`product_variant_id`, `category_id`, `customer_id`, `discount_id`, `payment_method_id`, `shift_id`) wajib memakai aturan terikat tenant:
   ```php
   Rule::exists('product_variants', 'id')->where('tenant_id', $tenantId)
   ```
   Akses ID milik tenant lain selalu mengembalikan `404 Not Found` (bukan `403` yang membocorkan keberadaan ID).
5. **RBAC Granular**: Setiap aksi controller dilindungi Policy / `CheckPermissionMiddleware` sesuai matriks izin pada [PRD.md](../PRD.md).

## 4. Integritas Finansial & Jejak Audit (`audit_logs`)

Tabel `audit_logs` bersifat append-only (tanpa endpoint edit/hapus di aplikasi) dan wajib mencatat:
- Autentikasi: `auth.login_failed`, `auth.pin_failed`, `auth.pin_locked`.
- Katalog & Harga: `product.price_changed` (before/after harga & HPP), `discount.created`, `discount.updated`.
- Transaksi Sensitif: `transaction.discount_override`, `transaction.voided`, `transaction.refunded`.
- Stok & Shift: `stock.adjusted`, `shift.closed_with_variance`, `stock.opname_completed` (Fase 5).
- Sinkronisasi Offline: `sync.payload_quarantined` (`severity: high`), `sync.conflict_resolved`.
- Akses & Konfigurasi: `employee.role_changed`, `employee.pin_reset`, `settings.tax_updated`.

## 5. Keamanan Aplikasi, Privasi Data & Header HTTP

- **Validasi Input Berlapis**: Zod di frontend (UX cepat) dan Laravel `FormRequest` strict di backend (trust boundary). Dilarang menggunakan `$request->all()` untuk mass-assignment; selalu pakai `$request->validated()`.
- **Proteksi XSS & Injection**: Query parameter binding penuh via Eloquent/Query Builder; tidak ada raw SQL yang menyambung input user; React escape output secara default; hindari `dangerouslySetInnerHTML`.
- **Header Keamanan Produksi**:
  - `Content-Security-Policy` ketat (membatasi `script-src`, `connect-src`, `img-src`, melarang inline script).
  - `Strict-Transport-Security: max-age=31536000; includeSubDomains` (HTTPS wajib).
  - `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`.
- **CORS Terbatas**: `config/cors.php` hanya mengizinkan origin frontend resmi (`supports_credentials => true`), tidak pernah wildcard `*`.
- **Privasi Data Pelanggan (UU PDP Indonesia)**: Hanya menyimpan data minimum operasional (nama, nomor HP opsional, email opsional), tanpa data kartu kredit/CVV (karena pembayaran EDC/QRIS non-tunai dicatat melalui nomor referensi manual saja), dan tidak menuliskan nomor HP/email pelanggan ke file log aplikasi.
