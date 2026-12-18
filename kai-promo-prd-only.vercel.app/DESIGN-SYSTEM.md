# Design System – Fitur Promo Access by KAI

Dokumen ini mendefinisikan standar visual, komponen, tipografi, dan tata letak (*mobile-first*) untuk fitur Promo Access by KAI.

---

## 1. Prinsip Desain
1. **Kepastian di atas estetika:** Status filter aktif dan cakupan promo harus langsung terbaca.
2. **Mobile-first:** Target sentuh minimal `44×44 px`, teks mudah dibaca, tanpa *horizontal scroll*.
3. **Konsistensi kartu:** Semua kartu promo memiliki struktur dan hierarki visual yang seragam.

---

## 2. Warna & Token Visual
| Token | Penggunaan | Keterangan |
|---|---|---|
| Primary (`#1D5FD8` / Biru KAI) | Tombol utama, status filter aktif, aksen interaktif | Kontras tinggi terhadap latar putih |
| Secondary / Accent (`#F57C00` / Oranye KAI) | Sorotan diskon, badge promo khusus | Menarik perhatian pada nilai promo |
| Surface (`#FFFFFF`) | Latar kartu promo | Bersih dan mudah dipindai |
| Background (`#F5F7FA`) | Latar halaman daftar | Memisahkan kartu dari latar |
| Text Primary (`#1E293B`) | Judul promo, nilai utama | Keterbacaan tinggi |
| Text Secondary (`#64748B`) | Periode, keterangan cakupan | Hierarki informasi pendukung |
| Badge Info (`#E0F2FE` / `#0369A1`) | Label cakupan (`Khusus Kota`, `Nasional`) | Membedakan cakupan secara cepat |

---

## 3. Tipografi
- **Judul Halaman:** `18px–20px`, SemiBold/Bold.
- **Nama Promo (Card Title):** `15px–16px`, SemiBold.
- **Status Filter & Label Cakupan:** `12px–13px`, Medium.
- **Periode & Ringkasan Syarat:** `12px–13px`, Regular.

---

## 4. Komponen Utama

### A. Filter Kota (`CityFilter`)
- Tampilan tombol/dropdown yang jelas interaktif (border tegas, ikon lokasi + ikon chevron/dropdown kontras).
- Label default: `"Pilih Kota"` atau nama kota aktif.
- Status bar di bawah/dekat filter: `"Menampilkan {N} promo untuk {Kota}"`.

### B. Kartu Promo (`PromoCard`)
Urutan informasi seragam dari atas ke bawah:
1. **Badge Cakupan:** `"Khusus {Kota}"`, `"Beberapa kota"`, atau `"Berlaku nasional"`.
2. **Judul Promo:** Nama promo singkat dan jelas.
3. **Alasan Tampil (jika relevan):** Misal `"Tampil karena berlaku nasional"`.
4. **Periode Berlaku:** Tanggal mulai – berakhir.
5. **Ringkasan Harga / Diskon:** Nilai potongan atau harga promo.

### C. Modal / Halaman Detail Promo (`PromoDetail`)
- Tombol tutup (`X`) yang jelas di pojok kanan atas.
- Subjudul `"Syarat & Ketentuan Utama"` di atas 3 poin syarat ringkas.
- Daftar lengkap kota cakupan (khususnya untuk promo hotel/multi-kota).

### D. Empty State (`EmptyPromoState`)
- Ikon/ilustrasi informatif (menandakan kondisi kosong, bukan error).
- Pesan: `"Belum ada promo khusus {Kota}."`
- Dua aksi jelas: tombol utama `"Pilih kota lain"` dan tombol sekunder `"Lihat Semua Promo"`.
