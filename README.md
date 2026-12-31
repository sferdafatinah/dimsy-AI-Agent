# Dimsy AI Agent — Sistem Manajemen & Asisten Bisnis Cerdas (Dapoyumya)

**Dimsy AI Agent** adalah platform dashboard analitik bisnis dan asisten virtual berbasis _Multi-Agent AI_ yang dirancang untuk membantu operasional usaha kuliner **Dapoyumya**. Sistem ini menggabungkan web dashboard berbasis **CodeIgniter 4** dengan backend **Python (FastAPI)** yang mengorkestrasi 7 agen AI spesialis untuk analisis penjualan, stok gudang, _food waste_, resep/HPP, katalog produk, optimasi promo, dan sentimen pelanggan.

---

## Fitur & Arsitektur Multi-Agent

```mermaid
flowchart LR
    U["Pengguna (Browser)"] --> CI["Web Dashboard (CodeIgniter 4)"]
    CI <--> DB[("MySQL Database (dimsy.sql - 16 Tabel)")]
    CI <--> API["AI Backend API (FastAPI - Python)"]
    API <--> DB
    API --> ORC["Orchestrator (LangGraph)"]
    ORC <--> LLM["LLM Provider (Groq / Gemini / OpenRouter)"]

    subgraph Agents["7 Specialist AI Agents"]
        A1["Sales Agent (ANN + BFS)"]
        A2["Inventory Agent (DFS)"]
        A3["Food Waste Agent (Fuzzy Logic)"]
        A4["Marketing Agent (Genetic Algorithm)"]
        A5["Product Agent (Expert System + DFS)"]
        A6["Recipe & HPP Agent (Knowledge Base)"]
        A7["Sentiment Agent (TF-IDF + Naive Bayes)"]
    end

    ORC --> A1
    ORC --> A2
    ORC --> A3
    ORC --> A4
    ORC --> A5
    ORC --> A6
    ORC --> A7
```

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


---

## Tim Pengembang (Kelompok 6 — Rafelio)

Proyek kolaborasi Semester 5 **Program Studi Sistem Informasi, Universitas Internasional Batam (2026)** untuk mata kuliah *Kecerdasan Buatan*, *Lab. Kecerdasan Buatan*, *Visualisasi Data Bisnis*, dan *Lab. Visualisasi Data Bisnis*.

| No | NPM | Nama | Peran & Kontribusi Utama |
| :-: | :-: | :--- | :--- |
| 1 | 2431182 | **Siti Ferda Fatinah Sessu** *(Ketua)* | Pengembangan penuh **Agent Product** (`DFS` + `Expert System`), perancangan & perombakan antarmuka web (CodeIgniter 4), integrasi backend multi-agent (`FastAPI`, `LangGraph`, `data_loader.py`, migrasi Excel ke MySQL), penyempurnaan *prompting* global & *guardrails*, serta *finishing* keseluruhan dataset UMKM. |
| 2 | 2431016 | **Eiric Ritandy** | Rekap data penjualan, pengeluaran operasional, dan daftar awal bahan baku; pengembangan modul **[Isi Nama Agent]**. |
| 3 | 2431073 | **Raja Nabila Putri** | Pengembangan **Agent Sentiment** (`TF-IDF` + `Naive Bayes`), dokumentasi wawancara, rekap penjualan awal, dan penyusunan dataset ulasan pelanggan. |
| 4 | 2431086 | **Richie Heart Wisely** | Pengembangan **Agent Recipe** (`Expert System`), pengambilan data lapangan UMKM, serta perumusan konsep antarmuka. |
| 5 | 2431107 | **Muhammad Rafi Ashodiq** | Wawancara pemilik UMKM, penyusunan draf awal HPP, perumusan konsep antarmuka, dan pengembangan modul **[Isi Nama Agent]**. |
| 6 | 2431120 | **Lionel Messi Yeheskiel P.** | Penyusunan ringkasan omzet & informasi profil usaha, serta pengembangan modul **[Isi Nama Agent]**. |
| 7 | 2431203 | **Detra Prima Hendri** | Pengambilan data lapangan & dokumentasi wawancara UMKM, perumusan konsep antarmuka, serta pengembangan modul **[Isi Nama Agent]**. |
