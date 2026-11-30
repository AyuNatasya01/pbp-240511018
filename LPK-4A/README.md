# LKP 4A - REST API Express (CRUD in-memory)

## Menjalankan
    npm install
    npm run dev

Server: `http://localhost:3000`. Data disimpan di memori, sehingga kembali ke data awal saat server restart.

## Daftar Endpoint

| Method | Endpoint | Body (JSON) | Sukses | Gagal |
|--------|----------|-------------|--------|-------|
| GET | `/api/items` | - | 200 | - |
| GET | `/api/items/:id` | - | 200 | 404 |
| POST | `/api/items` | `nama`, `harga` (wajib) | 201 | 400 |
| PUT | `/api/items/:id` | `nama` dan/atau `harga` | 200 | 400, 404 |
| DELETE | `/api/items/:id` | - | 200 | 404 |

## Contoh

### POST /api/items
Request:

```json
{ "nama": "Keyboard", "harga": 300000 }
```

Response `201`:

```json
{ "sukses": true, "data": { "id": 3, "nama": "Keyboard", "harga": 300000 } }
```

### PUT /api/items/1
Request:

```json
{ "harga": 7500000 }
```

Response `200`:

```json
{ "sukses": true, "data": { "id": 1, "nama": "Laptop", "harga": 7500000 } }
```

### DELETE /api/items/2
Response `200`:

```json
{ "sukses": true, "pesan": "Item berhasil dihapus" }
```

## Pesan Error
| Kode | Pesan |
|------|-------|
| 400 | `nama dan harga wajib diisi` |
| 400 | `harga harus berupa angka` |
| 400 | `nama tidak boleh kosong` |
| 404 | `Item tidak ditemukan` |
