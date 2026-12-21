# 🤖 Website SGDRC: Sunan Gunung Djati Robotic Competition

Website resmi untuk **SGD-RC**, kompetisi robotika tingkat nasional yang diselenggarakan oleh Robotika UIN Sunan Gunung Djati Bandung. Website ini mengurus semuanya dari landing page lomba, pendaftaran peserta dan verifikasi pembayaran, sampai pengumuman pemenang dan sertifikat digital.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)

![Landing page](docs/home.png)

## 💡 Masalah & Solusi

Pendaftaran lomba yang dikelola lewat formulir dan chat membuat panitia kewalahan mengecek bukti transfer, data peserta, dan sertifikat satu per satu.
Website ini memusatkan semuanya: peserta mendaftar dan memantau status sendiri, sementara panitia memverifikasi, mengekspor data, dan menerbitkan sertifikat dari satu dashboard.

## ✨ Fitur

**Publik**
- Landing page: tentang lomba, kategori lomba, galeri dokumentasi, sponsor, kontak, countdown acara
- Halaman guidebook dan informasi lomba

**Peserta**
- Registrasi dengan **verifikasi email**, login, lupa & reset password
- Formulir pendaftaran lomba + unggah bukti pembayaran
- Dashboard status pendaftaran, invoice / bukti pendaftaran (PDF), dan unduh sertifikat

**Admin / Panitia**
- Dashboard ringkasan pendaftaran
- Verifikasi pembayaran peserta, edit data peserta, refund
- Kelola informasi website (konten, sponsor, guidebook, pengaturan sertifikat)
- Penetapan pemenang & ekspor data peserta ke Excel

## 🛠️ Tech Stack

| Bagian | Teknologi |
|---|---|
| Framework | Next.js 16 (App Router, API Routes), React 19 |
| UI | Tailwind CSS, lucide-react |
| Database | MySQL (`mysql2`) |
| Auth | JWT + bcryptjs, verifikasi email via Nodemailer (Gmail) |
| Dokumen | jsPDF + html2canvas (invoice & sertifikat), xlsx (ekspor Excel) |

## 🚀 Menjalankan Secara Lokal

**Prasyarat:** Node.js 20+, MySQL / MariaDB (XAMPP, Laragon, dll).

```bash
npm install
cp .env.example .env.local     # lalu isi nilainya
```

Impor database (gunakan `utf8mb4` agar karakter seperti “ ” tidak rusak):

```bash
mysql -u root -e "CREATE DATABASE db_sgdrc CHARACTER SET utf8mb4"
mysql -u root --default-character-set=utf8mb4 db_sgdrc < database/db_sgdrc.sql
```

Jalankan:

```bash
npm run dev        # http://localhost:3000
```

**Akun admin demo:** `admin@example.com` / `admin123`

### Variabel environment

| Nama | Keterangan |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Koneksi MySQL |
| `JWT_SECRET` | Secret untuk token login (wajib) |
| `EMAIL_USER`, `EMAIL_PASS` | Akun Gmail pengirim email verifikasi ([App Password](https://support.google.com/accounts/answer/185833)) |

> **Catatan:** file tanda tangan dan stempel (`public/aset/legal/`) serta berkas unggahan peserta (`public/uploads/`) sengaja tidak disertakan di repositori publik. Tambahkan file Anda sendiri dan atur path-nya lewat menu Informasi di dashboard admin.

## 📁 Struktur

```
src/
├── app/
│   ├── (routing)/      # halaman publik, peserta, dan admin
│   └── api/            # REST API: auth, peserta, admin, lomba, sponsor, ...
├── components/         # landingpage/, peserta/, admin/
├── hooks/
└── lib/                # db, auth (JWT), email, PDF, format helper
database/db_sgdrc.sql   # skema + data awal
```

## 👤 Author

**Syafiq Albari** · [GitHub](https://github.com/disyyy) · [LinkedIn](https://www.linkedin.com/in/syafiqalbariii99/)
