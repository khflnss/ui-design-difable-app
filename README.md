# 🤟 Difable App

**Aplikasi mobile pembelajaran bahasa Inggris untuk siswa tunarungu, berbasis Hand Gesture Recognition SIBI dan konversi teks bilingual (Indonesia–Inggris).**

![Status](https://img.shields.io/badge/status-tahap%20UI%2FUX-yellow)
![Skema](https://img.shields.io/badge/skema-PKM--KC-blue)
![Framework](https://img.shields.io/badge/framework-Flutter-02569B)
![Design](https://img.shields.io/badge/design-Figma-F24E1E)

> 🚧 **Status saat ini:** tahap perancangan UI/UX (prototipe Figma). Pengembangan kode (coding) belum dimulai.

---

## 📖 Tentang Project

Difable App dikembangkan dalam skema **Program Kreativitas Mahasiswa – Karsa Cipta (PKM-KC)** oleh mahasiswa Program Studi Informatika, Universitas Al Azhar Indonesia.

Aplikasi ini membantu siswa tunarungu belajar kosakata bahasa Inggris dengan cara yang visual dan interaktif. Siswa mempraktikkan gerakan isyarat **SIBI** (Sistem Isyarat Bahasa Indonesia) di depan kamera HP, lalu aplikasi mendeteksinya dan menampilkan artinya dalam **bahasa Indonesia dan bahasa Inggris** secara bersamaan.

## 🎯 Latar Belakang

- Pendidikan inklusif menjadi prioritas di Indonesia, tetapi siswa tunarungu masih terbatas dalam hal media belajar yang mengakomodasi komunikasi visual.
- Bahasa Inggris punya kompleksitas tinggi (kosakata, struktur, tata bahasa), dan media belajar verbal konvensional kurang efektif bagi siswa tunarungu.
- Aplikasi yang menggabungkan **hand gesture recognition SIBI** dengan **konversi teks bilingual** untuk pembelajaran bahasa Inggris masih sangat terbatas.

## ❓ Rumusan Masalah

1. Bagaimana merancang dan mengembangkan aplikasi mobile pembelajaran bahasa Inggris berbasis hand gesture recognition SIBI yang sesuai kebutuhan siswa tunarungu?
2. Bagaimana mengimplementasikan konversi gestur SIBI menjadi teks bahasa Indonesia dan Inggris secara akurat dan efektif?
3. Bagaimana tingkat efektivitas, kemudahan penggunaan, motivasi belajar, dan penerimaan pengguna terhadap aplikasi?

## ✨ Fitur Utama

| Fitur | Deskripsi |
|---|---|
| 🖐️ **Gesture Recognition SIBI** | Mendeteksi gerakan tangan siswa lewat kamera secara real-time |
| 🔤 **Konversi Teks Bilingual** | Hasil gestur ditampilkan dalam teks Indonesia dan Inggris sekaligus |
| 📚 **Kamus SIBI** | Daftar kosakata beserta peragaan isyarat, dikelompokkan per tema (misalnya buah-buahan) |
| 📝 **Modul Latihan & Evaluasi** | Latihan singkat untuk menguji pemahaman kosakata |
| 👤 **Akun & Pengaturan** | Daftar/masuk, profil, dan pengaturan aplikasi |

## 🧑‍🏫 Skenario Penggunaan

1. Guru memperkenalkan Difable App sebagai media bantu belajar kosakata bahasa Inggris.
2. Siswa mencari kata di fitur **Kamus SIBI** (misalnya "makan").
3. Siswa mempraktikkan gerakan isyarat di depan kamera HP.
4. Aplikasi mendeteksi gestur dan menampilkan hasilnya, contoh: **Makan → Eat**.
5. Pembelajaran ditutup dengan evaluasi singkat.

## 🎨 Desain UI/UX

Prototipe dirancang menggunakan **Figma** dan **Canva**. Halaman yang sudah dirancang:

- Masuk / Daftar
- Beranda
- Informasi
- Akun & Pengaturan
- Kamus SIBI (contoh tema: buah-buahan)
- Gesture to Text

📁 File desain ada di folder [`design/`](./design).
🔗 **[Lihat prototipe interaktif di Figma](https://www.figma.com/proto/HdIRFmtZES3gJpf3np9iDW/DIFABLE-APP?node-id=98-25&starting-point-node-id=98%3A25&t=ex5kA2vmCNIe00tF-1)**

## 🛠️ Teknologi yang Direncanakan

| Kebutuhan | Teknologi |
|---|---|
| Aplikasi mobile | [Flutter](https://flutter.dev) |
| Model pengenalan gestur | YOLOv8 (dilatih untuk SIBI) |
| Inferensi on-device | TensorFlow Lite (`tflite_flutter`) |
| Akses kamera | Plugin `camera` |
| Penerjemahan Indonesia → Inggris | Kamus lokal + mesin penerjemah neural |
| Desain UI/UX | Figma, Canva |
| Penyimpanan data prototipe | Lokal di dalam aplikasi |

## 🧭 Metode Pengembangan

Project ini memakai metode **Waterfall**:

1. **Analisis kebutuhan**: studi literatur dan penentuan fitur utama
2. **Perancangan prototipe**: UI/UX di Figma dan Canva
3. **Pengembangan prototipe**: implementasi fitur dan deteksi gestur real-time
4. **Uji coba prototipe**: memastikan semua fitur berjalan sesuai rencana
5. **Evaluasi prototipe**: analisis hasil uji dan umpan balik pengguna

## 🗺️ Roadmap

- [x] Studi literatur dan analisis kebutuhan
- [x] Perancangan UI/UX di Figma
- [ ] Setup project Flutter
- [ ] Implementasi halaman (front end) sesuai desain
- [ ] Kamus SIBI dan penyimpanan data lokal
- [ ] Integrasi kamera dan model gesture recognition (TensorFlow Lite)
- [ ] Fitur konversi teks bilingual
- [ ] Modul latihan dan evaluasi
- [ ] Pengujian dengan pengguna (siswa dan guru)
- [ ] Evaluasi dan perbaikan fitur

## 📦 Luaran yang Diharapkan

- Aplikasi mobile Difable App dengan fitur pengenalan gestur SIBI dan konversi teks bilingual
- Aplikasi dapat digunakan masyarakat luas secara **gratis**
- Visualisasi bahasa isyarat dalam bentuk teks yang mudah dipahami
- Laporan kemajuan dan laporan akhir PKM-KC
- Publikasi dan diseminasi melalui media sosial

## 📚 Dasar Penelitian

- **Fadhilah (2023)**: CNN efektif untuk mengenali alfabet SIBI berbasis kamera, tetapi akurasi dipengaruhi pencahayaan dan variasi gerakan.
- **Sinaga et al. (2025)**: Google Neural Machine Translation cukup akurat untuk pasangan Indonesia–Inggris, namun masih lemah pada idiom dan konteks budaya.
- **Kemendikbud (2016)**: Pembelajaran bahasa Inggris untuk siswa tunarungu perlu pendekatan visual, adaptif, dan bertahap.

Dari ketiganya, Difable App mengisi celah dengan menghadirkan fitur penerjemah Indonesia → Inggris yang terintegrasi dengan pengenalan gestur.

## 👥 Tim

| Nama | Peran | Tanggung Jawab |
|---|---|---|
| **Adham** ([@username](https://github.com/username)) | Ketua · Fitur Aplikasi | Memimpin progres proposal dan prototipe Figma, mengevaluasi fitur berdasarkan kuesioner |
| **Auliya Nissa** ([@username](https://github.com/username)) | UI/UX & Prototipe | Merancang prototipe antarmuka di Figma, menerapkan prinsip UI/UX, evaluasi desain |
| **Nava** ([@username](https://github.com/username)) | Front End | Antarmuka yang responsif dan intuitif, testing fitur |
| **Akhdan** ([@username](https://github.com/username)) | Back End | Alur navigasi/routing, rancangan basis data, memastikan navigasi halaman berjalan lancar |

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
├── docs/
│   └── ...              # catatan riset, kebutuhan fitur
└── src/                 # (menyusul) kode Flutter
```

## 🤝 Kontribusi

Project ini masih dalam tahap awal. Kalau kamu tertarik membantu:

1. Fork repository ini
2. Buat branch baru: `git checkout -b fitur/nama-fitur`
3. Commit perubahanmu: `git commit -m "Tambah fitur ..."`
4. Push ke branch: `git push origin fitur/nama-fitur`
5. Buka Pull Request

Saran, masukan desain, dan laporan isu lewat tab **Issues** sangat diterima.

## 📄 Lisensi

_(Pilih lisensi, misalnya MIT, lalu tambahkan file `LICENSE`.)_

---

<p align="center">Dibuat dengan ❤️ untuk pendidikan yang lebih inklusif.</p>
