# Database Architecture & Schema: NexPOS

## 1. Konvensi Global MySQL 8 (InnoDB, `utf8mb4_unicode_ci`)

1. **Primary Key & External ID**: Setiap tabel memakai `id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY` untuk performa join InnoDB. Entitas sinkronisasi offline (`transactions`, `shifts`, `shift_cash_movements`, `parked_orders`, `refunds`) memiliki kolom tambahan `client_uuid CHAR(36) NOT NULL` (UUIDv7) dengan indeks unik `(tenant_id, client_uuid)`.
2. **Presisi Keuangan (Rupiah)**: Seluruh kolom uang (`price`, `cogs`, `subtotal`, `discount_amount`, `tax_amount`, `total_amount`, `cash_amount`) menggunakan `BIGINT` (signed untuk mendukung selisih/variance dan koreksi, unsigned untuk harga dasar) dalam satuan **1 Rupiah penuh**. Dilarang menggunakan `FLOAT`, `DOUBLE`, atau `DECIMAL` untuk nominal IDR.
3. **Persentase**: Tarif PPN, service charge, dan diskon persen disimpan dalam `INT UNSIGNED` satuan **basis points** (`1100` = 11,00%, `500` = 5,00%, `10000` = 100%).
4. **Isolasi Multi-Tenant**: Setiap tabel milik bisnis wajib memiliki `tenant_id BIGINT UNSIGNED NOT NULL` dengan indeks komposit berawalan `tenant_id` untuk mendukung isolasi query dan kinerja indeks.
5. **Immutability & Soft Delete**:
   - **Master data** (`outlets`, `users`, `categories`, `products`, `product_variants`, `customers`, `discounts`, `suppliers`) mendukung `deleted_at TIMESTAMP NULL` agar riwayat transaksi lama tetap utuh.
   - **Buku besar finansial & stok** (`transactions`, `transaction_items`, `transaction_payments`, `refunds`, `refund_items`, `stock_movements`, `shift_cash_movements`, `audit_logs`) bersifat **append-only** (dilarang `DELETE` atau `UPDATE` nominal historis).
6. **Zona Waktu**: Semua kolom `TIMESTAMP` / `DATETIME(3)` disimpan dalam **UTC**; konversi ke `Asia/Jakarta`, `Asia/Makassar`, atau `Asia/Jayapura` dilakukan pada lapisan presentasi/laporan berdasarkan `outlets.timezone`.

## 2. Diagram Hubungan Entitas Inti (ERD)

```mermaid
erDiagram
    tenants ||--o{ outlets : owns
    tenants ||--o{ users : employs
    tenants ||--|| tenant_settings : configures
    tenants ||--o{ categories : organizes
    tenants ||--o{ products : sells
    tenants ||--o{ customers : serves
    tenants ||--o{ payment_methods : accepts
    tenants ||--o{ discounts : defines

    roles ||--o{ users : assigns
    roles ||--o{ role_permission : grants
    permissions ||--o{ role_permission : mapped_to
    outlets ||--o{ outlet_user : scopes
    users ||--o{ outlet_user : assigned_to

    categories ||--o{ products : groups
    products ||--o{ product_variants : has
    product_variants ||--o{ outlet_product_prices : priced_per_outlet
    product_variants ||--o{ product_price_histories : versioned_price
    product_variants ||--o{ outlet_stocks : tracked_at
    outlets ||--o{ outlet_stocks : holds
    outlet_stocks ||--o{ stock_movements : audited_by

    outlets ||--o{ shifts : runs
    users ||--o{ shifts : opens
    shifts ||--o{ shift_cash_movements : records
    shifts ||--o{ transactions : captures
    customers ||--o{ transactions : optional_buyer
    transactions ||--o{ transaction_items : contains
    transactions ||--o{ transaction_payments : settled_by
    transactions ||--o{ refunds : reversed_by
    refunds ||--o{ refund_items : details
```

## 3. Definisi Tabel Relasional (MVP: Fase 1-4)

### 3.1 Tenancy, Pengaturan & Autentikasi

- **`tenants`**: `id`, `name VARCHAR(150)`, `slug VARCHAR(100) UNIQUE`, `status ENUM('active','suspended')`, `catalog_version BIGINT UNSIGNED DEFAULT 1`, `created_at`, `updated_at`.
- **`tenant_settings`**: `id`, `tenant_id UNIQUE`, `brand_name VARCHAR(120) DEFAULT 'NexPOS'`, `brand_logo_url VARCHAR(255) NULL`, `tax_enabled BOOLEAN DEFAULT FALSE`, `tax_name VARCHAR(40) DEFAULT 'PPN'`, `tax_rate_bps INT UNSIGNED DEFAULT 1100`, `tax_inclusive BOOLEAN DEFAULT FALSE`, `service_charge_enabled BOOLEAN DEFAULT FALSE`, `service_charge_rate_bps INT UNSIGNED DEFAULT 0`, `rounding_mode ENUM('none','nearest_100','nearest_500','down_100') DEFAULT 'none'`, `receipt_footer TEXT NULL`, `updated_at`.
- **`outlets`**: `id`, `tenant_id`, `code VARCHAR(16)` (unik per tenant, dipakai di format nomor struk), `name VARCHAR(150)`, `address TEXT NULL`, `phone VARCHAR(30) NULL`, `timezone VARCHAR(40) DEFAULT 'Asia/Jakarta'`, `receipt_header TEXT NULL`, `receipt_footer_override TEXT NULL`, `is_active BOOLEAN DEFAULT TRUE`, `created_at`, `updated_at`, `deleted_at`. Index: `UNIQUE (tenant_id, code)`.
- **`roles`**: `id`, `tenant_id NULL` (NULL = role sistem standar: `owner`, `outlet_manager`, `cashier`, `inventory_staff`, `accountant`), `code VARCHAR(40)`, `name VARCHAR(80)`, `max_discount_bps INT UNSIGNED DEFAULT 0` (mis. Kasir 1000 = 10%, Manajer 5000 = 50%, Owner 10000 = 100%). Index: `UNIQUE (tenant_id, code)`.
- **`permissions`**: `id`, `code VARCHAR(80) UNIQUE` (mis. `pos.sell`, `pos.void`, `pos.refund`, `inventory.adjust`, `reports.financial.view`), `group_name VARCHAR(50)`, `description VARCHAR(180)`.
- **`role_permission`**: `role_id`, `permission_id`, `PRIMARY KEY (role_id, permission_id)`.
- **`users`**: `id`, `tenant_id`, `role_id`, `name VARCHAR(120)`, `email VARCHAR(160) UNIQUE`, `password VARCHAR(255)` (Argon2id), `pin_hash VARCHAR(255) NULL` (Argon2id hash untuk PIN 6 digit kasir/supervisor), `pin_failed_attempts TINYINT UNSIGNED DEFAULT 0`, `pin_locked_until TIMESTAMP NULL`, `is_active BOOLEAN DEFAULT TRUE`, `last_login_at TIMESTAMP NULL`, `created_at`, `updated_at`, `deleted_at`. Index: `(tenant_id, is_active)`.
- **`outlet_user`**: `tenant_id`, `outlet_id`, `user_id`, `PRIMARY KEY (outlet_id, user_id)`, Index `(tenant_id, user_id)`.
- **`personal_access_tokens`**: Migrasi standar Laravel Sanctum v4 (jika diperlukan untuk perangkat terotorisasi khusus; web PWA utama memakai SPA cookie session).

### 3.2 Katalog, Varian & Riwayat Harga

- **`categories`**: `id`, `tenant_id`, `name VARCHAR(100)`, `sort_order INT DEFAULT 0`, `is_active BOOLEAN DEFAULT TRUE`, `created_at`, `updated_at`, `deleted_at`. Index: `(tenant_id, is_active, sort_order)`.
- **`products`**: `id`, `tenant_id`, `category_id NULL`, `name VARCHAR(180)`, `description TEXT NULL`, `image_url VARCHAR(255) NULL`, `track_stock BOOLEAN DEFAULT TRUE`, `is_taxable BOOLEAN DEFAULT TRUE`, `has_variants BOOLEAN DEFAULT FALSE`, `is_active BOOLEAN DEFAULT TRUE`, `created_at`, `updated_at`, `deleted_at`. Index: `(tenant_id, category_id, is_active)`.
- **`product_variants`**: `id`, `tenant_id`, `product_id`, `name VARCHAR(120) DEFAULT 'Reguler'` (produk tanpa varian tetap memiliki tepat 1 baris varian default agar seluruh logika harga, barcode, stok, dan item transaksi seragam tanpa duplikasi jalur kode!), `sku VARCHAR(64)`, `barcode VARCHAR(64) NULL`, `default_price BIGINT UNSIGNED`, `default_cogs BIGINT UNSIGNED DEFAULT 0`, `low_stock_threshold INT UNSIGNED DEFAULT 5`, `is_active BOOLEAN DEFAULT TRUE`, `created_at`, `updated_at`, `deleted_at`. Index: `UNIQUE (tenant_id, sku)`, `INDEX (tenant_id, barcode)`, `INDEX (tenant_id, product_id)`.
- **`outlet_product_prices`**: Override harga/ketersediaan per outlet. `id`, `tenant_id`, `outlet_id`, `product_variant_id`, `selling_price BIGINT UNSIGNED`, `is_available BOOLEAN DEFAULT TRUE`, `updated_at`. Index: `UNIQUE (tenant_id, outlet_id, product_variant_id)`.
- **`product_price_histories`**: Sumber kebenaran harga historis untuk verifikasi transaksi offline. `id`, `tenant_id`, `outlet_id NULL`, `product_variant_id`, `catalog_version BIGINT UNSIGNED`, `selling_price BIGINT UNSIGNED`, `cogs BIGINT UNSIGNED`, `effective_from DATETIME(3)`, `effective_to DATETIME(3) NULL`, `changed_by_user_id`. Index: `(tenant_id, product_variant_id, outlet_id, catalog_version)`.

### 3.3 Inventori & Buku Besar Stok

- **`outlet_stocks`**: Saldo stok aktual per varian per outlet. `id`, `tenant_id`, `outlet_id`, `product_variant_id`, `quantity INT NOT NULL DEFAULT 0` (signed agar mendukung kasus rekonsiliasi stok negatif dari offline sync), `updated_at`. Index: `UNIQUE (tenant_id, outlet_id, product_variant_id)`.
- **`stock_movements`** *(immutable)*: `id`, `tenant_id`, `outlet_id`, `product_variant_id`, `movement_type ENUM('sale','void_restock','refund_restock','adjustment_in','adjustment_out','opname_variance','po_receive','transfer_out','transfer_in')`, `quantity_delta INT NOT NULL`, `quantity_before INT NOT NULL`, `quantity_after INT NOT NULL`, `unit_cogs BIGINT UNSIGNED DEFAULT 0`, `reference_type VARCHAR(40)`, `reference_id BIGINT UNSIGNED`, `notes VARCHAR(255) NULL`, `created_by_user_id`, `created_at DATETIME(3)`. Index: `(tenant_id, outlet_id, product_variant_id, created_at)`.
- **`stock_adjustments`**: `id`, `tenant_id`, `outlet_id`, `reference_no VARCHAR(40)`, `reason ENUM('damaged','expired','lost','found','correction','initial_stock','other')`, `notes TEXT NULL`, `created_by_user_id`, `created_at`. Index: `UNIQUE (tenant_id, reference_no)`.
- **`stock_adjustment_items`**: `id`, `stock_adjustment_id`, `product_variant_id`, `quantity_delta INT NOT NULL`, `unit_cogs BIGINT UNSIGNED DEFAULT 0`, `notes VARCHAR(255) NULL`.

### 3.4 Shift, Pelanggan, Diskon, Pembayaran & Transaksi

- **`shifts`**: `id`, `tenant_id`, `outlet_id`, `client_uuid CHAR(36)`, `cashier_user_id`, `status ENUM('open','closed')`, `opening_cash BIGINT UNSIGNED`, `expected_cash BIGINT NULL`, `actual_cash BIGINT NULL`, `cash_variance BIGINT NULL`, `opened_at DATETIME(3)`, `closed_at DATETIME(3) NULL`, `closed_by_user_id NULL`, `closing_notes TEXT NULL`. Index: `UNIQUE (tenant_id, client_uuid)`, `INDEX (tenant_id, outlet_id, status)`.
- **`shift_cash_movements`** *(immutable)*: `id`, `tenant_id`, `shift_id`, `client_uuid CHAR(36)`, `type ENUM('cash_in','cash_out')`, `amount BIGINT UNSIGNED`, `reason VARCHAR(200)`, `created_by_user_id`, `created_at DATETIME(3)`. Index: `UNIQUE (tenant_id, client_uuid)`.
- **`customers`**: `id`, `tenant_id`, `name VARCHAR(150)`, `phone VARCHAR(30) NULL`, `email VARCHAR(160) NULL`, `notes TEXT NULL`, `created_at`, `updated_at`, `deleted_at`. Index: `(tenant_id, phone)`, `(tenant_id, name)`.
- **`discounts`**: `id`, `tenant_id`, `name VARCHAR(120)`, `code VARCHAR(40) NULL`, `scope ENUM('item','order')`, `type ENUM('percentage','fixed')`, `value BIGINT UNSIGNED` (basis points jika percentage, Rupiah jika fixed), `min_order_amount BIGINT UNSIGNED DEFAULT 0`, `max_discount_amount BIGINT UNSIGNED NULL`, `starts_at DATETIME NULL`, `ends_at DATETIME NULL`, `is_active BOOLEAN DEFAULT TRUE`, `created_at`, `updated_at`, `deleted_at`. Index: `(tenant_id, is_active, code)`.
- **`payment_methods`**: `id`, `tenant_id`, `code VARCHAR(40)`, `name VARCHAR(80)` (mis. `Tunai`, `QRIS`, `EDC Debit`, `Transfer Bank`), `category ENUM('cash','qris','card','bank_transfer','ewallet','other')`, `requires_reference BOOLEAN DEFAULT FALSE`, `is_active BOOLEAN DEFAULT TRUE`, `sort_order INT DEFAULT 0`. Index: `UNIQUE (tenant_id, code)`.
- **`receipt_sequences`**: `tenant_id`, `outlet_id`, `sequence_date DATE`, `last_number INT UNSIGNED NOT NULL DEFAULT 0`, `PRIMARY KEY (tenant_id, outlet_id, sequence_date)`.
- **`transactions`** *(immutable financial header; hanya `status` yang dapat berubah ke `voided`, `partially_refunded`, `refunded`)*: `id`, `tenant_id`, `outlet_id`, `shift_id`, `cashier_user_id`, `customer_id NULL`, `client_uuid CHAR(36)`, `receipt_number VARCHAR(40)`, `local_receipt_number VARCHAR(40) NULL`, `status ENUM('completed','voided','partially_refunded','refunded')`, `catalog_version BIGINT UNSIGNED`, `subtotal BIGINT UNSIGNED`, `item_discount_total BIGINT UNSIGNED DEFAULT 0`, `order_discount_id NULL`, `order_discount_amount BIGINT UNSIGNED DEFAULT 0`, `service_charge_amount BIGINT UNSIGNED DEFAULT 0`, `tax_amount BIGINT UNSIGNED DEFAULT 0`, `rounding_amount BIGINT DEFAULT 0`, `grand_total BIGINT UNSIGNED`, `total_paid BIGINT UNSIGNED`, `change_amount BIGINT UNSIGNED DEFAULT 0`, `total_cogs BIGINT UNSIGNED DEFAULT 0`, `is_offline_synced BOOLEAN DEFAULT FALSE`, `has_sync_conflict BOOLEAN DEFAULT FALSE`, `discount_approved_by_user_id NULL`, `voided_at DATETIME(3) NULL`, `voided_by_user_id NULL`, `void_reason VARCHAR(255) NULL`, `transacted_at DATETIME(3)`, `synced_at DATETIME(3) NULL`, `created_at DATETIME(3)`. Index: `UNIQUE (tenant_id, client_uuid)`, `UNIQUE (tenant_id, receipt_number)`, `INDEX (tenant_id, outlet_id, transacted_at)`, `INDEX (tenant_id, shift_id)`.
- **`transaction_items`** *(immutable)*: `id`, `tenant_id`, `transaction_id`, `product_id`, `product_variant_id`, `product_name_snapshot VARCHAR(180)`, `variant_name_snapshot VARCHAR(120)`, `sku_snapshot VARCHAR(64)`, `quantity INT UNSIGNED`, `unit_price BIGINT UNSIGNED`, `unit_cogs BIGINT UNSIGNED`, `discount_id NULL`, `discount_amount BIGINT UNSIGNED DEFAULT 0`, `line_total BIGINT UNSIGNED`, `is_taxable BOOLEAN`, `notes VARCHAR(200) NULL`. Index: `(tenant_id, transaction_id)`.
- **`transaction_payments`** *(immutable)*: `id`, `tenant_id`, `transaction_id`, `payment_method_id`, `payment_method_name_snapshot VARCHAR(80)`, `payment_category ENUM('cash','qris','card','bank_transfer','ewallet','other')`, `amount BIGINT UNSIGNED`, `reference_no VARCHAR(100) NULL`, `created_at DATETIME(3)`. Index: `(tenant_id, transaction_id)`, `(tenant_id, payment_method_id)`.
- **`refunds`** *(immutable)*: `id`, `tenant_id`, `outlet_id`, `transaction_id`, `shift_id`, `refund_number VARCHAR(40)`, `type ENUM('full','partial')`, `payment_method_id`, `refund_amount BIGINT UNSIGNED`, `restock_items BOOLEAN DEFAULT TRUE`, `reason VARCHAR(255) NOT NULL`, `requested_by_user_id`, `approved_by_user_id`, `created_at DATETIME(3)`. Index: `UNIQUE (tenant_id, refund_number)`, `INDEX (tenant_id, transaction_id)`.
- **`refund_items`** *(immutable)*: `id`, `refund_id`, `transaction_item_id`, `product_variant_id`, `quantity INT UNSIGNED`, `refund_line_amount BIGINT UNSIGNED`, `restocked BOOLEAN`.
- **`parked_orders`**: Pesanan ditahan (tersinkron online bila online, atau lokal Dexie bila offline). `id`, `tenant_id`, `outlet_id`, `client_uuid CHAR(36)`, `cashier_user_id`, `customer_id NULL`, `label VARCHAR(80)` (mis. `Meja 4` / `Bapak Budi`), `payload_json JSON`, `created_at`, `updated_at`. Index: `UNIQUE (tenant_id, client_uuid)`, `INDEX (tenant_id, outlet_id)`.

### 3.5 Sinkronisasi Offline & Audit Log

- **`sync_batches`**: `id`, `tenant_id`, `outlet_id`, `idempotency_key CHAR(36)`, `device_id VARCHAR(64)`, `user_id`, `total_items INT UNSIGNED`, `synced_count INT UNSIGNED`, `conflict_count INT UNSIGNED`, `quarantined_count INT UNSIGNED`, `created_at DATETIME(3)`. Index: `UNIQUE (tenant_id, idempotency_key)`.
- **`sync_conflicts`**: `id`, `tenant_id`, `outlet_id`, `client_uuid CHAR(36)`, `transaction_id NULL`, `conflict_type ENUM('negative_stock','price_drift','price_or_policy_mismatch','shift_mismatch')`, `status ENUM('open','resolved','dismissed') DEFAULT 'open'`, `details_json JSON`, `raw_payload_json JSON NULL`, `resolved_by_user_id NULL`, `resolved_at DATETIME(3) NULL`, `resolution_notes TEXT NULL`, `created_at DATETIME(3)`. Index: `(tenant_id, outlet_id, status)`.
- **`audit_logs`** *(immutable)*: `id`, `tenant_id`, `outlet_id NULL`, `actor_user_id NULL`, `approved_by_user_id NULL`, `action VARCHAR(80)` (mis. `transaction.voided`, `product.price_changed`, `stock.adjusted`, `auth.pin_failed`), `entity_type VARCHAR(60)`, `entity_id BIGINT UNSIGNED NULL`, `severity ENUM('info','warning','high') DEFAULT 'info'`, `before_json JSON NULL`, `after_json JSON NULL`, `ip_address VARCHAR(45) NULL`, `user_agent VARCHAR(255) NULL`, `created_at DATETIME(3)`. Index: `(tenant_id, created_at)`, `(tenant_id, action, created_at)`.

## 4. Tabel Terencana Fase 5 (Supply Chain & Inter-Outlet)

Skema berikut disiapkan agar konsisten dengan `stock_movements` dan `outlet_stocks` tanpa migrasi destruktif pada fase berikutnya:
- **`stock_opnames`** & **`stock_opname_items`**: `status ENUM('draft','counting','completed','cancelled')`, menyimpan `system_quantity`, `counted_quantity`, `variance_quantity`; saat disetujui (`completed`), menghasilkan baris `stock_movements(type='opname_variance')`.
- **`suppliers`**: `id`, `tenant_id`, `name`, `contact_name`, `phone`, `email`, `address`, `payment_terms_days`, `is_active`, `deleted_at`.
- **`purchase_orders`** & **`purchase_order_items`**: `po_number`, `outlet_id`, `supplier_id`, `status ENUM('draft','ordered','partial_received','received','cancelled')`, `ordered_qty`, `received_qty`, `unit_cost`; setiap penerimaan menghasilkan `stock_movements(type='po_receive')` dan memperbarui `product_variants.default_cogs` secara rata-rata tertimbang.
- **`stock_transfers`** & **`stock_transfer_items`**: `transfer_number`, `from_outlet_id`, `to_outlet_id`, `status ENUM('draft','in_transit','received','cancelled')`, `sent_at`, `received_at`; pengiriman memotong stok sumber (`transfer_out`), penerimaan menambah stok tujuan (`transfer_in`).

## 5. Strategi Konkurensi & Penguncian (Anti-Deadlock)

1. **Pengurangan Stok Serentak**: Sebelum mengubah `outlet_stocks`, urutkan `product_variant_id` secara menaik (`ASC`), lalu lakukan `SELECT ... FROM outlet_stocks WHERE tenant_id = ? AND outlet_id = ? AND product_variant_id IN (...) ORDER BY product_variant_id ASC FOR UPDATE` di dalam `DB::transaction()`. Urutan deterministik mencegah deadlock lintas transaksi kasir paralel.
2. **Penomoran Struk Atomik**: Gunakan `INSERT INTO receipt_sequences ... ON DUPLICATE KEY UPDATE last_number = LAST_INSERT_ID(last_number + 1)` atau `SELECT ... FOR UPDATE` pada baris `(tenant_id, outlet_id, sequence_date)` di dalam transaksi yang sama untuk menghasilkan `INV-{OUTLET_CODE}-{YYYYMMDD}-{0001}` tanpa tabrakan.
3. **Pencegahan Double Refund**: Saat memproses refund, kunci baris `transactions` dengan `lockForUpdate()`, hitung total kuantitas yang sudah di-refund sebelumnya dari `refund_items`, dan tolak jika permintaan melebihi sisa kuantitas item asli.

## 6. Skema Client-Side IndexedDB (Dexie `nexpos_db`, v1)

```typescript
// frontend/src/db/schema.ts (blueprints)
db.version(1).stores({
  meta: 'key',                                                     // catalog_version, tenant_id, active_outlet_id, last_synced_at
  categories: 'id, sort_order, is_active',
  products: 'id, category_id, name, is_active',
  variants: 'id, product_id, sku, barcode, is_active',             // menyimpan effective_price outlet aktif & stok lokal estimasi
  discounts: 'id, code, scope, is_active',
  payment_methods: 'id, category, is_active, sort_order',
  active_shift: 'client_uuid, outlet_id, status',
  parked_orders: 'client_uuid, outlet_id, updated_at',
  outbox_transactions: 'client_uuid, status, outlet_id, offline_created_at', // status: pending|syncing|synced|conflict|quarantined|failed
  outbox_cash_movements: 'client_uuid, status, shift_client_uuid, created_at',
  local_receipts: 'client_uuid, receipt_number, transacted_at'     // arsip struk lokal 7 hari terakhir untuk cetak ulang offline
});
```
