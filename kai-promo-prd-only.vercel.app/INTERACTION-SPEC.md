# Interaction Specification – Fitur Promo Access by KAI

Dokumen ini menjelaskan alur interaksi, *state transitions*, dan umpan balik sistem pada fitur Promo Access by KAI.

---

## 1. Alur Interaksi Utama

### A. Memilih & Mengganti Filter Kota (`UX-02`)
1. **Trigger:** Pengguna mengetuk komponen filter kota di bagian atas halaman.
2. **State Change:** Daftar pilihan kota terbuka (mendukung pencarian cepat atau daftar pilihan jelas).
3. **Selection:** Pengguna memilih satu kota (misal `"Surabaya"`).
4. **Feedback:**
   - Label filter berubah menjadi `"Surabaya"`.
   - Daftar promo diperbarui dengan transisi ringan.
   - Teks status di dekat filter diperbarui: `"Menampilkan {N} promo untuk Surabaya"`.

### B. Memindai Daftar & Memahami Alasan Promo (`UX-01`, `UX-03`, `UX-05`)
1. Pengguna menggulir daftar promo secara vertikal.
2. Setiap kartu menampilkan badge cakupan kota secara langsung.
3. Jika promo bersifat nasional atau multi-kota, kartu menampilkan keterangan singkat alasan kemunculannya (misal `"Berlaku di beberapa kota termasuk Surabaya"`).

### C. Membuka & Menutup Detail Promo (`UX-04`)
1. **Trigger:** Pengguna mengetuk kartu promo.
2. **State Change:** Panel/modal detail promo terbuka menampilkan masa berlaku, daftar kota lengkap, dan 3 poin `"Syarat & Ketentuan Utama"`.
3. **Close:** Pengguna mengetuk tombol tutup (`X`) di pojok kanan atas atau area luar modal untuk kembali ke daftar promo tanpa kehilangan posisi filter kota.

### D. Kondisi Kosong / Empty State (`UX-04`)
1. **Trigger:** Pengguna memilih kota yang belum memiliki promo (misal `"Padang"`).
2. **State Change:** Daftar promo digantikan oleh komponen *Empty State* dengan ikon yang jelas.
3. **Action:**
   - Mengetuk `"Pilih kota lain"` membuka kembali pemilih filter kota.
   - Mengetuk `"Lihat Semua Promo"` mereset filter ke semua kota.

---

## 2. Aturan Mikrokopi Interaksi
- Status hasil: `"Menampilkan {N} promo untuk {Kota}"`
- Empty state: `"Belum ada promo khusus {Kota}. Promo nasional tetap ditampilkan di bawah."` (atau opsi `"Pilih kota lain"` / `"Lihat Semua Promo"` jika kosong total).
- Hindari pesan bernada menyalahkan pengguna atau istilah teknis seperti `"Error"` / `"Filter gagal"`.
