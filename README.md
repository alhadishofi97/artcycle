[readme_md_dokumentasi_proyek_artsycle.md](https://github.com/user-attachments/files/35572549/readme_md_dokumentasi_proyek_artsycle.md)
# ♻️🎨 ARTSYCLE (ART + RECYCLE)

> **"From Waste to Wonderful Art!"**  
> **Slogan:** *Pilah Sampah, Olah Kreativitas, Ciptakan Karya!*

**ARTSYCLE** adalah website media pembelajaran digital interaktif mata pelajaran **Seni Rupa untuk siswa kelas V Sekolah Dasar (SD)**. Aplikasi ini mengajak siswa mengenali berbagai jenis sampah di lingkungan sekitar, memilah sampah yang dapat dimanfaatkan secara aman, serta mengolah barang bekas menjadi karya seni rupa yang kreatif, estetis, dan memiliki nilai guna.

---

## 🎯 Tujuan Pembelajaran

Melalui pembelajaran interaktif di **ARTSYCLE**, siswa diharapkan mampu:
1. Mengenali berbagai jenis sampah berdasarkan karakteristik bahannya.
2. Membedakan sampah **organik**, **anorganik**, dan **residu**.
3. Memilih bahan bekas yang **bersih, kering, dan aman** untuk dijadikan karya seni.
4. Mengenali teknik berkarya seni rupa seperti **kolase**, **mozaik**, dan **konstruksi**.
5. Merancang dan membuat karya seni dari bahan bekas melalui proyek kreatif.
6. Menunjukkan sikap kreatif dan peduli terhadap kelestarian lingkungan.

---

## ✨ Fitur Utama Website

1. **Halaman Pembuka (Landing Page)**
   - Identitas visual ceria ramah anak dengan maskot seniman cilik, animasi daun bergerak, ikon daur ulang, dan alat seni melayang.
   - Navigasi cepat menuju ruang belajar utama dan informasi tentang ARTSYCLE.
2. **Dashboard / Menu Utama Interaktif**
   - Sapaan personal dengan input nama siswa yang tersimpan otomatis.
   - Indikator progres belajar (`%`), skor kuis terbaik, dan sistem perolehan poin.
   - 7 kartu navigasi menu pembelajaran (**A – G**).
3. **Materi A — Let's Know Waste! (*Kenali Sampah di Sekitar Kita*)**
   - Penjelasan bahasa sederhana mengenai pengertian sampah, kategori organik, anorganik, residu, dampak sampah bagi lingkungan, serta prinsip **3R** (*Reduce, Reuse, Recycle*).
   - Dilengkapi ilustrasi visual dan tombol narasi suara (*Text-to-Speech* Bahasa Indonesia).
4. **Materi B — Let's Sort It! (*Ayo Jadi Detektif Sampah!*)**
   - Permainan interaktif **Drag & Drop** (serta mode ketuk/tap untuk layar sentuh mobile) untuk memilah 9 jenis benda ke tempat sampah Organik, Anorganik, atau Residu.
   - Umpan balik langsung, penjelasan edukatif setiap benda, indikator progres, poin, dan tombol ulang permainan.
5. **Materi C — Art Inspiration Gallery (*Galeri Inspirasi Seni dari Barang Bekas*)**
   - Katalog ide karya seni terbagi dalam 4 kategori: **Paper Art**, **Plastic Art**, **Natural Art**, dan **Mixed Material Art**.
   - Setiap kartu dapat diklik untuk menampilkan rincian bahan, teknik seni rupa, nilai estetika, dan manfaat karya.
6. **Materi D — Let's Create Art! (*My Recycled Art Project*)**
   - Pembelajaran berbasis proyek (*Project-Based Learning*) dengan 8 tahapan proyek terstruktur.
   - **Lembar Perencanaan Karya Digital** lengkap dengan papan sketsa interaktif (*HTML5 Canvas*), unggah foto karya dengan *live preview*, tombol **Simpan Rancangan**, dan **Cetak Hasil**.
7. **Materi E — ARTSYCLE Quiz (*Are You a Recycle Art Master?*)**
   - 15 soal pilihan ganda kontekstual (tingkat kognitif C1–C4) yang tampil satu soal per halaman dengan *progress bar*.
   - Penilaian otomatis, predikat pencapaian (*Art Master!*, *Creative Artist!*, *Junior Artist!*, *Keep Practicing!*), pembahasan lengkap setiap soal, dan **Sertifikat Digital** siap cetak untuk nilai minimal 80.
8. **Materi F — Creative Mission (*Misi Rahasia Penyelamat Bumi!*)**
   - Tantangan observasi lingkungan untuk menemukan 3 benda bekas, memeriksa keamanannya, merancang ide karya, serta melengkapi *checklist* misi.
9. **Materi G — My Reflection (*Apa yang Aku Pelajari Hari Ini?*)**
   - Jurnal refleksi harian dengan pilihan emotikon perasaan dan pertanyaan reflektif yang tersimpan otomatis.
10. **Halaman Penutup**
    - Apresiasi akhir (*"YOU ARE A CREATIVE ECO ARTIST!"*) dengan tombol kembali ke beranda atau menu utama.

---

## 🛡️ Aspek Keamanan & Peduli Lingkungan

ARTSYCLE menekankan bahwa **tidak semua sampah dapat dijadikan karya seni**. Siswa dibimbing untuk hanya menggunakan bahan yang:
- ✅ Bersih dan kering
- ✅ Tidak berbau dan tidak beracun
- ✅ Tidak memiliki bagian tajam
- ❌ Menghindari pecahan kaca, baterai bekas, limbah medis, bahan kimia, dan benda berbahaya lainnya
- 👨‍🏫 Menggunakan alat potong seperti gunting atau *cutter* wajib dengan pendampingan guru atau orang dewasa.

---

## 🛠️ Teknologi yang Digunakan

- **HTML5** (Semantik & aksesibel)
- **CSS3 & Tailwind CSS** (Desain responsif untuk desktop, tablet, dan ponsel, serta aturan `@media print` untuk cetak sertifikat & lembar proyek)
- **JavaScript Vanilla (ES6+)** (Tanpa framework berat, tanpa backend, dan tanpa API berbayar)
- **Web Storage API (`localStorage`)** untuk menyimpan nama siswa, progres modul, poin, jawaban kuis, rancangan proyek, misi, dan refleksi secara lokal di browser.
- **Web Speech API (`speechSynthesis`)** untuk fitur narasi suara materi.

---

## 📁 Struktur Proyek

Anda dapat menyusun repositori GitHub dengan struktur berikut (atau langsung menggunakan versi satu file `index.html` / `artcycle.html`):

```text
ARTSYCLE/
├── index.html          # Halaman utama & seluruh modul pembelajaran interaktif
├── README.md           # Dokumentasi proyek
└── assets/             # (Opsional) Folder tambahan untuk gambar/ikon/audio kustom
    ├── images/
    ├── icons/
    └── audio/
```

---

## 🚀 Cara Menjalankan & Deploy ke GitHub Pages

### Menjalankan Secara Lokal
1. Unduh atau *clone* repositori ini ke komputer Anda:
   ```bash
   git clone https://github.com/username-anda/ARTSYCLE.git
   ```
2. Buka folder proyek dan klik dua kali file `index.html` (atau `artcycle.html`) menggunakan browser modern seperti Google Chrome, Microsoft Edge, Mozilla Firefox, atau Safari.

### Publikasi Gratis via GitHub Pages
1. Unggah seluruh file ke repositori GitHub Anda (pastikan file utama bernama `index.html`).
2. Buka tab **Settings** → **Pages** pada repositori GitHub.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga tautan website aktif dan siap diakses oleh guru maupun siswa!

---

## 📄 Lisensi

Proyek ini dibuat untuk tujuan pendidikan dan media pembelajaran Seni Rupa Sekolah Dasar. Bebas digunakan dan dikembangkan lebih lanjut oleh guru, siswa, maupun pengembang media edukasi.
