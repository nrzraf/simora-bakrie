# Database

Jalankan `npm run db:migrate`, atau eksekusi `001_schema.sql` lewat konsol SQL penyedia dengan akun tepercaya.

Skema bersifat idempoten (`IF NOT EXISTS`), aman dijalankan berulang. Untuk perubahan kolom di masa depan, tetap perlu `ALTER TABLE` tersendiri.

## Tabel

| Tabel | Isi |
|---|---|
| `users` | Akun, peran, organisasi, NIM, telepon, status |
| `sessions` | Sesi aktif; hanya hash token yang disimpan |
| `events` | Kegiatan dan statusnya |
| `qr_sessions` | Sesi QR per kegiatan |
| `registrations` | RSVP peserta |
| `attendance` | Kehadiran, satu baris per peserta per kegiatan |
| `proposals` | Pengajuan proposal kegiatan |
| `proposal_files` | Lampiran berkas (base64, maks 4 MB) |
| `notifications` | Notifikasi per akun |
| `mail_log` | Catatan rencana pengiriman email |
| `rate_limits` | Penghitung pembatasan laju |
| `audit_logs` | Jejak tindakan pengguna |

## Relasi

- `users` → `sessions`: satu akun, banyak sesi.
- `events` → `qr_sessions`: satu sesi QR aktif per kegiatan.
- `events` + `users` → `attendance`: kunci primer gabungan, mencegah absensi ganda.
- `proposals` → `proposal_files`: satu proposal, satu lampiran.
- `users` → `audit_logs`: pelaku tindakan.

## Perawatan

Bersihkan data kedaluwarsa secara berkala:

```sql
DELETE FROM sessions    WHERE expires_at < CURRENT_TIMESTAMP;
DELETE FROM rate_limits WHERE expires_at < CURRENT_TIMESTAMP;
```

Cadangkan lewat penyedia. Jangan menjalankan `DROP TABLE` pada database berisi data pengguna.
