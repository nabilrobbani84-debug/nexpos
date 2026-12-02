---
name: nexpos-engineering-skill
description: >
  Permanent operating rules for AI coding agents working on NexPOS.
  Enforces PRD.md business rules, DESIGN.md UI system, financial safety,
  shadcn/ui v4.23.1, anti-slop v4.0.1, and ponytail v5.3.3 discipline.
---

# NexPOS AI Coding Agent Skill

Aturan tetap ini berlaku pada setiap sesi pengembangan, perbaikan bug, refactor, dan review kode di repositori NexPOS.

---

## 1. Mandatory Agent Workflow (12 Langkah Wajib)

Setiap kali menerima tugas, agent wajib menjalankan urutan berikut:

1. **Baca [PRD.md](PRD.md)**: Verifikasi Feature ID (`FR-xxx`), prioritas (`P0`/`P1`/`P2`), cakupan role RBAC (6 peran), dan Business Rules (`BR-001`..`BR-011`) yang terkait.
2. **Baca [DESIGN.md](DESIGN.md) untuk semua pekerjaan UI**: Gunakan token warna semantik, skala tipografi/spasi, 23 standar komponen, aturan responsif, dan checklist kualitas visual sebagai data desain.
3. **Periksa `SKILL.md` ini**: Pastikan seluruh prinsip rekayasa dan aturan keselamatan finansial terpenuhi.
4. **Inspeksi struktur repositori sebelum menulis kode**: Baca file terkait, caller, migrasi, skema Zod/FormRequest, dan tes yang sudah ada. Jangan menebak path atau perilaku kode.
5. **Gunakan komponen dan utilitas yang sudah ada**: Prioritaskan komponen `shadcn/ui` terpasang, domain service backend, dan helper bersama sebelum membuat kode baru.
6. **Patuhi seluruh Business Rules (`BR-001`..`BR-011`)**: Jangan mengubah rumus pajak, diskon, pembulatan IDR, stok negatif, refund/void, cash drawer, penomoran transaksi, atau zona waktu `Asia/Jakarta` di luar spesifikasi.
7. **Tulis kode paling sederhana yang tuntas**: Ikuti hierarki perubahan terkecil (`ponytail` v5.3.3 `full` mode).
8. **Hindari dependency tanpa kebutuhan nyata**: Gunakan fitur standar Laravel/PHP 8.4, MySQL 8, Browser API, `Intl.NumberFormat('id-ID')`, atau paket yang sudah terpasang. Jangan menambah library baru hanya untuk beberapa baris logika.
9. **Hindari duplikasi business logic**: Kalkulasi transaksi (`TransactionCalculator`), mutasi stok (`StockLedgerService`), dan cek izin RBAC hanya boleh memiliki satu sumber kebenaran di backend.
10. **Jaga keamanan transaksi & isolasi tenant**: Tegakkan autentikasi Sanctum SPA cookie, 4 lapis isolasi `tenant_id`, validasi outlet, dan audit log pada aksi sensitif.
11. **Tulis dan jalankan testing**: Setiap logika non-trivial (uang, stok, RBAC, validasi, sync, parser, alur UI kritis) wajib memiliki tes otomatis yang lulus sebelum tugas dinyatakan selesai.
12. **Laporkan perubahan secara ringkas dan jujur**: Sebutkan file yang diubah, perintah verifikasi yang benar-benar dijalankan beserta hasilnya, serta 1-2 baris hal yang dilewati/risiko tersisa.

---

## 2. Engineering Principles

- **YAGNI**: Jangan membangun fitur P1/P2, opsi konfigurasi spekulatif, atau abstraksi "untuk nanti" saat mengerjakan P0 (kecuali seam skema terencana seperti `outlet_id` dan `client_uuid` yang sudah ditetapkan di PRD/Database).
- **KISS**: Controller tipis, Action/Service langsung memanggil Eloquent dan Query Builder tanpa lapisan Repository/Interface wrapper yang tidak perlu.
- **DRY secara proporsional**: Satukan logika bisnis yang benar-benar sama (khususnya perhitungan uang, stok, dan format IDR); jangan memaksakan abstraksi generik untuk dua bagian UI yang berbeda kebutuhan.
- **SOLID ketika relevan**: Pisahkan tanggung jawab kalkulasi murni (`TransactionCalculator`), persistensi stok (`StockLedgerService`), dan kontroler HTTP; hindari over-engineering kelas kecil.
- **Type Safety**: TypeScript `strict` mode tanpa `any` liar; PHP 8.4 dengan typed properties, return types, dan enum; validasi kontrak dengan Zod (frontend) dan `FormRequest` (backend).
- **Server-Side Validation**: Validasi frontend hanya untuk UX; seluruh trust boundary, foreign key tenant (`Rule::exists(...)->where('tenant_id', $tenantId)`), batas diskon role, dan ketersediaan stok wajib divalidasi di backend.
- **Database Transaction Integrity**: Seluruh operasi penjualan, pembayaran, mutasi stok, refund, void, penerimaan PO, dan tutup shift wajib dibungkus `DB::transaction()` dengan `lockForUpdate()` terurut (`product_variant_id ASC`) untuk mencegah race condition dan deadlock.
- **Accessibility (WCAG 2.2 AA)**: Kontrol native (`<button>`, `<a href>`), focus ring terlihat (`>= 3:1`), kontras terverifikasi di light & dark mode, target sentuh `>= 44x44px`, navigasi keyboard penuh, dan dukungan `prefers-reduced-motion`.
- **Responsive-First**: Desain dan uji mulai dari mobile (`390px`), tablet (`820px`), lalu desktop (`1280px`) dengan nol horizontal overflow.
- **Secure-by-Default**: Sanctum SPA Cookie (`HttpOnly`, `Secure`, `SameSite=Lax`), password/PIN Argon2id, rate-limit login & PIN lockout, tanpa menyimpan token rahasia di `localStorage`, tanpa raw SQL tak terikat parameter, dan tanpa integrasi palsu.

---

## 3. Financial Safety (Larangan Mutlak)

Pelanggaran terhadap salah satu aturan berikut dianggap cacat kritis dan wajib ditolak:

1. **Dilarang mempercayai harga satuan atau total dari frontend**: Server wajib mengambil harga jual, HPP, dan status pajak dari katalog database server (`outlet_product_prices` / `product_variants` atau `product_price_histories` untuk sync offline P1) lalu menghitung ulang subtotal, diskon, pajak, pembulatan, grand total, dan kembalian.
2. **Dilarang menggunakan floating-point untuk uang**: Seluruh nominal Rupiah wajib disimpan dan dihitung sebagai bilangan bulat (`BIGINT` MySQL, `int` PHP, integer `number` TS) dalam satuan 1 Rupiah penuh; persentase dalam basis points (`INT UNSIGNED`, 1% = `100`) dengan pembulatan integer `round_half_up`.
3. **Dilarang menghapus transaksi selesai tanpa audit**: Tabel `transactions`, `transaction_items`, `transaction_payments`, `refunds`, `stock_movements`, `shift_cash_movements`, dan `audit_logs` bersifat append-only. Pembatalan atau pengembalian hanya melalui alur resmi Void/Refund (`FR-023`) dengan alasan wajib, otorisasi supervisor, dan catatan `audit_logs`.
4. **Dilarang mengubah histori transaksi secara diam-diam**: Edit nama/harga/HPP produk di katalog tidak boleh mengubah snapshot item maupun angka transaksi yang sudah `completed`.
5. **Dilarang mengurangi stok dua kali saat sinkronisasi atau retry jaringan**: Setiap pembuatan transaksi dan batch sync wajib menyertakan `Idempotency-Key` dan `client_uuid` (UUIDv7) dengan constraint unik `UNIQUE(tenant_id, client_uuid)` sehingga permintaan ulang selalu idempoten.
6. **Dilarang menganggap pembayaran berhasil hanya karena UI menampilkan sukses**: Transaksi online baru berstatus `completed` setelah respons sukses tervalidasi dari server; transaksi offline (P1) wajib berstatus eksplisit `Menunggu Sinkronisasi` sampai server mengonfirmasi; pembayaran QRIS/gateway resmi (P2) baru lunas setelah verifikasi signature webhook/status server resmi.

---

## 4. Verified Upstream Standards

| Sumber | Versi Terverifikasi | Aturan Praktis di NexPOS |
|---|---|---|
| `shadcn-ui/ui` | `shadcn` v4.23.1 | Cek `npx shadcn@latest info --json` & `docs <komponen>` sebelum pakai; pasang lewat CLI (`add`), jangan salin file mentah. Gunakan `FieldGroup`/`Field`, `InputGroup`, `ToggleGroup`, `Empty`, `Alert`, `Skeleton`, `Spinner`, `sonner`, `data-icon`, `gap-*` (bukan `space-y-*`), `size-*`, dan token semantik. |
| `miqdadbadjuber/anti-slop` | v4.0.1 | Terapkan mode **During** pada UI baru dan **4-block Delivery Gate** sebelum selesai. Hard Gate: nol em dash pada UI copy (R-02), mobile tanpa overflow & target >= 44px (R-03), nol angka/nama dummy (R-17/R-18/R-38), nol link/tombol mati (R-24/R-26), kontras AA (R-25), wajib Empty/Loading/Error (R-27), keyboard & semantik (R-32/R-39), verifikasi build & klik nyata (R-35). |
| `DietrichGebert/ponytail` | v5.3.3 | Mode **`full`**. Ambil solusi terkecil yang tuntas (cek butuh ada -> reuse kode -> stdlib/platform -> dep terpasang -> kode minimal). Jangan pernah memotong validasi trust boundary, integritas data/uang, keamanan, aksesibilitas, atau kalibrasi cetak termal. Tandai kompromi MVP dengan `// shortcut: <batas>, <kapan upgrade>`. |

### Kebersihan Komentar Kode (`antislop-code`)
- Komentar hanya menjelaskan **mengapa** (aturan bisnis, urutan row lock, batasan platform) dalam 1 baris (maks 2 baris).
- Dilarang menulis separator dekoratif (`// ====`), narasi langkah (`// Step 1:`), emoji di komentar, atau komentar yang mengulang nama fungsi/variabel.

---

## 5. Verification & Change Reporting Standard

Sebelum menyatakan pekerjaan selesai:
- **Backend**: `./vendor/bin/pint --test` dan `php artisan test` (terhadap MySQL 8 test DB) lulus.
- **Frontend**: `npx tsc --noEmit`, `npm run lint`, `npm run test`, dan `npm run build` lulus.
- **UI & Alur Kritis**: Lulus Visual Quality Checklist di [DESIGN.md](DESIGN.md) pada mode terang & gelap serta viewport mobile/tablet/desktop (`npx playwright test` untuk alur E2E).
- **Format Laporan Akhir**: Ringkas daftar file yang diubah, bukti verifikasi nyata, dan tutup dengan 1-2 baris catatan mengenai hal yang belum diperiksa/dilewati serta risiko yang perlu diketahui reviewer.
