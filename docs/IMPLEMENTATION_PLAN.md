# Phased Implementation Plan: NexPOS

## 1. Strategi Eksekusi: Vertical Slices Terverifikasi

Implementasi dibagi dalam fase-fase vertikal kecil. Setiap fase menghasilkan fungsionalitas nyata (migrasi DB + API + UI sesuai `DESIGN.md` + pengujian otomatis) yang langsung dapat dijalankan dan diverifikasi, bukan membangun seluruh skema atau seluruh tampilan kosong terlebih dahulu.

### Prasyarat Lingkungan Lokal (Terverifikasi)
Berdasarkan pemeriksaan lingkungan lokal saat ini:
- **Tersedia**: Node.js `v22.20.0`, npm `11.9.0`, PHP `8.4.7` (via Laravel Herd), Composer `2.8.8`, Git `2.45.1`, Docker CLI.
- **Perlu disiapkan di Fase 0**:
  - Jalankan **MySQL 8** melalui `docker-compose.yml` (karena `mysqld` tidak terpasang langsung di PATH lokal), menyediakan dua database terpisah: `nexpos` (dev) dan `nexpos_test` (PHPUnit).
  - Catatan minor Herd CLI: PHP CLI saat ini menampilkan peringatan startup karena ekstensi opsional `php_redis-8.4.dll` dan `php_mongodb-8.4.dll` tidak ada di instalasi Herd; NexPOS tidak memakai Redis maupun MongoDB di MVP sehingga tidak menghambat eksekusi, namun sebaiknya dinonaktifkan di `php.ini` Herd agar output terminal PHPUnit tetap bersih.

## 2. Peta Fase & Pemetaan 25 Modul Produk

| Fase | Fokus Utama | Modul Tercakup (#) | Status Target |
|---|---|---|---|
| **Fase 0** | Fondasi Monorepo, MySQL 8 Docker, Token Desain, Auth Shell | Infrastruktur & Scaffolding | Siap bangun fitur |
| **Fase 1** | Tenancy, Auth, PIN, Karyawan, RBAC, Multi-Outlet, Pengaturan | #1, #16, #17, #19, #25 | Dasar administrasi berjalan |
| **Fase 2** | Katalog Produk, Kategori, Varian, Inventori & Penyesuaian Stok | #4, #5, #6, #7 | Manajemen barang & stok akurat |
| **Fase 3** | Shift & Kas, POS Inti, Pelanggan, Diskon, Pembayaran, Riwayat, Void/Refund, Struk | #3, #11, #12, #13, #14, #15, #18, #23 | Toko dapat berjualan penuh (online) |
| **Fase 4** | PWA & Offline-First Sync, Dashboard Operasional, Analitik & Laporan Keuangan | #2, #21, #22, #24 | **Gerbang Rilis MVP (21/25 modul)** |
| **Fase 5** | Supply Chain & Stok Multi-Outlet: Opname, Supplier, PO, Transfer Antar-Outlet | #8, #9, #10, #20 | **Cakupan Penuh 25/25 modul** |
| **Fase 6** | Promo Lanjutan, Loyalitas, Queue Ekspor Besar, Adaptor Payment Resmi (opsional) | Peningkatan Pasca-Rilis | Sesuai kebutuhan pasar |

---

## 3. Rincian Setiap Fase & Kriteria Selesai (Exit Criteria)

### Fase 0: Fondasi Monorepo & Sistem Desain
- **Deliverables**:
  - `docker-compose.yml` untuk MySQL 8 (`nexpos` + `nexpos_test`).
  - `backend/`: Instalasi Laravel 13 + Sanctum v4 (`php artisan install:api`), konfigurasi Sanctum SPA Cookie, CORS, timezone UTC, standar respons JSON error, serta Laravel Pint.
  - `frontend/`: Instalasi Vite + React + TypeScript strict + Tailwind CSS v4 + `npx shadcn@latest init` (`--base radix`) + komponen inti `shadcn/ui` + Lucide React + TanStack Query + Zustand + React Hook Form + Zod + Dexie + `vite-plugin-pwa` + Vitest + Playwright.
  - Penerapan seluruh token warna mode terang & gelap (terverifikasi WCAG AA), font `Plus Jakarta Sans` + `IBM Plex Mono`, dan komponen `AppShell` responsif 3 rentang layar dari [DESIGN.md](../DESIGN.md).
- **Exit Criteria**: `php artisan test`, `tsc --noEmit`, `npm run build`, dan `npm run test` lulus dengan nol error; mode terang/gelap dan shell navigasi terverifikasi di desktop, tablet, dan smartphone.

### Fase 1: Multi-Tenant, Auth, RBAC, Outlet & Pengaturan (#1, #16, #17, #19, #25)
- **Deliverables**:
  - Migrasi & seeder: `tenants`, `tenant_settings`, `outlets`, `roles`, `permissions`, `role_permission`, `users`, `outlet_user`, `payment_methods`, `audit_logs`.
  - Middleware `ResolveTenant`, `ResolveOutlet`, `CheckPermission`, trait `BelongsToTenant`, dan `AuditLogger`.
  - Endpoint & UI: Login email/password, ganti kasir PIN 6 digit, verifikasi PIN supervisor, pemilih outlet aktif, manajemen Outlet, manajemen Karyawan + Role, Pengaturan Branding (`NexPOS` configurable), Pajak/Service/Pembulatan IDR, dan Metode Pembayaran.
- **Exit Criteria**: `TenantIsolationTest` & `RbacAndPinOverrideTest` lulus penuh pada MySQL 8; seluruh navigasi hanya menampilkan menu yang sudah dibangun dan sesuai role (R-24).

### Fase 2: Katalog, Varian, Inventori & Penyesuaian Stok (#4, #5, #6, #7)
- **Deliverables**:
  - Migrasi: `categories`, `products`, `product_variants`, `outlet_product_prices`, `product_price_histories`, `outlet_stocks`, `stock_movements`, `stock_adjustments`, `stock_adjustment_items`.
  - Layanan domain: `StockLedgerService` (dengan `lockForUpdate()` terurut) dan pencatatan otomatis `product_price_histories` + kenaikan `tenants.catalog_version` setiap perubahan harga/produk.
  - UI Bahasa Indonesia lengkap (Empty/Loading/Error states): CRUD Kategori, CRUD Produk + Varian + Harga per Outlet, halaman Saldo Stok (filter Menipis/Habis), Buku Besar Mutasi Stok, dan Form Penyesuaian Stok.
- **Exit Criteria**: Tes PHPUnit memastikan perubahan harga selalu membentuk riwayat versi katalog, mutasi stok bersifat append-only, dan isolasi tenant berlaku pada seluruh endpoint katalog & stok.

### Fase 3: Shift, POS Inti, Pembayaran, Void/Refund & Struk (#3, #11, #12, #13, #14, #15, #18, #23)
- **Deliverables**:
  - Migrasi: `shifts`, `shift_cash_movements`, `customers`, `discounts`, `receipt_sequences`, `transactions`, `transaction_items`, `transaction_payments`, `refunds`, `refund_items`, `parked_orders`.
  - Layanan domain: `TransactionCalculator` (server-authoritative integer Rupiah), `CreateTransactionAction`, `VoidTransactionAction`, `CreateRefundAction`, `ShiftReconciliationService`.
  - UI Layar POS responsif 3 rentang (HP Drawer, Tablet 58/42 split, Desktop 65/35 split + shortcut `F2`/`F4`/`F8`/`Esc`), barcode scanner HID hook, pilih varian cepat, tahan pesanan, pelanggan cepat, diskon preset & manual (+ PIN override), split payment & keypad nominal cepat IDR, Riwayat Transaksi, alur Void & Partial/Full Refund, Buka/Kas Masuk-Keluar/Tutup Shift, serta Cetak Struk Termal 58mm/80mm + tombol salin/WhatsApp `wa.me`.
- **Exit Criteria**: `TransactionCalculatorTest`, `TransactionAndStockTest`, `VoidAndRefundTest`, `ShiftReconciliationTest`, dan Playwright `pos-shift-lifecycle` + `void-refund-supervisor` seluruhnya PASS.

### Fase 4: Offline-First PWA Sync, Dashboard & Laporan Keuangan (#2, #21, #22, #24, Gerbang MVP)
- **Deliverables**:
  - Migrasi: `sync_batches`, `sync_conflicts`.
  - Backend: `/sync/bootstrap`, `/sync/changes`, `OfflineSyncReconciler` (`/sync/transactions/batch`), resolusi konflik (`/sync/conflicts`), serta endpoint agregasi Dashboard, Analitik Penjualan, Laporan Keuangan (Laba Kotor berdasar HPP, Pajak, Shift), dan Ekspor CSV.
  - Frontend: Skema Dexie `nexpos_db`, sinkronisasi otomatis & manual, indikator status koneksi/antrean di header, layar POS membaca katalog dari Dexie agar tetap instan saat offline, layar Tinjauan Konflik Sinkronisasi, Dashboard Operasional berbasis data nyata, serta halaman Laporan + Grafik Recharts (`shadcn/ui Chart`) + unduh CSV.
- **Exit Criteria (MVP Release Gate)**:
  - `OfflineSyncReconciliationTest`, seluruh Vitest (`fake-indexeddb`), dan seluruh 4 skenario Playwright E2E (`pos-offline-sync`, `responsive-a11y-gate`, dll.) lulus tanpa console error.
  - Audit lengkap 4-blok `anti-slop` Delivery Gate lulus 100% pada seluruh halaman MVP (light & dark mode; phone, tablet, desktop).

### Fase 5: Supply Chain & Transfer Stok Antar-Outlet (#8, #9, #10, #20)
- **Deliverables**:
  - Migrasi & API + UI untuk `stock_opnames`, `suppliers`, `purchase_orders` (penerimaan parsial/penuh + update HPP rata-rata tertimbang), dan `stock_transfers` (`draft` -> `in_transit` -> `received`).
  - Integrasi penuh seluruh alur stok baru ke `StockLedgerService` dan `audit_logs`.
- **Exit Criteria**: PHPUnit untuk alur opname variance, penerimaan PO parsial + perhitungan HPP rata-rata tertimbang, serta transfer antar-outlet (memastikan stok sumber berkurang saat dikirim dan tujuan bertambah saat diterima) lulus seluruhnya.

### Fase 6: Peningkatan Pasca-Rilis (Berdasarkan Validasi Pengguna)
- Hanya dikerjakan setelah umpan balik pengguna nyata: mesin promo kompleks (BOGO/bundle), poin loyalitas, pemrosesan ekspor besar via Laravel Database Queue bila ekspor sinkron melampaui 5 detik, dan adaptor payment gateway resmi bila kredensial merchant sudah tersedia.
