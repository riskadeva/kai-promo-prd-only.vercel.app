# Dokumentasi Lengkap: PRD + UX Skill – Fitur Promo Access by KAI

Dokumen ini menggabungkan **Acceptance Criteria**, **Design System**, **Interaction Specification**, **UX Specification**, dan **Perbandingan PRD Only vs PRD + UX Skill** dalam satu berkas.

---

## 1. Acceptance Criteria (`UX-01` s.d. `UX-05`)

### UX-01: Kejelasan Lokasi dan Cakupan Promo di Daftar
- **Given** pengguna berada di halaman daftar Promo
- **When** pengguna melihat kartu promo tanpa membuka halaman detail
- **Then** setiap kartu promo menampilkan badge/label cakupan kota secara jelas (`"Khusus {Kota}"`, `"Beberapa kota"`, atau `"Berlaku nasional"`).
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

### Checklist Verifikasi (`SC-01` s.d. `SC-05`)
- [x] **SC-01:** Cakupan promo terlihat dari daftar tanpa membuka detail.
- [x] **SC-02:** Kota aktif jelas setelah dipilih atau diganti.
- [x] **SC-03:** Alasan promo tetap tampil bisa dijelaskan dari UI.
- [x] **SC-04:** Periode dan syarat utama terlihat sebelum keputusan.
- [x] **SC-05:** Promo bisa dibandingkan tanpa membuka satu per satu.
- [x] **Scope:** Tidak ada fitur di luar ruang lingkup PRD (pembayaran, pemesanan tiket, manajemen akun).

---

## 2. Design System

### Prinsip Desain
1. **Kepastian di atas estetika:** Status filter aktif dan cakupan promo harus langsung terbaca.
2. **Mobile-first:** Target sentuh minimal `44×44 px`, teks mudah dibaca, tanpa *horizontal scroll*.
3. **Konsistensi kartu:** Semua kartu promo memiliki struktur dan hierarki visual yang seragam.

### Warna & Token Visual
| Token | Penggunaan | Keterangan |
|---|---|---|
| Primary (`#1D5FD8` / Biru KAI) | Tombol utama, status filter aktif, aksen interaktif | Kontras tinggi terhadap latar putih |
| Secondary / Accent (`#F57C00` / Oranye KAI) | Sorotan diskon, badge promo khusus | Menarik perhatian pada nilai promo |
| Surface (`#FFFFFF`) | Latar kartu promo | Bersih dan mudah dipindai |
| Background (`#F5F7FA`) | Latar halaman daftar | Memisahkan kartu dari latar |
| Text Primary (`#1E293B`) | Judul promo, nilai utama | Keterbacaan tinggi |
| Text Secondary (`#64748B`) | Periode, keterangan cakupan | Hierarki informasi pendukung |
| Badge Info (`#E0F2FE` / `#0369A1`) | Label cakupan (`Khusus Kota`, `Nasional`) | Membedakan cakupan secara cepat |

### Tipografi
- **Judul Halaman:** `18px–20px`, SemiBold/Bold.
- **Nama Promo (Card Title):** `15px–16px`, SemiBold.
- **Status Filter & Label Cakupan:** `12px–13px`, Medium.
- **Periode & Ringkasan Syarat:** `12px–13px`, Regular.

### Komponen Utama
- **Filter Kota (`CityFilter`):** Tombol/dropdown interaktif (border tegas, ikon lokasi + ikon dropdown kontras), label `"Pilih Kota"` atau nama kota aktif, serta status bar `"Menampilkan {N} promo untuk {Kota}"`.
- **Kartu Promo (`PromoCard`):** Urutan seragam: (1) Badge Cakupan, (2) Judul Promo, (3) Alasan Tampil, (4) Periode Berlaku, (5) Ringkasan Harga/Diskon.
- **Detail Promo (`PromoDetail`):** Tombol tutup (`X`) di pojok kanan atas, subjudul `"Syarat & Ketentuan Utama"` di atas 3 poin syarat ringkas, serta daftar lengkap kota cakupan.
- **Empty State (`EmptyPromoState`):** Ikon/ilustrasi informatif, pesan `"Belum ada promo khusus {Kota}."`, serta tombol `"Pilih kota lain"` dan `"Lihat Semua Promo"`.

---

## 3. Interaction Specification

### Alur Interaksi Utama
1. **Memilih & Mengganti Filter Kota (`UX-02`):** Pengguna mengetuk filter kota → daftar kota terbuka → pengguna memilih kota (misal `"Surabaya"`) → label berubah, daftar diperbarui dengan transisi ringan, dan status `"Menampilkan {N} promo untuk Surabaya"` tampil.
2. **Memindai Daftar & Alasan Promo (`UX-01`, `UX-03`, `UX-05`):** Pengguna menggulir daftar; setiap kartu menampilkan badge cakupan dan alasan kemunculan jika promo bersifat multi-kota/nasional.
3. **Membuka & Menutup Detail Promo (`UX-04`):** Pengguna mengetuk kartu → modal/panel detail terbuka → pengguna mengetuk tombol tutup (`X`) atau area luar modal untuk kembali tanpa kehilangan filter.
4. **Kondisi Kosong / Empty State (`UX-04`):** Saat kota tanpa promo dipilih (misal `"Padang"`), tampil *Empty State* dengan ikon jelas dan opsi `"Pilih kota lain"` atau `"Lihat Semua Promo"`.

### Aturan Mikrokopi
- Status hasil: `"Menampilkan {N} promo untuk {Kota}"`
- Empty state: `"Belum ada promo khusus {Kota}. Promo nasional tetap ditampilkan di bawah."` (atau opsi `"Pilih kota lain"` / `"Lihat Semua Promo"` jika kosong total).
- Hindari istilah teknis (`"Error"`, `"Filter gagal"`) atau kalimat yang menyalahkan pengguna.

---

## 4. UX Specification & Hasil Usability Testing (Worksheet 13)

### Pemetaan Kebutuhan UX
| ID | Kebutuhan UX | Spesifikasi Solusi UI | Kriteria Keberhasilan |
|---|---|---|---|
| **UX-01** | Mengetahui lokasi & cakupan promo sebelum membuka detail | Badge cakupan di setiap kartu (`Khusus {Kota}`, `Beberapa kota`, `Berlaku nasional`) | `SC-01` |
| **UX-02** | Memastikan filter kota telah diterapkan | Tombol filter kontras dengan ikon dropdown + teks status `"Menampilkan {N} promo untuk {Kota}"` | `SC-02` |
| **UX-03** | Memahami alasan promo tetap muncul | Keterangan singkat di kartu (misal `"Tampil karena berlaku nasional"`) | `SC-03` |
| **UX-04** | Memahami periode, syarat, dan kondisi kosong | Periode di kartu, subjudul `"Syarat & Ketentuan Utama"` (3 poin) di detail, serta *empty state* informatif | `SC-04` |
| **UX-05** | Membandingkan promo tanpa pengecekan berulang | Struktur kartu seragam (nama, cakupan, periode, harga) + tombol tutup (`X`) yang jelas di detail | `SC-05` |

### Ringkasan Usability Testing (10 Pengguna U1–U10, 4 Tugas T1–T4)
Total **40 percobaan tugas**: **35 berhasil (completion rate 87,5%)** dengan **22 total error**.

| Task | Completion Rate | Rata-rata Waktu | Temuan Utama & Perbaikan |
|---|---|---|---|
| **T1** (Filter Surabaya) | 90% | 18,0 detik | Filter kota kurang terlihat interaktif → pertegas ikon dropdown/filter & label `"Pilih Kota"`. |
| **T2** (Cakupan promo hotel) | 80% | 21,3 detik | Cakupan kota tersembunyi di detail → tampilkan ringkasan kota/badge jumlah kota di kartu luar. |
| **T3** (Masa berlaku & syarat) | 100% | 16,9 detik | Paling lancar; tambahkan tombol tutup (`X`) jelas & subjudul `"Syarat & Ketentuan Utama"`. |
| **T4** (Empty state Padang) | 80% | 19,9 detik | Layar kosong dikira error → tambahkan ilustrasi *empty state* & tombol `"Lihat Semua Promo"`. |

---

## 5. Perbandingan: PRD Only vs PRD + UX Skill

| Aspek | PRD Only | PRD + UX Skill |
|---|---|---|
| **Fokus Utama** | Menjelaskan *apa* yang dibutuhkan pengguna (problem statement, persona, UX-01..05, success criteria). | Menerjemahkan kebutuhan PRD menjadi aturan antarmuka konkret, mikrokopi, pola kartu, dan checklist verifikasi. |
| **Kejelasan Filter Kota (`UX-02`)** | Hanya menyebutkan perlunya umpan balik filter. | Menetapkan teks status eksplisit `"Menampilkan {N} promo untuk {Kota}"`, ikon dropdown kontras, dan transisi daftar. |
| **Informasi Cakupan Promo (`UX-01`, `UX-03`)** | Menyebutkan lokasi harus jelas tanpa detail spesifik. | Mewajibkan badge cakupan di kartu luar (`Khusus {Kota}`, `Beberapa kota`, `Berlaku nasional`) dan keterangan alasan promo tetap tampil. |
| **Konsistensi & Perbandingan (`UX-05`)** | Tidak mengatur struktur kartu secara rinci. | Menyeragamkan urutan informasi di setiap kartu (nama, cakupan, periode, harga) agar mudah dibandingkan tanpa membuka detail satu per satu. |
| **Penanganan Empty State (`UX-04`)** | Belum diatur secara spesifik. | Mengatur mikrokopi ramah pengguna (*tidak menyalahkan pengguna*), ilustrasi jelas, serta tombol `"Pilih kota lain"` dan `"Lihat Semua Promo"`. |
| **Verifikasi & Dokumentasi** | `README.md`, `CHANGELOG.md`, dan prototype dasar. | Dilengkapi Acceptance Criteria, Design System, Interaction Spec, UX Spec, `AGENTS.md`, dan `SKILL.md` yang dapat ditelusuri ke setiap `UX-0x`. |

### Dampak terhadap Hasil Usability Testing
- **Alur membaca masa berlaku dan syarat (`T3`)** mencapai **100% completion rate** (rata-rata 16,9 detik, hanya 2 error) karena struktur syarat yang ringkas (3 poin) dan langsung terbaca.
- **Total completion rate** mencapai **87,5% (35/40 tugas berhasil)**, dan seluruh temuan perbaikan prioritas tinggi dapat langsung dipetakan kembali ke spesifikasi di atas untuk iterasi berikutnya.
