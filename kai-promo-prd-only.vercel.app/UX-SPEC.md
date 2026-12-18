# UX Specification – Fitur Promo Access by KAI

Dokumen ini merangkum spesifikasi pengalaman pengguna (*UX Specification*) yang menghubungkan temuan riset (PRD), aturan UX Skill, serta hasil evaluasi *Usability Testing* (Worksheet 13).

---

## 1. Pemetaan Kebutuhan UX (`UX-01` s.d. `UX-05`)

| ID | Kebutuhan UX | Spesifikasi Solusi UI | Kriteria Keberhasilan |
|---|---|---|---|
| **UX-01** | Mengetahui lokasi & cakupan promo sebelum membuka detail | Badge cakupan di setiap kartu (`Khusus {Kota}`, `Beberapa kota`, `Berlaku nasional`) | `SC-01` |
| **UX-02** | Memastikan filter kota telah diterapkan | Tombol filter kontras dengan ikon dropdown + teks status `"Menampilkan {N} promo untuk {Kota}"` | `SC-02` |
| **UX-03** | Memahami alasan promo tetap muncul | Keterangan singkat di kartu (misal `"Tampil karena berlaku nasional"`) | `SC-03` |
| **UX-04** | Memahami periode, syarat, dan kondisi kosong | Periode di kartu, subjudul `"Syarat & Ketentuan Utama"` (3 poin) di detail, serta *empty state* informatif | `SC-04` |
| **UX-05** | Membandingkan promo tanpa pengecekan berulang | Struktur kartu seragam (nama, cakupan, periode, harga) + tombol tutup (`X`) yang jelas di detail | `SC-05` |

---

## 2. Temuan Usability Testing & Iterasi Perbaikan (Worksheet 13)

Pengujian dilakukan terhadap **10 pengguna (U1–U10)** dengan **4 tugas (T1–T4)** (*40 percobaan tugas*), menghasilkan **completion rate 87,5%** (35/40 berhasil) dan **22 total error**.

| Task | Completion Rate | Rata-rata Waktu | Temuan Utama & Perbaikan |
|---|---|---|---|
| **T1** (Filter Surabaya) | 90% | 18,0 detik | Filter kota kurang terlihat interaktif → pertegas ikon dropdown/filter & label `"Pilih Kota"`. |
| **T2** (Cakupan promo hotel) | 80% | 21,3 detik | Cakupan kota tersembunyi di detail → tampilkan ringkasan kota/badge jumlah kota di kartu luar. |
| **T3** (Masa berlaku & syarat) | 100% | 16,9 detik | Paling lancar; tambahkan tombol tutup (`X`) jelas & subjudul `"Syarat & Ketentuan Utama"`. |
| **T4** (Empty state Padang) | 80% | 19,9 detik | Layar kosong dikira error → tambahkan ilustrasi *empty state* & tombol `"Lihat Semua Promo"`. |
