# Dokumentasi Starter Web Portofolio

## 1. Struktur Folder

Buat folder proyek seperti ini:

```
portfolio/
│── index.html
│── styles.css
│── /assets
     ├── avatar.jpg
     ├── project1.jpg
     ├── project2.jpg
     └── icon-*.svg
```

* **index.html** → file utama halaman web.
* **styles.css** → file CSS styling.
* **/assets** → tempat simpan gambar, foto, icon, logo.

---

## 2. Cara Menjalankan

1. Download semua file (`index.html`, `styles.css`).
2. Letakkan di satu folder.
3. Klik dua kali `index.html` → otomatis terbuka di browser.
   (Tidak butuh server, murni statis HTML + CSS).

---

## 3. Struktur Halaman

* **Header** → berisi brand / nama kamu + navigasi.
* **Hero** → foto avatar + teks singkat.
* **Tentang Saya** → deskripsi, skills, pengalaman.
* **Proyek** → daftar project dengan tags & link.
* **Kontak** → form sederhana (tidak ada backend).
* **Footer** → hak cipta + social media.

---

## 4. Cara Ganti Konten

### Nama & Brand

Di `index.html` bagian header:

```html
<a href="#" class="brand">NamaSaya</a>
```

Ganti `"NamaSaya"` dengan nama kamu.

### Avatar

Di `index.html` bagian hero:

```html
<img src="assets/avatar.jpg" alt="Foto Profil" class="avatar" />
```

Ganti dengan foto `avatar.jpg` kamu (taruh di folder `/assets`).

### Proyek

Di bagian `#proyek`, tambahkan / ganti `div.project`:

```html
<div class="project">
  <h3>Judul Proyek</h3>
  <p>Deskripsi singkat proyek.</p>
  <ul class="tags">
    <li>HTML</li>
    <li>CSS</li>
  </ul>
  <a href="https://linkproyek.com" class="link">Lihat Detail →</a>
</div>
```

### Form Kontak

Form default tidak terkoneksi backend.
Kalau mau aktif → bisa hubungkan dengan:

* **Formspree** (gratis) → [https://formspree.io](https://formspree.io)
* **Netlify Forms** → [https://docs.netlify.com/forms/setup/](https://docs.netlify.com/forms/setup/)

Contoh integrasi Formspree:

```html
<form action="https://formspree.io/f/your-id" method="POST" class="contact">
  ...
</form>
```

---

## 5. Styling & Customisasi

* Warna utama (`--accent`) bisa diganti di `styles.css`:

```css
:root {
  --accent: #7c94ff; /* ganti dengan warna lain */
}
```

Contoh: hijau neon `#00ff88`, merah `#ff3b3b`.

* Font → default pakai **system-ui**. Bisa ganti Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
```

Lalu di CSS:

```css
body { font-family: "Poppins", sans-serif; }
```

---

## 6. Assets Rekomendasi

### Foto & Avatar

* [Unsplash](https://unsplash.com/) (gratis, bebas pakai)
* [Pexels](https://www.pexels.com/) (gratis, bebas pakai)
* [UI Faces](https://uifaces.co/) (random avatar)

### Icon Sosial Media

* [Simple Icons](https://simpleicons.org/) → SVG icon social media
* [Font Awesome](https://fontawesome.com/icons) → ikon siap pakai

### Placeholder

* [Placehold.co](https://placehold.co/) → gambar placeholder custom ukuran
* [UI Avatars](https://ui-avatars.com/) → avatar otomatis dari nama

---

## 7. Deployment (Opsional)

Kalau mau online:

* **GitHub Pages** (gratis, gampang)
* **Netlify** (gratis, tinggal drag & drop folder)
* **Vercel** (gratis, integrasi GitHub)
