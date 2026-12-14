# Hasil pengujian — 14 Desember 2026

- `npm test`: 17 lulus, 0 gagal.
- `npx tsc --noEmit`: lulus.
- `npm run build`: lulus. Route `/`, `/login`, `/api/[...path]`.
- `npm audit --omit=dev`: 0 kerentanan.

Pengujian menjalankan handler API dengan cookie sesi terpisah di atas PGlite. Gambar QR PNG dibuat dan dibaca kembali oleh jsQR, lalu hasilnya dikirim ke handler check-in.

## Cakupan

1. Akses tanpa sesi dan mutasi dari origin asing ditolak.
2. Registrasi selalu menghasilkan Anggota; surel duplikat ditolak.
3. Login memverifikasi kata sandi; peran diambil dari akun.
4. Hanya Admin yang dapat membuat akun dan menghapusnya.
5. Validasi tanggal kegiatan dan pembatasan penerbit QR.
6. Anggota tidak menerima token QR atau data akun lain.
7. Pemindaian PNG mencatat kehadiran yang terlihat oleh sesi Admin.
8. Absensi ganda dan permintaan bersamaan tidak membuat catatan duplikat.
9. Koreksi manual, QR yang diganti, dicabut, kedaluwarsa, dan kegiatan salah.
10. Perubahan peran mencabut sesi; logout menghapus sesi di server.
11. Pembatasan laju tersimpan di database.

## Diuji manual pada produksi

Login 10 kali berturut-turut, empat peran, registrasi anggota, cron GET/POST, unggah dan unduh berkas proposal, serta 10 halaman tanpa luapan horizontal pada 1440 px dan 390 px.

## Belum diverifikasi

Pemindaian kamera pada perangkat fisik, pengiriman email sungguhan, pengujian beban, dan pengujian end-to-end peramban otomatis.
