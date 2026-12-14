# SIMORA

Sistem pengelolaan acara dan presensi QR untuk organisasi mahasiswa Universitas Bakrie.
Next.js 16 App Router, React 19, TypeScript, PostgreSQL, sesi berbasis cookie.

- Produksi: https://simora-bakrie.vercel.app (region `sin1`)
- Peran: Admin, Pengurus, Pembina, Anggota
- Organisasi: BEM, SENAT, HMTIF, HMSIF, HMILKOM, HMM, HMPOL, HMTL, HMITP, HMTI

## Jalankan lokal

Butuh Node.js 22.13+ dan PostgreSQL 16+.

```bash
npm ci
cp .env.example .env.local   # isi DATABASE_URL dan APP_URL
npm run db:migrate           # buat 12 tabel
npm run db:admin             # buat akun Admin pertama
npm run dev
```

Hapus `ADMIN_PASSWORD` dari `.env.local` setelah akun dibuat. `npm run db:seed` mengisi 6 kegiatan contoh (opsional).

## Deploy

1. Import repo ke Vercel. Build `npm run build`, install `npm ci`, Node 22.x.
2. Tambah environment variable produksi: `DATABASE_URL`, `APP_URL`, `CRON_SECRET`.
3. Jalankan `db:migrate` dan `db:admin` dari komputer lokal yang menunjuk database cloud. Sekali saja, bukan saat build.

Gunakan connection string pooler mode transaksi (port 6543). Mode sesi dibatasi 15 koneksi dan menyebabkan 503 saat trafik naik.

`vercel.json` menjadwalkan pengingat H-1 setiap `0 1 * * *` (08:00 WIB).

## Peran

| Peran | Cakupan |
|---|---|
| Admin | Semua data, kelola akun semua peran, audit log |
| Pengurus | Kegiatan, QR absensi, koreksi kehadiran, proposal |
| Pembina | Menyetujui atau menolak proposal |
| Anggota | RSVP dan presensi mandiri |

Login memakai satu formulir; peran diambil dari akun, bukan dipilih pengguna.
Registrasi mandiri selalu menghasilkan Anggota.

## Struktur

```text
app/                          Halaman React dan CSS
app/api/[...path]/route.ts    Titik masuk API (runtime Node)
components/simora/            Komponen UI dan pemindai QR
server/service.ts             Validasi, otorisasi, transaksi, routing
server/security.ts            Hash scrypt, token sesi
server/db.ts                  Pool PostgreSQL
lib/simora/attendance.ts      Aturan tiket QR
database/001_schema.sql       Skema 12 tabel (idempoten)
scripts/                      Migrasi, pembuatan Admin, seed
tests/backend.test.mjs        Pengujian integrasi
```

## API

Semua mutasi wajib `Content-Type: application/json` dan `Origin` yang cocok dengan `APP_URL`. Selain login/register/cron, wajib cookie sesi.

| Endpoint | Metode | Akses |
|---|---|---|
| `auth/register` | POST | Publik; selalu Anggota |
| `auth/login` | POST | Publik |
| `auth/logout` | POST | Hapus sesi |
| `auth/me` · `auth/profile` · `auth/password` | GET · PATCH · PATCH | Akun sendiri |
| `state` | GET | Data sesuai peran |
| `users` · `users/:id` | POST · PATCH/DELETE | Admin; semua peran |
| `events` · `events/:id` | POST · PATCH | Admin, Pengurus |
| `events/:id/qr` | POST / DELETE | Admin, Pengurus |
| `events/:id/checkin` | POST | Anggota |
| `events/:id/attendance/:userId` | PATCH | Admin, Pengurus |
| `events/:id/register` | POST / DELETE | Anggota (RSVP) |
| `proposals` | POST | Admin, Pengurus |
| `proposals/:id` | DELETE | Pembuat atau Admin |
| `proposals/:id/decide` | POST | Pembina, Admin |
| `proposals/:id/file` | POST / GET | Lampir: pembuat atau Admin |
| `notifications/read` | POST | Akun sendiri |
| `audit` | GET | Admin |
| `cron/reminder` | GET / POST | Kunci `CRON_SECRET` |

## Keamanan

Kata sandi di-hash dengan scrypt dan salt acak per akun. Cookie membawa token 256 bit; database hanya menyimpan SHA-256-nya. Masa berlaku sesi 8 jam, `HttpOnly`, `SameSite=Lax`, `Secure` di produksi.

Kueri memakai parameter. Otorisasi diperiksa di server, bukan dengan menyembunyikan tombol. Pembatasan laju disimpan di database: login 15/15 menit per akun dan 40/15 menit per IP, registrasi 5/15 menit per akun, presensi 15/menit.

Presensi memakai transaksi, `SELECT … FOR UPDATE` pada kegiatan, dan kunci primer gabungan `attendance(event_id, user_id)`, sehingga absensi ganda tidak mungkin terjadi meski permintaan datang bersamaan.

Kesalahan tak dikenal dibalas pesan generik 503; detailnya hanya masuk log server. Tidak ada `NEXT_PUBLIC_` untuk rahasia apa pun.

## Batas implementasi

Belum ada verifikasi email, lupa kata sandi, MFA, atau pengiriman email sungguhan (`mail_log` hanya mencatat niat kirim). QR masih dapat difoto dan dibagikan selama masa berlakunya. Katalog organisasi bersifat statis, belum ada pemisahan data antar organisasi.

## Pengujian

```bash
npm test          # 17 pengujian integrasi
npm run typecheck
npm run build
```

Pengujian memakai PGlite terisolasi; tidak menyentuh database produksi. Hasil terakhir ada di [TEST-RESULTS.md](TEST-RESULTS.md).
