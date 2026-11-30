NutriHemat REST API (v1)

> **Proyek:** NutriHemat — Aplikasi Pemantauan Gizi Menu Merakyat Berbasis Laravel 12 API, Sanctum & Machine Learning (SDGs No. 2)  
> **Institusi:** Institut Teknologi dan Bisnis PalComTech — Mata Kuliah Integrasi Sistem  
> **Anggota Kelompok:**|  1. Muhammad Ade Suliwardana (`021240015`)<br>2. Natasya Syawalna (`021240033`)<br>3. Sultan Jamaluddin (`021240066`) |

---

## Panduan Mulai Cepat (Quickstart)

Jalankan perintah berikut pada folder proyek (sudah otomatis menggunakan **SQLite**, tanpa perlu setup MySQL/XAMPP):

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed
php artisan serve
```

* **Base URL:** `http://127.0.0.1:8000`
* **Cek Daftar Rute:** `php artisan route:list --path=api`
* **Akun Uji Seeder:**
  * **Email:** `ade.suliwardana@palcomtech.ac.id`
  * **Password:** `Rahasia123!`
* **Aturan Token:** Jalankan **Endpoint 1 (`POST /api/v1/auth/login`)** terlebih dahulu, lalu salin nilai `data.token` untuk menggantikan placeholder `<TOKEN>` pada endpoint lainnya.

### Daftar Endpoint Utama yang Didokumentasikan
1. [`POST /api/v1/auth/login`](#1-post-apiv1authlogin) — Autentikasi & penerbitan Bearer Token
2. [`GET /api/v1/foods`](#2-get-apiv1foods) — Melihat & memfilter katalog makanan ekonomis
3. [`GET /api/v1/foods/{id}`](#3-get-apiv1foodsid) — Melihat detail nutrisi satu makanan berdasarkan ID
4. [`POST /api/v1/logs`](#4-post-apiv1logs) — Mencatat konsumsi makanan harian pengguna
5. [`POST /api/v1/ml/recommend`](#5-post-apiv1mlrecommend) — Analisis defisit protein & rekomendasi menu murah (ML)

---

## 1. `POST /api/v1/auth/login`

### Method, path, dan fungsi
* **Method & Path:** `POST /api/v1/auth/login`
* **Fungsi:** Mengautentikasi email dan password pengguna serta menerbitkan *Bearer Token* Laravel Sanctum untuk mengakses seluruh endpoint terproteksi.

### Akses dan input
* **Autentikasi:** Public (tidak memerlukan token).
* **Header Wajib:**
  * `Accept: application/json`
  * `Content-Type: application/json`
* **Field Body (JSON):**

| Field | Tipe | Wajib | Aturan Validasi | Contoh |
| :--- | :--- | :--- | :--- | :--- |
| `email` | string | Ya | Format email yang valid | `"ade.suliwardana@palcomtech.ac.id"` |
| `password` | string | Ya | String, minimal 8 karakter | `"Rahasia123!"` |

### Contoh request
* **URL Lengkap:** `http://127.0.0.1:8000/api/v1/auth/login`
* **Body (`raw` / `JSON`):**
```json
{
  "email": "ade.suliwardana@palcomtech.ac.id",
  "password": "Rahasia123!"
}
```
* **Perintah cURL:**
```bash
curl -i -X POST http://127.0.0.1:8000/api/v1/auth/login \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"ade.suliwardana@palcomtech.ac.id","password":"Rahasia123!"}'
```

### Respons sukses
* **Status HTTP:** `200 OK`
```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "user": {
      "id": 1,
      "name": "Muhammad Ade Suliwardana",
      "email": "ade.suliwardana@palcomtech.ac.id",
      "role": "admin",
      "weight_kg": 65,
      "height_cm": 170,
      "daily_calorie_target": 2500,
      "daily_protein_target": 65
    },
    "token_type": "Bearer",
    "token": "<TOKEN>"
  }
}
```
> Salin nilai `data.token` dari respons di atas untuk dipakai pada header `Authorization: Bearer <TOKEN>` di endpoint berikutnya.

### Respons gagal
* **Skenario 1 — Validasi Input Gagal:**
  * **Pemicu:** Mengirim `password` kurang dari 8 karakter (contoh: `"123"`).
  * **Status HTTP:** `422 Unprocessable Entity`
  * **Pesan JSON:**
    ```json
    {
      "success": false,
      "message": "Validasi data gagal",
      "errors": {
        "password": [
          "Password minimal 8 karakter."
        ]
      }
    }
    ```
  * **Cara Memperbaiki Request:** Isi `password` minimal 8 karakter dan pastikan format `email` benar.
* **Skenario 2 — Kredensial Tidak Cocok:**
  * **Pemicu:** Email tidak terdaftar atau password salah (contoh: `"SalahPassword123"`).
  * **Status HTTP:** `401 Unauthorized`
  * **Pesan JSON:** `{"success": false, "message": "Email atau password salah."}`
  * **Cara Memperbaiki Request:** Gunakan email `ade.suliwardana@palcomtech.ac.id` dan password `Rahasia123!`.

---

## 2. `GET /api/v1/foods`

### Method, path, dan fungsi
* **Method & Path:** `GET /api/v1/foods`
* **Fungsi:** Mengambil daftar katalog makanan ekonomis/warteg beserta kandungan nutrisi dan estimasi harga, mendukung pencarian nama dan filter kategori.

### Akses dan input
* **Autentikasi:** Terproteksi Laravel Sanctum (`Bearer <TOKEN>`).
* **Header Wajib:**
  * `Accept: application/json`
  * `Authorization: Bearer <TOKEN>`
* **Parameter Query (Opsional):**

| Parameter | Tipe | Wajib | Aturan / Pilihan Nilai | Contoh |
| :--- | :--- | :--- | :--- | :--- |
| `search` | string | Tidak | Kata kunci pencarian nama makanan | `Tempe` |
| `category` | string | Tidak | `makanan_pokok`, `lauk_protein`, `sayuran`, `camilan` | `lauk_protein` |
| `max_price` | integer | Tidak | Filter batas harga maksimum (Rupiah) | `3000` |

### Contoh request
* **URL Lengkap:** `http://127.0.0.1:8000/api/v1/foods?search=Tempe`
* **Body:** Tidak ada.
* **Perintah cURL:**
```bash
curl -i "http://127.0.0.1:8000/api/v1/foods?search=Tempe" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <TOKEN>"
```

### Respons sukses
* **Status HTTP:** `200 OK`
```json
{
  "success": true,
  "message": "Katalog makanan ekonomis berhasil diambil",
  "data": [
    {
      "id": 7,
      "food_name": "Tempe Orek Kering",
      "serving_unit": "porsi",
      "calorie_kcal": 175,
      "protein_g": 10.5,
      "carbs_g": 14,
      "fat_g": 8.5,
      "fiber_g": 3.5,
      "estimated_price_idr": 3000,
      "category": "lauk_protein"
    },
    {
      "id": 12,
      "food_name": "Tempe Goreng Tepung",
      "serving_unit": "potong",
      "calorie_kcal": 120,
      "protein_g": 7,
      "carbs_g": 9,
      "fat_g": 6.5,
      "fiber_g": 1.8,
      "estimated_price_idr": 1500,
      "category": "lauk_protein"
    }
  ]
}
```

### Respons gagal
* **Pemicu:** Mengirim request tanpa menyertakan header `Authorization: Bearer <TOKEN>` atau token tidak valid.
* **Status HTTP:** `401 Unauthorized`
* **Pesan JSON:**
```json
{
  "success": false,
  "message": "Unauthenticated. Sertakan header Authorization: Bearer <TOKEN> yang valid."
}
```
* **Cara Memperbaiki Request:** Login ulang di `POST /api/v1/auth/login`, salin nilai `data.token`, lalu pasang di header `Authorization: Bearer <TOKEN>`.

---

## 3. `GET /api/v1/foods/{id}`

### Method, path, dan fungsi
* **Method & Path:** `GET /api/v1/foods/{id}`
* **Fungsi:** Melihat rincian lengkap kandungan gizi (kalori, protein, karbohidrat, lemak, serat) dan estimasi harga satu makanan berdasarkan ID.

### Akses dan input
* **Autentikasi:** Terproteksi Laravel Sanctum (`Bearer <TOKEN>`).
* **Header Wajib:**
  * `Accept: application/json`
  * `Authorization: Bearer <TOKEN>`
* **Parameter Path:**

| Parameter | Tipe | Wajib | Aturan | Contoh |
| :--- | :--- | :--- | :--- | :--- |
| `id` | integer | Ya | Angka bulat positif ID makanan terdaftar (`1`–`12` pada data seeder) | `12` |

### Contoh request
* **URL Lengkap:** `http://127.0.0.1:8000/api/v1/foods/12`
* **Body:** Tidak ada.
* **Perintah cURL:**
```bash
curl -i http://127.0.0.1:8000/api/v1/foods/12 \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <TOKEN>"
```

### Respons sukses
* **Status HTTP:** `200 OK`
```json
{
  "success": true,
  "message": "Detail makanan berhasil diambil",
  "data": {
    "id": 12,
    "food_name": "Tempe Goreng Tepung",
    "serving_unit": "potong",
    "calorie_kcal": 120,
    "protein_g": 7,
    "carbs_g": 9,
    "fat_g": 6.5,
    "fiber_g": 1.8,
    "estimated_price_idr": 1500,
    "category": "lauk_protein"
  }
}
```

### Respons gagal
* **Pemicu:** Mengirim parameter `{id}` yang tidak ada di database (contoh: `9999`).
* **Status HTTP:** `404 Not Found`
* **Pesan JSON:**
```json
{
  "success": false,
  "message": "Data makanan dengan ID 9999 tidak ditemukan."
}
```
* **Cara Memperbaiki Request:** Gunakan ID makanan yang valid (`1` s.d. `12`) yang dapat dicek terlebih dahulu melalui `GET /api/v1/foods`.

---

## 4. `POST /api/v1/logs`

### Method, path, dan fungsi
* **Method & Path:** `POST /api/v1/logs`
* **Fungsi:** Mencatat makanan harian yang dikonsumsi pengguna berdasarkan porsi warung serta menghitung otomatis total kalori, protein, dan estimasi biaya harian.

### Akses dan input
* **Autentikasi:** Terproteksi Laravel Sanctum (`Bearer <TOKEN>`).
* **Header Wajib:**
  * `Accept: application/json`
  * `Content-Type: application/json`
  * `Authorization: Bearer <TOKEN>`
* **Field Body (JSON):**

| Field | Tipe | Wajib | Aturan Validasi | Contoh |
| :--- | :--- | :--- | :--- | :--- |
| `food_id` | integer | Ya | Harus ada di tabel `foods` (`exists:foods,id`) | `12` |
| `serving_count` | numeric | Ya | Minimal `0.5`, maksimal `20` | `2.0` |
| `meal_type` | string | Ya | Salah satu: `sarapan`, `makan_siang`, `makan_malam`, `camilan` | `"makan_siang"` |
| `log_date` | string | Tidak | Tanggal valid format `YYYY-MM-DD` (default: hari ini) | `"2026-11-30"` |

### Contoh request
* **URL Lengkap:** `http://127.0.0.1:8000/api/v1/logs`
* **Body (`raw` / `JSON`):**
```json
{
  "food_id": 12,
  "serving_count": 2.0,
  "meal_type": "makan_siang",
  "log_date": "2026-11-30"
}
```
* **Perintah cURL:**
```bash
curl -i -X POST http://127.0.0.1:8000/api/v1/logs \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"food_id":12,"serving_count":2.0,"meal_type":"makan_siang","log_date":"2026-11-30"}'
```

### Respons sukses
* **Status HTTP:** `201 Created`
```json
{
  "success": true,
  "message": "Catatan konsumsi berhasil ditambahkan",
  "data": {
    "log_id": 5,
    "food_id": 12,
    "food_name": "Tempe Goreng Tepung",
    "serving_count": 2,
    "unit": "potong",
    "meal_type": "makan_siang",
    "log_date": "2026-11-30",
    "total_calories": 240,
    "total_protein_g": 14,
    "total_estimated_cost": 3000
  }
}
```

### Respons gagal
* **Pemicu:** Mengisi nilai `serving_count` menjadi `0` (kurang dari batas minimal `0.5`).
* **Status HTTP:** `422 Unprocessable Entity`
* **Pesan JSON:**
```json
{
  "success": false,
  "message": "Validasi data gagal",
  "errors": {
    "serving_count": [
      "Jumlah porsi minimal 0.5."
    ]
  }
}
```
* **Cara Memperbaiki Request:** Ubah nilai `serving_count` menjadi minimal `0.5` (misalnya `1.0` atau `2.0`), pastikan `food_id` tersedia di katalog `foods`, dan `meal_type` sesuai pilihan yang diizinkan.

---

## 5. `POST /api/v1/ml/recommend`

### Method, path, dan fungsi
* **Method & Path:** `POST /api/v1/ml/recommend`
* **Fungsi:** Menganalisis total asupan protein harian pengguna terhadap target fisik harian, menentukan status defisit gizi, dan memberikan rekomendasi tambahan menu protein paling ekonomis.

### Akses dan input
* **Autentikasi:** Terproteksi Laravel Sanctum (`Bearer <TOKEN>`).
* **Header Wajib:**
  * `Accept: application/json`
  * `Content-Type: application/json`
  * `Authorization: Bearer <TOKEN>`
* **Field Body (JSON):**

| Field | Tipe | Wajib | Aturan Validasi | Contoh |
| :--- | :--- | :--- | :--- | :--- |
| `date` | string | Tidak | Format tanggal `YYYY-MM-DD` (default: tanggal hari ini) | `"2026-11-02"` |
| `max_budget_idr` | integer | Tidak | Anggaran tambahan maksimal dalam Rupiah, minimal `1000` | `10000` |

### Contoh request
> Gunakan tanggal `"2026-11-02"` pada akun seeder `ade.suliwardana@palcomtech.ac.id` untuk menguji data riwayat konsumsi sampel (`28.5g` dari target `65g`).

* **URL Lengkap:** `http://127.0.0.1:8000/api/v1/ml/recommend`
* **Body (`raw` / `JSON`):**
```json
{
  "date": "2026-11-02"
}
```
* **Perintah cURL:**
```bash
curl -i -X POST http://127.0.0.1:8000/api/v1/ml/recommend \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"date":"2026-11-02"}'
```

### Respons sukses
* **Status HTTP:** `200 OK`
```json
{
  "success": true,
  "message": "Analisis Machine Learning berhasil diproses",
  "data": {
    "date": "2026-11-02",
    "daily_summary": {
      "current_protein_g": 28.5,
      "target_protein_g": 65,
      "deficit_protein_g": 36.5
    },
    "status_gizi": "DEFISIT_PROTEIN_SEDANG",
    "ml_recommendation": {
      "summary_reasoning": "Asupan protein harian baru mencapai 43% dari target fisik Anda. Diperlukan opsi protein murah.",
      "suggested_items": [
        {
          "food_id": 5,
          "food_name": "Telur Rebus Matang",
          "portion": "1 butir",
          "protein_addition_g": 6.5,
          "estimated_cost_idr": 2500
        },
        {
          "food_id": 8,
          "food_name": "Tahu Bacem / Goreng",
          "portion": "2 potong",
          "protein_addition_g": 10,
          "estimated_cost_idr": 2000
        }
      ],
      "total_additional_budget_idr": 4500
    }
  }
}
```

### Respons gagal
* **Pemicu:** Mengirimkan format tanggal `date` yang tidak sesuai standar (contoh: `"02-11-2026"`).
* **Status HTTP:** `422 Unprocessable Entity`
* **Pesan JSON:**
```json
{
  "success": false,
  "message": "Validasi data gagal",
  "errors": {
    "date": [
      "Format tanggal wajib YYYY-MM-DD (contoh: 2026-11-02)."
    ]
  }
}
```
* **Cara Memperbaiki Request:** Ubah penulisan `date` ke format `YYYY-MM-DD`, misalnya `"2026-11-02"`.

---

## Lampiran: Daftar Endpoint Pendukung Lainnya

| Method & Path | Autentikasi | Fungsi |
| :--- | :--- | :--- |
| `POST /api/v1/auth/register` | Public | Registrasi akun baru & kalkulasi otomatis target BMR/protein |
| `GET /api/v1/auth/me` | Sanctum | Mengambil detail profil fisik & target gizi pengguna aktif |
| `PUT /api/v1/auth/profile` | Sanctum | Memperbarui berat/tinggi/aktivitas & hitung ulang target gizi |
| `POST /api/v1/auth/logout` | Sanctum | Mencabut token Sanctum sesi aktif |
| `POST /api/v1/foods` | Sanctum + Admin | Menambahkan item makanan baru ke master katalog |
| `GET /api/v1/logs?date=YYYY-MM-DD` | Sanctum | Melihat riwayat konsumsi harian & ringkasan `daily_nutrition` |
| `DELETE /api/v1/logs/{id}` | Sanctum | Menghapus catatan konsumsi harian berdasarkan ID |
