# Product Requirements Document (PRD)
# Web Katalog Baju (Fashion Catalog Web App)

| Atribut | Detail |
| :--- | :--- |
| **Nama Proyek** | Web Katalog Baju (contoh nama: *Nusantara Wear* / sesuaikan dengan nama brand Anda) |
| **Versi Dokumen** | 1.0 (MVP — Minimum Viable Product) |
| **Tanggal** | 28 Desember 2026 |
| **Target Developer** | Pemula (dibimbing dengan struktur yang bersih & bertahap) |
| **Tech Stack** | Next.js (App Router), Tailwind CSS, Supabase (PostgreSQL, Storage, Auth) |
| **Target Deployment** | Vercel |

> **Catatan Mentor (20 Tahun Pengalaman):**
> Banyak pemula gagal menyelesaikan proyek pertamanya bukan karena kurang pintar, tetapi karena ingin membuat semuanya sekaligus (keranjang belanja, pembayaran otomatis, chat real-time, ongkir otomatis, dll.).
>
> Untuk versi pertama (**MVP**), fokus kita adalah membangun **katalog baju yang cepat, cantik di HP, mudah dikelola oleh admin, dan langsung bisa menghasilkan penjualan lewat tombol WhatsApp**. Jika versi ini sudah berjalan dan online, fitur lanjutan bisa ditambahkan dengan mudah.

---

## 1. Ringkasan Produk (Product Overview)

### 1.1 Latar Belakang
Penjual pakaian (UMKM / toko fashion online) sering kali hanya mengandalkan media sosial (Instagram/TikTok) untuk memajang produk. Kekurangannya: calon pembeli sulit mencari baju berdasarkan kategori, ukuran, atau harga, serta tidak tahu mana barang yang masih tersedia atau sudah habis.

### 1.2 Tujuan Produk (Goals)
1. **Bagi Pembeli:** Menyediakan galeri katalog baju yang rapi, cepat dibuka di HP, mudah dicari/difilter, dan praktis untuk langsung bertanya atau memesan via WhatsApp.
2. **Bagi Pemilik Toko (Admin):** Menyediakan halaman khusus untuk menambah, mengubah, menandai stok habis, dan menghapus produk tanpa perlu menyentuh kode program.
3. **Bagi Developer (Anda):** Melatih fundamental *full-stack web development* modern: *routing*, *responsive UI*, mengambil & menyimpan data di database (CRUD), *upload* gambar, dan autentikasi sederhana.

### 1.3 Metrik Keberhasilan (Success Metrics — Tahap Belajar & Rilis)
- Pengunjung dapat menemukan baju dan melihat detailnya dalam maksimal **3 klik**.
- Tampilan 100% rapi (*responsive*) di layar HP (lebar `360px–430px`) maupun Desktop.
- Admin dapat menambahkan 1 produk baru lengkap dengan foto dalam waktu **< 2 menit**.
- Website berhasil *deploy* ke internet (Vercel) dan bisa diakses publik tanpa error.

---

## 2. Target Pengguna (User Personas)

1. **Pengunjung / Calon Pembeli (Public User)**
   - Tidak perlu login atau daftar akun.
   - Mayoritas mengakses dari smartphone.
   - Ingin melihat foto baju dengan jelas, mengecek harga, ukuran tersedia, bahan, lalu langsung klik pesan ke WhatsApp penjual.

2. **Pemilik Toko (Admin)**
   - Satu akun (atau beberapa akun internal) yang login menggunakan email & password.
   - Mengelola daftar produk (tambah baju baru, update harga/stok, unggah foto, hapus produk lama) dan kategori.

---

## 3. Ruang Lingkup (Scope)

### 3.1 Termasuk dalam Versi 1 (In-Scope / MVP)
- [x] Halaman Utama (*Homepage*) dengan banner promo, kategori, dan produk unggulan/terbaru.
- [x] Halaman Katalog lengkap dengan fitur **Pencarian (Search)**, **Filter Kategori**, **Filter Ukuran**, dan **Urutkan Harga**.
- [x] Halaman Detail Produk dengan galeri gambar, informasi lengkap (harga, ukuran, warna, bahan, stok), dan tombol **Pesan via WhatsApp**.
- [x] Halaman Admin terproteksi login (**Supabase Auth**).
- [x] Manajemen Produk (Tambah, Edit, Hapus, Ubah Status Stok) + Upload Foto (**Supabase Storage**).
- [x] Manajemen Kategori sederhana.

### 3.2 Di Luar Versi 1 (Out-of-Scope / Rencana Fase 2)
> *Jangan kerjakan bagian ini sebelum MVP selesai 100%.*
- [ ] Akun/Registrasi untuk pembeli (*Customer Auth*).
- [ ] Keranjang belanja (*Shopping Cart*) & Checkout multi-produk.
- [ ] Integrasi *Payment Gateway* (Midtrans, Xendit, dll.).
- [ ] Perhitungan ongkos kirim otomatis (RajaOngkir/Biteship).
- [ ] Fitur ulasan/rating pembeli & sistem kupon diskon.

---

## 4. Kebutuhan Fungsional (Functional Requirements)

### 4.1 Sisi Pengunjung (Public / Storefront)

| ID | Fitur | Deskripsi & Kriteria Penerimaan (Acceptance Criteria) | Prioritas |
| :--- | :--- | :--- | :--- |
| **FR-01** | **Navbar & Footer** | Navbar berisi logo/nama toko, menu (*Beranda*, *Katalog*), dan kolom pencarian cepat (atau ikon cari di mobile). Footer berisi info toko, alamat singkat, jam operasional, dan link WhatsApp/Instagram. | P0 (Wajib) |
| **FR-02** | **Homepage (`/`)** | Menampilkan: (1) Hero Banner dengan tombol CTA *"Lihat Koleksi"*, (2) Daftar Kategori (mis. Kaos, Kemeja, Jaket, Dress), (3) Grid *Produk Unggulan* / *Terbaru* (maksimal 8 produk) dengan tombol *"Lihat Semua"*. | P0 (Wajib) |
| **FR-03** | **Halaman Katalog (`/katalog`)** | Menampilkan semua produk dalam bentuk grid kartu (*product card*): 2 kolom di HP, 3–4 kolom di Desktop. Setiap kartu menampilkan foto utama, nama produk, kategori, harga (format Rupiah `Rp 150.000`), dan badge *"Habis"* jika stok kosong. | P0 (Wajib) |
| **FR-04** | **Search, Filter & Sort** | Di halaman katalog, pengguna bisa: mencari berdasarkan nama baju, memfilter berdasarkan **Kategori** dan **Ukuran** (`S, M, L, XL, XXL`), serta mengurutkan berdasarkan *Terbaru*, *Harga Terendah*, atau *Harga Tertinggi*. State filter disimpan di URL query (mis. `/katalog?category=kemeja&sort=price_asc`) agar link bisa dibagikan. | P0 (Wajib) |
| **FR-05** | **Detail Produk (`/produk/[slug]`)** | Menampilkan galeri foto (1 foto utama + thumbnail foto lain jika ada), nama baju, harga, badge ketersediaan stok, pilihan ukuran & warna (bisa diklik untuk memilih sebelum pesan), deskripsi lengkap (bahan, panduan ukuran), dan rekomendasi 4 produk serupa. | P0 (Wajib) |
| **FR-06** | **Pesan via WhatsApp** | Tombol utama *"Pesan via WhatsApp"* di halaman detail. Saat diklik, membuka `https://wa.me/<NOMOR_TOKO>?text=...` dengan teks otomatis berisi: nama baju, ukuran yang dipilih, harga, dan URL halaman produk. Jika stok berstatus *Habis*, tombol dinonaktifkan (*disabled*) dengan label *"Stok Habis"*. | P0 (Wajib) |

### 4.2 Sisi Admin (`/admin`)

| ID | Fitur | Deskripsi & Kriteria Penerimaan (Acceptance Criteria) | Prioritas |
| :--- | :--- | :--- | :--- |
| **FR-07** | **Autentikasi Admin (`/admin/login`)** | Halaman login dengan Email & Password menggunakan Supabase Auth. Jika pengguna belum login dan mencoba membuka `/admin/*`, otomatis diarahkan (*redirect*) ke `/admin/login`. Tersedia tombol *Logout*. | P0 (Wajib) |
| **FR-08** | **Dashboard Admin (`/admin`)** | Menampilkan ringkasan angka: Total Produk, Produk Tersedia, Produk Habis, dan Total Kategori, serta tabel daftar produk terbaru dengan tombol cepat *Edit* dan *Hapus*. | P1 (Penting) |
| **FR-09** | **Tambah & Edit Produk** | Form untuk mengisi: Nama Baju, Slug (otomatis terisi dari nama, bisa diedit), Kategori, Harga (angka), Ukuran tersedia (checkbox `S, M, L, XL, XXL`), Warna, Bahan, Deskripsi, Status Stok (`Tersedia` / `Habis`), Checkbox *Produk Unggulan*, dan Upload Foto (1–4 gambar, maks 2MB/foto, format JPG/PNG/WebP). | P0 (Wajib) |
| **FR-10** | **Hapus Produk** | Admin dapat menghapus produk dengan dialog konfirmasi (*"Yakin ingin menghapus produk ini?"*). Menghapus produk juga disarankan menghapus file gambarnya di Supabase Storage agar storage tidak penuh. | P0 (Wajib) |
| **FR-11** | **Manajemen Kategori** | Admin dapat melihat, menambah, dan menghapus kategori baju (misal: *Kaos*, *Kemeja*, *Celana*, *Outerwear*). | P1 (Penting) |

---

## 5. Kebutuhan Non-Fungsional (Non-Functional Requirements)

1. **Desain Responsif (Mobile-First):**
   - Harus nyaman digunakan dengan satu tangan di HP.
   - Grid katalog: `grid-cols-2` di mobile, `md:grid-cols-3`, `lg:grid-cols-4` di desktop.
2. **Performa & Gambar:**
   - Gunakan komponen `<Image />` bawaan Next.js untuk optimasi gambar otomatis dan mencegah *layout shift* (gambar lompat-lompat saat loading).
   - Rasio foto produk diseragamkan (disarankan `aspect-[3/4]` atau `aspect-square`) agar grid selalu rapi sejajar.
3. **SEO Dasar:**
   - Gunakan *Server Components* Next.js untuk halaman publik (`/`, `/katalog`, `/produk/[slug]`) agar halaman cepat dimuat dan terbaca Google.
   - Gunakan `generateMetadata` pada halaman detail produk sehingga saat link dibagikan ke WhatsApp/Instagram, muncul judul baju dan fotonya (*Open Graph preview*).
4. **Keamanan (Security — Sangat Penting di Supabase!):**
   - Wajib mengaktifkan **Row Level Security (RLS)** di semua tabel Supabase.
   - Publik (`anon`) hanya boleh `SELECT` (membaca) data katalog.
   - Hanya pengguna terautentikasi (`authenticated` / Admin) yang boleh `INSERT`, `UPDATE`, `DELETE`.
   - File `.env.local` **tidak boleh** di-commit ke GitHub.
5. **UX Feedback:**
   - Tampilkan *loading skeleton* saat data dimuat, *empty state* jika hasil pencarian kosong (*"Baju tidak ditemukan, coba kata kunci lain"*), dan notifikasi *toast/alert* saat admin berhasil simpan/hapus produk.

---

## 6. Arsitektur Teknis & Tech Stack

| Lapisan | Teknologi | Alasan Pemilihan (Untuk Pemula & Produksi) |
| :--- | :--- | :--- |
| **Framework** | **Next.js 15+ (App Router)** | Standar industri React; mendukung Server Components (cepat & ramah SEO) serta routing berbasis folder yang sangat mudah dipahami. |
| **Bahasa** | **TypeScript** *(disarankan)* atau JavaScript | TypeScript sangat membantu pemula menangkap bug salah ketik nama kolom database sebelum aplikasi dijalankan. |
| **Styling** | **Tailwind CSS** | Mempercepat pembuatan UI modern & responsive tanpa pusing bolak-balik membuat file CSS terpisah. |
| **Ikon** | **Lucide React** (`lucide-react`) | Ringan, konsisten, dan sangat mudah dipakai di React/Next.js. |
| **Database** | **Supabase (PostgreSQL)** | Gratis untuk mulai (*free tier* lega), punya UI dashboard tabel mirip spreadsheet, dan langsung terintegrasi Auth + Storage. |
| **File Storage** | **Supabase Storage** | Menyimpan foto-foto baju secara aman dan menyediakan URL publik untuk ditampilkan di website. |
| **Autentikasi** | **Supabase Auth** (`@supabase/ssr`) | Tidak perlu membuat sistem login, hash password, dan session dari nol. |
| **Hosting** | **Vercel** | Integrasi 1 klik dari GitHub, gratis untuk proyek personal/portofolio, dibuat oleh tim pembuat Next.js. |

---

## 7. Rancangan Database (Supabase / PostgreSQL)

Karena Anda menggunakan Supabase, kita cukup membutuhkan **2 tabel utama** dan **1 Storage Bucket**. Desain yang sederhana memudahkan pemeliharaan (*maintainability*).

### 7.1 Diagram Relasi (ERD)
```text
+--------------------+         +-------------------------+
|    categories      |         |        products         |
+--------------------+         +-------------------------+
| id (UUID, PK)      | 1 --- N | id (UUID, PK)           |
| name (TEXT)        |         | category_id (UUID, FK)  |
| slug (TEXT, UNIQUE)|         | name (TEXT)             |
| created_at         |         | slug (TEXT, UNIQUE)     |
+--------------------+         | description (TEXT)      |
                               | price (INTEGER)         |
                               | sizes (TEXT[])          |
                               | colors (TEXT[])         |
                               | material (TEXT)         |
                               | stock_status (TEXT)     |
                               | is_featured (BOOLEAN)   |
                               | images (TEXT[])         |
                               | created_at              |
                               | updated_at              |
                               +-------------------------+
```

### 7.2 Detail Kolom & Skema SQL (Siap Pakai di Supabase SQL Editor)

Anda bisa menjalankan skrip SQL ini langsung di menu **SQL Editor** pada dashboard Supabase nanti:

```sql
-- 1. Tabel Kategori
CREATE TABLE categories (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. Tabel Produk Baju
CREATE TABLE products (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
  name TEXT NOT NULL,
  slug TEXT NOT NULL UNIQUE,
  description TEXT,
  price INTEGER NOT NULL CHECK (price >= 0),
  sizes TEXT[] DEFAULT '{}',          -- Contoh: ARRAY['S', 'M', 'L', 'XL']
  colors TEXT[] DEFAULT '{}',         -- Contoh: ARRAY['Hitam', 'Putih', 'Navy']
  material TEXT,                      -- Contoh: 'Katun Combed 24s'
  stock_status TEXT NOT NULL DEFAULT 'available'
    CHECK (stock_status IN ('available', 'out_of_stock')),
  is_featured BOOLEAN DEFAULT FALSE,
  images TEXT[] DEFAULT '{}',         -- Array URL gambar dari Supabase Storage
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index untuk mempercepat pencarian & filter
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_slug ON products(slug);
CREATE INDEX idx_products_featured ON products(is_featured);

-- 3. Aktifkan Row Level Security (RLS)
ALTER TABLE categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

-- Policy: Semua orang boleh MELIHAT (SELECT)
CREATE POLICY "Public can view categories"
  ON categories FOR SELECT USING (true);

CREATE POLICY "Public can view products"
  ON products FOR SELECT USING (true);

-- Policy: Hanya admin yang sudah login boleh TAMBAH/UBAH/HAPUS
CREATE POLICY "Authenticated users can manage categories"
  ON categories FOR ALL
  USING (auth.role() = 'authenticated')
  WITH CHECK (auth.role() = 'authenticated');

CREATE POLICY "Authenticated users can manage products"
  ON products FOR ALL
  USING (auth.role() = 'authenticated')
  WITH CHECK (auth.role() = 'authenticated');

-- 4. Data Awal (Seed Kategori)
INSERT INTO categories (name, slug) VALUES
  ('Kaos', 'kaos'),
  ('Kemeja', 'kemeja'),
  ('Jaket & Hoodie', 'jaket-hoodie'),
  ('Celana', 'celana'),
  ('Dress', 'dress');
```

### 7.3 Konfigurasi Supabase Storage
- Buat Bucket bernama: `product-images`
- Set akses bucket ke: **Public** (agar foto baju bisa diakses pengunjung tanpa token).
- Tambahkan Storage Policy:
  - `SELECT`: Diizinkan untuk semua orang (`public`).
  - `INSERT`, `UPDATE`, `DELETE`: Hanya diizinkan untuk `authenticated` (Admin yang login).

---

## 8. Struktur Halaman (Sitemap) & Struktur Folder Next.js

### 8.1 Peta Halaman (Routes)
- `/` — Beranda (Hero, Kategori, Produk Unggulan/Terbaru)
- `/katalog` — Daftar seluruh baju + Search, Filter & Sort
- `/produk/[slug]` — Detail baju (misal: `/produk/kaos-oversize-hitam`)
- `/admin/login` — Halaman login admin
- `/admin` — Dashboard admin & daftar produk
- `/admin/produk/baru` — Form tambah baju baru
- `/admin/produk/[id]/edit` — Form edit baju
- `/admin/kategori` — Kelola daftar kategori

### 8.2 Rekomendasi Struktur Folder (`src/`)
```text
src/
├── app/
│   ├── (public)/                  # Route group untuk halaman pengunjung
│   │   ├── layout.tsx             # Layout dengan Navbar & Footer
│   │   ├── page.tsx               # Homepage (/)
│   │   ├── katalog/
│   │   │   └── page.tsx           # Halaman Katalog (/katalog)
│   │   └── produk/
│   │       └── [slug]/
│   │           └── page.tsx       # Detail Produk (/produk/[slug])
│   ├── admin/                     # Halaman khusus Admin
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── layout.tsx             # Layout Admin (Sidebar/Topbar + Proteksi Auth)
│   │   ├── page.tsx               # Dashboard & Tabel Produk
│   │   ├── kategori/
│   │   │   └── page.tsx
│   │   └── produk/
│   │       ├── baru/page.tsx
│   │       └── [id]/edit/page.tsx
│   ├── layout.tsx                 # Root layout (font, metadata global)
│   └── globals.css                # Konfigurasi Tailwind CSS
├── components/
│   ├── ui/                        # Komponen dasar (Button, Badge, Input, Modal)
│   ├── public/                    # Navbar, Footer, ProductCard, FilterBar, WhatsAppButton
│   └── admin/                     # ProductForm, ImageUploader, DeleteButton
├── lib/
│   ├── supabase/
│   │   ├── client.ts              # Supabase client untuk Browser (Client Components)
│   │   ├── server.ts              # Supabase client untuk Server Components & Server Actions
│   │   └── middleware.ts          # Helper refresh session & proteksi /admin
│   └── utils.ts                   # Helper formatRupiah(), generateSlug(), buildWhatsAppUrl()
├── types/
│   └── database.ts                # Definisi tipe data Product & Category
└── proxy.ts (atau middleware.ts)  # Proteksi route /admin sebelum halaman dirender
```

---

## 9. Panduan Desain UI/UX (Singkat & Praktis)

Untuk website fashion/baju, aturan emasnya adalah: **biarkan foto baju menjadi bintang utamanya**. Jangan memakai terlalu banyak warna mencolok.

- **Palet Warna Rekomendasi:**
  - Latar belakang (*Background*): Putih (`#FFFFFF`) & Abu sangat muda (`#F9FAFB`)
  - Teks Utama: Hitam lembut / Charcoal (`#111827`)
  - Teks Sekunder: Abu-abu (`#6B7280`)
  - Warna Aksen / Tombol Utama: Hitam pekat (`#18181B`) atau Hijau WhatsApp (`#16A34A`) khusus tombol *"Pesan via WhatsApp"*.
- **Tipografi:** Gunakan font sans-serif modern dari `next/font/google` seperti **Plus Jakarta Sans** atau **Inter**.
- **Komponen Kartu Produk (`ProductCard`):**
  ```text
  +----------------------+
  |   [Foto Baju 3:4]    |  <- Rounded halus (rounded-xl), efek zoom tipis saat hover
  |             [Habis]  |  <- Badge pojok kiri/kanan atas jika stok habis
  +----------------------+
  | Kategori (teks kecil)|  <- text-xs text-gray-500
  | Nama Baju (maks 2 br)|  <- font-medium line-clamp-2
  | Rp 149.000           |  <- font-bold text-gray-900
  +----------------------+
  ```

---

## 10. Roadmap Pengerjaan Bertahap (Estimasi 3–4 Minggu untuk Pemula)

Kerjakan fase demi fase secara berurutan. Jangan loncat ke fase berikutnya sebelum fase saat ini jalan tanpa error.

### Fase 1: Setup & Fondasi (Hari 1–3)
- [ ] Inisialisasi proyek: `npx create-next-app@latest katalog-baju` (pilih Tailwind CSS & App Router).
- [ ] Inisialisasi Git & buat repository di GitHub.
- [ ] Buat proyek baru di [Supabase](https://supabase.com), jalankan SQL di Bagian 7.2, dan buat bucket `product-images`.
- [ ] Buat akun Admin pertama secara manual lewat menu **Authentication > Users > Add User** di dashboard Supabase (lebih aman daripada membuka halaman register publik!).
- [ ] Hubungkan `.env.local` (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_WHATSAPP_NUMBER`).

### Fase 2: Tampilan Publik dengan Data Dummy (Hari 4–8)
- [ ] Buat `Navbar`, `Footer`, dan `ProductCard` menggunakan Tailwind CSS.
- [ ] Bangun tampilan `/`, `/katalog`, dan `/produk/[slug]` menggunakan data palsu (*dummy array*) terlebih dahulu.
- [ ] Pastikan tampilan sudah rapi di layar HP (*Inspect Element > Toggle Device Toolbar*).

### Fase 3: Integrasi Database Supabase — Read Only (Hari 9–13)
- [ ] Masukkan 5–10 contoh baju langsung dari dashboard Supabase (Table Editor).
- [ ] Ganti data dummy di `/`, `/katalog`, dan `/produk/[slug]` dengan query asli ke Supabase.
- [ ] Implementasikan fitur Search, Filter Kategori/Ukuran, Sort Harga, dan tombol **Pesan via WhatsApp**.

### Fase 4: Panel Admin — Auth & CRUD (Hari 14–21)
- [ ] Buat halaman `/admin/login` dan proteksi route `/admin/*`.
- [ ] Buat tabel daftar produk di `/admin`.
- [ ] Buat form **Tambah Produk** lengkap dengan fitur upload foto ke Supabase Storage.
- [ ] Buat fitur **Edit Produk**, **Toggle Stok (Tersedia/Habis)**, dan **Hapus Produk**.
- [ ] Buat halaman kelola kategori (`/admin/kategori`).

### Fase 5: Uji Coba, Polish & Deployment (Hari 22–25)
- [ ] Uji semua alur (*End-to-End*): Tambah baju di Admin -> Cek apakah langsung muncul di Katalog -> Klik Detail -> Test tombol WhatsApp -> Ubah ke Habis -> Hapus.
- [ ] Tambahkan *loading states* (`loading.tsx`) dan halaman `not-found.tsx` jika slug baju tidak ditemukan.
- [ ] *Deploy* ke **Vercel**, masukkan *Environment Variables* yang sama seperti `.env.local`, dan uji langsung dari HP Anda!

---

## 11. Variabel Lingkungan (`.env.local`)

Buat file `.env.local` di root proyek Anda (dan tambahkan `.env.local` ke `.gitignore`, Next.js biasanya sudah memasukkannya otomatis):

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOi...
NEXT_PUBLIC_WHATSAPP_NUMBER=6281234567890
```

> **Peringatan Keamanan:** Jangan pernah menaruh `SUPABASE_SERVICE_ROLE_KEY` dengan awalan `NEXT_PUBLIC_`, karena semua variabel `NEXT_PUBLIC_` bisa dilihat oleh siapa saja di browser!

---

## 12. Nasihat dari Senior Programmer (Untuk Pemula)

1. **Mulai dari yang berjalan, bukan yang sempurna.** Tampilan sederhana yang bisa *load* data dari Supabase dan *deploy* ke Vercel jauh lebih berharga daripada desain super rumit yang tidak pernah selesai.
2. **Biasakan membaca pesan error.** Jangan panik saat melihat layar merah di Next.js. Baca baris paling atas dan file mana yang disebut — 80% jawabannya ada di sana.
3. **Commit ke Git setiap 1 fitur kecil selesai.** Contoh: `feat: tambah halaman katalog`, `feat: integrasi tombol whatsapp`. Jika nanti kode rusak, Anda bisa kembali dengan tenang.
4. **Pisahkan urusan UI dan Data.** Simpan fungsi ambil data Supabase atau helper format harga di folder `src/lib/`, jangan dicampur semua di dalam satu file komponen yang panjangnya 500 baris.
5. **Konfigurasi `next.config.ts` untuk gambar Supabase.** Agar `<Image />` Next.js tidak error saat memuat foto dari Supabase Storage, nanti tambahkan domain Supabase Anda pada `images.remotePatterns` di `next.config.ts`.
