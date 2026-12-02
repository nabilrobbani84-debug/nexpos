# Design System & UI Guidelines: NexPOS

> **Versi**: 2.0 (Phase 2 Design System) | **Selaras dengan**: [PRD.md](PRD.md) v2.0
> **Fondasi**: `shadcn/ui` (`shadcn` v4.23.1, `--base radix`, Tailwind CSS v4) + filter kualitas `anti-slop` (v4.0.1)
> **Dial**: `ENERGY 1 / RHYTHM 2 / MOTION 1` | **Bahasa UI**: Bahasa Indonesia | **Mata Uang**: IDR

---

## 1. Design Principles & Visual Direction

Identitas visual NexPOS bertema **"Warm Ledger & Precision Counter"**: antarmuka SaaS ritel modern yang tenang, tajam, dan cepat dipakai kasir selama 8-12 jam di bawah pencahayaan toko yang terang maupun redup.

### Prinsip Inti
1. **Operational Efficiency First**: Setiap layar melayani satu keputusan kerja utama (checkout cepat, pemantauan stok, rekonsiliasi kas), bukan memajang kartu dekoratif.
2. **High Readability**: Nominal Rupiah, jumlah item, status stok, dan tombol bayar selalu terbaca dalam sekali lirik.
3. **Mobile-First & Multi-Device**: Didesain berurutan dari smartphone, tablet kasir (8-11 inci), hingga desktop tanpa memeras layout desktop ke layar kecil.
4. **Consistent Interaction Patterns**: Aksi konfirmasi, validasi form, empty/loading/error state, dan overlay mengikuti pola `shadcn/ui` yang sama di seluruh modul.
5. **Honest Interface**: Tidak ada metrik dummy, grafik tanpa pertanyaan bisnis, menu mati (R-24), atau klaim integrasi QRIS/payment gateway otomatis sebelum resmi tersedia.

### Larangan Visual Tegas (Anti-Patterns)
- **Dilarang**: template dashboard AI generik (4 stat card identik + grafik generik + feed dummy), gradien dekoratif (`0`), glassmorphism/blur (`0`), glow/neon (`0`), kartu serba pill/over-rounded, warna acak di luar token semantik, judul raksasa yang memakan ruang kerja kasir, emoji sebagai pengganti ikon, serta animasi yang memperlambat kasir.
- **Identitas Merek (R-23)**: Sebelum logo tenant diunggah melalui Pengaturan Profil Bisnis (`FR-002`), tampilkan wordmark teks nama bisnis (default `NexPOS`) dalam `Plus Jakarta Sans` semi-bold dengan monogram kotak sederhana.

---

## 2. Color System & Design Tokens (WCAG 2.2 AA Terverifikasi)

Seluruh 11 peran token warna semantik tersedia dalam **Mode Terang (default toko terang)** dan **Mode Gelap (toggle penuh untuk shift malam/ruang redup)**. Setiap rasio kontras di bawah telah diverifikasi secara matematis menggunakan rumus luminansi WCAG 2.x (target teks normal `>= 4,5:1`, teks besar & batas kontrol UI `>= 3:1`).

### 2.1 Tabel Token Semantik

| Token Semantik | Light Mode (Hex) | Dark Mode (Hex) | Rasio Kontras Terverifikasi (Light / Dark) | Penggunaan |
|---|---|---|---|---|
| **Background** (`--background`) | `#F7F6F2` | `#121417` | Dasar canvas (anti-silau) | Latar halaman utama |
| **Surface** (`--surface`, `--card`, `--popover`) | `#FFFFFF` | `#1A1D21` | Permukaan panel & kartu | Kartu produk, panel keranjang, dialog, tabel |
| **Foreground** (`--foreground`) | `#17191C` | `#F3F2EE` | `17.61:1` / `15.10:1` (di Surface) | Teks utama, nominal Rupiah, judul |
| **Primary** (`--primary` / `-fg`) | `#0F5C45` / `#FFFFFF` | `#34C796` / `#081C15` | `7.96:1` / `8.22:1` | CTA utama (`Proses Bayar`, `Simpan`), penanda menu aktif |
| **Secondary** (`--secondary` / `-fg`) | `#E8E5DC` / `#17191C` | `#2A2F37` / `#F3F2EE` | `13.98:1` / `12.02:1` | Tombol sekunder (`Batal`, `Tahan Pesanan`, preset pecahan uang) |
| **Muted** (`--muted` / `--muted-foreground`) | `#EFEDE7` / `#52565E` | `#24282E` / `#A5AAB3` | `7.36:1` / `7.25:1` (di Surface) | Header tabel, label bantu, metadata SKU/waktu |
| **Border** (`--border` / `--input` / `--ring`) | `#DDD9CE` / `#78756C` / `#0F5C45` | `#2D323B` / `#6D737D` / `#34C796` | Input `4.61:1` / `3.54:1`; Ring `7.96:1` / `7.86:1` | Garis pemisah tipis, batas input/kontrol (`>= 3:1`), focus ring |
| **Success** (`--success` / `-fg` / `-subtle`) | `#146C43` / `#FFFFFF` / `#E7F4EE` | `#4ADE9E` / `#071F14` / `#112B22` | Solid `6.45:1` / `10.07:1`; Subtle `7.04:1` / `8.36:1` | Status `Lunas`, `Online`, `Stok Aman`, konfirmasi berhasil |
| **Warning** (`--warning` / `-fg` / `-subtle`) | `#9A4B00` / `#FFFFFF` / `#FEF3DC` | `#F5B547` / `#1F1202` / `#30230D` | Solid `6.21:1` / `10.11:1`; Subtle `6.98:1` / `8.92:1` | `Stok Menipis`, `Offline / Menunggu Sync`, selisih kas |
| **Destructive** (`--destructive` / `-fg` / `-subtle`) | `#B42318` / `#FFFFFF` / `#FDECEB` | `#C62828` / `#FFFFFF` / `#361615` | Solid `6.57:1` / `5.62:1`; Subtle `5.75:1` / `7.01:1` | `Stok Habis`, `Void`, `Refund`, hapus data, pesan error |
| **Info** (`--info` / `-fg` / `-subtle`) | `#1D5B8C` / `#FFFFFF` / `#EBF4FB` | `#67B7F5` / `#071826` / `#122638` | Solid `7.17:1` / `8.28:1`; Subtle `7.97:1` / `8.03:1` | Informasi sistem (`Pencatatan Manual`, `Salinan Struk`, filter aktif) |

- **Aksen Perhatian Tunggal**: `--accent-brand` Terracotta (`#B44B10` teks `#FFFFFF` `5.31:1` di Light; `#F59E56` teks `#1D0E05` `8.87:1` di Dark) hanya dipakai untuk penanda status operasional prioritas (badge jumlah item keranjang, antrean offline, pesanan ditahan), tidak disebar ke seluruh elemen.
- **Aturan Tailwind v4**: Seluruh token dipetakan melalui `@theme inline` di `frontend/src/index.css`. Komponen wajib memakai utility semantik (`bg-surface`, `text-foreground`, `text-muted-foreground`, `bg-primary`), dilarang menulis kelas warna mentah (`bg-emerald-700`, `text-gray-500`) atau override `dark:` manual.

---

## 3. Typography Scale & Format Angka Rupiah

- **Font UI Utama**: `Plus Jakarta Sans` (`400`, `500`, `600`, `700`). Dipilih karena dirancang dengan proporsi modern yang sangat jelas untuk kosakata Bahasa Indonesia pada ukuran 12-15px dan memberi identitas unik (bukan font default AI seperti Inter/Geist/Space Grotesk).
- **Font Kode & Struk**: `IBM Plex Mono` (`400`, `500`, `600`) khusus untuk nomor struk (`INV-MAIN-20261201-0001`), kode SKU, barcode, dan pratinjau struk termal. Dilarang dipakai sebagai judul halaman.

| Kategori | Token / Peran | Mobile | Desktop | Weight / Line-Height | Aturan Khusus |
|---|---|---|---|---|---|
| **Heading** | `h1` (Judul Halaman) | `20px` | `22px` | `600` / `1.25` | Maksimal 1 `h1` per halaman; ringkas, tidak berlebihan |
| **Heading** | `h2` (Judul Bagian/Modal) | `16px` | `18px` | `600` / `1.3` | Kepala kartu, dialog, sheet |
| **Heading** | `h3` (Sub-bagian/Kartu) | `14px` | `15px` | `600` / `1.35` | Nama grup form, nama produk POS |
| **Body** | `body-md` (Utama) | `14px` | `14px` | `400` / `1.5` | Isi formulir, label kontrol, deskripsi |
| **Body** | `body-sm` (Sekunder) | `13px` | `13px` | `400` / `1.45` | Catatan item keranjang, teks bantuan |
| **Caption** | `caption` | `12px` | `12px` | `500` / `1.4` | Timestamp WIB, SKU, badge status (tanpa ALL-CAPS berjarak lebar) |
| **Numeric** | `num-std` | `14px` | `14px` | `500` / `1.2` | Wajib `tabular-nums lining-nums`; rata kanan di kolom angka |
| **Currency** | `currency-line` | `14px` | `15px` | `600` / `1.2` | `tabular-nums`; format `Rp 25.000` (negatif `-Rp 5.000`), tanpa `,00` |
| **Currency** | `currency-total` | `22px` | `26px` | `700` / `1.15` | `tabular-nums`; khusus Grand Total keranjang, modal bayar, dan kembalian |
| **Table** | `table-head` / `table-cell` | `12px` / `13px` | `12px` / `14px` | `600` / `400` | Header sentence case `text-muted-foreground`; kolom nominal & stok rata kanan `tabular-nums` |

**Aturan Microcopy (R-02, R-15, R-16)**: Gunakan kata kerja konkret Bahasa Indonesia (`Proses Bayar`, `Simpan Produk`, `Tambah Kategori`, `Cetak Struk`, `Ekspor CSV`). Dilarang memakai em dash, buzzword marketing, atau placeholder fiktif (`John Doe`); gunakan placeholder eksplisit (`Contoh: Kopi Susu Gula Aren`, `0812xxxxxxxx`).

---

## 4. Spacing, Radius & Elevation Scale

- **Spacing Scale (basis 4px)**: `4px` (`gap-1`), `8px` (`gap-2`), `12px` (`gap-3`), `16px` (`gap-4`), `20px` (`gap-5`), `24px` (`gap-6`), `32px` (`gap-8`).
  - Padding halaman: `16px` (mobile), `20px` (tablet), `24px` (desktop).
  - Padding kartu standar: `16px`; kartu produk POS: `12px` agar lebih banyak produk terlihat.
  - Jarak antar target sentuh bersebelahan: minimal `8px`.
  - Gunakan `flex flex-col gap-*` (bukan `space-y-*`) dan `size-*` untuk dimensi persegi.
- **Radius Scale (R-11, tidak serba bulat)**:
  - Badge & chip status: `6px` (`--radius-sm`).
  - Input, Select, Button, item menu: `8px` (`--radius-md`).
  - Card, Dialog, Sheet, Kartu Produk: `10px` (`--radius-lg`).
- **Elevation / Shadow (R-12)**: Permukaan default datar dengan batas `1px solid var(--border)`. Gunakan `shadow-sm` hanya untuk elemen overlay mengambang (`Dialog`, `Popover`, `DropdownMenu`, `Sheet`, `Drawer`, dan bilah sticky checkout mobile).
- **Ikonografi (`lucide-react`, R-04)**: Uniform `strokeWidth={1.75}`, hanya untuk ikon aksi/objek fungsional konkret. Wajib `aria-hidden="true"` bila disertai teks, atau `aria-label` pada tombol khusus ikon. Di dalam `Button`, gunakan atribut `data-icon="inline-start|inline-end"` tanpa kelas ukuran manual.

---

## 5. Component Guidelines (23 Komponen Standar, Fondasi `shadcn/ui` v4)

Seluruh komponen dipasang melalui `npx shadcn@latest add <komponen>` lalu disesuaikan tokennya via `src/index.css` dan varian `cva` tanpa mengulang markup mentah.

| # | Komponen | Fondasi `shadcn/ui` | Standar Penggunaan & Penyesuaian POS |
|---|---|---|---|
| 1 | **Button** | `Button` | Varian: `default` (Primary), `secondary`, `outline`, `ghost`, `destructive`. Tinggi standar `40px` desktop, `>= 44px` mobile, `48px` untuk tombol utama POS (`Bayar`). State proses memakai `Spinner` + `disabled`. |
| 2 | **Input** | `Input` + `FieldGroup`/`Field` | Selalu berada di dalam `Field` + `FieldLabel` terlihat; validasi memakai `data-invalid` pada `Field` dan `aria-invalid` pada `Input`. Input nominal Rupiah memakai prefix `Rp` (`InputGroupAddon`) + `inputMode="numeric"`. |
| 3 | **Select** | `Select` | Seluruh `SelectItem` wajib dibungkus `SelectGroup`. Gunakan untuk daftar opsi tetap (`<= 12` item); gunakan `Combobox` bila daftar panjang (produk/pelanggan). |
| 4 | **Search** | `InputGroup` + `InputGroupInput` | Ikon cari di kiri, tombol hapus (`X`, `aria-label="Hapus pencarian"`) saat terisi, mendukung shortcut `F2` di POS dan menangkap input barcode HID (P1). |
| 5 | **Dialog** | `Dialog` / `AlertDialog` | Wajib memiliki `DialogTitle` (dapat `sr-only` bila perlu) dan tutup dengan `Escape`. Gunakan `AlertDialog` untuk aksi destruktif (hapus, void, refund). |
| 6 | **Drawer** | `Drawer` (bottom sheet) | Dipakai di **mobile** untuk keranjang checkout, filter tabel, dan detail item agar nyaman dijangkau ibu jari. |
| 7 | **Sheet** | `Sheet` (side panel) | Dipakai di **tablet/desktop** untuk detail transaksi, pratinjau struk samping, atau form edit cepat tanpa kehilangan konteks daftar. |
| 8 | **Data Table** | `Table` (`@tanstack/react-table` jika perlu sort/filter kompleks) | Kolom dipilih berdasarkan keputusan pengguna (bukan generik Name/Status/Date/Actions). Angka rata kanan `tabular-nums`. Di mobile (`< 640px`), reflow menjadi daftar kartu ringkas atau scroll terkontrol dalam wrapper tabel agar halaman tidak overflow. |
| 9 | **Sidebar** | `Sidebar` | Terkelompok berdasarkan tugas (`Operasional`, `Katalog & Stok`, `Laporan`, `Pengaturan`), hanya menampilkan rute aktif sesuai 6 role RBAC. Item aktif ditandai latar `primary/10` + teks `primary` `600` + batang vertikal kiri `3px` yang tetap terlihat saat diciutkan (`aria-expanded`). |
| 10 | **Bottom Navigation** | Komponen layout nav mobile | Hanya tampil di `< 640px`, maksimal 4 destinasi inti berlabel teks (tanpa ikon saja) + `Lainnya` (`Sheet`), tinggi ringkas `60px` + `padding-bottom: env(safe-area-inset-bottom)`, halaman memberi ruang bawah agar konten tidak tertutup. |
| 11 | **Toast** | `sonner` (Radix base) | Posisi atas-tengah/kanan atas agar tidak menutupi tombol `Bayar` bawah. Durasi singkat `2,5-3,5 detik`; error kritis memakai `Alert`, bukan toast yang cepat hilang. |
| 12 | **Badge** | `Badge` | Radius `6px` hanya untuk status faktual (`Lunas`, `Void`, `Menipis`, `Habis`, `Manual`, `Offline`). Selalu membawa teks jelas (tidak pernah warna saja atau label marketing). |
| 13 | **Card** | `Card` | Gunakan komposisi penuh (`CardHeader`/`CardTitle`/`CardContent`/`CardFooter`) seperlunya. Latar `--surface`, border `1px solid var(--border)`, tanpa shadow kecuali melayang. |
| 14 | **Tabs** | `Tabs` / `ToggleGroup` | `TabsTrigger` wajib di dalam `TabsList`. Gunakan `Tabs` untuk perpindahan kategori/sub-halaman; gunakan `ToggleGroup` untuk pilihan 2-5 opsi (mis. `%` vs `Rp`, `58mm` vs `80mm`). |
| 15 | **Dropdown** | `DropdownMenu` | Item wajib dalam `DropdownMenuGroup`. Hanya memuat aksi yang benar-benar berfungsi; hapus item belum terbangun (R-26). |
| 16 | **Date Picker** | `Popover` + `Calendar` | Wajib menyediakan preset cepat operasional (`Hari Ini`, `Kemarin`, `7 Hari Terakhir`, `30 Hari Terakhir`, `Rentang Kustom`) dengan batas tanggal lokal `Asia/Jakarta` (`BR-011`). |
| 17 | **Product Card** *(POS)* | `<button>` komposisi `Card` | Seluruh kartu dapat diketuk (`min-h-[96px]`), menampilkan nama produk (maks 2 baris), harga jual `tabular-nums` tegas, badge stok (`Menipis`/`Habis` bila relevan), dan foto opsional berdimensi tetap (`aspect-square`, R-40). Produk habis (mode `block`) tampil `disabled` dengan label `Habis`. |
| 18 | **Cart Item** *(POS)* | Baris komposisi keranjang | Nama produk + varian + catatan singkat, tombol `-` / jumlah / `+` (`>= 44x44px` mobile / `40px` desktop), tombol hapus ber-`aria-label`, dan subtotal baris rata kanan `tabular-nums`. |
| 19 | **Payment Summary** *(POS)* | Footer sticky panel keranjang | Baris terpisah jelas: Subtotal, Diskon (P1, tampil jika `> 0`), Pajak (tampil jika aktif + nama pajak), Pembulatan (tampil jika `!= 0`), `Separator`, Grand Total (`currency-total`), dan satu tombol utama `Proses Bayar`. |
| 20 | **Receipt** *(POS)* | Komponen cetak `@media print` | Font `IBM Plex Mono`, opsi lebar `58mm` dan `80mm`, menampilkan branding bisnis, nomor transaksi, waktu WIB, kasir, item/qty/subtotal, rincian pajak & pembulatan, metode bayar (dengan label `Manual` jika manual), kembalian, footer, serta penanda `[SALINAN STRUK]` saat cetak ulang. |
| 21 | **Empty State** | `Empty` | Menjelaskan alasan kosong dan menyediakan satu aksi langsung (bedakan kosong awal vs hasil pencarian/filter nihil). |
| 22 | **Loading State** | `Skeleton` + `Spinner` | `Skeleton` mengikuti struktur daftar/kartu nyata agar layout tidak meloncat; tombol proses menampilkan `Spinner` + teks progres (`Memproses...`). |
| 23 | **Error State** | `Alert` (`variant="destructive"`) | Menyatakan apa yang gagal dalam Bahasa Indonesia yang jelas disertai tombol `Coba Lagi`. |

---

## 6. Responsive Breakpoints & POS Layout Rules

| Breakpoint | Rentang Lebar | Navigasi | Tata Letak POS & Halaman Admin |
|---|---|---|---|
| **Mobile** | `< 640px` | Bottom Navigation (maks 4 tab + `Sheet` Lainnya) | POS: pencarian + tab kategori horizontal + grid produk 2 kolom + **Sticky Checkout Summary** di atas bottom nav (`N item · Rp XX.XXX -> Bayar`) yang membuka `Drawer` keranjang & pembayaran. Filter/detail tabel menggunakan `Drawer`. |
| **Tablet** | `640px - 1023px` | Sidebar rail ikon dapat diperluas (`aria-expanded`) | POS split adaptif **58% Katalog (3 kolom) / 42% Panel Keranjang tetap**. Panel keranjang memakai `flex flex-col h-full min-h-0` dengan daftar item scrollable dan Payment Summary menempel di bawah sehingga area bayar tidak pernah terpotong. |
| **Desktop** | `>= 1024px` | Sidebar kiri penuh terkelompok + tombol ciutkan | POS split **65% Katalog (4-5 kolom) / 35% Panel Keranjang** + shortcut keyboard (`F2` cari, `F4` bayar, `Esc` tutup dialog). Dashboard menampilkan strip aksi prioritas (jika ada) + ringkasan omzet & rincian terstruktur. |

Aturan responsif keras:
- Minimum target sentuh **`44x44 CSS px`** di seluruh perangkat sentuh (`48x48 px` pada tombol `+`/`-`, pecahan uang cepat, dan tombol `Bayar`).
- Gunakan `dvh` (bukan `100vh`) untuk tinggi layar POS penuh agar tidak terpotong address bar mobile.
- Nol horizontal overflow (`document.documentElement.scrollWidth <= window.innerWidth`) pada seluruh lebar mulai `360px` ke atas.

---

## 7. POS Experience (10 Alur Inti Kasir)

Seluruh 10 kebutuhan kasir dirancang untuk meminimalkan jumlah interaksi:

| # | Tugas Kasir | Pola Interaksi Minimal | Target Efisiensi |
|---|---|---|---|
| 1 | **Mencari produk** | Input `Search` selalu di puncak katalog (fokus instan via `F2`; P1: auto-capture barcode scanner HID) | 0 klik (scan) atau 1 ketuk |
| 2 | **Memilih kategori** | Baris tab kategori horizontal dengan item `Semua` di awal, dapat digeser tanpa overflow halaman | 1 ketuk |
| 3 | **Menambah produk ke keranjang** | Ketuk `Product Card` non-varian -> langsung `+1`; produk bervarian -> `Dialog` pilih varian 1 ketuk | 1 ketuk (non-varian), 2 ketuk (varian) |
| 4 | **Mengubah kuantitas** | Tombol `-` / `+` pada `Cart Item` atau ketuk angka kuantitas untuk input langsung | 1 ketuk |
| 5 | **Menghapus item** | Kurangi sampai `0` atau ketuk ikon hapus pada baris item (konfirmasi hanya untuk `Kosongkan Keranjang`) | 1 ketuk |
| 6 | **Mengaplikasikan diskon (P1)** | Tombol `Diskon` pada item atau ringkasan keranjang -> `ToggleGroup` (`%` / `Rp`) atau pilih promo preset; memicu modal PIN Supervisor hanya jika melampaui batas role | 2 ketuk (dalam batas role) |
| 7 | **Melihat total pembayaran** | `Payment Summary` selalu terlihat (panel kanan tablet/desktop; sticky bar mobile) dengan `currency-total` | 0 klik (selalu terlihat) |
| 8 | **Memilih metode pembayaran** | Modal Pembayaran menampilkan tab `Tunai` (aktif default + tombol `Uang Pas` & pecahan Rupiah) dan metode manual aktif (`QRIS (Manual)`, `EDC`, `Transfer`) + opsi `Bayar Terpisah (Split)` | 1 ketuk (`Uang Pas` tunai) |
| 9 | **Memproses transaksi** | Satu tombol utama `Selesaikan Transaksi` berstate loading (`Spinner` + `disabled` anti-double submit) mengirim request ber-`Idempotency-Key` | 1 ketuk (total 3 ketuk untuk transaksi tunai pas!) |
| 10 | **Melihat & mencetak struk** | Layar sukses menampilkan kembalian besar (`currency-total`), pratinjau struk, tombol `Cetak Struk` (58/80mm), `Bagikan WhatsApp`, dan `Transaksi Baru` (`Enter`) | 1 ketuk cetak / mulai ulang |

---

## 8. Motion Guidelines

Selaras dengan dial `MOTION 1` (cepat, fungsional, tidak memperlambat kasir):

| Jenis Interaksi | Durasi & Kurva | Batasan |
|---|---|---|
| **Navigation transition** | `120ms ease-out` (perubahan lebar sidebar / state aktif) | Tanpa animasi geser seluruh halaman yang menunda input |
| **Modal / Sheet / Drawer transition** | `150ms ease-out` buka, `120ms ease-in` tutup | Fokus langsung pindah ke kontrol pertama yang relevan |
| **Cart feedback** | `100ms` sorotan latar halus pada baris item yang bertambah & pembaruan counter | Tanpa animasi terbang/bounce ikon keranjang |
| **Button interaction** | `80ms` perubahan warna/latar + `active:scale-[0.98]` halus | Memberi umpan balik taktil sentuhan di tablet |
| **Loading feedback** | `Skeleton` pulse halus & `Spinner` di tombol submit | Dihentikan saat `prefers-reduced-motion: reduce` |

**Wajib**: Bungkus seluruh transisi non-esensial dengan `@media (prefers-reduced-motion: reduce)` agar durasi transisi turun ke `0ms` dan animasi non-esensial berhenti.

---

## 9. Accessibility Standards (WCAG 2.2 AA)

1. **Contrast (SC 1.4.3 & 1.4.11)**: Seluruh teks normal `>= 4,5:1`, teks besar `>= 3:1`, dan batas kontrol/ikon/fokus `>= 3:1` di light & dark mode (terverifikasi pada Bagian 2).
2. **Focus Appearance & Not Obscured (SC 2.4.11 & 2.4.13)**: Focus ring `2px solid var(--ring)` dengan `outline-offset: 2px` selalu terlihat, tidak pernah dihapus dengan `outline: none` tanpa pengganti, dan elemen yang mendapat fokus tidak tertutup sticky bar/bottom nav (`scroll-margin-bottom`).
3. **Target Size (SC 2.5.8, ditingkatkan untuk POS)**: Minimum `44x44 CSS px` untuk semua target sentuh (melebihi batas minimum 24px WCAG 2.2) dengan spasi `>= 8px`.
4. **Keyboard & Semantics**: Seluruh aksi menggunakan `<button>`, navigasi memakai `<a href>`, `<html lang="id">`, landmark (`header`, `nav`, `main`), urutan `Tab` mengikuti urutan visual, dialog tertutup dengan `Escape`, dan base CSS menetapkan `cursor: pointer` pada kontrol aktif serta `cursor: not-allowed` saat `disabled`.
5. **Non-Color Status**: Status transaksi, stok, dan koneksi wajib menggabungkan warna + ikon + label teks Bahasa Indonesia.
6. **Zoom & Reflow**: Viewport meta tidak boleh mengunci zoom (`user-scalable=no` dilarang); layout tetap terbaca pada zoom 200%.

---

## 10. Visual Quality Checklist (Pre-Merge Gate)

Setiap PR UI wajib memeriksa seluruh butir berikut (menggabungkan `anti-slop` Delivery Gate & R-31):

- [ ] Seluruh warna memakai token semantik `DESIGN.md`; zero gradien dekoratif, zero glassmorphism, zero glow, zero emoji sebagai ikon.
- [ ] Kontras terverifikasi WCAG 2.2 AA pada **Light Mode dan Dark Mode** (termasuk badge, input border, dan focus ring).
- [ ] Seluruh nominal Rupiah memakai format `Rp XX.XXX` (integer, tanpa `,00`) dengan `tabular-nums`, dan tanggal memakai `Asia/Jakarta`.
- [ ] Setiap halaman data memiliki **Empty State** (sebab + aksi), **Loading State** (`Skeleton`), dan **Error State** (`Alert` + coba lagi).
- [ ] Nol menu mati, nol tombol non-fungsional, nol data dummy (`John Doe`, angka omzet palsu), dan nol em dash pada copy UI.
- [ ] Teruji di 3 ukuran nyata (`390px` mobile, `820px` tablet, `1280px` desktop) dengan nol overflow horizontal, target sentuh `>= 44px`, dan sticky checkout/area bayar tidak terpotong.
- [ ] Navigasi keyboard (`Tab`, `Enter`, `Escape`) dan `prefers-reduced-motion` berfungsi normal.
- [ ] Aplikasi dibuild (`tsc --noEmit`, `npm run build`) dan setiap elemen interaktif diklik langsung tanpa console error.
