# 🚀 Simaju Blog & News Plugin

Satu solusi lengkap untuk manajemen konten di dalam ekosistem **Simaju Core Framework**. Plugin ini dirancang untuk memberikan skalabilitas tinggi bagi aplikasi enterprise yang membutuhkan fitur pengumuman, berita, atau blog internal.

## ✨ Fitur Utama
- **CRUD Engine**: API siap pakai untuk mengelola artikel.
- **Auto-Migration**: Skema database yang teroptimasi untuk performa tinggi.
- **Slug System**: URL yang ramah SEO (misal: `/blog/peluncuran-simaju`).
- **Plug & Play**: Terintegrasi langsung dengan Simaju Web Plugin Manager.

## 🛠️ Persyaratan
- Simaju Core Framework v1.0.0+
- SQLite / MySQL / PostgreSQL (Sesuai koneksi default Core)

## 📦 Instalasi
### Melalui Dashboard Admin
1. Buka halaman **Admin > Plugins**.
2. Klik **Install Plugin**.
3. Masukkan URL: `https://github.com/neocore-tech/simaju-plugin.git`

### Melalui CLI
```bash
./simaju plugin:install https://github.com/neocore-tech/simaju-plugin.git
./simaju plugin:migrate blog-news
```

---
Dibuat dengan ❤️ oleh **Ilham Permana** untuk ekosistem Simaju.
