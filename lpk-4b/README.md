# LPK 4B - REST API Express dan MongoDB

REST API sederhana untuk mengelola item menggunakan Express.js, Mongoose, dan MongoDB Atlas.

## Setup

1. Pastikan Node.js dan npm sudah terpasang.
2. Isi file `.env` dengan connection string MongoDB Atlas:

   ```env
   MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/pbp_db
   PORT=3000
   ```

   Ganti nilai `MONGODB_URI` dengan connection string Atlas milik Anda.

3. Install dependency:

   ```bash
   npm install
   ```

4. Jalankan server dalam mode development:

   ```bash
   npm run dev
   ```

Server berjalan di `http://localhost:3000` (atau port yang ditentukan oleh `PORT`).

## Endpoint CRUD

Semua endpoint menggunakan base URL `/api/items`.

| Method | Endpoint | Keterangan |
| --- | --- | --- |
| GET | `/api/items` | Mengambil semua item |
| GET | `/api/items/:id` | Mengambil item berdasarkan ID |
| POST | `/api/items` | Membuat item baru |
| PUT | `/api/items/:id` | Memperbarui item berdasarkan ID |
| DELETE | `/api/items/:id` | Menghapus item berdasarkan ID |
