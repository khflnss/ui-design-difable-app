# 🤟 Difable App

**Rancangan UI/UX aplikasi mobile pembelajaran bahasa Inggris untuk siswa tunarungu, berbasis gestur SIBI dan teks bilingual (Indonesia–Inggris).**

![Status](https://img.shields.io/badge/status-UI%2FUX%20selesai-brightgreen)
![Skema](https://img.shields.io/badge/skema-PKM--KC-blue)
![Design](https://img.shields.io/badge/design-Figma-F24E1E)

> 📌 **Catatan cakupan:** repository ini berisi hasil perancangan **UI/UX (prototipe Figma)**. Implementasi kode aplikasi belum dikerjakan pada tahap ini.

---

## 📖 Tentang Project

Difable App adalah project **PKM-KC (Program Kreativitas Mahasiswa – Karsa Cipta)** dari mahasiswa Informatika, Universitas Al Azhar Indonesia.

Idenya: siswa tunarungu mempraktikkan gerakan isyarat **SIBI** (Sistem Isyarat Bahasa Indonesia) di depan kamera HP, lalu aplikasi menampilkan artinya dalam **bahasa Indonesia dan bahasa Inggris** sekaligus. Dengan begitu belajar kosakata bahasa Inggris menjadi lebih visual dan interaktif.

## 🎯 Masalah yang Ingin Diselesaikan

- Siswa tunarungu masih kekurangan media belajar yang mengakomodasi komunikasi visual.
- Media belajar bahasa Inggris yang bersifat verbal kurang efektif bagi mereka.
- Aplikasi yang menggabungkan pengenalan gestur SIBI dengan teks bilingual untuk belajar bahasa Inggris masih sangat terbatas.

## ✨ Fitur yang Dirancang

| Fitur | Deskripsi |
|---|---|
| 🖐️ **Gesture to Text** | Siswa memeragakan isyarat di depan kamera, hasilnya tampil sebagai teks |
| 🔤 **Teks Bilingual** | Hasil ditampilkan dalam bahasa Indonesia dan Inggris sekaligus |
| 📚 **Kamus SIBI** | Daftar kosakata dengan peragaan isyarat, dikelompokkan per tema (misalnya buah-buahan) |
| 📝 **Latihan & Evaluasi** | Latihan singkat untuk menguji pemahaman kosakata |
| 👤 **Akun & Pengaturan** | Daftar/masuk, profil, dan pengaturan aplikasi |

## 🧑‍🏫 Skenario Penggunaan

1. Guru memperkenalkan Difable App sebagai media bantu belajar kosakata.
2. Siswa mencari kata di **Kamus SIBI** (misalnya "makan").
3. Siswa memeragakan isyarat di depan kamera HP.
4. Aplikasi menampilkan hasilnya, contoh: **Makan → Eat**.
5. Pembelajaran ditutup dengan evaluasi singkat.

## 🎨 Desain UI/UX

🔗 **[Lihat prototipe interaktif di Figma](https://www.figma.com/proto/HdIRFmtZES3gJpf3np9iDW/DIFABLE-APP?node-id=98-25&starting-point-node-id=98%3A25&t=ex5kA2vmCNIe00tF-1)**

Halaman yang sudah dirancang:

- Masuk / Daftar
- Beranda
- Informasi
- Akun & Pengaturan
- Kamus SIBI
- Gesture to Text

Alat yang dipakai: **Figma** dan **Canva**.

<!-- Tambahkan gambar setelah di-export ke folder design/mockup/ -->
<!-- ![Prototipe Difable App](design/mockup/prototipe.png) -->

## 📊 Status Project

| Tahap | Status |
|---|---|
| Studi literatur & analisis kebutuhan | ✅ Selesai |
| Perancangan UI/UX (Figma) | ✅ Selesai |
| Storyboard skenario penggunaan | ✅ Selesai |
| Implementasi aplikasi (coding) | ⏳ Belum dimulai |
| Integrasi model gesture recognition | ⏳ Belum dimulai |
| Pengujian dengan pengguna | ⏳ Belum dimulai |

## 🔭 Rencana Pengembangan Selanjutnya

Teknologi berikut **baru rencana** dan belum diimplementasikan:

- **Flutter** untuk aplikasi mobile
- **YOLOv8** (dilatih untuk SIBI) dan **TensorFlow Lite** untuk pengenalan gestur
- **Kamus lokal + mesin penerjemah neural** untuk konversi teks Indonesia → Inggris

## 👥 Tim

| Nama | Peran |
|---|---|
| **Adham** ([@username](https://github.com/username)) | Ketua · Fitur Aplikasi |
| **Auliya Nissa** ([@username](https://github.com/username)) | UI/UX & Prototipe |
| **Nava** ([@username](https://github.com/username)) | Front End |
| **Akhdan** ([@username](https://github.com/username)) | Back End |

**Dosen Pendamping:** Andi Arniaty Arsyad, Ph.D
**Institusi:** Universitas Al Azhar Indonesia

## 📂 Struktur Repository

```
difable-app/
├── README.md
├── design/
│   ├── mockup/          # export tampilan aplikasi (PNG/PDF)
│   ├── storyboard/      # storyboard skenario penggunaan
│   └── style-guide.md   # warna, font, komponen
└── docs/
    └── ringkasan-proposal.md   # latar belakang, tujuan, metode, jadwal
```

## 📚 Dokumentasi Lengkap

Latar belakang, rumusan masalah, tujuan, tinjauan pustaka, metode, dan jadwal ada di [`docs/ringkasan-proposal.md`](./docs/ringkasan-proposal.md).
