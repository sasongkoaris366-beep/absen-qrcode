# Aplikasi Absensi Online Peserta Didik Berbasis Web dengan QR Code

Aplikasi absensi online modern untuk peserta didik dengan fitur scan QR Code, dibangun menggunakan Next.js 16, TypeScript, Prisma, dan shadcn/ui.

## 📋 Fitur Utama

### 1. **Dashboard Admin**
- Ringkasan kehadiran hari ini (Hadir, Sakit, Izin, Alpa, Terlambat)
- Statistik visual dengan kartu informatif
- Tingkat kehadiran real-time

### 2. **Manajemen Siswa & QR Code**
- ✅ CRUD data siswa lengkap
- 🎫 Generate QR Code otomatis berdasarkan NIS
- 📥 Impor data siswa dari Excel dengan template
- 📥 Download template Excel
- 🎨 Tampilan QR Code yang menarik untuk dicetak

### 3. **Sistem Absensi dengan Scanner**
- 📷 Halaman kamera khusus untuk scan QR Code
- ⚱️ Deteksi otomatis dan cepat
- ⏰ Validasi otomatis berdasarkan jam masuk
- 📱 Responsive dan mobile-friendly

### 4. **Pengaturan Fleksibel**
- 🏫 Konfigurasi nama sekolah
- ⏰ Atur jam masuk
- ⏰ Atur batas jam terlambat
- 📊 Logika validasi otomatis:
  - ≤ Jam Masuk = **Hadir**
  - > Jam Masuk s/d Batas Terlambat = **Terlambat**
  - > Batas Terlambat = **Alpa**

### 5. **Rekapitulasi Bulanan**
- 📊 Tabel laporan absensi bulanan
- 📅 Filter berdasarkan bulan dan tahun
- 📥 Export ke **Excel** (.xlsx)
- 📥 Export ke **PDF**
- 📈 Ringkasan statistik per bulan

## 🛠️ Teknologi yang Digunakan

### Frontend
- **Next.js 16** - React framework dengan App Router
- **TypeScript 5** - Type-safe JavaScript
- **Tailwind CSS 4** - Utility-first CSS framework
- **shadcn/ui** - Komponen UI modern dengan Tailwind CSS
- **Lucide Icons** - Icon library modern

### Backend
- **Next.js API Routes** - RESTful API
- **Prisma ORM** - Database ORM modern
- **SQLite** - Database lokal (production-ready)

### Library Tambahan
- **html5-qrcode** - QR Code scanning
- **xlsx** - Excel import/export
- **jspdf** - PDF generation
- **sonner** - Toast notifications
- **react-qr-code** - QR Code generation

## 📦 Instalasi Lokal

### Prerequisites
- Node.js 18+ atau Bun
- Git

### Langkah-langkah Instalasi

1. **Clone repository**
   ```bash
   git clone <repository-url>
   cd my-project
   ```

2. **Install dependencies**
   ```bash
   bun install
   # atau
   npm install
   ```

3. **Setup database**
   ```bash
   bun run db:push
   # atau
   npx prisma db push
   ```

4. **Jalankan development server**
   ```bash
   bun run dev
   # atau
   npm run dev
   ```

5. **Buka browser**
   ```
   http://localhost:3000
   ```

## 🚀 Deployment ke Production

### 1. **Vercel** (Recommended - Gratis)

Vercel adalah platform hosting yang paling mudah untuk Next.js.

**Langkah-langkah:**
1. Push code ke GitHub/GitLab/Bitbucket
2. Login ke [Vercel](https://vercel.com)
3. Klik "New Project"
4. Import repository dari GitHub
5. Vercel akan otomatis mendeteksi Next.js
6. Configure environment variables:
   ```
   DATABASE_URL=file:./db/custom.db
   ```
7. Deploy! Vercel akan otomatis build dan deploy

**Catatan:** Vercel mendukung SQLite untuk development, tapi untuk production disarankan menggunakan PostgreSQL/MySQL.

### 2. **Netlify** (Gratis - Perlu Konfigurasi Tambahan)

Netlify mendukung Next.js dengan beberapa konfigurasi.

**Langkah-langkah:**
1. Build project:
   ```bash
   bun run build
   ```
2. Push code ke GitHub
3. Login ke [Netlify](https://netlify.com)
4. "Add new site" → "Import from Git"
5. Configure build settings:
   - Build command: `bun run build`
   - Publish directory: `.next`
6. Add environment variables di Netlify dashboard
7. Deploy

**Catatan:** Untuk SQLite di Netlify, perlu menggunakan Netlify Functions atau migrasi ke database eksternal (Supabase, PlanetScale).

### 3. **InfinityFree** (Gratis - PHP-based Hosting)

InfinityFree adalah hosting gratis berbasis PHP, jadi perlu beberapa penyesuaian:

**Langkah-langkah:**
1. Build project untuk production:
   ```bash
   bun run build
   ```
2. Export static files (ubah ke static export):
   - Edit `next.config.js`:
     ```js
     module.exports = {
       output: 'export',
       images: { unoptimized: true }
     }
     ```
3. Build ulang: `bun run build`
4. Upload folder `out/` ke InfinityFree via File Manager atau FTP
5. Untuk database dan API, perlu:
   - Menggunakan PHP backend terpisah
   - Atau migrasi ke Vercel/Netlify

**Rekomendasi:** Gunakan Vercel/Netlify untuk Next.js project karena lebih mudah dan sesuai dengan stack teknologi.

### 4. **Railway** (Gratis Trial)

Railway menyediakan database dan hosting dalam satu platform.

**Langkah-langkah:**
1. Login ke [Railway](https://railway.app)
2. "New Project" → "Deploy from GitHub repo"
3. Railway akan otomatis mendeteksi Next.js
4. Tambah database:
   - Click "+" → Add Database → PostgreSQL
5. Set environment variables:
   ```
   DATABASE_URL=postgresql://...
   ```
6. Deploy!

### 5. **Render** (Gratis Trial)

Render juga mendukung Next.js dengan database built-in.

**Langkah-langkah:**
1. Push code ke GitHub
2. Login ke [Render](https://render.com)
3. "New" → "Web Service"
4. Connect GitHub repository
5. Configure:
   - Build Command: `bun run build`
   - Start Command: `bun run start`
6. Add PostgreSQL database
7. Set `DATABASE_URL` di environment variables
8. Deploy!

## 📝 Panduan Penggunaan

### 1. Setup Awal

1. **Buka aplikasi** di `http://localhost:3000`
2. **Masuk ke menu Pengaturan**
3. **Konfigurasi:**
   - Nama Sekolah
   - Jam Masuk (default: 07:00)
   - Batas Jam Terlambat (default: 07:30)
4. **Simpan pengaturan**

### 2. Tambah Data Siswa

**Opsi 1: Manual Input**
1. Masuk ke menu "Data Siswa"
2. Klik "Tambah Siswa"
3. Isi data:
   - NIS (Nomor Induk Siswa)
   - Nama Lengkap
   - Kelas
   - Jenis Kelamin
4. Klik "Simpan"

**Opsi 2: Import dari Excel**
1. Download template Excel terlebih dahulu
2. Isi data siswa di template
3. Klik "Impor Excel"
4. Pilih file Excel yang sudah diisi
5. Data akan otomatis terimpor

### 3. Generate QR Code

1. Di menu "Data Siswa", cari siswa yang ingin dibuatkan QR Code
2. Klik ikon QR Code pada baris siswa
3. Preview QR Code akan muncul
4. Klik "Download QR" untuk download gambar
5. Cetak QR Code dan bagikan ke siswa

### 4. Melakukan Absensi dengan Scanner

1. Masuk ke menu "Scanner QR"
2. Klik "Mulai Scanner"
3. Berikan izin kamera jika diminta
4. Arahkan kamera ke QR Code siswa
5. Sistem akan otomatis:
   - Mendeteksi QR Code
   - Mencatat waktu masuk
   - Menentukan status (Hadir/Terlambat/Alpa)
   - Menampilkan notifikasi
6. Lanjutkan ke siswa berikutnya

### 5. Melihat Dashboard

1. Dashboard menampilkan:
   - Total siswa terdaftar
   - Jumlah hadir hari ini
   - Jumlah sakit, izin, alpa
   - Jumlah terlambat
   - Tingkat kehadiran (persentase)

### 6. Rekap Bulanan

1. Masuk ke menu "Rekap Absensi"
2. Pilih bulan dan tahun yang diinginkan
3. Tabel rekap akan muncul
4. Untuk export:
   - Klik "Export Excel" untuk file .xlsx
   - Klik "Export PDF" untuk file .pdf

## 🎨 Customization

### Mengubah Warna Utama

Edit `tailwind.config.ts` atau menggunakan CSS variables di shadcn/ui:

```css
:root {
  --primary: ...;
  --secondary: ...;
}
```

### Mengubah Logo

Ganti file logo di `public/logo.svg`

### Mengubah Default Pengaturan

Edit file API:
- `/src/app/api/pengaturan/route.ts`

## 🗄️ Database Schema

### Siswa
- id, nis (unique), nama, kelas, jenisKelamin, qrCodeUrl

### Absensi
- id, siswaId, tanggal, waktuMasuk, status, createdAt, updatedAt

### Pengaturan
- id, namaSekolah, jamMasuk, jamTerlambat

## 🔧 Troubleshooting

### Scanner tidak berfungsi
- Pastikan izin kamera diberikan
- Gunakan HTTPS di production (keamanan browser)
- Cek console untuk error messages

### Error database
- Jalankan `bun run db:push` lagi
- Pastikan `DATABASE_URL` di `.env` sudah benar

### Build error di Vercel
- Cek apakah semua dependencies terinstall
- Pastikan tidak ada environment variable yang terlewat

## 📄 License

MIT License - Bebas digunakan dan dimodifikasi.

## 👥 Support

Untuk pertanyaan dan bantuan, silakan:
- Buka issue di GitHub repository
- Hubungi tim support

## 🔄 Update & Maintenance

Untuk update dependencies:
```bash
bun update
# atau
npm update
```

Untuk backup database:
```bash
cp db/custom.db db/backup/custom-$(date +%Y%m%d).db
```

---

**Selamat menggunakan Aplikasi Absensi Online! 🎉**
