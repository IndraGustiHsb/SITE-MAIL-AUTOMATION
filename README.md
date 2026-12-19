# SITE MAIL AUTOMATION

Dashboard awal untuk mengelola distribusi laporan email per site.

## Status saat ini
- Frontend dashboard statis untuk GitHub Pages.
- Upload Excel (.xlsx/.xls/.csv), membaca sheet pertama.
- Kolom wajib: `SITE_ID` dan `EMAIL_TO`; `SUBJECT` opsional.
- Upload beberapa file laporan; pencocokan lampiran berdasarkan SITE_ID pada nama file.
- Pencarian, pilih site, ringkasan kesiapan, dan preview daftar email.
- **Pengiriman email belum aktif.** Tombol preview tidak mengirim email.

## Menjalankan GitHub Pages
1. Buka Settings > Pages.
2. Pada Build and deployment, pilih Deploy from a branch.
3. Pilih branch `main` dan folder `/ (root)), lalu Save.
4. Tunggu deployment selesai. URL umumnya `https://indragustihsb.github.io/SITE-MAIL-AUTOMATION/`.

## Rencana integrasi pengiriman Outlook 365
Pengiriman aktual harus dilakukan dari backend, bukan browser/GitHub Pages:
- Microsoft Entra ID OAuth dan Microsoft Graph `Mail.Send`.
- Backend serverless (mis. Vercel) untuk autentikasi, validasi, antrean dan pengiriman.
- Database/storage privat untuk daftar site, file laporan, status, dan audit.
- Satu email terpisah per site dengan penerima dan lampiran yang cocok.
- Retry, pembatasan laju, idempotensi, serta log sukses/gagal.

Jangan pernah menyimpan Microsoft client secret, refresh token, atau Supabase service-role key di repository publik atau kode frontend.

## Format data Excel
| SITE_ID | EMAIL_TO | SUBJECT |
|---|---|---|
| SITE001 | site001@example.com | Laporan performansi SITE001 |

Nama lampiran sebaiknya memuat SITE_ID, contoh `SITE001.pdf`.
