# UAS-MBD
# Integrasi & Perbandingan API Keuangan VELORA (SQL vs NoSQL)

Proyek ini membandingkan implementasi dan performa **API Keuangan VELORA** menggunakan dua jenis database berbeda:
- **Repo SQL (MySQL + FastAPI/SQLAlchemy):** https://github.com/naysheila/API_keuangan_VELORA.git (port `5000`)
- **Repo NoSQL (MongoDB + FastAPI):** https://github.com/naysheila/API_nosql_VELORA.git (port `5001`)

---

## Panduan Cara Menjalankan Proyek

### 1. Menjalankan API SQL (Port `5000`)
Pastikan layanan **MySQL** (misal lewat XAMPP/Laragon) sudah berjalan dan database `db_keuangan` tersedia.

```powershell
cd D:\API_keuangan_VELORA_fixed\API_keuangan_VELORA-main
.\venv\Scripts\activate
uvicorn app.main:app --reload --port 5000
```

### 2. Menjalankan API NoSQL (Port `5001`)
Pastikan layanan **MongoDB** sudah berjalan (database `db_keuangan_nosql`).

```powershell
cd "C:\Users\Ayu Dian\Downloads\API_nosql_VELORA-main (2)\API_nosql_VELORA-main"
.\venv\Scripts\activate
uvicorn app.main:app --reload --port 5001
```

---

## Hasil Pengujian & Perbandingan Performa (Bruno)

Pengujian dilakukan pada modul **Users** dan endpoint **Health Check** menggunakan aplikasi **Bruno**:

| Operasi | Endpoint SQL (`5000`) | Status SQL | Waktu SQL | Endpoint NoSQL (`5001`) | Status NoSQL | Waktu NoSQL | Lebih Cepat |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| **Health Check** | `GET /health` | `200 OK` | 104 ms | `GET /check` | `200 OK` | **10 ms** | **NoSQL** |
| **Create User** | `POST /api/v1/users` | `201 Created` | **57 ms** | `POST /users` | `201 Created` | 110 ms | **SQL** |
| **List Users** | `GET /api/v1/users` | `200 OK` | **62 ms** | `GET /users` | `200 OK` | 75 ms | **SQL** |
| **Update User** | `PUT /api/v1/users/{id}` | `200 OK` | 53 ms | `PUT /users/{id}` | `200 OK` | **26 ms** | **NoSQL** |
| **Delete User** | `DELETE /api/v1/users/{id}` | `204 No Content` | **20 ms** | `DELETE /users/{id}` | `200 OK` | 30 ms | **SQL** |
| **Rata-rata (5 Operasi)** | — | — | 59.2 ms | — | — | **50.2 ms** | **NoSQL** |
| **Rata-rata (4 CRUD)** | — | — | **48.0 ms** | — | — | 60.25 ms | **SQL** |

---

## Kelebihan & Kekurangan (SQL vs NoSQL)

### SQL (MySQL)
- **Kelebihan:** Struktur data terorganisir dengan relasi tabel yang jelas (foreign key antar `users`, `transactions`, `categories`, `goals`, dll.), serta pada pengujian ini mencatat rata-rata operasi CRUD yang lebih cepat dan stabil (**48.0 ms**).
- **Kekurangan:** Skema kaku (perubahan kolom perlu migrasi), dan pada pengujian ini *Health Check* lebih lambat (**104 ms**).

### NoSQL (MongoDB)
- **Kelebihan:** Skema fleksibel berbasis dokumen JSON, tidak perlu *join* kompleks, serta *Health Check* (**10 ms**) dan operasi *Update* (**26 ms**) sangat cepat.
- **Kekurangan:** Tidak cocok secara alami untuk relasi transaksi keuangan yang ketat, serta pada pengujian ini operasi *Create* (**110 ms**) dan rata-rata CRUD (**60.25 ms**) lebih lambat dibanding SQL.

---

## Kesimpulan
- Jika dihitung dari **rata-rata 5 operasi (termasuk Health Check)**, **NoSQL** lebih cepat (**50.2 ms** vs **59.2 ms**).
- Jika dihitung dari **rata-rata 4 operasi CRUD murni**, **SQL** lebih unggul (**48.0 ms** vs **60.25 ms**).
- Untuk aplikasi keuangan seperti **VELORA** yang memiliki banyak relasi data, **SQL (MySQL)** lebih disarankan sebagai database utama.
