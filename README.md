# Dimsy AI Agent — Sistem Manajemen & Asisten Bisnis Cerdas (Dapoyumya)

**Dimsy AI Agent** adalah platform dashboard analitik bisnis dan asisten virtual berbasis _Multi-Agent AI_ yang dirancang untuk membantu operasional usaha kuliner **Dapoyumya**. Sistem ini menggabungkan web dashboard berbasis **CodeIgniter 4** dengan backend **Python (FastAPI)** yang mengorkestrasi 7 agen AI spesialis untuk analisis penjualan, stok gudang, _food waste_, resep/HPP, katalog produk, optimasi promo, dan sentimen pelanggan.

---

## Fitur & Arsitektur Multi-Agent

Backend AI (`ai_backend/`) menggunakan orkestrator (`graph_orchestrator.py`) untuk mengarahkan pertanyaan pengguna ke agen spesialis yang relevan, dilengkapi dukungan LLM (**Groq**, **Gemini**, atau **OpenRouter**) serta _fast fallback_ otomatis ke algoritma lokal apabila koneksi API tidak tersedia:

1. **Sales Agent (`agent_sales`)** — Analisis tren penjualan dan prediksi menggunakan _Artificial Neural Network (ANN)_ serta penelusuran _Breadth-First Search (BFS)_.
2. **Inventory Agent (`agent_inventory`)** — Pemantauan stok gudang, alokasi stok, dan analisis dampak rantai pasok (_DFS_).
3. **Food Waste Agent (`agent_foodwaste`)** — Analisis risiko bahan kedaluwarsa dan limbah makanan menggunakan _Fuzzy Logic_.
4. **Marketing Agent (`agent_marketing`)** — Rekomendasi strategi promosi dan optimasi kampanye menggunakan _Genetic Algorithm_.
5. **Product Agent (`agent_product`)** — Eksplorasi katalog dan rekomendasi produk berbasis _Expert System_ & _DFS_.
6. **Recipe & HPP Agent (`agent_recipe`)** — Perhitungan komposisi bahan baku dan Harga Pokok Penjualan (HPP) berbasis _Knowledge Base_.
7. **Sentiment Agent (`agent_sentiment`)** — Analisis ulasan dan kepuasan pelanggan menggunakan _TF-IDF_ dan _Naive Bayes_.

---

## Struktur Proyek

```text
dimsy/
├── ai_backend/                        # Backend Python & Multi-Agent AI
│   ├── agents/                        # 7 modul agen spesialis & algoritma inti
│   ├── data/                          # Dataset mentah (Excel & CSV)
│   ├── config_api.example.py          # Template konfigurasi API Key LLM
│   ├── migrasi_semua_excel.example.py # Template skrip migrasi Excel ke MySQL
│   ├── data_loader.py                 # Penghubung data database & agen
│   ├── graph_orchestrator.py          # Orkestrator routing antar-agen
│   ├── main.py                        # Entry point server API (FastAPI/Uvicorn)
│   └── prompts.py                     # System prompt untuk setiap agen
├── app/                               # Aplikasi Web CodeIgniter 4 (Controllers, Models, Views)
├── public/                            # Aset frontend (AdminLTE, CSS, JS, Gambar)
├── dimsy.sql                          # File database MySQL lengkap (16 tabel)
├── env                                # Template konfigurasi environment CodeIgniter
└── composer.json                      # Dependensi PHP
```

---

## Panduan Instalasi & Menjalankan Proyek

### 1. Prasyarat

- **XAMPP** (PHP >= 8.1 dan MySQL / MariaDB)
- **Composer** (untuk dependensi PHP CodeIgniter 4)
- **Python >= 3.10**

### 2. Setup Database (`dimsy.sql`)

1. Jalankan modul **Apache** dan **MySQL** di XAMPP Control Panel.
2. Buka `http://localhost/phpmyadmin`, buat database baru bernama **`dimsy`**.
3. Pilih database `dimsy` → masuk ke tab **Import** → pilih file **`dimsy.sql`** dari folder utama proyek → klik **Import**.

### 3. Setup Web Frontend (CodeIgniter 4)

1. Salin file `env` menjadi `.env` di folder utama proyek:
   ```bash
   cp env .env
   ```
2. Buka `.env`, lalu sesuaikan pengaturan _base URL_ dan koneksi database:

   ```ini
   CI_ENVIRONMENT = development
   app.baseURL = 'http://localhost:8080/'

   database.default.hostname = 127.0.0.1
   database.default.database = dimsy
   database.default.username = root
   database.default.password =
   database.default.DBDriver = MySQLi
   ```

3. Instal dependensi PHP (jika folder `vendor/` belum ada):
   ```bash
   composer install
   ```

### 4. Setup AI Backend (Python)

1. Masuk ke folder `ai_backend` dan salin file template konfigurasi API:
   ```bash
   cd ai_backend
   cp config_api.example.py config_api.py
   ```
2. Buka `ai_backend/config_api.py`, lalu isi minimal salah satu _API Key_ (`GROQ_API_KEY`, `GEMINI_API_KEY`, atau `OPENROUTER_API_KEY`) sesuai `LLM_PROVIDER` yang dipilih.
3. Instal pustaka Python yang diperlukan:
   ```bash
   pip install fastapi uvicorn pymysql pandas openpyxl sqlalchemy numpy scikit-learn
   ```

### 5. Menjalankan Aplikasi

Buka **dua terminal** secara bersamaan:

- **Terminal 1 — Jalankan Backend AI (Python):**
  ```bash
  cd ai_backend
  uvicorn main:app --reload --port 8000
  ```
- **Terminal 2 — Jalankan Web Dashboard (CodeIgniter):**
  ```bash
  php spark serve
  ```
- Akses aplikasi melalui browser di **`http://localhost:8080`**.
