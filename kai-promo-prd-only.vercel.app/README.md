# Access by KAI – Fitur Promo (PRD)

**Worksheet 8 – UX Requirements | Product Requirements Document (PRD)**

| Informasi | Keterangan |
|---|---|
| Nama Mahasiswa | Riska Nurhayati Deva |
| NIM | 202310370311371 |
| Tanggal Pengerjaan | 14 November 2026 |
| Produk | Access by KAI |
| Fokus | Fitur Promo, khususnya filter kota dan informasi lokasi/cakupan promo |
| Bukti Pendukung | Worksheet 3 (User Identification & Stakeholder Map), Worksheet 5 (Hasil Wawancara), Worksheet 6 (Empathy Map & User Persona), Worksheet 7 (User Journey Map) |

## 1. Product Overview

Access by KAI merupakan aplikasi yang digunakan untuk mendukung kebutuhan perjalanan kereta api. Fokus dokumen ini adalah fitur Promo, terutama pengalaman pengguna ketika memilih filter kota dan memahami promo yang ditampilkan.

PRD ini merumuskan kebutuhan pengalaman pengguna berdasarkan hasil riset dan worksheet sebelumnya, dan menjadi dasar tahap perancangan desain berikutnya.

## 2. Background and Problem Statement

Berdasarkan wawancara terhadap lima responden (R1–R5), pengguna mengharapkan promo yang ditampilkan sesuai dengan kota yang dipilih. Namun, ketika kota pada filter diganti, daftar promo terkadang masih terlihat sama atau menampilkan promo yang dianggap kurang sesuai. Pengguna jadi ragu apakah filter sudah diterapkan atau promo memang berlaku di beberapa kota.

Akibatnya, pengguna melakukan pengecekan tambahan dengan membuka detail promo untuk memeriksa lokasi, periode, dan syarat promo, sehingga pencarian promo menjadi lebih lama.

> **Problem Statement:** Pengguna Access by KAI mengalami kesulitan memahami hubungan antara filter kota dan promo yang ditampilkan karena hasil promo tidak berubah secara jelas setelah kota diganti dan informasi cakupan promo belum mudah diketahui dari daftar promo.

## 3. Target User and Persona

| Elemen | Deskripsi |
|---|---|
| Nama Persona | Dina (nama representatif, bukan nama responden) |
| Umur | 21 tahun |
| Pekerjaan | Mahasiswa |
| Goal | Menemukan promo perjalanan atau hotel yang sesuai dengan kota tujuan agar dapat menghemat biaya perjalanan |
| Behavior | Membuka fitur Promo, memilih kota melalui filter, melihat daftar promo, lalu memeriksa lokasi, periode, dan syarat promo sebelum menentukan pilihan |
| Pain Point | Bingung ketika daftar promo tidak terlihat berubah setelah kota diganti dan harus memeriksa detail promo satu per satu |
| Need | Informasi lokasi dan cakupan promo yang jelas serta kepastian bahwa filter kota telah diterapkan |

Dasar persona: hasil wawancara lima responden (R1–R5).

## 4. User Goals, Needs, and Expectations

**Tujuan pengguna:** menemukan promo yang sesuai dengan kota tujuan perjalanan agar dapat menghemat biaya.

| Kebutuhan | Deskripsi |
|---|---|
| 1 | Mengetahui lokasi dan cakupan promo dengan jelas |
| 2 | Mengetahui bahwa filter kota telah diterapkan setelah memilih atau mengganti kota |
| 3 | Memahami alasan promo tetap ditampilkan setelah kota pada filter diganti |
| 4 | Memahami periode dan ketentuan promo sebelum menggunakannya |
| 5 | Menemukan dan membandingkan promo tanpa pengecekan berulang |

**Harapan pengguna:**
- Daftar promo memberikan hasil yang jelas setelah pengguna memilih atau mengganti kota.
- Lokasi dan cakupan promo dapat diketahui tanpa membuka detail setiap promo.
- Ada kepastian bahwa filter kota sudah diterapkan.
- Pengguna dapat mengetahui apakah promo berlaku di satu kota, beberapa kota, atau nasional.
- Proses pencarian promo terasa lebih mudah dan tidak membingungkan.

## 5. User Journey Summary

| Tahap | Aktivitas Pengguna | Pengalaman/Masalah | Kebutuhan UX |
|---|---|---|---|
| 1. Membuka aplikasi | Membuka Access by KAI dan memilih menu Promo | Berharap menemukan promo untuk kota tujuan | Informasi promo mudah ditemukan |
| 2. Melihat daftar promo | Melihat dan membaca promo yang tersedia | Belum tahu promo mana yang sesuai kota tujuan | Lokasi/cakupan promo terlihat jelas |
| 3. Memilih filter kota | Memilih kota pada filter Promo | Belum yakin filter sudah diterapkan | Umpan balik penerapan filter |
| 4. Melihat hasil filter | Membandingkan daftar promo setelah kota dipilih atau diganti | Daftar masih terlihat sama sehingga ragu filter bekerja | Hasil dan alasan promo ditampilkan jelas |
| 5. Mengecek detail promo | Membuka detail, memeriksa lokasi, periode, syarat | Harus memeriksa promo satu per satu | Informasi penting mudah ditemukan |
| 6. Menentukan pilihan | Memilih promo atau mencari promo lain | Ragu jika cakupan promo belum jelas | Mudah menentukan promo yang sesuai |

## 6. UX Requirements

Rumusan ini tidak menetapkan teknologi atau bentuk implementasi tertentu sehingga tetap terbuka untuk eksplorasi desain.

| ID | UX Requirement | Hubungan dengan Masalah Pengguna |
|---|---|---|
| UX-01 | Pengguna dapat mengetahui lokasi dan cakupan promo dengan mudah sebelum memutuskan membuka detail promo | Sulit mengetahui apakah promo sesuai dengan kota tujuan |
| UX-02 | Pengguna dapat memahami bahwa filter kota telah berhasil diterapkan setelah memilih atau mengganti kota | Ragu apakah filter bekerja ketika hasil tidak berubah |
| UX-03 | Pengguna dapat memahami alasan suatu promo tetap ditampilkan setelah kota pada filter diganti | Tidak tahu apakah promo berlaku di beberapa kota atau nasional |
| UX-04 | Pengguna dapat menemukan dan memahami informasi periode serta ketentuan promo sebelum menggunakannya | Perlu memeriksa detail promo untuk memastikan ketentuan |
| UX-05 | Pengguna dapat membandingkan dan menentukan promo yang sesuai kota tujuan tanpa pengecekan berulang | Butuh waktu tambahan membuka promo satu per satu |

## 7. Priority and Rationale

| Urutan | ID | Prioritas | Alasan |
|---|---|---|---|
| 1 | UX-01 | Tinggi | Kebutuhan yang berulang dalam jawaban lima responden dan berhubungan langsung dengan kesesuaian promo terhadap kota tujuan |
| 2 | UX-02 | Tinggi | Pengguna bingung dan ragu ketika tidak melihat perubahan yang jelas setelah mengganti filter kota |
| 3 | UX-03 | Tinggi | Pengguna membutuhkan penjelasan apakah promo berlaku di beberapa kota atau nasional |
| 4 | UX-04 | Sedang | Diperlukan untuk memastikan promo dapat digunakan, tetapi bukan sumber utama kebingungan pada filter kota |
| 5 | UX-05 | Sedang | Mengurangi pengecekan berulang setelah informasi lokasi dan filter lebih jelas |

Dasar prioritas: keterkaitan dengan masalah utama, dampak terhadap proses pencarian promo, dan pola kebutuhan dalam wawancara. Ini penilaian awal yang dapat ditinjau kembali setelah pengujian desain.

## 8. Success Criteria

Indikator awal untuk mengevaluasi rancangan (belum merupakan hasil pengujian).

| ID | Kriteria Keberhasilan |
|---|---|
| SC-01 | Pengguna dapat menemukan informasi kota atau cakupan promo dari daftar promo tanpa membuka detail setiap promo |
| SC-02 | Pengguna dapat mengenali bahwa pilihan filter kota telah diterapkan |
| SC-03 | Pengguna dapat menjelaskan mengapa promo tertentu tetap muncul (berlaku di beberapa kota atau nasional) |
| SC-04 | Pengguna dapat menemukan informasi periode dan ketentuan promo sebelum memutuskan menggunakannya |
| SC-05 | Pengguna dapat memilih promo yang sesuai skenario kota tujuan tanpa memeriksa seluruh promo satu per satu |

## 9. Scope and Limitations

- **Ruang lingkup:** pengalaman pengguna saat membuka fitur Promo, memilih filter kota, memahami hasil filter, melihat informasi lokasi/cakupan promo, dan menentukan promo.
- **Di luar ruang lingkup:** sistem pembayaran, proses pemesanan tiket kereta, pengelolaan akun, serta perubahan kebijakan atau program promo dari penyedia.
- **Batasan:** disusun berdasarkan lima wawancara pengguna dan worksheet sebelumnya; belum menetapkan rancangan visual, struktur teknis, integrasi sistem, atau implementasi fitur.

## 10. Kesimpulan

Fokus utama perbaikan adalah kejelasan informasi lokasi dan cakupan promo serta kejelasan umpan balik setelah filter kota digunakan. Lima UX Requirements telah disusun dan diprioritaskan; yang tertinggi adalah membantu pengguna mengetahui lokasi dan cakupan promo sebelum membuka detailnya. Dokumen ini menjadi dasar untuk menyusun prompt dan mengembangkan alternatif desain pada tahap berikutnya.

## Lampiran: Dasar Riset

Sumber utama: jawaban wawancara R1–R5 pada delapan pertanyaan mengenai penggunaan fitur Promo, pemahaman filter kota, pengalaman ketika hasil promo tidak berubah, tindakan pengguna, serta informasi yang dibutuhkan.
