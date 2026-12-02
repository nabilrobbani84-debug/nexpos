# Product Requirements Document (PRD): NexPOS

> **Versi Dokumen**: 2.0 (Phase 1 Product Discovery)
> **Status**: Siap Review Sebelum Implementasi
> **Produk**: NexPOS (nama dan branding dapat dikonfigurasi per bisnis)
> **Bahasa Utama UI**: Bahasa Indonesia
> **Mata Uang & Zona Waktu Default**: IDR (Rupiah, integer penuh) | `Asia/Jakarta` (WIB)

---

## 1. Executive Summary

**NexPOS** adalah aplikasi Point of Sale (POS) berbasis cloud yang dirancang untuk UMKM, toko retail, coffee shop, kedai F&B counter-service, dan bisnis berkembang di Indonesia. NexPOS memadukan kecepatan operasional kasir lintas perangkat (desktop, tablet, smartphone) dengan akurasi stok, kontrol kas shift, hak akses peran yang ketat, serta ketahanan transaksi saat internet terputus (PWA offline-first pada tahap P1).

Dokumen ini disusun sebagai spesifikasi operasional lengkap yang dapat langsung digunakan tim engineering dan QA untuk menyusun skema database, kontrak API, antarmuka pengguna, dan skenario pengujian. Seluruh kemampuan diprioritaskan secara disiplin ke dalam **P0 (MVP, 13 fitur inti)**, **P1 (Pengembangan Lanjutan & Ketahanan Operasional, 10 fitur)**, dan **P2 (Skala Multi-Outlet & Integrasi Resmi, 7 fitur)**. Tidak ada integrasi pembayaran atau QRIS yang diklaim aktif sebelum penyedia resmi dan kredensial produksi tersedia.

---

## 2. Product Vision

Menjadi perangkat kasir dan operasional toko berbasis cloud yang ringkas, andal, dan akurat secara finansial bagi pelaku usaha Indonesia, sehingga pemilik bisnis dapat mengendalikan penjualan, stok, dan kas dari satu sistem tanpa kerumitan ERP dan tanpa ketergantungan pada perangkat kasir tertutup.

---

## 3. Product Goals

1. **Kecepatan Kasir di Jam Sibuk**: Menyederhanakan alur pilih produk hingga cetak struk dalam sesedikit mungkin ketukan agar antrean pelanggan bergerak cepat dan kesalahan input turun.
2. **Integritas Finansial Mutlak**: Menjamin seluruh perhitungan harga, diskon, pajak, pembulatan Rupiah, kembalian, dan refund divalidasi di server menggunakan bilangan bulat Rupiah (`integer`/`BIGINT`), tanpa floating-point.
3. **Akurasi Inventori Berbasis Buku Besar**: Memastikan setiap penjualan, pembatalan, penyesuaian, pembelian, dan stock opname menghasilkan mutasi stok yang dapat diaudit.
4. **Kontrol Internal & Pencegahan Kebocoran**: Memisahkan kewenangan antar 6 peran pengguna, melindungi aksi sensitif (void, refund, diskon berlebih, penyesuaian stok), dan membandingkan kas sistem terhadap kas fisik laci.
5. **Pengiriman Bertahap Tanpa Overengineering**: Meluncurkan MVP (P0) yang benar-benar bisa dipakai berjualan terlebih dahulu, lalu memperluas ke operasional lanjutan/offline (P1) dan multi-outlet/integrasi resmi (P2) tanpa migrasi destruktif.

---

## 4. Target Users

| Segmen Usaha | Karakteristik Operasional | Skala Awal Target |
|---|---|---|
| **Toko Retail UMKM** | Minimarket mandiri, toko kelontong modern, apotek ringan, toko aksesoris/fashion dengan puluhan hingga ribuan SKU dan barcode | 1-3 kasir, 1-5 outlet |
| **Coffee Shop & Kedai Minuman** | Transaksi cepat berulang, produk bervarian (ukuran, panas/dingin), catatan pesanan, kombinasi pembayaran tunai dan QRIS/transfer | 1-2 tablet kasir per gerai |
| **Restoran Cepat Saji / Counter-Service** | Pembayaran di muka (pay-at-counter), antrean jam makan siang padat, pencatatan biaya harian (petty cash) dan tutup shift ketat | 1-3 terminal kasir |
| **Bisnis Multi-Outlet Berkembang (P2)** | Pemilik dengan 2+ cabang yang membutuhkan pemantauan omzet terpusat, penyesuaian harga per cabang, dan transfer stok antar-outlet | 2-20 outlet |

---

## 5. User Personas & Matriks Hak Akses

NexPOS mendefinisikan **6 persona pengguna** yang dipetakan langsung ke 6 role sistem RBAC:

### 5.1 Profil Persona

| Persona (Role Code) | Kebutuhan Utama | Kendala di Lapangan | Aktivitas Harian | Hak Akses Utama |
|---|---|---|---|---|
| **1. Business Owner** (`owner`) | Visibilitas omzet, margin laba kotor, kontrol harga & diskon, keamanan dari kecurangan kasir, ekspansi outlet | Tidak selalu berada di toko; laporan manual di kertas/spreadsheet rawan selisih dan terlambat | Memantau ringkasan penjualan harian, meninjau selisih kas shift, menyetujui perubahan kebijakan harga/pajak, mengelola akses staf | Akses penuh seluruh modul, pengaturan bisnis/branding/pajak, semua outlet (P2), audit log, dan ekspor data |
| **2. Business Admin** (`business_admin`) | Mengelola master data produk, kategori, harga, promo, supplier, dan akun pegawai atas nama pemilik tanpa mengubah konfigurasi kepemilikan/billing inti | Perubahan harga dan input katalog puluhan produk memakan waktu bila hanya bisa dilakukan Owner | Membuat/memperbarui katalog & kategori, mengatur harga/HPP, mendaftarkan pegawai & role operasional, memproses PO & data supplier | Kelola katalog, kategori, diskon, pelanggan, supplier, PO, pegawai (kecuali membuat/menghapus Owner), lihat laporan operasional |
| **3. Store Manager** (`store_manager`) | Mengawasi operasional harian gerai, mengatasi masalah di kasir (void/refund/diskon), memastikan stok dan kas shift cocok | Harus cepat memberi persetujuan di meja kasir tanpa membocorkan akun Owner; sering terjadi selisih stok saat jam ramai | Membuka/memeriksa shift kasir, memberi persetujuan void/refund/diskon via PIN, menyetujui penyesuaian stok & stock opname, merekap tutup shift harian | Operasional POS penuh, persetujuan void/refund/diskon sampai batas manajer, manajemen stok/opname/PO gerai sendiri, laporan penjualan gerai |
| **4. Cashier** (`cashier`) | Memproses penjualan secepat mungkin, menghitung kembalian tanpa salah, mencatat pembayaran non-tunai, mencetak/mengirim struk | Antrean panjang memicu salah ketuk; internet toko kadang tidak stabil; bingung jika layar terlalu rumit | Membuka shift (P1), memindai/memilih item ke keranjang, menerima pembayaran tunai/non-tunai, mencetak struk, melihat riwayat transaksi shift sendiri, menutup shift | Akses layar POS, keranjang, pembayaran, cetak/salin struk, tambah/cari pelanggan (P1), buka/tutup shift sendiri (P1), tanpa akses ubah harga/HPP atau laporan laba |
| **5. Inventory Staff** (`inventory_staff`) | Menjaga ketersediaan stok barang, mencatat barang masuk dari supplier, mendeteksi stok menipis/rusak, melaksanakan stock opname | Stok fisik sering tidak cocok dengan catatan penjualan; penerimaan barang parsial dari supplier sering tercecer | Memantau daftar stok menipis, mencatat penyesuaian stok (rusak/kedaluwarsa), membuat & menerima PO (P1), menghitung stock opname (P1), memproses transfer stok (P2) | Baca produk/kategori, baca kartu & mutasi stok, buat penyesuaian stok, kelola supplier/PO/opname (persetujuan final oleh Manager/Admin/Owner), tanpa akses laporan keuangan & void |
| **6. Accountant** (`accountant`) | Rekonsiliasi penjualan harian per metode bayar (tunai, EDC, QRIS, transfer), pembukuan pajak PPN, verifikasi HPP, pengeluaran toko, dan selisih kas | Data kasir sering tercampur antara tunai dan non-tunai; kesulitan mengecek transaksi yang di-void/refund dan mencocokkan mutasi bank | Menarik laporan penjualan, rekap metode pembayaran, laporan laba kotor, laporan pajak, laporan shift & selisih kas, catatan pengeluaran (P1), ekspor CSV | Akses baca penuh (read-only) ke riwayat transaksi, shift, pengeluaran, laporan penjualan/keuangan, audit log, dan ekspor CSV; tanpa hak ubah transaksi/katalog |

### 5.2 Matriks Hak Akses (RBAC)

| Modul / Aksi | Owner | Business Admin | Store Manager | Cashier | Inventory Staff | Accountant |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Pengaturan Profil Bisnis, Pajak, Pembulatan, Metode Bayar | Penuh | Edit (non-ownership) | Baca | - | - | Baca |
| Manajemen Pegawai & Penetapan Role | Penuh | Kelola (non-Owner) | Staf gerai sendiri | - | - | - |
| Kategori & Produk (CRUD + Harga) | Penuh | Penuh | Edit (gerai sendiri) | Baca | Baca | Baca |
| Ubah HPP / COGS Produk | Ya | Ya | Opsional (default tidak) | - | Saat terima PO | Baca |
| Transaksi POS (Keranjang, Checkout, Bayar, Struk) | Ya | Ya | Ya | Ya | - | - |
| Riwayat Transaksi & Cetak Ulang Struk | Semua | Semua | Gerai sendiri | Gerai/shift sendiri | - | Semua (Baca) |
| Void & Refund Transaksi (P1) | Ya | Ya | Ya (atau PIN Override) | Butuh PIN Supervisor | - | Baca |
| Diskon Manual di POS (P1) | Tanpa batas | Maks. 50% | Maks. 50% (konfigurabel) | Maks. 10% (konfigurabel) | - | - |
| Inventori: Lihat Saldo & Mutasi Stok | Semua | Semua | Gerai sendiri | Baca stok gerai | Gerai ditugaskan | Semua (Baca) |
| Penyesuaian Stok (Adjustment) | Ya | Ya | Ya | - | Ya (perlu alasan) | Baca |
| Supplier, PO & Stock Opname (P1) | Penuh | Penuh | Approve & Kelola | - | Draft & Receive | Baca |
| Shift Management & Kas Laci (P1) | Semua | Semua | Gerai sendiri | Shift sendiri | - | Semua (Baca) |
| Pencatatan Pengeluaran / Petty Cash (P1) | Penuh | Penuh | Gerai sendiri | Kas keluar shift | - | Baca |
| Laporan Penjualan Dasar & Ekspor CSV | Semua | Semua | Gerai sendiri | - | - | Semua |
| Laporan Keuangan (HPP, Laba Kotor, Pajak, Selisih Kas) | Semua | Baca | Gerai sendiri (opsional) | - | - | Semua |
| Multi-Outlet & Transfer Stok (P2) | Penuh | Penuh | Transfer gerai sendiri | - | Draft & Terima | Baca |
| Audit Log & Resolusi Konflik Sync | Semua | Semua | Gerai sendiri | - | - | Baca |

---

## 6. Analisis 12 Proses Bisnis & User Journey

Setiap proses bisnis inti dipetakan ke alur langkah nyata dan keterkaitannya dengan prioritas fitur:

1. **Pembukaan Toko (Store Opening)**:
   - *P0*: Pemilik/Admin menyelesaikan profil bisnis, tarif pajak, pembulatan Rupiah, metode bayar, dan produk awal; kasir login dan layar POS siap melayani transaksi.
   - *P1*: Kasir memulai shift harian (`FR-020`) dengan memasukkan modal kas awal di laci (`opening_cash`) agar seluruh penerimaan tunai hari itu terlacak dalam satu sesi shift.
2. **Pengelolaan Produk (Product Management)**:
   - Business Admin/Owner membuat kategori (`FR-004`) dan produk (`FR-005`) dengan SKU, harga jual integer Rupiah, HPP, flag pajak, flag pelacakan stok, dan stok awal. Perubahan harga memengaruhi transaksi berikutnya tanpa mengubah histori transaksi lama.
3. **Transaksi Penjualan (Sales Transaction)**:
   - Kasir mencari produk berdasarkan kategori/nama (P0) atau memindai barcode (P1), menambahkan ke keranjang (`FR-006`), menyesuaikan jumlah/catatan, menautkan pelanggan atau diskon (P1), lalu menekan `Proses Bayar` (`FR-007`). Server menghitung ulang seluruh angka secara otoritatif dan menerbitkan nomor transaksi berurutan.
4. **Pembayaran (Payment)**:
   - Kasir memilih pembayaran Tunai (`FR-008`, hitung kembalian otomatis) atau metode Non-Tunai manual (`FR-009`: QRIS statis, EDC Debit/Kredit, Transfer Bank dengan input nomor referensi) atau kombinasi split payment. Saat pembayaran penuh terkonfirmasi, transaksi terkunci sebagai `completed` dan struk (`FR-012`) dicetak atau dibagikan.
5. **Pengembalian Barang (Returns, Refund & Void)**:
   - *P1 (`FR-023`)*: Jika terjadi salah input pada transaksi baru atau pelanggan mengembalikan barang, kasir mengajukan Void (pembatalan penuh) atau Refund (penuh/parsial per item) dengan alasan wajib dan persetujuan PIN Store Manager/Admin/Owner. Sistem mengembalikan stok (jika `restock=true`) dan mencatat arus keluar kas jika refund tunai.
6. **Pengelolaan Stok (Inventory Management)**:
   - Setiap transaksi `completed` otomatis mengurangi saldo stok barang terlacak (`FR-010`) dalam transaksi database atomik dan menulis baris mutasi `sale`. Staf gudang atau Manajer mencatat penyesuaian stok rusak/hilang/koreksi dengan alasan wajib dan memantau barang di bawah batas stok minimum.
7. **Pembelian Barang (Purchasing / Purchase Order)**:
   - *P1 (`FR-017`, `FR-018`)*: Staf Gudang/Admin membuat PO ke Supplier, mengirim pesanan (`ordered`), lalu mencatat penerimaan barang penuh atau parsial (`partial_received`/`received`). Penerimaan otomatis menambah stok (`po_receive`) dan menghitung ulang HPP rata-rata tertimbang.
8. **Stock Opname (Physical Stock Count)**:
   - *P1 (`FR-019`)*: Staf Gudang membuat sesi hitung fisik, memasukkan jumlah barang nyata per SKU, sistem menampilkan selisih terhadap stok tercatat, lalu Store Manager meninjau dan menyetujui posting selisih (`opname_variance`) ke buku besar stok.
9. **Pengelolaan Pegawai (Employee Management)**:
   - Owner/Business Admin mendaftarkan staf (`FR-003`), menetapkan satu dari 6 peran RBAC, mengatur PIN kasir/supervisor (P1), serta menonaktifkan akun staf yang berhenti tanpa menghapus histori transaksinya.
10. **Tutup Shift (Shift Closing)**:
    - *P1 (`FR-020`)*: Di akhir jam kerja, kasir memastikan seluruh transaksi offline telah tersinkronisasi (bila online), menghitung uang tunai fisik di laci, memasukkan `actual_cash`, dan menutup shift. Sistem menghitung `expected_cash` dan `cash_variance`, mencetak ringkasan shift, serta mencatat audit log bila terdapat selisih.
11. **Pelaporan Penjualan (Sales & Financial Reporting)**:
    - Owner, Manager, dan Accountant membuka laporan (`FR-013`, P2 `FR-027`) dengan filter tanggal (`Asia/Jakarta`) untuk melihat omzet kotor, omzet bersih, HPP, laba kotor, pajak terkumpul, rincian per metode bayar, produk terlaris, dan mengekspor CSV untuk pembukuan.
12. **Operasional Multi-Outlet (Multi-Outlet Operations)**:
    - *P2 (`FR-024`, `FR-025`)*: Owner menambahkan cabang baru, mengatur harga/ketersediaan produk per outlet, menugaskan staf ke outlet tertentu, memantau laporan konsolidasi maupun per cabang, dan mengirim stok antar-outlet melalui alur transfer (`in_transit` -> `received`).

---

## 7. Feature Prioritization & Master Requirement Table

### 7.1 Prinsip Prioritas

- **P0 (Wajib untuk MVP, 13 Fitur)**: Cakupan paling ramping agar satu toko dapat berdiri, mengelola produk & pegawai, bertransaksi tunai/non-tunai manual secara aman, mengurangi stok otomatis, mencetak struk, dan melihat laporan penjualan dasar.
- **P1 (Pengembangan Lanjutan, 10 Fitur)**: Melengkapi kebutuhan operasional harian penuh (barcode, CRM, diskon, supplier, PO, stock opname, shift & kas laci, pengeluaran, void/refund, dan ketahanan offline PWA).
- **P2 (Advanced, 7 Fitur)**: Ekspansi multi-cabang, transfer stok, loyalitas, analitik mendalam, dan integrasi pembayaran/QRIS/pihak ketiga **hanya jika penyedia dan kredensial resmi tersedia**.

### 7.2 Tabel Ringkas Requirement (Traceability Matrix)

| ID | Nama Fitur | Prioritas | Proses Bisnis Terkait | Aturan Bisnis | Persona Utama |
|---|---|:---:|---|---|---|
| `FR-001` | Authentication & Session Management | P0 | Pembukaan toko, Pegawai | `BR-011` | Semua 6 persona |
| `FR-002` | Business Profile & Store Configuration | P0 | Pembukaan toko | `BR-003`, `BR-004`, `BR-005`, `BR-011` | Owner, Business Admin |
| `FR-003` | Employee Management & RBAC | P0 | Pengelolaan pegawai | `BR-011` | Owner, Business Admin, Store Manager |
| `FR-004` | Category CRUD | P0 | Pengelolaan produk | - | Owner, Business Admin, Store Manager |
| `FR-005` | Product CRUD | P0 | Pengelolaan produk | `BR-001`, `BR-003`, `BR-005` | Owner, Business Admin, Store Manager |
| `FR-006` | POS Shopping Cart | P0 | Transaksi penjualan | `BR-001`, `BR-003`, `BR-004` | Cashier, Store Manager |
| `FR-007` | POS Checkout & Server Calculation | P0 | Transaksi penjualan | `BR-001`, `BR-003`, `BR-004`, `BR-005`, `BR-010`, `BR-011` | Cashier, Store Manager |
| `FR-008` | Cash Payment | P0 | Pembayaran | `BR-004`, `BR-008` | Cashier, Store Manager |
| `FR-009` | Manual Payment Method Recording | P0 | Pembayaran | `BR-008` | Cashier, Store Manager, Owner |
| `FR-010` | Basic Inventory Deduction & Stock Ledger | P0 | Pengelolaan stok | `BR-005`, `BR-011` | Inventory Staff, Manager, Cashier (auto) |
| `FR-011` | Transaction History & Detail View | P0 | Pelaporan, Transaksi | `BR-010`, `BR-011` | Cashier, Manager, Accountant, Owner |
| `FR-012` | Receipt Generation, Print & Digital Share | P0 | Pembayaran, Transaksi | `BR-003`, `BR-004`, `BR-010`, `BR-011` | Cashier, Store Manager |
| `FR-013` | Basic Sales Report & Daily Summary | P0 | Pelaporan penjualan | `BR-001`, `BR-003`, `BR-004`, `BR-008`, `BR-011` | Owner, Admin, Manager, Accountant |
| `FR-014` | Barcode Scanning | P1 | Transaksi, Stok | - | Cashier, Inventory Staff |
| `FR-015` | Customer CRM | P1 | Transaksi penjualan | - | Cashier, Manager, Admin, Owner |
| `FR-016` | Discounts & Preset Promotions | P1 | Transaksi penjualan | `BR-002`, `BR-003`, `BR-004` | Owner, Admin, Manager, Cashier |
| `FR-017` | Supplier Management | P1 | Pembelian barang | - | Inventory Staff, Admin, Owner |
| `FR-018` | Purchase Order & Goods Receiving | P1 | Pembelian barang, Stok | `BR-001`, `BR-011` | Inventory Staff, Manager, Admin |
| `FR-019` | Stock Opname | P1 | Stock opname, Stok | `BR-005`, `BR-011` | Inventory Staff, Manager, Owner |
| `FR-020` | Shift Management & Cash Drawer | P1 | Pembukaan toko, Tutup shift | `BR-008`, `BR-009`, `BR-011` | Cashier, Store Manager, Accountant |
| `FR-021` | Expense & Petty Cash Recording | P1 | Tutup shift, Pelaporan | `BR-009`, `BR-011` | Cashier, Manager, Admin, Accountant |
| `FR-022` | PWA & Offline Synchronization | P1 | Transaksi, Stok | `BR-001`, `BR-005`, `BR-010`, `BR-011` | Cashier, Store Manager, Owner |
| `FR-023` | Refund & Void Transaction | P1 | Pengembalian barang | `BR-005`, `BR-006`, `BR-007`, `BR-009`, `BR-011` | Store Manager, Owner, Cashier (PIN) |
| `FR-024` | Multi-Outlet Management | P2 | Operasional multi-outlet | `BR-001`, `BR-010`, `BR-011` | Owner, Business Admin, Accountant |
| `FR-025` | Inter-Outlet Stock Transfer | P2 | Operasional multi-outlet, Stok | `BR-005`, `BR-011` | Inventory Staff, Manager, Admin |
| `FR-026` | Customer Loyalty Program | P2 | Transaksi penjualan | `BR-002`, `BR-004` | Owner, Admin, Cashier |
| `FR-027` | Advanced Analytics | P2 | Pelaporan penjualan | `BR-001`, `BR-011` | Owner, Accountant, Manager |
| `FR-028` | Payment Gateway Integration | P2 | Pembayaran | `BR-008` | Owner, Cashier |
| `FR-029` | Official QRIS Provider Integration | P2 | Pembayaran | `BR-008` | Owner, Cashier |
| `FR-030` | Third-Party Integrations | P2 | Pelaporan, Multi-outlet | `BR-011` | Owner, Accountant, Admin |

---

## 8. Functional Requirements, User Stories & Acceptance Criteria (Detail Developer-Ready)

### 8.1 Fitur Prioritas P0 (Wajib untuk MVP)

#### `FR-001`: Authentication & Session Management (`P0`)
- **Description**: Autentikasi pengguna berbasis email dan kata sandi menggunakan sesi aman (Laravel Sanctum SPA cookie) dengan perlindungan rate-limit dan manajemen sesi aktif.
- **User Story**: Sebagai pengguna terdaftar (Owner hingga Cashier), saya ingin masuk ke aplikasi dengan kredensial saya agar hanya dapat mengakses data dan fitur milik bisnis saya sesuai peran.
- **Acceptance Criteria**:
  1. Pengguna dapat login dengan email dan kata sandi valid lalu diarahkan ke halaman utama sesuai perannya (Kasir langsung ke layar POS; peran lain ke ringkasan operasional).
  2. Pengguna yang tidak terautentikasi dialihkan ke halaman login saat mengakses rute terproteksi.
  3. Tombol keluar (`Logout`) mengakhiri sesi di server dan menghapus state sesi aktif di browser.
  4. Akun berstatus nonaktif tidak dapat masuk meskipun kata sandi benar.
- **Business Rules**: Setiap akun terikat pada tepat satu `tenant_id`; `last_login_at` dicatat dalam UTC dan ditampilkan dalam `Asia/Jakarta` (`BR-011`).
- **Validation Rules**: `email` wajib, format email valid, maks 160 karakter; `password` wajib, minimal 8 karakter.
- **Error Conditions**: `401` kredensial salah (pesan umum tanpa membocorkan apakah email terdaftar); `403` akun nonaktif; `429` terlalu banyak percobaan gagal (> 5 kali/menit per email+IP).

#### `FR-002`: Business Profile & Store Configuration (`P0`)
- **Description**: Pengelolaan identitas bisnis dan konfigurasi operasional toko, termasuk nama merek (default `NexPOS` yang dapat diubah), alamat, telepon, template header/footer struk, konfigurasi pajak, pembulatan Rupiah, kebijakan stok negatif, dan zona waktu.
- **User Story**: Sebagai Business Owner atau Business Admin, saya ingin mengatur nama toko, tarif pajak, aturan pembulatan Rupiah, dan footer struk agar sistem langsung sesuai dengan aturan usaha saya.
- **Acceptance Criteria**:
  1. Perubahan nama merek/toko langsung tampil di header aplikasi dan pratinjau struk.
  2. Konfigurasi pajak (aktif/nonaktif, nama pajak mis. `PPN`, tarif %, inklusif/eksklusif) dan mode pembulatan Rupiah tersimpan dan langsung diterapkan pada transaksi baru.
  3. Kebijakan stok negatif (`block` vs `allow_with_warning`) dapat diatur oleh Owner.
  4. Perubahan konfigurasi pajak/kebijakan dicatat ke `audit_logs`.
- **Business Rules**: `BR-003` (pajak), `BR-004` (pembulatan IDR), `BR-005` (stok negatif), `BR-011` (`Asia/Jakarta` default).
- **Validation Rules**: `brand_name` wajib 2-120 karakter; `tax_rate_bps` integer `0` sampai `10000` (0%-100%); `rounding_mode` salah satu dari `none`, `nearest_100`, `nearest_500`, `down_100`; `phone` maks 30 karakter.
- **Error Conditions**: `403` jika role selain Owner/Business Admin mencoba mengubah; `422` jika tarif pajak di luar rentang atau format tidak valid.

#### `FR-003`: Employee Management & Role-Based Access Control (`P0`)
- **Description**: CRUD akun pegawai dalam tenant, penetapan satu dari 6 peran sistem (`owner`, `business_admin`, `store_manager`, `cashier`, `inventory_staff`, `accountant`), aktivasi/nonaktivasi akun, dan penegakan hak akses di backend serta menu UI.
- **User Story**: Sebagai Business Owner, saya ingin membuat akun untuk kasir, manajer, staf gudang, dan akuntan dengan hak akses terpisah agar setiap orang hanya bisa melakukan tugasnya.
- **Acceptance Criteria**:
  1. Owner dapat membuat, mengedit role, mereset kata sandi, dan menonaktifkan pegawai; Business Admin dapat mengelola seluruh role kecuali `owner`.
  2. Sidebar dan rute UI otomatis menyembunyikan menu yang tidak diizinkan bagi role aktif.
  3. Permintaan API langsung ke endpoint tanpa izin wajib ditolak server dengan `403 Forbidden`.
  4. Owner terakhir yang aktif dalam satu tenant tidak dapat dinonaktifkan atau diturunkan perannya.
- **Business Rules**: Perubahan role atau status aktif wajib mencatat `audit_logs`; pengguna tidak dapat mengubah perannya sendiri ke tingkat lebih tinggi.
- **Validation Rules**: `name` wajib 2-120 karakter; `email` wajib unik global/sistem; `role_code` harus salah satu dari 6 role terdaftar; `password` minimal 8 karakter saat buat akun baru.
- **Error Conditions**: `403` mencoba mengelola role `owner` tanpa hak Owner; `409` menonaktifkan Owner aktif terakhir; `422` email sudah terdaftar.

#### `FR-004`: Category CRUD (`P0`)
- **Description**: Pengelolaan kategori produk untuk mengelompokkan katalog pada layar POS dan laporan penjualan.
- **User Story**: Sebagai Business Admin, saya ingin membuat dan mengurutkan kategori produk agar kasir dapat menemukan menu dengan cepat di layar POS.
- **Acceptance Criteria**:
  1. Admin/Owner/Manager dapat membuat, mengubah nama, mengatur urutan tampil (`sort_order`), mengaktifkan/menonaktifkan, dan soft-delete kategori.
  2. Kategori aktif tampil sebagai tab filter di layar POS sesuai urutan `sort_order`.
  3. Menghapus kategori yang masih memiliki produk tidak menghapus produknya (produk menjadi "Tanpa Kategori" atau sistem meminta pemindahan kategori terlebih dahulu).
- **Business Rules**: Nama kategori tidak boleh duplikat (case-insensitive) di antara kategori aktif dalam tenant yang sama.
- **Validation Rules**: `name` wajib 1-100 karakter; `sort_order` integer `>= 0`.
- **Error Conditions**: `409`/`422` nama kategori duplikat dalam tenant; `404` mengakses kategori tenant lain.

#### `FR-005`: Product CRUD (`P0`)
- **Description**: Pengelolaan produk lengkap meliputi nama, kategori, SKU, harga jual (integer Rupiah), HPP/COGS (integer Rupiah), kode barcode opsional, varian produk (melalui skema seragam `product_variants` dengan minimal 1 varian default), toggle `track_stock`, toggle `is_taxable`, ambang stok menipis, stok awal saat pembuatan, dan foto produk opsional.
- **User Story**: Sebagai Business Admin, saya ingin menambah dan memperbarui produk beserta harga jual, HPP, dan pengaturan stoknya agar langsung tersedia di layar kasir.
- **Acceptance Criteria**:
  1. Produk tanpa varian otomatis memiliki 1 varian default (`Reguler`) tanpa mewajibkan pengguna mengisi tabel varian rumit; produk bervarian (mis. `M`, `L`) dapat ditambah dalam formulir yang sama.
  2. Perubahan harga jual atau HPP otomatis menaikkan `catalog_version` dan menyimpan catatan riwayat harga (`product_price_histories`) serta `audit_logs`.
  3. Produk dapat dicari berdasarkan nama, SKU, atau barcode dan difilter berdasarkan kategori serta status aktif.
  4. Soft-delete menyembunyikan produk dari POS tanpa merusak riwayat transaksi sebelumnya.
- **Business Rules**: `BR-001` (harga & HPP integer Rupiah `>= 0`), `BR-003` (`is_taxable`), `BR-005` (`track_stock`). Pengubahan stok sesudah produk dibuat tidak boleh dilakukan lewat edit langsung kolom stok produk (wajib lewat mekanisme mutasi stok `FR-010`).
- **Validation Rules**: `name` wajib 1-180 karakter; `sku` wajib unik per tenant (maks 64 karakter); `selling_price` integer `>= 0`; `cogs` integer `>= 0`; `initial_stock` integer `>= 0`; `low_stock_threshold` integer `>= 0`; `category_id` opsional milik tenant yang sama.
- **Error Conditions**: `422` SKU duplikat dalam tenant, harga negatif/desimal, atau `category_id` tidak valid; `403` role tanpa izin mencoba mengubah HPP/harga.

#### `FR-006`: POS Shopping Cart (`P0`)
- **Description**: Panel keranjang belanja interaktif di layar kasir untuk merakit pesanan sebelum pembayaran.
- **User Story**: Sebagai Cashier, saya ingin menambahkan produk, mengubah jumlah dengan cepat, menambahkan catatan pesanan, dan melihat estimasi total secara instan agar pelayanan di konter cepat.
- **Acceptance Criteria**:
  1. Mengetuk produk tanpa varian langsung menambah kuantitas `+1` ke keranjang dalam `< 50 ms`; produk bervarian membuka dialog pilih varian 1 ketuk.
  2. Kasir dapat menaikkan (`+`), menurunkan (`-`), mengetik jumlah manual, menghapus item, memberi catatan singkat per item (mis. "Es sedikit"), atau mengosongkan keranjang.
  3. Keranjang menampilkan subtotal, estimasi pajak (jika aktif), pembulatan, dan estimasi total dalam format `Rp XX.XXX` berangka tabular.
  4. Keranjang tidak mengizinkan lanjut ke pembayaran jika kosong.
- **Business Rules**: `BR-001`, `BR-003`, `BR-004`. Estimasi di klien hanya untuk pratinjau UI; nilai final selalu dihitung server saat checkout (`FR-007`).
- **Validation Rules**: `quantity` integer `>= 1` dan `<= 9999`; `notes` opsional maks 200 karakter.
- **Error Conditions**: Peringatan instan jika `track_stock=true` dan kuantitas melebihi stok tersedia (saat kebijakan stok negatif = `block`).

#### `FR-007`: POS Checkout & Server-Authoritative Calculation (`P0`)
- **Description**: Penyelesaian transaksi penjualan di server secara atomik (`DB::transaction()`), menghitung ulang seluruh komponen finansial dari katalog server, menerbitkan nomor transaksi berurutan, menyimpan snapshot item, dan memicu pengurangan stok.
- **User Story**: Sebagai Cashier, saya ingin menyelesaikan transaksi secara aman tanpa risiko total salah hitung atau transaksi tercatat ganda saat jaringan tersendat.
- **Acceptance Criteria**:
  1. Klien hanya mengirim `client_uuid` (UUIDv7), daftar `{product_variant_id, quantity, notes}`, dan daftar pembayaran; server selalu membaca `unit_price`, `unit_cogs`, dan `is_taxable` dari database server.
  2. Transaksi, item snapshot, pembayaran, dan pengurangan stok tersimpan atomik dalam satu transaksi database.
  3. Pengiriman ulang permintaan dengan `Idempotency-Key` / `client_uuid` yang sama mengembalikan transaksi yang sudah terbentuk tanpa membuat duplikat atau mengurangi stok dua kali.
  4. Nomor struk harian unik dibuat secara atomik mengikuti `BR-010`.
- **Business Rules**: `BR-001`, `BR-003`, `BR-004`, `BR-005`, `BR-010`, `BR-011`.
- **Validation Rules**: Header `Idempotency-Key` wajib UUID valid; `items` minimal 1 item; seluruh `product_variant_id` aktif milik tenant yang sama; `quantity` integer `>= 1`.
- **Error Conditions**: `422` stok tidak mencukupi (saat mode `block`), produk tidak aktif, atau pembayaran kurang; `409` `Idempotency-Key` sama dipakai untuk payload berbeda; `500` rollback penuh tanpa mutasi parsial.

#### `FR-008`: Cash Payment (`P0`)
- **Description**: Penerimaan pembayaran tunai di modal checkout dengan bantuan tombol pecahan Rupiah cepat dan perhitungan kembalian otomatis di server.
- **User Story**: Sebagai Cashier, saya ingin memasukkan uang tunai yang diberikan pelanggan atau memilih pecahan Rupiah cepat agar saya tahu nominal kembalian secara akurat.
- **Acceptance Criteria**:
  1. Modal pembayaran menampilkan nominal `Total Bayar`, tombol `Uang Pas`, dan saran pecahan Rupiah yang relevan (`Rp 10.000`, `Rp 20.000`, `Rp 50.000`, `Rp 100.000` atau kelipatan atas total).
  2. Jika uang diterima `>= grand_total`, kembalian tampil jelas sebelum dan sesudah konfirmasi.
  3. Server memverifikasi `total_paid >= grand_total` dan menyimpan `change_amount = total_paid - grand_total`.
- **Business Rules**: `BR-004`, `BR-008`.
- **Validation Rules**: `amount` integer Rupiah `>= 1`; tidak boleh kurang dari sisa tagihan pada pembayaran tunggal.
- **Error Conditions**: `422` jumlah uang tunai kurang dari `grand_total` (`INSUFFICIENT_PAYMENT`).

#### `FR-009`: Manual Payment Method Recording (`P0`)
- **Description**: Pengelolaan dan pencatatan pembayaran non-tunai secara manual (mis. QRIS Statis toko, EDC Debit, EDC Kredit, Transfer Bank, E-Wallet manual) beserta nomor referensi dan dukungan pembayaran terpisah (split payment).
- **User Story**: Sebagai Cashier, saya ingin mencatat pembayaran QRIS statis, EDC, atau transfer bank secara manual setelah memastikan bukti pembayaran pelanggan agar laporan per metode bayar akurat.
- **Acceptance Criteria**:
  1. Owner/Admin dapat mengaktifkan atau menonaktifkan metode pembayaran manual dan menentukan apakah nomor referensi bersifat wajib atau opsional.
  2. Pada UI checkout dan struk, metode non-tunai manual ditampilkan secara jujur sebagai pencatatan kasir (mis. `QRIS (Manual)` / `EDC Debit`), tanpa mengeklaim verifikasi otomatis dari penyedia QRIS atau payment gateway.
  3. Kasir dapat menggabungkan lebih dari satu metode pembayaran dalam satu transaksi (mis. `QRIS Rp 50.000 + Tunai Rp 25.000`).
  4. Total komponen non-tunai tidak boleh melebihi `grand_total`; kembalian hanya dihitung dari komponen tunai.
- **Business Rules**: `BR-008`.
- **Validation Rules**: `payment_method_id` wajib aktif milik tenant; jika `requires_reference=true`, `reference_no` wajib 1-100 karakter; `sum(non_cash) <= grand_total`; `sum(all_payments) >= grand_total`.
- **Error Conditions**: `422` nomor referensi kosong saat diwajibkan, total non-tunai melebihi total tagihan (`NON_CASH_OVERPAYMENT`), atau metode pembayaran nonaktif.

#### `FR-010`: Basic Inventory Deduction & Stock Ledger (`P0`)
- **Description**: Pengurangan stok otomatis saat checkout untuk produk dengan `track_stock=true`, buku besar mutasi stok append-only (`stock_movements`), tampilan saldo & status stok (Aman/Menipis/Habis), dan form penyesuaian stok dasar (stok masuk, keluar, rusak, koreksi).
- **User Story**: Sebagai Inventory Staff atau Store Manager, saya ingin stok berkurang otomatis setiap kali ada penjualan dan dapat mencatat barang rusak/tambah stok dengan alasan jelas agar saldo stok selalu sesuai kondisi toko.
- **Acceptance Criteria**:
  1. Checkout mengurangi `outlet_stocks.quantity` menggunakan row lock terurut (`product_variant_id ASC`) dan menambahkan baris `stock_movements(movement_type='sale')`.
  2. Produk dengan `track_stock=false` (mis. jasa atau menu tanpa hitung stok) tidak mengurangi stok dan selalu dapat dijual.
  3. Staf berizin dapat membuat penyesuaian stok (`adjustment_in` / `adjustment_out`) dengan memilih alasan (`initial_stock`, `damaged`, `expired`, `lost`, `found`, `correction`) yang langsung tercatat di `stock_movements` dan `audit_logs`.
  4. Daftar stok menampilkan badge teks + warna untuk status `Aman`, `Menipis` (`<= low_stock_threshold`), dan `Habis` (`<= 0`).
- **Business Rules**: `BR-005`, `BR-011`. Baris `stock_movements` tidak boleh diubah atau dihapus.
- **Validation Rules**: `quantity_delta` integer bukan nol; `reason` wajib dari daftar enum; `notes` wajib saat `reason='other'`.
- **Error Conditions**: `422` penyesuaian atau penjualan menyebabkan stok negatif saat kebijakan `block` aktif (`INSUFFICIENT_STOCK`).

#### `FR-011`: Transaction History & Detail View (`P0`)
- **Description**: Halaman daftar dan detail seluruh transaksi penjualan dengan pencarian cepat, filter periode/kasir/metode pembayaran/status, dan akses cetak ulang struk.
- **User Story**: Sebagai Cashier, Store Manager, atau Accountant, saya ingin mencari transaksi lama berdasarkan nomor struk atau tanggal untuk memeriksa rincian item dan pembayarannya.
- **Acceptance Criteria**:
  1. Daftar transaksi dipaginasi dan diurutkan terbaru ke terlama menggunakan tanggal operasional `Asia/Jakarta`.
  2. Mendukung pencarian exact/prefix `receipt_number` dan filter rentang tanggal, kasir, metode pembayaran, serta status transaksi.
  3. Klik baris membuka rincian lengkap: snapshot nama produk/varian, kuantitas, harga saat transaksi, pajak, pembulatan, rincian metode bayar, nomor referensi, dan kasir.
  4. Menyediakan tombol `Cetak Ulang Struk` yang menandai struk sebagai salinan.
- **Business Rules**: `BR-010`, `BR-011`. Snapshot transaksi tidak berubah meskipun nama atau harga produk di katalog telah diedit.
- **Validation Rules**: `date_from <= date_to`; rentang filter maksimal 366 hari per query.
- **Error Conditions**: `404` mengakses ID transaksi tenant lain; `422` rentang tanggal tidak valid.

#### `FR-012`: Receipt Generation, Print & Digital Share (`P0`)
- **Description**: Pembentukan struk transaksi yang siap dicetak pada printer termal 58mm atau 80mm melalui CSS `@media print` (plus adaptor WebUSB/WebSerial ESC/POS opsional hanya pada browser yang mendukung via feature detection) serta berbagi teks struk ke clipboard / tautan `wa.me`.
- **User Story**: Sebagai Cashier, saya ingin langsung mencetak struk 58mm/80mm atau mengirim ringkasan struk ke WhatsApp pelanggan setelah pembayaran selesai.
- **Acceptance Criteria**:
  1. Struk menampilkan nama bisnis/branding, alamat/telepon toko, nomor struk, tanggal/jam WIB, nama kasir, daftar item + kuantitas + subtotal baris, pajak, pembulatan, grand total, metode bayar, nominal dibayar, kembalian, dan footer struk.
  2. Ukuran cetak `58mm` dan `80mm` dapat dipilih di pengaturan tanpa potongan teks horizontal.
  3. Cetak ulang menampilkan penanda eksplisit `[SALINAN STRUK]`.
  4. Fitur kirim WhatsApp membuka `https://wa.me/<nomor>?text=...` atau menyalin teks struk tanpa mengeklaim integrasi WhatsApp Business API.
- **Business Rules**: `BR-003`, `BR-004`, `BR-010`, `BR-011`.
- **Validation Rules**: Nomor HP untuk `wa.me` dinormalisasi ke format `62...` jika diisi.
- **Error Conditions**: Pesan informatif jika browser memblokir popup print atau perangkat tidak mendukung WebUSB/WebSerial (otomatis fallback ke dialog cetak OS).

#### `FR-013`: Basic Sales Report & Daily Summary (`P0`)
- **Description**: Ringkasan harian operasional dan laporan penjualan dasar berdasarkan rentang tanggal meliputi Penjualan Kotor, Penjualan Bersih, HPP, Laba Kotor, Pajak terkumpul, Jumlah Transaksi, Rata-rata Transaksi, komposisi per Metode Pembayaran, Produk Terlaris, serta ekspor CSV.
- **User Story**: Sebagai Business Owner atau Accountant, saya ingin melihat omzet harian, rincian metode bayar, produk terlaris, dan mengunduh CSV agar dapat memeriksa kesehatan penjualan dan membukukan pemasukan.
- **Acceptance Criteria**:
  1. Hanya menghitung transaksi berstatus `completed` (dan mengurangi nilai refund saat P1 aktif; mengecualikan transaksi `voided`).
  2. Seluruh angka berasal dari agregasi query nyata MySQL; jika belum ada transaksi, menampilkan empty state jujur (tanpa angka contoh).
  3. Filter cepat: Hari Ini, Kemarin, 7 Hari Terakhir, 30 Hari Terakhir, dan Rentang Kustom (`Asia/Jakarta`).
  4. Tombol `Ekspor CSV` mengunduh berkas UTF-8 BOM yang terbuka rapi di Microsoft Excel/Google Sheets.
- **Business Rules**: `BR-001`, `BR-003`, `BR-004`, `BR-008`, `BR-011`.
- **Validation Rules**: `date_from <= date_to`, maks 366 hari per permintaan; `export_type` valid.
- **Error Conditions**: `403` jika role Cashier/Inventory Staff mengakses laporan keuangan; `422` tanggal tidak valid.

---

### 8.2 Fitur Prioritas P1 (Pengembangan Lanjutan & Ketahanan Operasional)

#### `FR-014`: Barcode Scanning (`P1`)
- **Description**: Pemindaian barcode produk menggunakan scanner USB/Bluetooth HID (keyboard wedge) maupun kamera perangkat mobile untuk menambah item langsung ke keranjang POS atau mencari produk di halaman inventori/opname.
- **User Story**: Sebagai Cashier di toko retail, saya ingin memindai barcode barang dengan scanner agar item masuk keranjang tanpa mengetik pencarian manual.
- **Acceptance Criteria**:
  1. Input cepat dari scanner HID (`< 50 ms` antar karakter diakhiri `Enter`) otomatis mencari kecocokan exact pada `product_variants.barcode` dan menambah `+1` ke keranjang.
  2. Di perangkat mobile/tablet, tombol `Pindai Kamera` membuka pemindai kamera (meminta izin kamera) untuk membaca EAN-13, EAN-8, UPC-A, dan Code-128.
  3. Memberikan umpan balik visual singkat saat barcode ditemukan atau tidak ditemukan.
- **Business Rules**: Barcode bersifat opsional per varian; pencarian memprioritaskan produk aktif.
- **Validation Rules**: Panjang string barcode 3-64 karakter alfanumerik/simbol standar.
- **Error Conditions**: Toast peringatan `"Barcode <kode> tidak ditemukan di katalog aktif"` (tidak mengosongkan keranjang yang sedang berjalan); pesan jelas jika izin kamera ditolak.

#### `FR-015`: Customer CRM (`P1`)
- **Description**: Direktori data pelanggan (nama, nomor HP, email, catatan), penautan pelanggan ke transaksi POS, dan tampilan riwayat belanja per pelanggan.
- **User Story**: Sebagai Cashier atau Business Admin, saya ingin mencatat data pelanggan dan menautkannya ke transaksi agar toko mengenali pelanggan tetap dan riwayat belanjanya.
- **Acceptance Criteria**:
  1. Kasir dapat mencari pelanggan berdasarkan nama/no. HP atau mendaftarkan pelanggan baru langsung dari layar POS tanpa meninggalkan keranjang.
  2. Detail pelanggan menampilkan daftar transaksi, total nilai belanja, dan tanggal kunjungan terakhir.
  3. Data kontak pelanggan tidak dicatat di log aplikasi (privasi PII).
- **Business Rules**: Pelanggan bersifat opsional pada transaksi (pembeli walk-in tetap bisa checkout tanpa pelanggan).
- **Validation Rules**: `name` wajib 1-150 karakter; `phone` opsional (unik per tenant jika diisi, format digit 8-20 karakter); `email` opsional format valid.
- **Error Conditions**: `422` nomor HP sudah terdaftar pada pelanggan lain dalam tenant yang sama.

#### `FR-016`: Discounts & Preset Promotions (`P1`)
- **Description**: Penerapan diskon manual (per item atau per transaksi, tipe persen basis points atau nominal Rupiah) dengan batas maksimal per role + persetujuan PIN supervisor, serta daftar diskon preset aktif berdasarkan kode/periode tanggal.
- **User Story**: Sebagai Store Manager atau Cashier, saya ingin memberikan diskon promo yang sah di kasir sambil membatasi besar diskon agar margin toko tetap terlindungi.
- **Acceptance Criteria**:
  1. Diskon preset dapat dibuat dengan lingkup `item` atau `order`, tipe `%` atau `Rp`, nilai minimum belanja, batas potongan maksimum, dan rentang tanggal berlaku.
  2. Diskon manual oleh Kasir yang melebihi `role.max_discount_bps` (default 10%) otomatis memunculkan prompt PIN Supervisor.
  3. Server memvalidasi kelayakan diskon (tanggal, minimum order, batas role, token PIN) dan menghitung ulang nominal potongan (`BR-002`).
- **Business Rules**: `BR-002`, `BR-003`, `BR-004`.
- **Validation Rules**: Diskon `%` antara `1` sampai `10000` basis points; diskon `Rp` integer `>= 1` dan dipotong maksimal sebesar subtotal/baris terkait.
- **Error Conditions**: `403` diskon melampaui batas role tanpa persetujuan PIN valid (`DISCOUNT_LIMIT_EXCEEDED`); `422` promo kedaluwarsa atau belum memenuhi minimum belanja.

#### `FR-017`: Supplier Management (`P1`)
- **Description**: Pengelolaan master data pemasok barang (nama perusahaan, kontak person, nomor telepon, email, alamat, termin pembayaran dalam hari, catatan).
- **User Story**: Sebagai Inventory Staff atau Business Admin, saya ingin menyimpan daftar pemasok dan kontaknya agar pembuatan Purchase Order cepat dan konsisten.
- **Acceptance Criteria**:
  1. CRUD lengkap pemasok dengan pencarian nama/kontak dan status aktif/nonaktif.
  2. Halaman detail pemasok menampilkan riwayat Purchase Order terkait.
  3. Soft-delete pemasok tidak menghapus histori PO terdahulu.
- **Business Rules**: Hanya pemasok berstatus aktif yang dapat dipilih pada PO baru.
- **Validation Rules**: `name` wajib 2-150 karakter; `payment_terms_days` integer `0` sampai `365`.
- **Error Conditions**: `404` akses supplier tenant lain; `422` format email/termin tidak valid.

#### `FR-018`: Purchase Order & Goods Receiving (`P1`)
- **Description**: Pengelolaan pesanan pembelian barang ke pemasok (`draft` -> `ordered` -> `partial_received` -> `received` / `cancelled`) beserta penerimaan barang penuh atau bertahap yang otomatis menambah stok dan memperbarui HPP rata-rata tertimbang.
- **User Story**: Sebagai Inventory Staff, saya ingin membuat PO dan mencatat barang datang secara bertahap agar stok masuk dan HPP produk otomatis akurat.
- **Acceptance Criteria**:
  1. PO dapat disimpan sebagai `draft`, ditandai `ordered`, atau dibatalkan sebelum ada penerimaan barang.
  2. Penerimaan barang mendukung kuantitas parsial per item; status otomatis berpindah ke `partial_received` lalu `received` saat seluruh item terpenuhi.
  3. Setiap penerimaan atomik menambah `outlet_stocks`, menulis `stock_movements(movement_type='po_receive')`, dan memperbarui `default_cogs` menggunakan rata-rata tertimbang (weighted average cost) untuk stok positif.
- **Business Rules**: `BR-001` (biaya beli integer Rupiah), `BR-011`. PO yang sudah berstatus `received` atau `cancelled` bersifat read-only.
- **Validation Rules**: Minimal 1 item dengan `ordered_qty >= 1` dan `unit_cost >= 0`; `received_qty_now` harus `>= 1` dan tidak melebihi sisa `ordered_qty - received_qty` (kecuali opsi over-receive eksplisit tidak diaktifkan).
- **Error Conditions**: `409` mencoba membatalkan PO yang sudah menerima barang sebagian/penuh; `422` kuantitas terima melebihi sisa pesanan.

#### `FR-019`: Stock Opname (`P1`)
- **Description**: Sesi penghitungan stok fisik secara berkala untuk membandingkan stok tercatat sistem terhadap stok nyata di rak/gudang, meninjau selisih, dan memposting koreksi setelah persetujuan Store Manager/Admin/Owner.
- **User Story**: Sebagai Inventory Staff dan Store Manager, saya ingin melakukan stock opname terjadwal agar selisih stok akibat penyusutan atau kesalahan pencatatan segera terdeteksi dan dikoreksi secara resmi.
- **Acceptance Criteria**:
  1. Sesi opname dibuat dengan cakupan seluruh produk terlacak atau kategori tertentu (`status='counting'`).
  2. Staf memasukkan `counted_quantity` (mendukung input manual maupun scan barcode); sistem menampilkan `system_quantity` dan `variance_quantity = counted - system`.
  3. Saat disetujui (`complete`), sistem mengunci stok terkait, menghitung selisih aktual pada saat posting, membuat `stock_movements(movement_type='opname_variance')`, dan menulis `audit_logs`.
- **Business Rules**: `BR-005`, `BR-011`. Hanya 1 sesi opname berstatus `counting` yang boleh aktif untuk kombinasi produk/outlet yang sama agar tidak terjadi posting ganda.
- **Validation Rules**: `counted_quantity` integer `>= 0`; wajib ada catatan alasan bila `variance_quantity != 0`.
- **Error Conditions**: `403` Staf Gudang mencoba menyelesaikan/approve opname tanpa izin approval; `409` opname sudah selesai atau dibatalkan.

#### `FR-020`: Shift Management & Cash Drawer (`P1`)
- **Description**: Siklus kerja kasir berbasis shift: buka shift dengan modal awal (`opening_cash`), pelacakan otomatis penjualan tunai dan arus kas laci, serta tutup shift dengan perhitungan uang fisik aktual dan rekonsiliasi selisih (`cash_variance`).
- **User Story**: Sebagai Cashier dan Store Manager, saya ingin membuka dan menutup shift dengan penghitungan uang laci agar pertanggungjawaban kas setiap pergantian kasir transparan.
- **Acceptance Criteria**:
  1. Ketika modul shift aktif, kasir wajib membuka shift dengan `opening_cash` sebelum melakukan checkout POS.
  2. Hanya ada 1 shift berstatus `open` per kasir pada satu waktu.
  3. Saat tutup shift, kasir memasukkan `actual_cash`; sistem menghitung `expected_cash` (`BR-009`) dan `cash_variance = actual_cash - expected_cash`, lalu menyimpan ringkasan shift yang dapat dicetak.
  4. Mode tutup shift mendukung konfigurasi **blind close** (nilai `expected_cash` disembunyikan sampai kasir mengetik kas fisik) yang dapat diaktifkan oleh Owner.
  5. Selisih kas (`cash_variance != 0`) otomatis dicatat ke `audit_logs`.
- **Business Rules**: `BR-008`, `BR-009`, `BR-011`.
- **Validation Rules**: `opening_cash` dan `actual_cash` integer `>= 0`; `closing_notes` wajib jika `cash_variance != 0`.
- **Error Conditions**: `409` membuka shift baru saat shift lama belum ditutup, atau menutup shift yang masih memiliki transaksi offline `pending` belum tersinkronisasi; `422` transaksi POS ditolak jika tidak ada shift terbuka (`NO_OPEN_SHIFT`).

#### `FR-021`: Expense & Petty Cash Recording (`P1`)
- **Description**: Pencatatan pengeluaran operasional toko dan arus kas laci (`kas masuk` tambahan modal / `kas keluar` pembelian operasional harian seperti es batu, plastik, atau uang kembalian).
- **User Story**: Sebagai Cashier atau Store Manager, saya ingin mencatat pengeluaran kecil langsung dari laci kasir agar kas akhir shift tidak terbaca selisih kurang dan akuntan mengetahui rincian biaya harian.
- **Acceptance Criteria**:
  1. Arus kas laci (`cash_in` / `cash_out`) terhubung ke shift aktif dan langsung memengaruhi `expected_cash` shift tersebut (`BR-009`).
  2. Pengeluaran non-laci (mis. dibayar dari rekening toko oleh Admin/Manager) dicatat sebagai pengeluaran operasional umum agar tidak mendistorsi kas laci kasir.
  3. Setiap entri memuat kategori biaya, nominal integer Rupiah, keterangan wajib, sumber dana, dan pengguna pencatat.
  4. Pengeluaran tampil pada ringkasan laporan keuangan harian/bulanan dan dapat diekspor CSV.
- **Business Rules**: `BR-009`, `BR-011`. Entri kas shift bersifat append-only (koreksi dibuat dengan entri balik, bukan menghapus catatan lama).
- **Validation Rules**: `amount` integer `>= 1`; `reason` wajib 3-200 karakter; `type` salah satu dari `cash_in`, `cash_out`, `general_expense`.
- **Error Conditions**: `422` mencatat `cash_in`/`cash_out` laci tanpa shift aktif; `403` Kasir mencoba mencatat pengeluaran umum di luar shift sendiri.

#### `FR-022`: PWA & Offline Synchronization (`P1`)
- **Description**: Kemampuan aplikasi diinstal sebagai PWA dengan caching aset (Workbox) dan database lokal IndexedDB (Dexie) agar kasir tetap bisa memproses penjualan dan mencetak struk saat internet terputus, lalu menyinkronkan secara idempoten dan aman saat online.
- **User Story**: Sebagai Cashier di toko dengan koneksi internet tidak stabil, saya ingin tetap bisa melayani pelanggan saat internet mati dan seluruh transaksi tersinkron otomatis saat koneksi pulih tanpa data hilang atau ganda.
- **Acceptance Criteria**:
  1. Aplikasi tetap dapat dimuat ulang (`reload`) saat offline dan menampilkan katalog produk, harga, pajak, metode bayar, dan shift aktif dari snapshot Dexie terakhir.
  2. Transaksi offline disimpan ke `outbox_transactions` dengan `client_uuid` (UUIDv7), `catalog_version`, dan nomor struk lokal sementara (`OFF-...`); indikator header menampilkan jumlah antrean menunggu.
  3. Saat koneksi pulih (atau tombol `Sinkronkan Sekarang` ditekan), klien mengirim batch ke server. Server memverifikasi harga terhadap `product_price_histories` pada `catalog_version` transaksi dan menghitung ulang seluruh total.
  4. Jika terjadi perubahan harga setelah offline atau stok menjadi negatif karena penjualan paralel, transaksi tunai tetap dibukukan (tidak dibuang) sambil membuat entri `sync_conflicts` untuk ditinjau Manajer.
  5. Jika payload terindikasi dimanipulasi (harga tidak cocok riwayat atau diskon melebihi batas tanpa izin), server mengkarantina transaksi ke `sync_conflicts(status='quarantined')` dan menulis `audit_logs(severity='high')`.
  6. Jika sesi login kedaluwarsa saat kembali online (`401`), sistem meminta login ulang tanpa menghapus data outbox IndexedDB.
- **Business Rules**: `BR-001`, `BR-005`, `BR-010`, `BR-011`. Mutasi administratif (CRUD produk, void/refund, ubah role, tutup shift final) tetap wajib online.
- **Validation Rules**: Batch wajib menyertakan `Idempotency-Key` dan setiap item menyertakan `client_uuid` (UUIDv7), `catalog_version`, dan `offline_created_at`.
- **Error Conditions**: Retry otomatis dengan exponential backoff pada error jaringan/5xx; berhenti retry pada status `quarantined` dan memunculkan peringatan tindakan Manajer.

#### `FR-023`: Refund & Void Transaction (`P1`)
- **Description**: Pembatalan transaksi penuh (Void) dan pengembalian dana penuh atau parsial per item (Refund) dengan kewajiban alasan, otorisasi PIN supervisor, opsi pengembalian stok, dan jejak audit penuh. *(Catatan: diprioritaskan di awal P1 sejalan dengan `FR-020` Shift & Cash Drawer karena refund tunai memotong kas laci; dapat ditarik ke P0 bila bisnis membutuhkan pembatalan transaksi sebelum P1.)*
- **User Story**: Sebagai Store Manager, saya ingin membatalkan transaksi yang salah input atau memproses refund sebagian barang pelanggan dengan persetujuan PIN agar stok, kas laci, dan laporan penjualan tetap akurat.
- **Acceptance Criteria**:
  1. **Void** hanya diizinkan pada transaksi `completed` dalam batas jendela operasional (`BR-007`), membatalkan seluruh nilai transaksi, dan mengembalikan stok jika `restock_items=true`.
  2. **Refund** mendukung pengembalian penuh maupun parsial (per item & kuantitas); server menghitung nilai refund proporsional termasuk pajak/diskon (`BR-006`) dan mengubah status transaksi menjadi `partially_refunded` atau `refunded`.
  3. Permintaan oleh Kasir wajib melewati verifikasi PIN Supervisor sekali pakai (`60 detik`); `approved_by_user_id` tercatat di tabel refund/transaksi dan `audit_logs`.
  4. Refund metode tunai otomatis mengurangi `expected_cash` pada shift aktif kasir yang memproses.
- **Business Rules**: `BR-005`, `BR-006`, `BR-007`, `BR-009`, `BR-011`. Transaksi asli tidak pernah dihapus dari database.
- **Validation Rules**: `reason` wajib 5-255 karakter; `refund_qty` per item `>= 1` dan `<= (original_qty - already_refunded_qty)`; `payment_method_id` refund wajib aktif.
- **Error Conditions**: `403` PIN supervisor salah/kedaluwarsa/terkunci; `409` transaksi sudah di-void atau sudah 100% di-refund; `422` kuantitas refund melebihi sisa item terjual (`REFUND_QTY_EXCEEDED`).

---

### 8.3 Fitur Prioritas P2 (Advanced & Skala Bisnis)

#### `FR-024`: Multi-Outlet Management (`P2`)
- **Description**: Pengelolaan beberapa cabang/outlet dalam satu tenant, pemilih outlet aktif di header, override harga dan ketersediaan produk per outlet, penugasan staf per outlet, serta laporan terpisah maupun konsolidasi lintas outlet.
- **User Story**: Sebagai Business Owner dengan beberapa cabang, saya ingin mengelola katalog pusat sambil menyesuaikan harga dan memantau stok serta omzet masing-masing cabang dari satu akun.
- **Acceptance Criteria**:
  1. Owner/Admin dapat membuat dan menonaktifkan outlet baru dengan kode outlet unik, alamat, header struk, dan zona waktu masing-masing.
  2. Setiap stok, shift, dan transaksi terisolasi per `outlet_id`; pengguna non-Owner/non-Accountant hanya melihat outlet yang ditugaskan.
  3. Harga produk dapat mengikuti harga pusat atau di-override khusus untuk outlet tertentu (`outlet_product_prices`).
- **Business Rules**: `BR-001`, `BR-010` (kode outlet menjadi segmen nomor transaksi), `BR-011`.
- **Validation Rules**: `code` outlet 2-16 karakter alfanumerik huruf besar, unik dalam tenant.
- **Error Conditions**: `403` mengakses `X-Outlet-Id` yang tidak ditugaskan kepada user; `409` kode outlet duplikat.

#### `FR-025`: Inter-Outlet Stock Transfer (`P2`)
- **Description**: Pemindahan persediaan barang antar-outlet dalam satu tenant menggunakan siklus `draft` -> `in_transit` -> `received` / `cancelled` untuk mencegah stok ganda atau hilang selama pengiriman.
- **User Story**: Sebagai Inventory Staff, saya ingin mengirim stok berlebih dari Outlet A ke Outlet B dengan status pengiriman yang jelas agar stok masing-masing outlet selalu akurat.
- **Acceptance Criteria**:
  1. Saat transfer dikirim (`dispatch`), stok outlet sumber langsung berkurang (`transfer_out`) dan status menjadi `in_transit`.
  2. Saat outlet tujuan mengonfirmasi penerimaan (`receive`), stok outlet tujuan bertambah (`transfer_in`) sesuai kuantitas diterima (dengan pencatatan selisih jika terjadi kerusakan saat transit).
  3. Pembatalan transfer dari status `in_transit` mengembalikan stok ke outlet sumber secara atomik.
- **Business Rules**: `BR-005`, `BR-011`. Outlet sumber dan outlet tujuan harus berbeda dan berada dalam tenant yang sama.
- **Validation Rules**: `from_outlet_id != to_outlet_id`; minimal 1 item terlacak dengan `quantity >= 1`.
- **Error Conditions**: `422` stok outlet sumber kurang saat `dispatch` atau outlet asal sama dengan tujuan; `409` menerima transfer yang sudah berstatus `received`.

#### `FR-026`: Customer Loyalty Program (`P2`)
- **Description**: Program poin loyalitas pelanggan yang mengonversi nilai transaksi bersih menjadi poin dan memungkinkan penukaran poin sebagai potongan pembayaran di kasir.
- **User Story**: Sebagai Business Owner, saya ingin memberi poin otomatis kepada pelanggan terdaftar agar meningkatkan frekuensi belanja ulang.
- **Acceptance Criteria**:
  1. Owner mengatur rasio perolehan poin (mis. 1 poin per Rp 10.000 belanja bersih) dan nilai tukar poin dalam Rupiah.
  2. Poin bertambah otomatis saat transaksi `completed` dengan pelanggan tertaut, dan berkurang proporsional jika transaksi di-void/refund.
  3. Riwayat perolehan dan penukaran poin tercatat dalam ledger terpisah yang dapat diaudit.
- **Business Rules**: `BR-002` (penukaran poin tidak membuat total negatif), `BR-004`.
- **Validation Rules**: Penukaran poin `<= saldo poin aktif` dan memenuhi batas minimum penukaran.
- **Error Conditions**: `422` saldo poin tidak mencukupi.

#### `FR-027`: Advanced Analytics (`P2`)
- **Description**: Analisis bisnis lanjutan mencakup perbandingan performa antar-outlet, tren penjualan per jam dan hari, margin kontribusi per kategori/SKU, kinerja penjualan per kasir, serta identifikasi produk bergerak lambat (slow-moving/dead stock).
- **User Story**: Sebagai Business Owner atau Accountant, saya ingin menganalisis jam tersibuk, margin per kategori, dan barang yang jarang terjual agar dapat mengambil keputusan promo dan pembelian stok berbasis data.
- **Acceptance Criteria**:
  1. Setiap grafik menyertakan judul berupa pertanyaan bisnis konkret dan sumber periode data nyata.
  2. Mendukung perbandingan dua periode waktu (mis. minggu ini vs minggu lalu) dan perbandingan lintas outlet.
  3. Seluruh data analitik dapat diekspor ke CSV.
- **Business Rules**: `BR-001`, `BR-011`.
- **Validation Rules**: Rentang periode analisis maksimal 366 hari per query.
- **Error Conditions**: `403` akses oleh role tanpa izin analitik; `422` filter outlet/periode tidak valid.

#### `FR-028`: Payment Gateway Integration (`P2`)
- **Description**: Adaptor pembayaran online/terminal resmi (kartu, virtual account, e-wallet) melalui penyedia payment gateway berlisensi setelah kredensial produksi dan perjanjian merchant tersedia.
- **User Story**: Sebagai Business Owner, saya ingin pembayaran non-tunai tertentu terverifikasi otomatis oleh payment gateway resmi agar kasir tidak perlu memeriksa mutasi secara manual.
- **Acceptance Criteria**:
  1. Status pembayaran hanya berubah menjadi `paid` setelah verifikasi signature webhook kriptografis dari penyedia resmi atau hasil query status server-to-server.
  2. Webhook diproses secara idempoten agar callback berulang tidak menggandakan pencatatan pembayaran.
  3. Fitur tidak aktif dan tidak ditampilkan sebagai tersambung jika kredensial merchant belum dikonfigurasi.
- **Business Rules**: `BR-008`. Dilarang keras membuat simulator/mock status pembayaran yang menyamar sebagai integrasi nyata.
- **Validation Rules**: Signature HMAC/header webhook wajib diverifikasi sebelum memproses payload; nominal callback harus persis sama dengan nominal tagihan.
- **Error Conditions**: `401` signature webhook tidak valid; `409` transaksi sudah lunas atau kedaluwarsa (`PAYMENT_EXPIRED`).

#### `FR-029`: Official QRIS Provider Integration (`P2`)
- **Description**: Integrasi resmi ke PJSP/acquirer QRIS untuk menerbitkan kode QRIS dinamis sesuai nominal transaksi eksak (`grand_total`) dan menerima notifikasi settlement otomatis.
- **User Story**: Sebagai Cashier, saya ingin menampilkan QRIS dinamis dengan nominal otomatis agar pelanggan tidak salah ketik angka dan status lunas muncul otomatis di layar kasir.
- **Acceptance Criteria**:
  1. Sistem menerbitkan string QRIS dinamis dari API penyedia resmi dengan batas waktu kedaluwarsa (mis. 5 menit).
  2. Transaksi baru diselesaikan setelah callback resmi terverifikasi; jika kedaluwarsa, kasir dapat membuat ulang QR atau beralih ke metode bayar lain.
  3. Apabila penyedia/kredensial resmi belum tersedia, aplikasi hanya menyediakan pencatatan `QRIS (Manual)` (`FR-009`) dan secara eksplisit tidak mengklaim integrasi QRIS otomatis.
- **Business Rules**: `BR-008`.
- **Validation Rules**: Nominal QRIS dinamis integer Rupiah `>= 1` dan sama persis dengan porsi pembayaran QRIS pada transaksi.
- **Error Conditions**: `502`/`504` penyedia QRIS tidak merespons (kasir diberi opsi coba ulang atau fallback manual); `409` QR kedaluwarsa.

#### `FR-030`: Third-Party Integrations (`P2`)
- **Description**: Ekspor terstruktur atau sinkronisasi ke perangkat lunak akuntansi eksternal (mis. format impor Jurnal/Accurate) dan konektor API eksternal resmi berdasarkan kebutuhan pelanggan.
- **User Story**: Sebagai Accountant, saya ingin mengekspor rekap jurnal penjualan harian dalam format siap impor ke software akuntansi agar tidak perlu menginput ulang secara manual.
- **Acceptance Criteria**:
  1. Pemetaan akun dasar (Penjualan, Diskon, PPN Keluaran, Kas, Bank/Non-Tunai, HPP) dapat dikonfigurasi sebelum ekspor.
  2. Integrasi API langsung hanya diaktifkan dengan kredensial resmi dan pencatatan log kegagalan/retry.
- **Business Rules**: `BR-011`.
- **Validation Rules**: Validasi kelengkapan pemetaan akun sebelum mengunduh/mengirim data.
- **Error Conditions**: `422` pemetaan akun belum lengkap; kegagalan koneksi pihak ketiga tidak boleh memblokir operasional kasir POS.

---

## 9. Non-Functional Requirements (NFR)

| ID | Kategori | Persyaratan Terukur | Verifikasi |
|---|---|---|---|
| `NFR-001` | **Security** | Autentikasi Sanctum SPA Cookie (`HttpOnly`, `Secure`, `SameSite=Lax`, CSRF), password & PIN Argon2id, isolasi multi-tenant 4 lapis (`TenantScope` + `Rule::exists` terikat `tenant_id`), rate-limit login & PIN lockout (5x gagal -> 15 menit), header CSP/HSTS, audit log immutable untuk seluruh aksi sensitif. | PHPUnit `TenantIsolationTest`, `RbacAndPinOverrideTest`, review keamanan |
| `NFR-002` | **Performance** | Interaksi lokal layar POS (tambah item, ubah qty, buka modal bayar) `< 50 ms`; API checkout online p95 `< 500 ms`; pencarian produk/barcode `< 150 ms`; laporan harian 30 hari `< 1.500 ms` pada 100.000 baris transaksi terindeks. | Profiling query MySQL `EXPLAIN`, benchmark API & uji browser |
| `NFR-003` | **Scalability** | Arsitektur stateless pada lapisan aplikasi Laravel sehingga dapat diskalakan horizontal di belakang load balancer; indeks MySQL 8 berawalan `tenant_id` untuk mendukung ratusan tenant dan ribuan transaksi per outlet per hari tanpa perubahan skema besar. | Uji beban pada indeks komposit MySQL 8 |
| `NFR-004` | **Availability** | Target ketersediaan layanan cloud `>= 99,5%` pada jam operasional toko, didukung deployment minim downtime dan ketahanan operasional lokal via PWA (P1) saat gangguan jaringan eksternal. | Monitoring healthcheck `/api/v1/health` & log uptime pasca-rilis |
| `NFR-005` | **Accessibility** | Memenuhi WCAG 2.1 Level AA: kontras teks normal `>= 4,5:1`, teks besar & batas input `>= 3:1` di mode terang & gelap; target sentuh minimal `44x44px` (`48x48px` pada kontrol POS); navigasi keyboard penuh (`Tab`, `Enter`, `Escape`) dengan fokus terlihat; nol scroll horizontal pada lebar `>= 360px`. | Perhitungan rasio kontras otomatis, Playwright responsive & keyboard test |
| `NFR-006` | **Reliability** | Seluruh operasi finansial dan mutasi stok memakai `Idempotency-Key` dan `DB::transaction()` agar kegagalan parsial atau pengiriman ulang jaringan tidak pernah menciptakan transaksi ganda atau saldo stok korup. | PHPUnit idempotency & rollback tests |
| `NFR-007` | **Data Integrity** | Seluruh uang disimpan dalam bilangan bulat Rupiah (`BIGINT`), persentase dalam basis points (`INT UNSIGNED`), buku besar transaksi/pembayaran/stok/audit bersifat append-only, foreign key ketat, dan penguncian stok deterministik (`ORDER BY product_variant_id ASC FOR UPDATE`) untuk mencegah deadlock. | PHPUnit `TransactionCalculatorTest`, uji konkurensi & migrasi MySQL 8 |
| `NFR-008` | **Offline Resilience** | (P1) PWA tetap dapat dimuat ulang tanpa internet, menampung minimal 500 transaksi offline di IndexedDB dengan permintaan `navigator.storage.persist()`, menyinkronkan ulang dengan exponential backoff, dan tidak pernah membuang transaksi tunai yang sudah selesai karena konflik stok/harga. | Vitest (`fake-indexeddb`) & Playwright `context.setOffline(true)` |
| `NFR-009` | **Maintainability** | Modular monolith bersih (thin controller, domain service tunggal untuk kalkulasi & stok), TypeScript `strict` mode, zero duplicated business logic, dokumentasi terpisah tanpa tumpang tindih, dan gerbang CI otomatis (Pint, PHPUnit, `tsc --noEmit`, ESLint, Vitest, Playwright). | Pipeline CI lulus 100% sebelum merge |

---

## 10. Business Rules (Aturan Bisnis Wajib & Rumus Integer IDR)

> **Prinsip Penyimpanan Uang**: Seluruh nominal Rupiah disimpan sebagai **bilangan bulat (`BIGINT`)** dalam satuan 1 Rupiah penuh. Dilarang memakai `FLOAT` atau `DOUBLE` pada database maupun kalkulasi keuangan. Persentase disimpan dalam **basis points (`INT UNSIGNED`)** di mana `100` = 1,00% dan `1100` = 11,00%. Pembulatan aritmetika persentase ke integer memakai **round half up**: `intdiv($numerator * 2 + $denominator, $denominator * 2)` untuk bilangan non-negatif.

#### `BR-001`: Harga Produk (Product Pricing)
- Setiap varian produk memiliki `default_price` (harga jual, integer `>= 0`) dan `default_cogs` (HPP, integer `>= 0`). Pada P2, `outlet_product_prices` dapat meng-override `default_price` per outlet.
- Harga otoritatif selalu diambil dari database server saat checkout. Transaksi menyimpan snapshot `unit_price` dan `unit_cogs` pada `transaction_items` sehingga perubahan harga di kemudian hari tidak mengubah laporan atau struk historis.
- Pada P1 (Offline Sync), server memvalidasi harga transaksi offline terhadap `product_price_histories` sesuai `catalog_version` saat transaksi dibuat.

#### `BR-002`: Diskon (Discounts, P1)
- Urutan penerapan: **Diskon per Item** diterapkan terlebih dahulu pada `line_gross`, lalu **Diskon per Transaksi (Order)** diterapkan pada `subtotal` hasil penjumlahan seluruh `line_net`.
- Diskon persen dihitung: `discount = round_half_up(base_amount * value_bps / 10000)`, dibatasi `max_discount_amount` jika dikonfigurasi.
- Diskon nominal (`fixed`) tidak boleh melebihi `base_amount` sehingga `line_net >= 0` dan `after_discount >= 0` (total transaksi tidak pernah negatif).
- Diskon manual di atas `role.max_discount_bps` (default: Cashier `1000` = 10%, Store Manager & Admin `5000` = 50%, Owner `10000` = 100%) wajib disertai `supervisor_approval_token` yang sah.

#### `BR-003`: Pajak yang Dapat Dikonfigurasi (Configurable Tax)
- Konfigurasi per bisnis: `tax_enabled` (`true`/`false`), `tax_name` (default `PPN`), `tax_rate_bps` (mis. `1100` = 11% atau `1000` = 10% PB1 restoran), dan `tax_inclusive` (`false` = eksklusif ditambahkan di atas harga, `true` = inklusif sudah termasuk di dalam harga jual).
- Pajak hanya dihitung pada proporsi `after_discount` milik item dengan `is_taxable = true`.
- **Eksklusif (`tax_inclusive = false`)**:
  `tax_amount = round_half_up(taxable_base * tax_rate_bps / 10000)`
  `pre_round_total = after_discount + tax_amount`
- **Inklusif (`tax_inclusive = true`)**:
  `tax_amount = round_half_up(taxable_base * tax_rate_bps / (10000 + tax_rate_bps))`
  `pre_round_total = after_discount` (pajak dipisahkan untuk pelaporan dan tampilan struk tanpa menaikkan tagihan pelanggan).

#### `BR-004`: Pembulatan Rupiah (IDR Rounding)
- Mode pembulatan yang didukung:
  - `none`: `grand_total = pre_round_total`, `rounding_amount = 0`.
  - `nearest_100`: dibulatkan ke kelipatan `Rp 100` terdekat (sisa `>= 50` naik, `< 50` turun).
  - `nearest_500`: dibulatkan ke kelipatan `Rp 500` terdekat (sisa `>= 250` naik, `< 250` turun).
  - `down_100`: dibulatkan ke bawah ke kelipatan `Rp 100` (menguntungkan pelanggan).
- `rounding_amount = grand_total - pre_round_total` (boleh bernilai negatif atau positif) wajib disimpan di tabel `transactions`, ditampilkan di struk bila `!= 0`, dan dipisahkan pada laporan keuangan agar rekonsiliasi kas dan pajak tetap presisi.

*Contoh Kalkulasi Deterministik (`tax_inclusive=false`, `PPN 11%`, `rounding_mode=nearest_100`)*:
- 2x Kopi Susu @ `Rp 22.000` = `44.000` (kena pajak), diskon item 5% (`500 bps`) = `2.200` -> `line_net = 41.800`.
- `subtotal = 41.800`, `order_discount = 0` -> `after_discount = 41.800`.
- `tax_amount = round_half_up(41800 * 1100 / 10000) = round_half_up(4598.0) = 4.598`.
- `pre_round_total = 41.800 + 4.598 = 46.398`.
- `grand_total (nearest_100) = 46.400`, `rounding_amount = +2`.
- Pembayaran Tunai `50.000` -> `change_amount = 3.600`.

#### `BR-005`: Stok Negatif (Negative Stock Policy)
- Berlaku hanya untuk produk dengan `track_stock = true`.
- **Mode Transaksi Online**: Mengikuti pengaturan bisnis `negative_stock_policy`:
  - `block` (default): transaksi ditolak (`422 INSUFFICIENT_STOCK`) jika `current_stock < requested_qty`.
  - `allow_with_warning`: transaksi diizinkan sehingga saldo stok dapat menjadi negatif dan muncul dalam daftar peringatan stok untuk segera disesuaikan/restock.
- **Mode Sinkronisasi Offline (P1)**: Transaksi tunai yang sudah selesai di kasir tetap diterima walau stok server tidak mencukupi (mencegah hilangnya pencatatan kas riil), stok diizinkan turun di bawah nol, dan sistem wajib membuat entri `sync_conflicts(type='negative_stock')` agar segera ditindaklanjuti Manajer.

#### `BR-006`: Refund (P1)
- Refund hanya berlaku untuk transaksi berstatus `completed` atau `partially_refunded`.
- Mendukung refund penuh maupun parsial per item dengan penguncian baris transaksi (`lockForUpdate()`) guna mencegah double refund; total kuantitas refund per `transaction_item_id` tidak boleh melebihi kuantitas terjual asli.
- Nilai refund per item dihitung proporsional terhadap `line_net`, porsi diskon order, dan porsi pajak eksklusif yang benar-benar dibayar pelanggan.
- Pilihan `restock_items = true` (default untuk barang layak jual kembali) menghasilkan mutasi `refund_restock`; `false` (barang rusak/makanan terbuka) tidak mengembalikan stok namun tetap mencatat refund keuangan.
- Refund mengurangi Penjualan Bersih pada tanggal refund diproses (atau ditelusuri ke transaksi asal pada laporan audit) dan mencatat `requested_by_user_id` + `approved_by_user_id`.

#### `BR-007`: Void Transaction (P1)
- Void membatalkan **seluruh** transaksi tanpa pengembalian sebagian.
- Diizinkan hanya untuk transaksi `completed` yang belum memiliki refund dan masih dalam jendela pembatalan operasional (default: pada hari operasional `Asia/Jakarta` yang sama atau selama shift terkait masih `open`; pembatalan lintas hari wajib menggunakan mekanisme Refund agar laporan harian yang sudah ditutup tidak berubah diam-diam).
- Void wajib menyertakan alasan, persetujuan supervisor (atau dilakukan langsung oleh Manager/Admin/Owner), mencatat `voided_at`, `voided_by_user_id`, dan `audit_logs`. Transaksi `voided` dikecualikan dari omzet penjualan.

#### `BR-008`: Payment Reconciliation
- `total_paid = sum(transaction_payments.amount)` wajib `>= grand_total`.
- Total seluruh pembayaran non-tunai dalam satu transaksi wajib `<= grand_total`; kembalian (`change_amount = total_paid - grand_total`) hanya boleh keluar dari porsi tunai.
- Pada P0/P1, pembayaran non-tunai (QRIS Statis, EDC, Transfer) adalah **pencatatan manual** dengan nomor referensi opsional/wajib untuk membantu Akuntan mencocokkan laporan penjualan terhadap mutasi bank/EDC/QRIS harian.

#### `BR-009`: Cash Drawer (P1)
- Perhitungan perkiraan kas laci per shift bersifat deterministik:
  `expected_cash = opening_cash + sum(cash_payments_net) - sum(cash_refunds) + sum(cash_in) - sum(cash_out)`
  di mana `cash_payments_net = cash_tendered - change_amount` untuk transaksi `completed`/`partially_refunded` pada shift tersebut (transaksi `voided` tidak menambah kas).
- Saat tutup shift: `cash_variance = actual_cash - expected_cash` (`< 0` berarti kurang kas/shortage, `> 0` berarti lebih kas/overage, `0` berarti cocok).
- Setiap selisih (`cash_variance != 0`) wajib diberi catatan penjelasan dan masuk ke `audit_logs`.

#### `BR-010`: Transaction Numbering
- Format nomor transaksi server: `INV-{OUTLET_CODE}-{YYYYMMDD}-{NNNN}` (contoh: `INV-MAIN-20261201-0001`), dengan urutan `NNNN` di-reset harian pada pukul `00:00:00` sesuai zona waktu outlet (`Asia/Jakarta`) dan digenerate secara atomik melalui tabel `receipt_sequences`.
- Format nomor sementara offline (P1): `OFF-{OUTLET_CODE}-{DEVICE_SHORT}-{NNNN}` dicetak di struk lokal saat offline; ketika tersinkronisasi, server menerbitkan `receipt_number` kanonis `INV-...` sambil tetap menyimpan `local_receipt_number` agar dapat dicari pelanggan/kasir.
- Nomor transaksi bersifat unik per tenant dan tidak pernah dipakai ulang meskipun transaksi di-void.

#### `BR-011`: Timezone `Asia/Jakarta`
- Seluruh timestamp disimpan di MySQL 8 dalam format **UTC** (`DATETIME(3)` / `TIMESTAMP`).
- Zona waktu default bisnis dan outlet adalah **`Asia/Jakarta` (UTC+7 / WIB)** (dapat dikonfigurasi ke `Asia/Makassar` WITA atau `Asia/Jayapura` WIT pada pengaturan outlet P2).
- Batas hari operasional untuk penomoran struk (`YYYYMMDD`), filter "Hari Ini" pada laporan penjualan, dan batas hari Void dihitung berdasarkan tanggal lokal `Asia/Jakarta` (mis. transaksi `2026-12-01 23:30 WIB` / `16:30 UTC` masuk ke laporan tanggal `01 Des 2026`).

---

## 11. MVP Scope (P0) vs Out of Scope

### 11.1 Batas Rilis MVP (P0)
MVP mencakup tepat **13 fitur P0** (`FR-001` sampai `FR-013`):
- 1 toko/outlet default dibuat otomatis saat pendaftaran bisnis (skema tetap menyimpan `outlet_id` agar siap ekspansi ke P2 tanpa refactor destruktif).
- Login email/password, 6 role RBAC, pengaturan profil/branding/pajak/pembulatan, CRUD kategori & produk (termasuk varian dasar), layar POS responsif dengan keranjang & checkout otoritatif server, pembayaran tunai & pencatatan metode bayar manual (termasuk split payment), pengurangan stok otomatis & buku besar stok dasar, riwayat transaksi, cetak/bagikan struk 58mm/80mm, dan laporan penjualan dasar + ekspor CSV.
- Transaksi P0 berjalan online tanpa kewajiban buka shift (`shift_id` nullable sampai `FR-020` diaktifkan pada P1) dan tanpa diskon (`discount_amount = 0` sampai `FR-016` aktif pada P1).

### 11.2 Out of Scope (Eksplisit Ditolak / Tidak Dibangun)
1. **Integrasi Pembayaran & QRIS Palsu/Simulasi**: Tidak membuat tombol "Simulasikan QRIS Lunas" atau mock webhook payment gateway yang menipu pengguna seolah tersambung resmi.
2. **Integrasi WhatsApp Business API Palsu**: Berbagi struk digital memakai mekanisme jujur (`wa.me` link / salin teks).
3. **Akuntansi General Ledger Penuh**: Tidak membangun bagan akun (COA), jurnal umum, buku besar neraca, penyusutan aset tetap, atau penggajian/absensi karyawan.
4. **Manajemen Resep Bahan Baku (BOM) & Denah Meja Restoran Full-Service**: Tidak masuk cakupan P0 maupun P1 karena fokus awal adalah retail UMKM, coffee shop, dan F&B counter-service.
5. **Aplikasi Mobile Native Terpisah (Kotlin/Swift)**: Kebutuhan lintas perangkat dipenuhi oleh web responsif (P0) dan PWA installable (P1).

---

## 12. Risks & Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| **Salah Input Transaksi pada P0 Sebelum Void/Refund (P1) Rilis** | Jika toko memakai P0 murni di produksi tanpa `FR-023`, kasir tidak bisa membatalkan salah ketik nominal/item. | Jadwalkan `FR-023` (Void & Refund) sebagai item pertama P1, atau tarik `Basic Void` (khusus Owner/Manager) ke akhir P0 sebelum pilot produksi nyata. |
| **Kecurangan pada Pembayaran QRIS / Transfer Manual (P0/P1)** | Pelanggan menunjukkan bukti transfer palsu atau kasir salah memilih metode bayar. | Beri label jelas `Pencatatan Manual`, wajibkan input nomor referensi/4 digit akhir transaksi bila diaktifkan Owner, dan sediakan rekap per metode bayar bagi Akuntan untuk rekonsiliasi mutasi bank harian. |
| **Stok Negatif & Drift Harga pada Sinkronisasi Offline (P1)** | Penjualan paralel saat offline membuat stok tidak sinkron atau harga katalog berubah di tengah sesi offline. | Verifikasi terhadap `product_price_histories` pada `catalog_version` dan catat konflik ke halaman `sync_conflicts` untuk ditinjau Manajer tanpa membuang transaksi tunai sah. |
| **Batas Hari Operasional Lewat Tengah Malam (Kafe Tutup Jam 01.00 WIB)** | Transaksi pukul 00.30 WIB terpecah ke tanggal laporan berikutnya dibandingkan shift sore. | Penomoran & laporan harian tetap konsisten pada `00:00 WIB` (`BR-011`), sementara laporan per Shift (`FR-020`) menyatukan seluruh transaksi dalam satu shift kerja lintas tengah malam. |
| **Ketergantungan Printer Termal Lintas OS (iOS vs Android/Windows)** | Safari/iOS tidak mendukung WebUSB/WebSerial. | Jadikan CSS `@media print` 58mm/80mm sebagai jalur utama lintas semua OS; WebUSB/WebSerial hanya peningkatan progresif berbasis feature detection. |

---

## 13. Success Metrics (Target KPI Pasca-Peluncuran)

> Seluruh angka di bawah adalah **target keberhasilan** yang akan diukur setelah rilis nyata (bukan klaim performa saat ini).

| Area | Metrik Target | Target P0 / P1 | Cara Pengukuran |
|---|---|---|---|
| **Kecepatan Operasional** | Waktu rata-rata checkout 3 item (dari ketuk pertama sampai struk tampil) | `<= 20 detik` | Pengujian usability & telemetri durasi sesi kasir |
| **Kemudahan Onboarding** | Persentase kasir baru yang berhasil menyelesaikan transaksi pertama tanpa bantuan teknis | `>= 90%` dalam `< 5 menit` | Uji lapangan (UAT) dengan pengguna UMKM nyata |
| **Akurasi Finansial** | Jumlah selisih perhitungan antara subtotal/pajak/total server vs audit manual | `0` galat kalkulasi | 100% lulus PHPUnit `TransactionCalculatorTest` + audit pilot |
| **Akurasi Stok & Kas** | Selisih stok sistem vs mutasi ledger (`sum(stock_movements) == outlet_stocks.quantity`) | `100%` konsisten | Query rekonsiliasi berkala & uji konkurensi |
| **Ketahanan Offline (P1)** | Tingkat keberhasilan sinkronisasi transaksi offline tanpa kehilangan data atau duplikasi | `100%` data tersinkron/terkarantina aman (`0` data hilang) | Pengujian Playwright offline & monitoring `sync_batches` |

---

## 14. Future Roadmap

| Tahap | Cakupan Fitur | Fokus Nilai Bisnis |
|---|---|---|
| **Tahap 1: MVP (P0)** | `FR-001` sampai `FR-013` (13 fitur) | Toko tunggal dapat beroperasi penuh secara online dengan akurasi harga server, pengurangan stok otomatis, struk 58/80mm, RBAC 6 peran, dan laporan penjualan dasar. |
| **Tahap 2: Operasional Harian & Offline (P1)** | `FR-014` sampai `FR-023` (10 fitur) | Ketahanan offline PWA, shift & rekonsiliasi kas laci, void/refund ber-PIN supervisor, pengeluaran, diskon, barcode, CRM, supplier, PO, dan stock opname. |
| **Tahap 3: Ekspansi & Integrasi Resmi (P2)** | `FR-024` sampai `FR-030` (7 fitur) | Manajemen multi-outlet, transfer stok antar-cabang, poin loyalitas, analitik lanjutan, serta integrasi resmi payment gateway, QRIS dinamis, dan software akuntansi setelah kredensial resmi tersedia. |
