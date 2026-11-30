# LKP 4B - REST API Express + MongoDB Atlas

## Menjalankan
1. `npm install`
2. Buat file `.env` berisi `MONGODB_URI` dan `PORT`.
3. `npm run dev`

## Endpoint
| Method | Endpoint | Body | Sukses | Gagal |
|--------|----------|------|--------|-------|
| GET | /api/items | - | 200 | 500 |
| GET | /api/items/:id | - | 200 | 400, 404 |
| POST | /api/items | nama, harga, kategori (opsional) | 201 | 400 |
| PUT | /api/items/:id | field yang diubah | 200 | 400, 404 |
| DELETE | /api/items/:id | - | 200 | 400, 404 |