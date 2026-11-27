# OpenAds Cloud (MVP Jaringan Iklan Digital)

Platform jaringan iklan mandiri (mirip Google Ads versi ringan) yang dirancang untuk di-hosting gratis menggunakan **GitHub Pages** dan database **Supabase**.

## Struktur File
- `index.html` — Dasbor Pengiklan, simulasi penayang, dan pengaturan koneksi database.
- `ad-widget.js` — Skrip widget ringan yang dipasang di website/blog mitra penayang untuk menampilkan iklan secara real-time.
- `supabase_setup.sql` — Skrip SQL untuk membuat tabel database di Supabase.

## Cara Menjalankan Secara Online (100% Gratis)

### Langkah 1: Siapkan Database di Supabase
1. Daftar dan buat proyek baru di [Supabase](https://supabase.com).
2. Buka menu **SQL Editor** di sidebar kiri, salin seluruh isi file `supabase_setup.sql`, lalu klik **Run**.
3. Buka menu **Project Settings > API**, lalu salin **Project URL** dan **anon public key**.

### Langkah 2: Upload ke GitHub & Aktifkan GitHub Pages
1. Buat repositori baru di [GitHub](https://github.com) (atur sebagai **Public**).
2. Upload semua file (`index.html`, `ad-widget.js`, `supabase_setup.sql`, `README.md`) ke repositori tersebut.
3. Masuk ke menu **Settings > Pages** pada repositori Anda, pilih branch `main` lalu klik **Save**.
4. Buka tautan website GitHub Pages Anda (`https://username.github.io/nama-repo/`).

### Langkah 3: Hubungkan Aplikasi
1. Buka tab **3. Kode Embed & Koneksi Database** pada aplikasi web Anda.
2. Tempelkan **Project URL** dan **Anon Public Key** Supabase, lalu klik **Simpan & Hubungkan ke Supabase**.
3. Salin kode embed yang muncul untuk dipasang di website penayang mana pun.
