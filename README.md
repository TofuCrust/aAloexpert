# AloeXpert - Aloe Vera Expert System & AI Assistant 🌱

![AloeXpert Banner](public/assets/img/banner-placeholder.png)

> _Note: Ganti path gambar di atas dengan screenshot halaman Home projectmu nanti._

**AloeXpert** adalah Sistem Pakar berbasis web yang dirancang untuk mendiagnosis penyakit pada tanaman Lidah Buaya (_Aloe Vera_) menggunakan metode **Certainty Factor (CF)**. Sistem ini juga dilengkapi dengan **Aloe AI**, asisten cerdas berbasis Generative AI (Ollama/Mixtral) untuk konsultasi perawatan tanaman secara interaktif.

Project ini dikembangkan sebagai bagian dari Studi Kasus/Kerja Praktek di **Universitas Janabadra**.

---

## 🚀 Fitur Utama

### 🧠 1. Sistem Pakar (Aloe Insight)

- **Metode Certainty Factor:** Mendiagnosis masalah tanaman (Kekurangan Nutrisi, Hama, Kelebihan Air, dll) berdasarkan gejala yang dipilih user beserta tingkat keyakinannya.
- **Rule-Based Engine:** Menggunakan basis pengetahuan dinamis yang dapat dikelola oleh pakar/admin.
- **Hasil Detail:** Memberikan persentase keyakinan, penyebab, dan solusi penanganan.

### 🤖 2. Aloe AI (Smart Assistant)

- **Local LLM Integration:** Terintegrasi dengan **Ollama (Model Mixtral)** yang berjalan di server lokal.
- **Context Aware:** AI diprogram dengan _system prompt_ khusus sebagai ahli agrikultur untuk menjawab pertanyaan seputar budidaya Aloe Vera.
- **Privacy Focused:** Data chat diproses secara lokal tanpa dikirim ke cloud public API.

### 🛠 3. Manajemen Admin

- **Dashboard Analitik:** Statistik penggunaan sistem dan penyakit yang sering muncul.
- **Dynamic Knowledge Base:** Admin bisa menambah/edit Penyakit, Gejala, dan Rules (Aturan CF) tanpa menyentuh kodingan.
- **User Management:** Pengelolaan role user dan admin.

---

## 🛠️ Tech Stack

Project ini dibangun menggunakan teknologi modern:

- **Backend Framework:** Laravel 11 (PHP)
- **Database:** MySQL / MariaDB
- **Frontend:** Blade Templating, Tailwind CSS / Bootstrap (sesuaikan), JavaScript
- **AI Engine:** [Ollama](https://ollama.com/) (Running locally)
- **Web Server:** Nginx (Deployment target: Fedora/Linux Server)

---

## ⚙️ Instalasi & Setup (Local Development)

Ikuti langkah ini untuk menjalankan project di komputer lokal:

### Prasyarat

- PHP >= 8.2
- Composer
- MySQL
- Node.js & NPM
- **Ollama** (Wajib install untuk fitur Chat AI)

### Langkah-langkah

1.  **Clone Repository**

    ```bash
    git clone [https://github.com/TofuCrust/aloexpert.git](https://github.com/TofuCrust/aloexpert.git)
    cd aloexpert
    ```

2.  **Install Dependencies**

    ```bash
    composer install
    npm install && npm run build
    ```

3.  **Konfigurasi Environment**
    Duplikat file `.env.example` menjadi `.env` dan atur database:

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

    _Edit file `.env` dan sesuaikan `DB_DATABASE`, `DB_USERNAME`, dll._

4.  **Database Migration & Seeding**

    ```bash
    php artisan migrate --seed
    ```

5.  **Setup AI (Ollama)**
    Pastikan Ollama sudah berjalan di background. Default URL di controller biasanya `http://localhost:11434`.

    ```bash
    ollama pull mixtral
    # Atau sesuaikan model yang dipakai di controller
    ```

6.  **Jalankan Server**
    ```bash
    php artisan serve
    ```
    Buka `http://localhost:8000` di browser.

---

## 👨‍💻 Tim Pengembang

Project ini disusun oleh Mahasiswa **Informatics Engineering - Universitas Janabadra (2026)**:

- **Muhammad Fuad** (Ketua / Backend & AI Engineer)
- **Calvin Joshua Saputra** (Frontend & UI/UX)
- **Mahendra Anggitya Darmawan** (Data Research & Documentation)

---

## 📄 Lisensi

Project ini bersifat open-source di bawah lisensi [MIT](https://opensource.org/licenses/MIT).
