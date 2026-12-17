# Tugas Besar Cloud Computing – Kelompok

Implementasi aplikasi Voting menggunakan Docker Compose untuk memenuhi tugas besar mata kuliah Cloud Computing.

## Deskripsi Proyek

Proyek ini merupakan implementasi aplikasi Voting menggunakan Docker dan Docker Compose. Aplikasi dijalankan menggunakan beberapa container yang saling terhubung untuk menerapkan konsep containerization dan distributed application.

## Identitas Proyek

- Mata Kuliah: Cloud Computing
- Program Studi: Ilmu Komputer
- Universitas: Universitas Lampung
- Tahun Akademik: Ganjil 2026/2027

## Anggota Kelompok

1. Misele Aisya Saram
2. Kamila Putri Hasan
3. Wiyanda Savitri
4. Ni Kadek Wahyu Fortuna

## Teknologi yang Digunakan

- Docker
- Docker Compose
- Python
- Node.js
- .NET
- Redis
- PostgreSQL
- Nginx

## Arsitektur Aplikasi

Aplikasi terdiri dari beberapa komponen utama:

1. **Vote:** Antarmuka untuk memberikan suara.
2. **Redis:** Menampung data suara sementara.
3. **Worker:** Memproses data suara dari Redis.
4. **PostgreSQL:** Menyimpan hasil suara.
5. **Result:** Menampilkan hasil voting secara langsung.

## Cara Menjalankan Aplikasi

Pastikan Docker Desktop sudah berjalan.

Jalankan perintah berikut pada terminal di direktori proyek:

```bash
docker compose up -d
```

Untuk memeriksa status container:

```bash
docker compose ps
```

## Alamat Aplikasi

- Halaman Voting: http://localhost:8080
- Halaman Hasil Voting: http://localhost:8081

## Dokumentasi

Dokumentasi mengenai arsitektur, pengujian gangguan, monitoring, backup database, dan implementasi container tambahan akan dicantumkan dalam laporan tugas besar.

## Sumber Proyek

Proyek dasar menggunakan Docker Example Voting App:

https://github.com/dockersamples/example-voting-app
