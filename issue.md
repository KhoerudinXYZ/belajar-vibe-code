# Panduan Implementasi: Setup Project ElysiaJS + Drizzle + MySQL menggunakan Bun

Dokumen ini berisi langkah-langkah tingkat tinggi (high-level checklist) untuk menginisialisasi dan mengkonfigurasi project baru di folder ini. Terapkan langkah-langkah di bawah ini secara berurutan.

---

## Langkah 1: Inisialisasi Project dengan Bun
- Inisialisasi project baru menggunakan runtime **Bun** di direktori root saat ini.
- Pastikan berkas `package.json` dan konfigurasi dasar Bun terbentuk.

## Langkah 2: Instalasi Dependencies
- Instal framework web **ElysiaJS**.
- Instal ORM **Drizzle ORM** dan library driver database **MySQL** (seperti `mysql2`).
- Instal devDependencies yang dibutuhkan (seperti `drizzle-kit` untuk migrasi database dan TypeScript types jika diperlukan).

## Langkah 3: Konfigurasi Database & Drizzle
- Buat berkas konfigurasi Drizzle (`drizzle.config.ts`) untuk menentukan folder schema, output migrasi, dan parameter koneksi MySQL.
- Setup file environment (`.env`) untuk menyimpan kredensial koneksi database MySQL secara aman.
- Definisikan satu schema database sederhana (misalnya tabel `users`) menggunakan Drizzle schema.

## Langkah 4: Setup Server ElysiaJS
- Buat entry point utama aplikasi (misalnya `src/index.ts`).
- Konfigurasikan server Elysia sederhana yang berjalan pada port default (misalnya `3000`).
- Buat endpoint pengujian dasar (seperti `GET /health`) untuk memastikan server berjalan dengan baik.

## Langkah 5: Integrasi Elysia dengan Drizzle
- Di dalam server Elysia, inisialisasi instance Drizzle menggunakan koneksi database MySQL yang telah disiapkan.
- Buat endpoint sederhana (misalnya `GET /users` untuk mengambil data atau `POST /users` untuk menambah data) yang memanfaatkan Drizzle untuk berinteraksi dengan database MySQL.

## Langkah 6: Verifikasi & Pengujian
- Jalankan aplikasi dalam mode development menggunakan perintah Bun (misalnya `bun run dev`).
- Lakukan pengujian request ke endpoint server untuk memastikan seluruh komponen (Elysia, Drizzle, dan MySQL) terintegrasi dengan baik.
