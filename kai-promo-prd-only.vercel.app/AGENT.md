# AGENT.md

Panduan untuk coding agent yang mengerjakan repo ini.

## Konteks proyek
Prototype web untuk **fitur Promo pada Access by KAI**. Sumber kebenaran produk ada di `README.md` (PRD). Jangan menambah fitur di luar PRD.

## Urutan kerja
1. Baca `README.md` (PRD), terutama bagian 6 (UX Requirements), 7 (Prioritas), dan 8 (Success Criteria).
2. Baca `skills/ux-promo-requirements/SKILL.md` sebelum merancang atau menulis UI.
3. Kerjakan UX-01 → UX-05 sesuai urutan prioritas.
4. Setelah selesai, cek hasil terhadap SC-01 sampai SC-05 dan catat di `CHANGELOG.md`.

## Aturan
- Ruang lingkup hanya: membuka Promo, filter kota, memahami hasil filter, info lokasi/cakupan promo, menentukan promo.
- Di luar ruang lingkup: pembayaran, pemesanan tiket, akun, kebijakan promo.
- Semua teks antarmuka berbahasa Indonesia, singkat, dan jelas.
- Data promo pada prototype adalah data contoh (mock) dan harus diberi tanda jelas sebagai contoh.
- Jangan mengklaim hasil pengujian pengguna; success criteria baru indikator awal.
- Kode ditaruh di `apps/web`, jadi satu halaman yang bisa di-deploy dan dibuka di ponsel (layout mobile-first).

## Definisi selesai
- Setiap UX-0x punya wujud yang terlihat di UI.
- Checklist di SKILL.md terpenuhi.
- `CHANGELOG.md` diperbarui.
