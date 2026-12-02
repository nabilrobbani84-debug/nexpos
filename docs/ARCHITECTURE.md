# System Architecture: NexPOS

## 1. Gaya Arsitektur: Modular Monolith Pragmatis

NexPOS dibangun sebagai **Modular Monolith** (satu backend Laravel API + satu frontend React Vite PWA) dengan satu database relasional MySQL 8. Keputusan ini mengikuti prinsip YAGNI (`ponytail`):
- **Mengapa bukan Microservices**: Seluruh operasi inti POS (transaksi, pembayaran, pengurangan stok, pembaruan kas shift) memerlukan konsistensi ACID dalam satu `DB::transaction()`. Pemecahan layanan akan menambah distributed transaction dan latensi tanpa manfaat operasional bagi skala UMKM hingga ratusan outlet.
- **Mengapa tanpa Redis/Queue di MVP**: Autentikasi Sanctum, cache konfigurasi ringan, dan agregasi laporan harian MySQL 8 terindeks berjalan cukup cepat secara sinkron. Laravel Queue (driver `database`) baru diaktifkan bila ekspor CSV skala besar atau impor produk massal melampaui 5 detik.

```mermaid
flowchart LR
    subgraph Client["Perangkat Kasir & Admin (React 19 + Vite PWA)"]
        UI["shadcn/ui + Tailwind v4"]
        Zustand["Zustand (UI & Active Cart)"]
        Query["TanStack Query (Online Server State)"]
        Dexie["Dexie / IndexedDB (Catalog Cache & Offline Outbox)"]
        SW["Workbox Service Worker (App Shell Cache)"]
    end

    subgraph API["Laravel 13 REST API (PHP 8.4)"]
        Middleware["Sanctum SPA Auth + Tenant & Outlet Guard + Rate Limit"]
        Controllers["Thin REST Controllers (/api/v1)"]
        Domain["Domain Actions & Services (Calculator, StockLedger, SyncEngine)"]
        Models["Eloquent Models + TenantScope"]
    end

    DB[("MySQL 8 (InnoDB, ACID + Row Locking)")]

    UI --> Zustand
    UI --> Query
    UI --> Dexie
    Query -->|"HTTPS JSON + Cookie/CSRF + X-Outlet-Id"| Middleware
    Dexie -->|"Batch Sync + Idempotency-Key"| Middleware
    Middleware --> Controllers --> Domain --> Models --> DB
```

## 2. Struktur Monorepo

```text
nexpos/
├── PRD.md, DESIGN.md, SKILL.md, AGENTS.md
├── docs/                           # Spesifikasi arsitektur, DB, API, security, testing, plan
├── docker-compose.yml              # MySQL 8 lokal untuk dev & PHPUnit test database
├── backend/                        # Laravel 13 API (PHP 8.4)
│   ├── app/
│   │   ├── Domain/
│   │   │   ├── Auth/               # Login, PIN switch, supervisor approval
│   │   │   ├── Catalog/            # Produk, kategori, varian, riwayat harga
│   │   │   ├── Inventory/          # StockLedgerService, penyesuaian, opname/PO/transfer (Fase 5)
│   │   │   ├── Sales/              # TransactionCalculator, CreateTransactionAction, Void/Refund
│   │   │   ├── Shifts/             # OpenShift, CashMovement, CloseShift reconciliation
│   │   │   ├── Sync/               # Bootstrap, delta changes, OfflineSyncReconciler
│   │   │   ├── Reports/            # Query analitik, laba kotor, ekspor CSV
│   │   │   └── Audit/              # AuditLogger service
│   │   ├── Http/
│   │   │   ├── Controllers/Api/V1/ # Thin controllers per resource
│   │   │   ├── Middleware/         # ResolveTenant, ResolveOutlet, CheckPermission
│   │   │   ├── Requests/           # FormRequest validation (tenant-scoped exists rules)
│   │   │   └── Resources/          # JSON API Transformers
│   │   ├── Models/                 # Eloquent models + BelongsToTenant trait
│   │   └── Policies/               # RBAC authorization policies
│   ├── database/migrations/
│   └── tests/                      # PHPUnit Unit & Feature tests
└── frontend/                       # React + Vite + TypeScript strict + Tailwind v4
    ├── src/
    │   ├── app/                    # Router, providers (QueryClient, Theme, Auth, Sync)
    │   ├── components/
    │   │   ├── ui/                 # Komponen shadcn/ui terinstal via CLI
    │   │   └── layout/             # AppShell, Sidebar, MobileBottomNav, StatusStrip
    │   ├── db/                     # Skema Dexie IndexedDB & helper outbox
    │   ├── lib/                    # API client (fetch), formatIdr, barcode parser, printer
    │   ├── stores/                 # Zustand stores (cart, activeOutlet, ui)
    │   └── features/               # Slice fitur: auth, pos, products, inventory, shifts,
    │                               # transactions, customers, discounts, employees,
    │                               # outlets, reports, sync, settings
    └── e2e/                        # Playwright E2E specs
```

## 3. Lapisan Backend & Aturan Kepemilikan Logika

- **Controller Tipis**: Hanya menerima `FormRequest`, memanggil satu Domain Action/Service, dan mengembalikan `JsonResource`. Dilarang menulis query stok atau rumus uang di Controller.
- **Sumber Kebenaran Tunggal Perhitungan (`TransactionCalculator`)**: Satu kelas murni (tanpa efek samping DB) menerima daftar item + harga otoritatif server + diskon + tarif pajak/service + aturan pembulatan IDR, lalu mengembalikan struktur angka integer Rupiah yang deterministik. Kelas ini dipakai bersama oleh transaksi online, rekonsiliasi offline, dan kalkulasi refund.
- **Sumber Kebenaran Tunggal Mutasi Stok (`StockLedgerService`)**: Semua perubahan saldo `outlet_stocks` (penjualan, refund restock, penyesuaian, opname, penerimaan PO, transfer antar-outlet) WAJIB melewati layanan ini agar selalu terkunci (`lockForUpdate()` terurut `product_variant_id ASC`) dan selalu menghasilkan baris immutable di `stock_movements`.
- **Tanpa Abstraksi Berlebih**: Gunakan Eloquent + Model Scopes langsung di dalam Action/Service. Tidak perlu lapisan Repository/Interface generik untuk setiap model.

## 4. Kepemilikan State di Frontend

| Jenis State | Pemilik | Alasan |
|---|---|---|
| Data online back-office (laporan, karyawan, pengaturan, riwayat transaksi server) | **TanStack Query** | Caching, invalidation, loading/error state standar tanpa boilerplate manual. |
| Katalog POS aktif, snapshot shift aktif, pesanan ditahan (parked), antrean transaksi offline, salinan struk lokal | **Dexie (IndexedDB)** | Tahan reload browser dan mati lampu; menjadi sumber data lokal `useLiveQuery` agar layar kasir tetap cepat (< 50ms) saat offline. |
| State UI sementara (item keranjang yang sedang dirakit, tab aktif, modal bayar terbuka, sidebar collapsed) | **Zustand** | Ringan dan sinkron tanpa memicu re-render global; draft keranjang dipersist ringan ke Dexie saat berpindah atau parkir pesanan. |
| State form CRUD & validasi | **React Hook Form + Zod** | Validasi skema strict TypeScript yang selaras dengan kontrak API. |

## 5. Strategi PWA & Sinkronisasi Offline-First (Modul 24)

### 5.1 Ketahanan App Shell & Penyimpanan
- `vite-plugin-pwa` (Workbox) men-precache seluruh aset statis aplikasi (`js`, `css`, `html`, font lokal/bundled, ikon PWA) sehingga layar kasir tetap terbuka meskipun perangkat dimulai ulang tanpa internet.
- Saat inisialisasi sesi POS, aplikasi memanggil `navigator.storage.persist()` untuk menekan risiko pembersihan IndexedDB otomatis oleh browser.
- Pembaruan Service Worker memakai prompt terarah (`Update tersedia, muat ulang saat antrean sinkronisasi kosong`) agar kasir tidak terputus di tengah transaksi.

### 5.2 Siklus Hidup Transaksi Offline & Rekonsiliasi Server-Authoritative

```mermaid
sequenceDiagram
    participant C as Kasir (Browser + Dexie)
    participant API as Laravel Sync Engine
    participant DB as MySQL 8

    Note over C,API: 1. Bootstrap / Delta Sync (saat online)
    C->>API: GET /api/v1/sync/bootstrap (X-Outlet-Id)
    API->>DB: Baca katalog outlet, pajak, shift aktif, catalog_version
    API-->>C: Snapshot katalog + catalog_version (mis. v42)
    C->>C: Simpan snapshot ke Dexie

    Note over C: 2. Koneksi Terputus (Mode Offline)
    C->>C: Checkout di POS -> generate UUIDv7 client_uuid & local_receipt_no
    C->>C: Simpan ke Dexie outbox_transactions (status: pending)
    C->>C: Cetak struk lokal & kurangi estimasi stok lokal untuk tampilan

    Note over C,API: 3. Koneksi Pulih (Auto / Manual Sync)
    C->>API: POST /api/v1/sync/transactions/batch (Idempotency-Key + client_uuid + catalog_version)
    API->>DB: BEGIN TRANSACTION
    API->>DB: Cek UNIQUE(tenant_id, client_uuid)
    API->>DB: Ambil harga otoritatif server pada catalog_version v42 (product_price_histories)
    API->>API: Hitung ulang subtotal, diskon (cek batas RBAC), service, PPN, grand_total
    alt Total cocok & stok cukup
        API->>DB: Insert transaction, items, payments, lock & kurangi outlet_stocks, stock_movements
        API->>DB: COMMIT
        API-->>C: status: synced + canonical receipt_number
    else Total cocok & stok kurang (konkurensi offline)
        API->>DB: Insert transaction, izinkan stok negatif khusus sync offline + insert sync_conflicts(negative_stock)
        API->>DB: COMMIT
        API-->>C: status: synced_with_conflict (perlu tinjauan stok)
    else Total / harga / batas diskon tidak valid (indikasi manipulasi)
        API->>DB: Insert sync_conflicts(price_or_policy_mismatch) + audit_logs (high severity)
        API->>DB: COMMIT
        API-->>C: status: quarantined (menunggu keputusan Manajer)
    end
    C->>C: Perbarui status outbox Dexie & tarik delta katalog terbaru
```

### 5.3 Aturan Penting Sinkronisasi
1. **Idempotensi Mutlak**: Setiap transaksi memiliki `client_uuid` (UUIDv7) yang unik pada `(tenant_id, client_uuid)`. Jika jaringan terputus tepat saat server mengembalikan respons, retry klien mendapatkan respons `already_synced` beserta `transaction_id` kanonis tanpa transaksi ganda dan tanpa pemotongan stok dua kali.
2. **Jangan Pernah Membuang Uang Kas Nyata**: Penjualan offline yang sudah dibayar tunai oleh pelanggan tidak boleh ditolak begitu saja hanya karena stok habis akibat transaksi paralel atau perubahan harga yang terjadi setelah kasir offline. Sistem memverifikasi keabsahan harga terhadap versi katalog server (`product_price_histories` pada `catalog_version` yang tersinkron), mencatat transaksi dengan benar, lalu menandai konflik (`negative_stock` atau `price_drift`) untuk ditindaklanjuti Manajer.
3. **Anti-Manipulasi Harga**: Jika klien memodifikasi harga di luar riwayat `product_price_histories` atau melampaui batas diskon role tanpa approval PIN yang sah, transaksi **dikarantina** ke `sync_conflicts` (`status = 'quarantined'`) dan dicatat di `audit_logs`, bukan dibukukan otomatis dengan angka klien.
4. **Batasan Operasi Offline**:
   - **Diizinkan Offline**: Mencari katalog, membuat transaksi POS (tunai & non-tunai manual), menahan/melanjutkan pesanan lokal, mencetak struk lokal, mencatat kas masuk/keluar shift lokal (ikut masuk outbox).
   - **Wajib Online**: Login pertama kali di perangkat baru, Void/Refund, CRUD produk/harga, Stock Adjustment, Tutup Shift final (sebelum tutup shift, UI mendorong sinkronisasi semua outbox pending terlebih dahulu), laporan historis, manajemen user/role.
5. **Retry & Backoff**: Outbox mencoba sinkronisasi otomatis pada event `window.online`, interval 30 detik saat online, dan tombol manual `Sinkronkan Sekarang`. Error jaringan/5xx memakai exponential backoff (5s, 15s, 45s, maks 5 menit); error validasi/karantina berhenti retry otomatis dan menampilkan badge tindakan di header.

## 6. Strategi Perangkat Keras POS (Tanpa Integrasi Palsu)

- **Cetak Struk Termal (58mm / 80mm)**:
  - Jalur utama MVP (berjalan di semua OS/browser): template cetak HTML/CSS `@media print` dengan lebar akurat `58mm` / `80mm`, font `IBM Plex Mono`, tanpa margin browser tambahan, siap dipakai dengan printer termal OS driver standar.
  - Jalur progresif opsional: adaptor ESC/POS via `WebUSB` / `WebSerial` (hanya muncul di browser berbasis Chromium yang mendukung API tersebut melalui feature detection, tanpa mengklaim dukungan di Safari/iOS).
- **Barcode Scanner (USB / Bluetooth HID)**: Bekerja otomatis sebagai keyboard wedge. Hook `useBarcodeScanner` mendeteksi rentetan karakter cepat (< 50ms antar tombol) diakhiri `Enter` untuk menambahkan varian ke keranjang secara instan tanpa memindahkan kursor manual.
- **Berbagi Struk Digital**: Membentuk teks ringkas terstruktur Rupiah untuk disalin (`navigator.clipboard`) atau dibuka via tautan `https://wa.me/<nomor>?text=<encoded>` langsung dari perangkat kasir. Tidak ada layanan pengiriman WhatsApp backend palsu.
