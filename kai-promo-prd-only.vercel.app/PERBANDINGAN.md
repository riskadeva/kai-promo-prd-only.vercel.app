# Perbandingan: PRD Only vs PRD + UX Skill

Dokumen ini membandingkan hasil perancangan fitur Promo Access by KAI menggunakan pendekatan **PRD Only** dengan pendekatan **PRD + UX Skill**.

---

## 1. Ringkasan Perbedaan Pendekatan

| Aspek | PRD Only | PRD + UX Skill |
|---|---|---|
| **Fokus Utama** | Menjelaskan *apa* yang dibutuhkan pengguna (problem statement, persona, UX-01..05, success criteria). | Menerjemahkan kebutuhan PRD menjadi aturan antarmuka konkret, mikrokopi, pola kartu, dan checklist verifikasi (`SKILL.md`, `UX-SPEC.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`). |
| **Kejelasan Filter Kota (`UX-02`)** | Hanya menyebutkan perlunya umpan balik filter. | Menetapkan teks status eksplisit `"Menampilkan {N} promo untuk {Kota}"`, ikon dropdown kontras, dan transisi daftar. |
| **Informasi Cakupan Promo (`UX-01`, `UX-03`)** | Menyebutkan lokasi harus jelas tanpa detail spesifik. | Mewajibkan badge cakupan di kartu luar (`Khusus {Kota}`, `Beberapa kota`, `Berlaku nasional`) dan keterangan alasan promo tetap tampil. |
| **Konsistensi & Perbandingan (`UX-05`)** | Tidak mengatur struktur kartu secara rinci. | Menyeragamkan urutan informasi di setiap kartu (nama, cakupan, periode, harga) sehingga mudah dibandingkan tanpa membuka detail satu per satu. |
| **Penanganan Empty State (`UX-04`)** | Belum diatur secara spesifik. | Mengatur mikrokopi ramah pengguna (*tidak menyalahkan pengguna*), ilustrasi jelas, serta tombol `"Pilih kota lain"` dan `"Lihat Semua Promo"`. |
| **Verifikasi & Dokumentasi** | `README.md`, `CHANGELOG.md`, dan prototype dasar. | Dilengkapi `ACCEPTANCE-CRITERIA.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `UX-SPEC.md`, `AGENTS.md`, dan `SKILL.md` yang dapat ditelusuri ke setiap `UX-0x`. |

---

## 2. Dampak terhadap Hasil Usability Testing (Worksheet 13)

Berdasarkan pengujian terhadap **10 pengguna (U1–U10)** pada **4 tugas (T1–T4)**:
- **Alur membaca masa berlaku dan syarat (`T3`)** mencapai **100% completion rate** (rata-rata 16,9 detik, hanya 2 error) karena struktur syarat yang ringkas (3 poin) dan langsung terbaca.
- **Total completion rate** mencapai **87,5% (35/40 tugas berhasil)**.
- **Temuan perbaikan prioritas tinggi** yang muncul (keterlihatan tombol filter kota, ringkasan cakupan kota pada kartu luar promo hotel, dan kejelasan *empty state* Padang) dapat langsung dipetakan kembali ke aturan di `UX-SPEC.md`, `DESIGN-SYSTEM.md`, dan `ACCEPTANCE-CRITERIA.md` untuk iterasi desain berikutnya.
