<div align="center">
  <h1>🚀 Panduan Menjalankan Aplikasi (How to Run)</h1>
  <p><em>Panduan komprehensif menginstal dan menjalankan platform undangan digital menggunakan arsitektur Docker.</em></p>

  [![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-1-menjalankan-di-windows-docker-desktop)
  [![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)](#-2-menjalankan-di-mac-sonoma-apple-silicon--intel)
  [![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](#-3-menjalankan-deploy-di-vps-ubuntu-production)
</div>

---

Aplikasi Undangan Digital ini dibangun menggunakan arsitektur *container* berbasis **Docker 🐳**. Artinya, Anda dapat menjalankan aplikasi ini di sistem operasi apa pun dengan cara yang seragam dan tanpa perlu repot menginstal dependensi (seperti Node.js) satu per satu.

Pilih sistem operasi yang Anda gunakan dari daftar di bawah ini:

---

## 🪟 1. Menjalankan di Windows (Docker Desktop)

### 📋 Persiapan (Prerequisites):
1. **⚙️ Aktifkan WSL 2:** Pastikan fitur **Windows Subsystem for Linux** sudah aktif.
2. **🐳 Instal Docker:** Unduh dan instal [Docker Desktop untuk Windows](https://docs.docker.com/desktop/install/windows-install/).
3. **🟢 Jalankan Docker:** Buka aplikasi Docker Desktop dan pastikan statusnya *Running* (ikon paus hijau di pojok kanan bawah).
4. **🧑‍💻 Git:** Pastikan Anda sudah menginstal [Git for Windows](https://git-scm.com/download/win).

### 🛠️ Langkah Eksekusi:

1. Buka aplikasi **Terminal** atau **Git Bash**.
2. Kloning repositori ini (atau *extract* file zip proyek ke sebuah folder):
   ```bash
   git clone <URL_REPOSITORI_ANDA> wedding-invitation
   cd wedding-invitation
   ```
3. Salin konfigurasi environment:
   ```cmd
   copy backend\.env.example backend\.env
   ```
4. Jalankan aplikasi menggunakan **Docker Compose**:
   ```bash
   docker compose up -d --build
   ```
5. Tunggu proses instalasi selesai. Akses aplikasi melalui browser:
   - 🌸 **Undangan Tamu:** [http://localhost:8080](http://localhost:8080)
   - ⚙️ **Panel Admin:** [http://localhost:8080/admin/](http://localhost:8080/admin/)

---

## 🍏 2. Menjalankan di Mac Sonoma (Apple Silicon / Intel)

### 📋 Persiapan (Prerequisites):
1. **🐳 Instal Docker:** Unduh dan instal [Docker Desktop untuk Mac](https://docs.docker.com/desktop/install/mac-install/). *(Pilih versi Apple Silicon untuk Mac seri M, atau Intel untuk Mac seri lama).*
2. **🟢 Jalankan Docker:** Buka aplikasi Docker Desktop dari Launchpad dan tunggu hingga ikon Docker di menu bar atas berhenti berkedip (menandakan *Engine is running*).

### 🛠️ Langkah Eksekusi:

1. Buka aplikasi **Terminal** bawaan Mac atau **iTerm2**.
2. Pindah ke direktori tempat Anda menyimpan proyek ini:
   ```bash
   cd ~/Documents/wedding-invitation
   ```
3. Salin konfigurasi environment:
   ```bash
   cp backend/.env.example backend/.env
   ```
4. Build dan jalankan container:
   ```bash
   docker compose up -d --build
   ```
5. Akses aplikasi melalui browser:
   - 🌸 **Undangan Tamu:** [http://localhost:8080](http://localhost:8080)
   - ⚙️ **Panel Admin:** [http://localhost:8080/admin/](http://localhost:8080/admin/)

---

## ☁️ 3. Menjalankan (Deploy) di VPS Ubuntu (Production)

### 📋 Persiapan Server (Prerequisites):
1. Buka koneksi SSH ke server VPS Anda.
   ```bash
   ssh root@ip_vps_anda
   ```
2. Update *package list* dan instal **Docker** serta **Docker Compose**:
   ```bash
   sudo apt update && sudo apt upgrade -y
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER
   ```
3. *(Opsional)* Jika tidak menggunakan akun `root`, jalankan `newgrp docker` agar perintah docker dapat dijalankan tanpa `sudo`.

### 🛠️ Langkah Eksekusi (Deploy):

1. Kloning repositori ke VPS:
   ```bash
   git clone <URL_REPOSITORI_ANDA> wedding-invitation
   cd wedding-invitation
   ```
2. Salin dan edit file konfigurasi (⚠️ **Penting:** Ubah `ALLOWED_ORIGIN` jika menggunakan Domain):
   ```bash
   cp backend/.env.example backend/.env
   nano backend/.env
   ```
   *Contoh isi file `.env` untuk Production:*
   ```ini
   NODE_ENV=production
   ALLOWED_ORIGIN=https://undangan.domainanda.com
   ADMIN_PASSWORD=password_rahasia_anda_yang_kuat
   ```
3. Jalankan aplikasi menggunakan konfigurasi **Production** (ini akan mengikat port 80 secara langsung):
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
   ```
4. Pastikan semua container berjalan lancar:
   ```bash
   docker compose ps
   ```
5. Aplikasi kini bisa diakses menggunakan IP VPS Anda (atau domain jika DNS sudah diarahkan ke IP tersebut).

---

## 💡 Tips Troubleshooting Universal

| 🛑 Masalah / Gejala | ✅ Solusi (Jalankan di Terminal) |
|:---|:---|
| **Aplikasi ingin dimatikan (Stop)** | `docker compose down` (Dijalankan dari dalam folder proyek) |
| **Fitur gagal (Cek log Backend)** | `docker compose logs -f backend` |
| **Halaman `/admin/` menyasar ke halaman undangan tamu (Cache Nginx)** | `docker compose restart nginx` (Sering terjadi jika container baru di-rebuild) |
| **Port Conflict / Error Bind** | Matikan aplikasi lain yang berjalan di port 80/8080, atau ubah port di `docker-compose.yml` |

<div align="center">
  <br/>
  <p>Dibuat dengan ❤️ untuk sistem manajemen pernikahan yang praktis.</p>
</div>
