---
name: ux-promo-requirements
description: Panduan menerjemahkan UX requirements fitur Promo Access by KAI (filter kota, cakupan promo, umpan balik filter) menjadi desain antarmuka dan checklist verifikasi. Gunakan saat merancang, membangun, atau meninjau UI halaman Promo.
---

# UX Skill: Fitur Promo Access by KAI

## Masalah yang diselesaikan
Pengguna tidak bisa memastikan promo yang tampil relevan dengan kota yang dipilih. Hasil terlihat sama setelah kota diganti, dan cakupan promo baru diketahui setelah membuka detail.

## Pola desain per kebutuhan

| ID | Pola yang dipakai | Hindari |
|---|---|---|
| UX-01 | Tampilkan label cakupan di setiap kartu: "Khusus Malang", "Beberapa kota", atau "Berlaku nasional" | Menyembunyikan lokasi hanya di halaman detail |
| UX-02 | Tampilkan kota aktif dan jumlah hasil di dekat filter, misalnya "Menampilkan 4 promo untuk Surabaya"; beri transisi/penanda saat daftar diperbarui | Daftar berubah diam-diam tanpa penanda |
| UX-03 | Beri keterangan pada promo yang tetap muncul, misalnya "Tampil karena berlaku nasional" | Membiarkan pengguna menebak |
| UX-04 | Tampilkan periode berlaku di kartu; syarat singkat di ringkasan, lengkap di detail | Periode hanya ada di detail |
| UX-05 | Susunan informasi kartu seragam (nama, cakupan, periode, harga) agar mudah dibandingkan | Format berbeda tiap kartu |

## Aturan mikrokopi (Bahasa Indonesia)
- Kalimat pendek, kata kerja jelas, tanpa istilah teknis.
- Status filter: "Menampilkan promo untuk {kota}".
- Hasil kosong: "Belum ada promo khusus {kota}. Promo nasional tetap ditampilkan di bawah."
- Jangan menyalahkan pengguna dan jangan menyebut "filter rusak".

## Prinsip
1. Kepastian lebih penting dari kecantikan: pengguna harus tahu apa yang sedang aktif.
2. Informasi penentu keputusan ada di daftar, bukan di balik detail.
3. Setiap elemen harus bisa ditelusuri ke satu UX-0x.
4. Mobile-first: target sentuh nyaman, teks terbaca, tidak ada scroll horizontal.

## Checklist verifikasi
- [ ] SC-01: cakupan promo terlihat dari daftar tanpa membuka detail
- [ ] SC-02: kota aktif jelas setelah dipilih atau diganti
- [ ] SC-03: alasan promo tetap tampil bisa dijelaskan dari UI
- [ ] SC-04: periode terlihat sebelum keputusan
- [ ] SC-05: promo bisa dibandingkan tanpa membuka satu per satu
- [ ] Data contoh ditandai sebagai contoh
- [ ] Tidak ada fitur di luar ruang lingkup PRD
