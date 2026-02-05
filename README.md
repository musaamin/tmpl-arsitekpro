# Arsitek Pro - Website Profil Perusahaan Arsitektur

Website profil perusahaan arsitektur modern dengan desain premium dan responsive, dibangun menggunakan HTML, Tailwind CSS, dan Alpine.js.

## Fitur Utama

- **Desain Modern & Premium** - Tampilan elegan dengan palet warna gold dan dark
- **Responsive & Mobile Friendly** - Optimal di semua ukuran layar
- **Animasi Halus** - Transisi dan efek hover yang menarik
- **Navigasi Sticky** - Navbar yang berubah saat scroll
- **Multi Section** - Hero, Tentang, Layanan, Tim, Portofolio, Testimoni, Kontak

## Teknologi

- **HTML5** - Struktur semantic markup
- **Tailwind CSS** - Framework CSS utility-first via CDN
- **Alpine.js** - Framework JavaScript reaktif via CDN
- **Google Fonts** - Playfair Display & Inter

## Struktur Direktori

```
.
├── index.html                                     # File utama website
├── README.md                                      # Dokumentasi ini
├── assets/
│   ├── css/
│   │   └── style.css                              # Custom styles & animations
│   ├── js/
│   │   └── main.js                                # JavaScript functionality
│   └── images/                                    # Gambar website
│       ├── hero.jpg                               # Gambar hero section
│       ├── about.jpg                              # Gambar tentang kami
│       ├── team-1.jpg - team-4.jpg                # Foto tim
│       ├── portfolio-1.jpg - portfolio-6.jpg      # Gambar portofolio
│       └── testimonial-1.jpg - testimonial-3.jpg  # Foto testimoni
```

## Section Website

### 1. Hero Section
- Gambar full-screen dengan overlay
- Judul besar dengan animasi
- Call-to-action buttons
- Tombol scroll down interaktif

### 2. Tentang Kami
- Deskripsi perusahaan
- Statistik (15+ tahun, 200+ proyek, 50+ penghargaan)
- Gambar dengan efek overlay

### 3. Layanan Kami
6 layanan utama:
- Desain Arsitektur
- Desain Interior
- Masterplanning
- Konsultasi Proyek
- Visualisasi 3D
- Desain Berkelanjutan

### 4. Tim Kami
4 anggota tim dengan:
- Foto profil
- Nama & jabatan
- Social media links (hover effect)

### 5. Portofolio
Filter kategori:
- Semua
- Residensial
- Komersial
- Interior

6 proyek dengan hover effects

### 6. Testimoni
3 testimoni klien dengan:
- Foto profil
- Rating bintang
- Quote

### 7. Kontak
- Informasi kontak (alamat, email, telepon)
- Form kontak fungsional
- Layout 2 kolom

### 8. Footer
- Logo & deskripsi
- Tautan cepat
- Layanan
- Social media icons (Facebook, Instagram, X, YouTube, TikTok)
- Credit design

## Kustomisasi

### Mengganti Gambar
Ganti file gambar di folder `assets/images/` dengan nama yang sama:
- `hero.jpg` - Gambar utama (1920x1080px direkomendasikan)
- `about.jpg` - Gambar about section (1200x800px)
- `team-1.jpg` sampai `team-4.jpg` - Foto tim (600x800px)
- `portfolio-1.jpg` sampai `portfolio-6.jpg` - Gambar portofolio (800x600px)
- `testimonial-1.jpg` sampai `testimonial-3.jpg` - Foto testimoni (200x200px)

### Mengubah Warna
Edit di `index.html` bagian Tailwind config:
```
colors: {
    primary: '#1a1a1a',      // Warna utama (dark)
    secondary: '#c9a962',    // Warna aksen (gold)
    accent: '#f5f5f5',       // Warna latar (light gray)
}
```

### Mengubah Konten
Edit langsung di file `index.html` untuk mengubah:
- Nama perusahaan
- Deskripsi
- Informasi kontak
- Data tim
- Daftar portofolio
- Testimoni

### Mengubah Font
Font default menggunakan Google Fonts:
- **Playfair Display** - Heading & judul
- **Inter** - Body text

Ubah di bagian `<link>` Google Fonts di `<head>`

## Fitur JavaScript

- **Smooth Scroll** - Navigasi anchor yang halus
- **Navbar Transform** - Navbar berubah saat scroll
- **Mobile Menu** - Menu responsive untuk mobile
- **Form Validation** - Validasi form kontak
- **Portfolio Filter** - Filter portofolio berdasarkan kategori
- **Back to Top** - Tombol kembali ke atas
- **Hover Effects** - Efek hover pada card dan gambar

## Performa

- **CDN Dependencies** - Tailwind & Alpine.js dari CDN
- **Optimized Images** - Gambar JPG dengan kualitas optimal
- **Minified Code** - CSS & JS minimal
- **Fast Loading** - Tidak ada framework berat

## Kredit

- **Design by** [Bitnesia](https://www.bitnesia.com)
- **Images** [Unsplash](https://unsplash.com)
- **Icons** [Heroicons](https://heroicons.com)
- **Framework** [Tailwind CSS](https://tailwindcss.com)
- **JavaScript** [Alpine.js](https://alpinejs.dev)

