## 📋 Informasi Proyek

- *Mata Kuliah:* Teknologi Platform
- *Pertemuan:* 14
- *nama:* Aprilia Bunga
- *NIM:*26110013
- *Kelas:*A
- *Tanggal:* 21 Desember 2026

## 🎯 Ringkasan Fitur

| No | Komponen | Status |
|----|----------|--------|
| 1 | Image Hygiene (citra minimal & aman) | ✅ Selesai |
| 2 | RBAC — Kebijakan hak akses | ✅ Selesai |
| 3 | Resource Limits (CPU & Memori) | ✅ Selesai |

## 📋 Fitur

- ✅ Web Server Nginx
- ✅ PHP-FPM dengan dukungan PostgreSQL
- ✅ Pencadangan otomatis harian

## 🚀 Cara Menjalankan

### Pertama Kali

bash
# 1. Buat folder rahasia
mkdir secrets
mkdir backup

# 2. Salin konfigurasi lingkungan
copy .env.example .env

# 3. Bangun & jalankan
docker compose up -d --build


### Cara Jalankan

bash
docker compose up -d
docker compose logs web
docker compose ps
