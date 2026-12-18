# Change Log

Semua perubahan penting pada proyek ini dicatat di sini. Format mengikuti [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Rencana
- Ganti persona acuan dengan persona hasil wawancara pengguna (U1 sampai U5).
- Jalankan evals skill pada beberapa model dan perbaiki SKILL.md dari hasilnya.
- Validasi target UXR melalui usability test pada prototipe.

## [1.4.0] - 2026-12-18

### Ditambahkan
- Chat dengan toko, kurir, dan CS (FR5, UXR5): balasan cepat, status Terkirim dan Dibaca, tombol telepon, dan balasan simulasi.
- Pesan masuk memunculkan notifikasi di atas layar, angka merah di tab Bantuan, dan angka di tombol Toko, Kurir, serta Chat CS.
- Pengaturan notifikasi Pesan dari toko, kurir, dan CS di Akun. Mode demo punya tombol untuk mensimulasikan pesan masuk.

### Asumsi
- Isi chat dan balasan hanya contoh. Pada produk nyata, chat butuh server. PRD belum menyebut chat, perlu dikonfirmasi.

## [1.3.0] - 2026-12-18

### Ditambahkan
- Beranda lebih penuh: sapaan alamat, kategori, promo contoh, produk sering dibeli dalam kartu, dan Cara pesan antar (UN1, FR1).
- Kartu produk dengan ikon di Beranda dan Belanja, 6 produk baru, dan tata letak lebih lebar di tablet dan desktop.
- Pembayaran: bayar di tempat (tunai), kode voucher, penunjuk langkah, batas waktu bayar, petunjuk bayar, tombol Salin nomor, dan pesan berhasil di Pelacakan (FR8, UXR8).
- Tombol Aa di header untuk teks lebih besar.

### Asumsi
- Bayar di tempat dan voucher belum ada di PRD, perlu dikonfirmasi lalu dimasukkan ke FR8. Promo dan voucher bersifat contoh.

## [1.2.0] - 2026-12-18

### Ditambahkan
- Pilihan metode pembayaran di halaman Pembayaran: dompet digital (pilih penyedia), transfer virtual account (pilih bank), dan QRIS, semuanya simulasi (FR8, UXR8). Metode tersimpan dan tampil di bukti transaksi.
- Bilah bayar yang selalu terlihat di bawah layar dengan total harga (UXR8).
- Pengaturan Teks lebih besar di Akun, tautan Lewati ke isi halaman, dan fokus keyboard dikembalikan setelah pilihan diubah.
- Penanda huruf berwarna pada daftar produk agar mudah dipindai.

### Diubah
- Perkiraan tiba di Pelacakan ditampilkan sebagai teks terbesar (FR2, UXR1, UXR2).

### Asumsi
- Virtual account dan QRIS memperluas FR8 yang semula hanya dompet digital. PRD belum diubah, perlu dikonfirmasi.

## [1.1.0] - 2026-11-22

### Ditambahkan
- UX Skill lengkap di `skills/klik-indomaret-ux/`: `SKILL.md`, tiga berkas referensi (ux-writing, states-and-flows, test-cases), dan `evals/evals.json`.
- `AGENT.md`: panduan proyek untuk agen AI.
- Prototipe web alur Pesan Antar di folder `web/` yang dibuat mengikuti skill.
- Workflow `.github/workflows/pages.yml` untuk deployment ke GitHub Pages.
- Bagian 13 sampai 15 pada PRD (prototipe, UX Skill, struktur repositori).

### Diubah
- PRD dipindahkan dari `PRD.md` menjadi `README.md`. Salinan untuk skill ada di `skills/klik-indomaret-ux/references/PRD.md`.

## [1.0.0] - 2026-11-22

### Ditambahkan
- PRD awal perancangan ulang alur Pesan Antar Klik Indomaret.
- 8 User Need (UN1-UN8), 8 Functional Requirement (FR1-FR8), 8 UX Requirement (UXR1-UXR8).
- 8 User Story (US1-US8) beserta kriteria penerimaan.
- Ringkasan User Journey, Moment of Truth, dan struktur informasi.

### Sumber
- Worksheet 7 (User Journey) dan Worksheet 8 (UX Requirements).
- Ulasan Google Play Store Klik Indomaret, Juli sampai September 2026.
