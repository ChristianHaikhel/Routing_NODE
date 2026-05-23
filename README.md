# Routing Manual Node.js + TypeScript

Praktikum ini membuat server HTTP sederhana tanpa framework menggunakan modul bawaan Node.js.

## Menjalankan Project

```bash
cd project-node
npm start
```

Server berjalan di:

```text
http://localhost:3000
```

## Route yang Tersedia

- `GET /` menampilkan halaman utama.
- `GET /about` menampilkan halaman tentang kami.
- `GET /api/users` menampilkan data user dalam format JSON.
- `POST /api/users` mengembalikan contoh respons user berhasil dibuat.
- Route lain akan menampilkan halaman 404.

## Contoh Uji

```bash
curl http://localhost:3000/
curl http://localhost:3000/about
curl http://localhost:3000/api/users
curl -X POST http://localhost:3000/api/users
```
