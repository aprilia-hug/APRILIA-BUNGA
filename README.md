# ==========================================
# 🏗️ aprilia End-to-End — CPMK-4

## 📋 Informasi Proyek
- **Mata Kuliah:** Pengembangan Platform Aplikasi
- **Pertemuan:** 14
- **Anggota Kelompok:** ________________ / ________________
- **Tanggal:** ________________

## 🎯 Ringkasan Fitur
| No | Komponen | Status |
|----|----------|--------|
| 1 | Image Hygiene (citra minimal & aman) | ✅ Selesai |
| 2 | RBAC — Kebijakan hak akses | ✅ Selesai |
| 3 | Resource Limits (CPU & Memori) | ✅ Selesai |
| 4 | Healthcheck / Probes | ✅ Selesai |
| 5 | Backup Konfigurasi & Pemulihan | ✅ Selesai |
| 6 | Observabilitas (Log & Status) | ✅ Selesai |
| 7 | Dokumentasi Lengkap | ✅ Selesai |

 

# 🚀 aprilia Catatan

> Proyek lengkap — berjalan di Docker Compose, siap dipindahkan ke cloud.

## 📋 Fitur
- ✅ Web Server Nginx
- ✅ PHP-FPM dengan dukungan PostgreSQL
- ✅ Database PostgreSQL dengan inisialisasi otomatis
- ✅ Pencadangan otomatis harian
- ✅ Rahasia terpisah & aman
- ✅ Struktur rapi & siap deploy ke cloud

## 🚀 Cara Menjalankan

### Pertama Kali
```bash
# 1. Buat folder rahasia
mkdir secrets
mkdir backup

# 2. Buat file kata sandi
# 2. Buat file kata sandi
# PS D:\per14>[Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes("inabunga123"))
 
echo "inabunga123" > secrets/db_password.txt

# 3. Salin konfigurasi lingkungan
copy .env.example .env

# 4. Bangun & jalankan
docker compose up -d --build


# ==========================================
