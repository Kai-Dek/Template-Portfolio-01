===============================================
PORTFOLIO MAHASISWA - PANDUAN LENGKAP
===============================================

📁 STRUKTUR FOLDER
------------------
Template-MHS-01/
├── assets/
│   ├── icons/          (untuk icon-icon kecil)
│   └── images/         (untuk semua gambar)
│       ├── profile.jpg       (Foto profil di Hero - 400x400px)
│       ├── project1.jpg      (Project portfolio - 800x500px)
│       ├── project2.jpg      (Project portfolio - 800x500px)
│       ├── project3.jpg      (Project portfolio - 800x500px)
│       ├── project4.jpg      (Project portfolio - 800x500px)
│       ├── project5.jpg      (Project portfolio - 800x500px)
│       ├── project6.jpg      (Project portfolio - 800x500px)
│       ├── avatar1.jpg       (Testimoni avatar - 128x128px)
│       ├── avatar2.jpg       (Testimoni avatar - 128x128px)
│       └── avatar3.jpg       (Testimoni avatar - 128x128px)
├── index.html
├── style.css
├── script.js
└── README.txt (file ini)


🎨 CARA KUSTOMISASI
-------------------

1. MENGGANTI WARNA TEMA
   Buka style.css, cari bagian :root dan ubah nilai berikut:
   
   --primary: #2563eb;          → Warna utama (biru)
   --primary-dark: #1e40af;     → Warna hover (biru gelap)
   --primary-light: #dbeafe;    → Background accent (biru muda)
   
   Rekomendasi warna alternatif:
   - Purple: #7c3aed, #6d28d9, #ede9fe
   - Green: #059669, #047857, #d1fae5
   - Orange: #ea580c, #c2410c, #fed7aa
   - Red: #dc2626, #b91c1c, #fee2e2


2. MENGGANTI INFORMASI PRIBADI
   Buka index.html dan cari & ganti:
   
   - "Ahmad Fauzan" → Nama Anda
   - "Mahasiswa Teknik Informatika" → Jurusan Anda
   - "ahmad.fauzan@email.com" → Email Anda
   - Link WhatsApp: Ganti "6281234567890" dengan nomor WA Anda
   - Link sosial media di footer
   - "PortfolioKu" → Nama brand Anda


3. MENGGANTI GAMBAR
   
   a) Foto Profil (Hero Section):
      - Nama file: profile.jpg
      - Ukuran: 400x400px (1:1 - square)
      - Format: JPG/PNG
      - Tips: Gunakan background polos atau blur
   
   b) Project Portfolio:
      - Nama file: project1.jpg s/d project6.jpg
      - Ukuran: 800x500px (16:10)
      - Format: JPG/PNG
      - Tips: Screenshot atau mockup project Anda
   
   c) Avatar Testimoni:
      - Nama file: avatar1.jpg, avatar2.jpg, avatar3.jpg
      - Ukuran: 128x128px (1:1)
      - Format: JPG/PNG
      - Tips: Bisa pakai placeholder dari https://randomuser.me


4. MENGUBAH KONTEN SECTION
   
   A. HERO SECTION:
      - Line 34: Ganti greeting "Halo, saya"
      - Line 35: Ganti nama utama
      - Line 36: Ganti tagline/posisi
      - Line 37-40: Ganti deskripsi singkat
   
   B. ABOUT SECTION:
      - Line 57-58: Ganti heading
      - Line 59-66: Ganti paragraf tentang diri Anda
      - Line 69-79: Ubah angka statistik sesuai pencapaian
   
   C. SKILLS SECTION:
      - Line 91-148: Ada 4 skill cards
      - Ubah emoji icon (line 93, 105, 117, 129)
      - Ubah judul skill (line 94, 106, 118, 130)
      - Ubah deskripsi (line 95-98)
      - Ubah list sub-skills (line 100-104)
   
   D. PORTFOLIO SECTION:
      - Line 161-288: Ada 6 project cards
      - Setiap card punya:
        * Image (line 163)
        * Category tag (line 170)
        * Title (line 171)
        * Description (line 172-175)
        * Tech stack tags (line 177-181)
   
   E. TESTIMONIALS:
      - Line 305-383: Ada 3 testimonial cards
      - Ubah teks testimoni (line 308-312)
      - Ubah nama pemberi testimoni (line 319)
      - Ubah posisi/jabatan (line 320)


5. MENAMBAH/MENGURANGI PORTFOLIO
   
   MENAMBAH PROJECT:
   1. Copy satu blok <div class="portfolio-card"> lengkap (line 161-189)
   2. Paste sebelum </div> penutup portfolio-grid
   3. Ubah semua konten sesuai project baru
   4. Tambahkan gambar project baru di folder assets/images/
   
   MENGURANGI PROJECT:
   1. Hapus satu blok <div class="portfolio-card"> lengkap
   2. Pastikan struktur HTML tetap valid


6. MENGUBAH FONT
   Buka index.html line 9 dan ganti Google Fonts:
   
   Contoh font alternatif:
   - Poppins: https://fonts.google.com/specimen/Poppins
   - Montserrat: https://fonts.google.com/specimen/Montserrat
   - Roboto: https://fonts.google.com/specimen/Roboto
   
   Lalu di style.css line 43, ubah:
   --font-family: 'Poppins', sans-serif;


📱 TIPS RESPONSIVE
------------------
1. Website sudah responsive otomatis untuk:
   - Desktop (> 1024px)
   - Tablet (640px - 1024px)
   - Mobile (< 640px)

2. Untuk testing responsive:
   - Buka di browser (Chrome/Firefox)
   - Tekan F12 (Developer Tools)
   - Klik icon HP/Tablet
   - Pilih device berbeda


🔧 TROUBLESHOOTING
------------------

PROBLEM: Gambar tidak muncul
SOLUSI: 
- Cek nama file di HTML sama dengan nama file di folder
- Pastikan path nya benar: assets/images/namafile.jpg
- Cek extension (.jpg, .png) harus sama

PROBLEM: Warna tidak berubah
SOLUSI:
- Pastikan edit di style.css bagian :root
- Clear cache browser (Ctrl + F5)
- Cek tidak ada typo di kode CSS

PROBLEM: Menu mobile tidak berfungsi
SOLUSI:
- Pastikan file script.js sudah ter-load
- Cek di console browser (F12) ada error atau tidak
- Pastikan tidak ada typo di id="navToggle" dan id="navMenu"

PROBLEM: Section tidak smooth scroll
SOLUSI:
- Pastikan setiap section punya id yang benar
- id di HTML harus sama dengan href di navigation
- Contoh: <section id="about"> dan <a href="#about">


⚡ OPTIMASI PERFORMA
--------------------
1. COMPRESS GAMBAR:
   - Gunakan TinyPNG.com atau Squoosh.app
   - Target ukuran: < 200KB per gambar
   - Tetap jaga kualitas visual

2. MINIFY CODE (untuk production):
   - CSS: cssminifier.com
   - JavaScript: jscompress.com
   - HTML: htmlcompressor.com

3. LAZY LOADING:
   - Sudah diaktifkan di script.js
   - Gambar akan load saat terlihat di layar


🚀 DEPLOYMENT
-------------
1. GITHUB PAGES (GRATIS):
   - Upload semua file ke GitHub repository
   - Settings > Pages > Deploy from main branch
   - Website live dalam 2-3 menit

2. NETLIFY (GRATIS):
   - Drag & drop folder ke netlify.com/drop
   - Website langsung online dengan custom domain

3. VERCEL (GRATIS):
   - Connect GitHub repository
   - Auto deploy setiap kali push update


📝 CHECKLIST SEBELUM PUBLISH
----------------------------
☐ Semua gambar sudah diganti dengan milik sendiri
☐ Informasi pribadi sudah update (nama, email, WA)
☐ Link sosial media sudah benar
☐ Semua section sudah di-customize
☐ Test di berbagai device (mobile, tablet, desktop)
☐ Test semua link berfungsi
☐ Gambar sudah di-compress
☐ Typo sudah di-check
☐ Load time < 3 detik


🎓 RESOURCES TAMBAHAN
---------------------
- Color Palette: coolors.co
- Free Images: unsplash.com, pexels.com
- Icons: fontawesome.com, heroicons.com
- Mockups: mockup.photos, smartmockups.com
- Inspiration: dribbble.com, behance.net


💡 TIPS PROFESIONAL
-------------------
1. Gunakan foto berkualitas tinggi
2. Tulis deskripsi yang jelas dan singkat
3. Tunjukkan hasil nyata di portfolio
4. Update portfolio secara berkala
5. Minta feedback dari teman/dosen
6. Test di berbagai browser
7. Perhatikan loading speed
8. Gunakan call-to-action yang jelas


📧 SUPPORT
----------
Jika ada pertanyaan atau butuh bantuan:
- Baca dokumentasi ini dengan teliti
- Cek console browser untuk error message
- Search di Google dengan keyword spesifik
- Join komunitas developer di Discord/Telegram


===============================================
SELAMAT MEMBUAT PORTFOLIO YANG MEMUKAU! 🎉
===============================================