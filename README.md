# 🌸 Online Wedding Invitation App

## Stack
- **Frontend**: HTML/CSS/JS (Vanilla, Mobile-First)
- **Backend**: Node.js + Express + SQLite (`better-sqlite3`)
- **WhatsApp API**: Fonnte (swappable via `.env`)
- **Infrastructure**: Docker + Docker Compose + Nginx

---

## 🖥️ Menjalankan di Mac Sonoma (Local Development)

### Prasyarat

1. **Install Docker Desktop** (gratis untuk personal use):
   ```bash
   # Buka browser, download dari:
   # https://www.docker.com/products/docker-desktop/
   
   # Atau via Homebrew:
   brew install --cask docker
   ```
   Setelah install, buka aplikasi **Docker Desktop** dari Launchpad dan tunggu hingga ikon Docker di menu bar berwarna putih (artinya siap).

2. **Verifikasi Docker berjalan:**
   ```bash
   docker --version
   # Output: Docker version 26.x.x, ...
   
   docker compose version
   # Output: Docker Compose version v2.x.x
   ```

---

### Langkah 1 — Setup Environment Variables

```bash
# Masuk ke folder proyek
cd ~/Desktop/Cicilanpro/wedding-invitation

# Salin file contoh environment
cp backend/.env.example backend/.env
```

Isi file `.env` (opsional di tahap ini, bisa diisi belakangan):
```bash
# Buka dengan text editor bawaan macOS
open -e backend/.env
```

---

### Langkah 2 — Build & Jalankan

```bash
# Dari dalam folder wedding-invitation:
docker compose up --build
```

Tunggu beberapa menit saat pertama kali (proses download image & install dependencies). Saat berhasil, terminal akan menampilkan:
```
backend-1   | Backend server running on port 3001
```

---

### Langkah 3 — Buka di Browser

| Service  | URL                                  |
|----------|--------------------------------------|
| 🌸 Frontend (Undangan) | http://localhost:8080          |
| 🔧 API Health Check    | http://localhost:3001/api/health|

---

### Menghentikan Aplikasi

```bash
# Ctrl+C di terminal untuk stop, atau:
docker compose down
```

---

### Tips Troubleshooting Mac

| Masalah | Solusi |
|---------|--------|
| `port is already allocated` | Ganti port di `docker-compose.yml`, atau hentikan proses lain di port 8080 |
| Docker icon abu-abu/loading | Buka Docker Desktop dari Launchpad, tunggu start |
| `permission denied` saat build | Pastikan Docker Desktop sudah running sebelum menjalankan perintah |
| Backend tidak connect ke DB | Hapus folder `backend/data/`, lalu `docker compose up --build` ulang |

---

## 🚀 Production (VPS Ubuntu)

```bash
# 1. SSH ke VPS
ssh user@your-vps-ip

# 2. Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker

# 3. Clone repo
git clone <repo-url> && cd wedding-invitation

# 4. Setup env
cp backend/.env.example backend/.env && nano backend/.env

# 5. Deploy production (port 80, auto-restart)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build

# 6. Cek status
docker compose ps
docker compose logs -f
```

---

## 🗃️ Backup Database

```bash
# Backup SQLite tanpa menghentikan container
docker compose exec backend cp /data/db.sqlite /data/backup_$(date +%Y%m%d).sqlite
```

---

## 📁 Struktur Folder

```
wedding-invitation/
├── frontend/          ← Halaman undangan tamu (HTML/CSS/JS)
│   ├── index.html
│   ├── css/style.css
│   ├── js/main.js
│   └── Dockerfile
├── backend/           ← API Server (Node.js/Express/SQLite)
│   ├── server.js
│   ├── db.js
│   ├── routes/
│   │   ├── rsvp.js
│   │   ├── wishes.js
│   │   ├── guests.js
│   │   ├── settings.js
│   │   └── whatsapp.js
│   ├── data/          ← db.sqlite disimpan di sini (gitignored)
│   ├── .env.example
│   └── Dockerfile
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── docker-compose.prod.yml
└── README.md
```
