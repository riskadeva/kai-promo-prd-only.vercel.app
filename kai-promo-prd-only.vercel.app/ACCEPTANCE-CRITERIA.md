# Acceptance Criteria – Fitur Promo Access by KAI

Dokumen ini mendefinisikan kriteria penerimaan (*acceptance criteria*) untuk setiap kebutuhan UX (`UX-01` s.d. `UX-05`) dan kriteria keberhasilan (`SC-01` s.d. `SC-05`) pada fitur Promo Access by KAI.

---

## 1. Kriteria Penerimaan per UX Requirement

### UX-01: Kejelasan Lokasi dan Cakupan Promo di Daftar
- **Given** pengguna berada di halaman daftar Promo
- **When** pengguna melihat kartu promo tanpa membuka halaman detail
- **Then** setiap kartu promo menampilkan badge/label cakupan kota secara jelas (misal: `"Khusus {Kota}"`, `"Beberapa kota"`, atau `"Berlaku nasional"`).
- **And** untuk promo multi-kota (seperti promo hotel), ringkasan kota cakupan atau jumlah kota terlihat langsung pada kartu luar.

### UX-02: Umpan Balik Penerapan Filter Kota
- **Given** pengguna memilih atau mengganti kota pada filter kota
- **When** pilihan kota berubah (misal ke `"Surabaya"`)
- **Then** komponen filter terlihat interaktif (ikon dropdown/filter kontras, label `"Pilih Kota"`).
- **And** sistem menampilkan indikator status aktif di dekat filter: `"Menampilkan {N} promo untuk {Kota}"` serta transisi/penanda pembaruan daftar.

### UX-03: Penjelasan Alasan Promo Tetap Ditampilkan
- **Given** pengguna telah memilih filter kota tertentu (misal `"Surabaya"`)
- **When** promo yang bersifat multi-kota atau nasional tetap muncul di daftar
- **Then** kartu promo menampilkan keterangan alasan kemunculan (misal: `"Tampil karena berlaku nasional"` atau `"Berlaku di beberapa kota termasuk {Kota}"`).

### UX-04: Kejelasan Periode, Syarat, dan Empty State
- **Given** pengguna melihat kartu promo atau memilih kota yang belum memiliki promo khusus (misal `"Padang"`)
- **When** pengguna memeriksa masa berlaku dan syarat promo
- **Then** periode berlaku tampil langsung pada kartu daftar; ringkasan 3 poin syarat utama tampil jelas dengan subjudul `"Syarat & Ketentuan Utama"`, dan detail lengkap tersedia saat kartu dibuka.
- **When** hasil promo untuk kota tertentu kosong (*empty state*)
- **Then** tampilkan ilustrasi/ikon *empty state* yang jelas (bukan layar kosong menyerupai error), pesan `"Belum ada promo khusus {Kota}."`, serta tombol `"Pilih kota lain"` dan `"Lihat Semua Promo"`.

### UX-05: Perbandingan Promo Tanpa Pengecekan Berulang
- **Given** pengguna melihat lebih dari satu kartu promo di daftar
- **When** pengguna membandingkan antar promo
- **Then** seluruh kartu menggunakan susunan informasi yang seragam (nama promo, cakupan, periode, harga/diskon) dan tombol tutup (`X`) yang jelas pada tampilan detail.

---

## 2. Checklist Verifikasi (SC-01 s.d. SC-05)

- [x] **SC-01:** Cakupan promo terlihat dari daftar tanpa membuka detail.
- [x] **SC-02:** Kota aktif jelas setelah dipilih atau diganti.
- [x] **SC-03:** Alasan promo tetap tampil bisa dijelaskan dari UI.
- [x] **SC-04:** Periode dan syarat utama terlihat sebelum keputusan.
- [x] **SC-05:** Promo bisa dibandingkan tanpa membuka satu per satu.
- [x] **Scope:** Tidak ada fitur di luar ruang lingkup PRD (pembayaran, pemesanan tiket, manajemen akun).
