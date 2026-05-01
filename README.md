<div align="center">
  <h1>🌸 Digital Wedding Invitation Platform 💍</h1>
  <p><em>Sistem Undangan Pernikahan Digital Modern, Responsif, dan Siap Produksi</em></p>
  
  [![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
  [![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
  [![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://sqlite.org/)
  [![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com/)
  [![Fonnte API](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://fonnte.com)
</div>

---

Platform undangan digital mandiri yang dirancang untuk memberikan pengalaman terbaik bagi pengantin dan para tamu. Dilengkapi dengan **Panel Admin Interaktif**, **Sistem Manajemen Media Dinamis**, dan integrasi otomatis dengan **WhatsApp Blast**.

## ✨ Sorotan Fitur (Key Features)

### 🎨 Untuk Tamu (Frontend)
- **Desain Premium:** Antarmuka elegan dengan animasi *scroll-triggered* dan transisi halus.
- **Buku Tamu Interaktif:** Tinggalkan pesan dan doa yang langsung tampil secara *real-time* dengan sistem avatar.
- **Efek Visual:** Dilengkapi dengan *falling petals* (kelopak bunga berguguran) dan layar pemuatan kustom.
- **Responsif:** Tampil sempurna di perangkat *Mobile*, *Tablet*, maupun *Desktop*.

### ⚙️ Untuk Pengantin (Admin Panel)
- **Dashboard Statistik:** Pantau jumlah kehadiran, RSVP masuk, dan status pengiriman pesan secara instan.
- **Manajemen Tamu Cerdas:** Kelola tamu manual atau *import* otomatis via CSV.
- **WhatsApp Blast (Fonnte API):** Kirim undangan digital secara massal ke semua tamu hanya dengan satu klik! Token API dapat diatur langsung di UI.
- **Keamanan Anti-Spam:** Form RSVP dilindungi sistem verifikasi Nomor Handphone yang wajib terdaftar di buku tamu.
- **Media Manager Terpusat:** Ganti foto *Hero Background*, Galeri, foto mempelai, hingga QRIS langsung dari panel admin tanpa menyentuh kode program. Semua perubahan langsung sinkron!
- **Live Log:** Lacak aktivitas *server* dan pesan WhatsApp secara transparan.

## 🛠️ Stack Teknologi
- **Frontend:** HTML5, CSS3 (Vanilla), Vanilla JavaScript.
- **Backend:** Node.js, Express.js.
- **Database:** SQLite (`better-sqlite3`).
- **File Upload:** Multer.
- **Infrastruktur & Jaringan:** Docker, Docker Compose, Nginx (Reverse Proxy).
- **API External:** Fonnte (WhatsApp API).

---

## 🚀 Panduan Instalasi (Local Development)

### Prasyarat
Pastikan Anda sudah menginstal **Docker** dan **Docker Compose** di perangkat Anda (Mac/Windows/Linux).

### Langkah 1 — Kloning & Persiapan
```bash
# Masuk ke direktori proyek
cd wedding-invitation

# Buat file environment dari template
cp backend/.env.example backend/.env
```
Anda dapat mengedit `backend/.env` untuk menyesuaikan port atau password admin:
```env
NODE_ENV=development
PORT=3001
ALLOWED_ORIGIN=http://localhost:8080
ADMIN_PASSWORD=wedding2026
```

### Langkah 2 — Build & Jalankan Container
```bash
docker compose up -d --build
```

### Langkah 3 — Akses Aplikasi
| Layanan | URL Akses |
|---------|-----------|
| **Halaman Undangan Tamu** | [http://localhost:8080](http://localhost:8080) |
| **Panel Admin** | [http://localhost:8080/admin/](http://localhost:8080/admin/) |
| **API Health Check** | [http://localhost:3001/api/health](http://localhost:3001/api/health) |

*Catatan: Password login panel admin default adalah `wedding2026` (sesuai file `.env`).*

---

## ⚙️ Panduan Penggunaan Panel Admin
1. **Mengatur Informasi Dasar:** Buka menu **Pengaturan** untuk mengganti nama mempelai, tanggal acara, dan detail rekening.
2. **Mengganti Foto:** Buka menu **Media**, pilih foto untuk Galeri atau Background, lalu tekan tombol "Simpan Media". Tampilan undangan tamu akan otomatis terbarui!
3. **Mengatur WhatsApp Blast:**
   - Dapatkan token API gratis dari [fonnte.com](https://fonnte.com).
   - Masukkan token tersebut di menu **WhatsApp** pada panel admin.
   - Coba fungsionalitas dengan menekan "Test ke Nomor Saya".
4. **Keamanan RSVP:** Untuk mencegah spam, form RSVP & Ucapan di halaman undangan tamu *mewajibkan* pengisian Nomor Handphone. Nomor tersebut **harus terdaftar** di menu Manajemen Tamu agar ucapan dapat diterima sistem.

---

## 🛠️ Troubleshooting (Pemecahan Masalah)
1. **Halaman `/admin/` malah menampilkan Undangan Tamu?**
   Ini disebabkan oleh *DNS Caching* Nginx saat container di-*rebuild*. Solusinya, restart container Nginx:
   ```bash
   docker compose restart nginx
   ```
2. **Pesan WhatsApp gagal terkirim (undefined error)?**
   Pastikan Anda sudah memasukkan Token Fonnte yang valid di menu WhatsApp Admin. Token yang kedaluwarsa (expired) atau invalid akan langsung menampilkan pesan error dari penyedia layanan.
3. **Database atau Foto tidak tersimpan saat container dimatikan?**
   Jangan khawatir, aplikasi ini sudah menggunakan *Docker Volumes* (`/backend/data`). Semua konfigurasi, database SQLite, dan file foto unggahan Anda aman meskipun container dimatikan atau di-rebuild.

---

## 🚀 Deployment ke Production (Server VPS)
Proyek ini siap di-deploy ke VPS Ubuntu/Debian.

1. Hubungkan VPS Anda via SSH.
2. Kloning repositori ini dan masuk ke folder proyek.
3. Edit `backend/.env`, ubah `ALLOWED_ORIGIN` menjadi domain Anda (misal: `https://undangan.com`).
4. Jalankan perintah produksi:
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
   ```
5. *(Sangat Disarankan)* Konfigurasi sertifikat SSL/HTTPS di Cloudflare atau langsung di Nginx agar akses form RSVP lebih aman.
