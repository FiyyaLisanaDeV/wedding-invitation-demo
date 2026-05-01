# 📝 Changelog: Digital Wedding Invitation

Dokumen ini mencatat seluruh riwayat pengembangan, fitur baru, dan perbaikan *bug* yang telah dilakukan sejak awal proyek ini dibangun.

---

## [v1.0.0] - Siap Rilis (Production-Ready)
*Rilis stabil pertama dengan seluruh fitur inti yang telah disempurnakan dan diuji.*

### ✨ Fitur Baru & Penyempurnaan (Finalisasi)
- **Anti-Spam Guestbook:** Menambahkan kolom wajib "Nomor WhatsApp" pada form RSVP/Ucapan di *landing page*. Sistem kini memverifikasi apakah nomor tersebut ada di tabel Tamu sebelum menerima ucapan (Verifikasi Ketat).
- **Pengaturan Token Fonnte:** Menambahkan form *Fonnte API Token* di panel admin (Menu WhatsApp) yang disimpan aman ke database, menggantikan penggunaan *environment variable*.
- **Admin UI Fix:** Memperbaiki bug tata letak (layout) CSS pada tombol radio di panel admin.
- **Foreign Key Fix:** Memperbaiki *bug Error 500* saat menghapus tamu. Sistem kini menghapus *WhatsApp logs* terkait secara otomatis sebelum menghapus data tamu.

---

## [v0.9.0] - Media Manager & Dynamic Frontend
*Implementasi sistem manajemen aset gambar (media) secara dinamis.*

### ✨ Fitur Baru
- **Media Manager (Admin):** Menambahkan menu "Media" di panel admin dengan fitur *batch upload* dan pratinjau foto secara lokal.
- **Backend Media Route:** Membangun *endpoint* `/api/media` menggunakan `multer` untuk mengelola unggahan *file* gambar ke server (`/data/uploads/`).
- **Dynamic Binding (Frontend):** Memperbarui JavaScript *landing page* (`main.js`) agar mengambil *background* Hero, foto galeri, foto mempelai, dan QRIS langsung dari API (bukan *hardcode*).

---

## [v0.8.0] - WhatsApp Blast Integration
*Implementasi pengiriman pesan otomatis melalui API Fonnte.*

### ✨ Fitur Baru
- **Integrasi Fonnte:** Membangun *wrapper* Fonnte API di *backend* Node.js.
- **WhatsApp Panel (Admin):** Menambahkan menu khusus pengiriman pesan di panel admin dengan dukungan opsi *Template* (Formal, Casual, Custom).
- **Blast Feature:** Menambahkan kemampuan mengirim pesan sekaligus (*blast*) secara asinkron (berjalan di *background*) dengan jeda waktu anti-ban.
- **Live Logs:** Mengimplementasikan pencatatan riwayat pesan (terkirim/gagal) dan *endpoint* status pengiriman *real-time*.

---

## [v0.5.0] - Admin Dashboard & Dockerization
*Pemisahan layanan menggunakan Docker dan pembuatan Panel Admin lengkap.*

### ✨ Fitur Baru
- **Docker Compose:** Mengemas aplikasi menjadi 3 container terpisah: `frontend`, `backend`, dan `nginx` untuk manajemen *routing* terpusat.
- **Admin Dashboard UI:** Membangun struktur *dashboard* responsif bergaya *dark mode* premium (`admin/index.html`).
- **Manajemen Tamu:** Implementasi sistem CRUD (Create, Read, Update, Delete) untuk daftar tamu.
- **CSV Import:** Fitur unggah otomatis daftar tamu menggunakan *template* CSV.
- **RSVP & Ucapan Control:** Menambahkan fitur baca, sembunyikan/tampilkan, dan hapus ucapan dari panel admin.
- **Dynamic Settings:** Menambahkan menu "Pengaturan" untuk mengubah nama mempelai, tanggal acara, lokasi, dan data rekening.

---

## [v0.2.0] - Backend & Database Engine
*Pembangunan arsitektur server dan penyimpanan data.*

### ✨ Fitur Baru
- **Node.js + Express:** Pembuatan *server* API yang ringan dan cepat.
- **SQLite Engine:** Menggunakan `better-sqlite3` untuk *database* relasional yang portabel dan efisien.
- **Skema Database:** Pembuatan tabel awal: `settings`, `guests`, `rsvp`, dan `wishes`.
- **API Routes:** Mengembangkan *endpoint* RESTful untuk melayani *frontend* secara asinkron.

---

## [v0.1.0] - Frontend Landing Page (Initial Commit)
*Pembuatan fondasi visual undangan tamu (Mobile-First).*

### ✨ Fitur Baru
- **Struktur Dasar:** Pembuatan `index.html`, `style.css`, dan `main.js`.
- **Desain Premium:** Implementasi gaya visual elegan (warna *Cream*, *Gold*, *Deep Green*) dengan tipografi modern.
- **Efek Visual:** Menambahkan efek paralaks sederhana, animasi saat *scroll* menggunakan *Intersection Observer*, dan efek partikel daun berguguran (*falling petals*).
- **Layar Pemuatan (Loading Screen):** Animasi masuk saat tamu pertama kali membuka undangan.
- **Buku Tamu Avatar:** Menampilkan pesan tamu dengan desain berbalut *avatar* inisial nama.
