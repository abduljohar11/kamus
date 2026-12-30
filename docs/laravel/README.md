# Dokumentasi Laravel

> Ringkasan alur kerja **Laravel + Inertia.js + React (TSX)** dari data masuk (request) hingga tampil ke pengguna (response), beserta daftar cheatsheet lengkapnya.

---

## Alur Data Laravel (Masuk → Keluar)

Setiap kali pengguna membuka halaman atau menekan tombol **Simpan**, alur datanya berjalan seperti ini:

```text
User (React/Inertia)
  → Route (routes/web.php)
    → Middleware (Auth / Validasi Akses)
      → FormRequest (Validasi Input)
        → Controller (Logika Aplikasi)
          → Eloquent / Query Builder (Database)
            → Response (Inertia::render / Redirect)
              → Tampilan React (TSX)

```

### Penjelasan Tiap Tahap

1. **Request Masuk (Browser / React)**
   Pengguna membuka URL lewat `<Link>` atau mengirim data form lewat `useForm` (`post`, `patch`, `delete`) atau `router`.
2. **Routing (`routes/web.php`)**
   Laravel mencocokkan URL dan HTTP method (`GET`, `POST`, `PUT/PATCH`, `DELETE`) untuk menentukan Controller mana yang harus menangani request.
3. **Middleware**
   _Satpam_ sebelum masuk ke Controller (misalnya cek apakah user sudah login dengan `auth`, atau cek role admin).
4. **FormRequest / Validasi**
   Data dari form diperiksa aturan validasinya (`required`, `string`, `unique`, `exists`, dll). Jika gagal, Laravel otomatis mengirim balik pesan error ke `errors` di React.
5. **Controller**
   Pusat kendali yang menerima data bersih (`$request->validated()`), memanggil logika bisnis (misal perhitungan harga/status), dan menyiapkan data untuk dikirim balik.
6. **Eloquent / Query Builder (Database)**
   Mengambil, menambah, mengubah, atau menghapus data di tabel database (yang strukturnya dibuat lewat **Migration**).
7. **Response (Keluar ke Browser)**

- Jika **membuka halaman (`GET`)**: mengembalikan `Inertia::render('NamaHalaman', ['data' => $hasil])`.
- Jika **mengubah data (`POST/PATCH/DELETE`)**: mengembalikan `redirect()->route(...)->with('success', '...')`.

8. **Render di React (TSX)**
   Inertia menerima _props_ dari Laravel, lalu komponen React menampilkannya ke layar menggunakan `.map()`, `.filter()`, `useState`, dan menampilkan notifikasi jika ada.

---

| Topik                    | Ringkasan Isi                                                                                                        | Link                                                |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
| **Routing**              | HTTP methods, route group, prefix, middleware, dan perintah Artisan route.                                           | [Buka Routing](/laravel/routing.md)                 |
| **Controller & Request** | Basic, Invokable, Resource controller, `HasMiddleware`, dan `FormRequest`.                                           | [Buka Controller & Request](/laravel/controller.md) |
| **Validasi**             | Daftar lengkap _Available Validation Rules_ (Booleans, Strings, Numbers, Arrays, Dates, Files, Database, Utilities). | [Buka Validasi](/laravel/validasi.md)               |
| **Migration & Database** | 9 bagian schema migration: generate, struktur, Artisan, tabel, kolom, modifier, index, dan foreign key.              | [Buka Migration & Database](/laravel/migration.md)  |
| **Query**                | 16 bagian `DB::table()`: select, raw, joins, unions, where, ordering, upsert, locking, dan debugging.                | [Buka Query](/laravel/query.md)                     |
| **Eloquent & Query**     | 12 bagian model Eloquent: konvensi, CRUD, soft delete, pruning, scopes, dan events.                                  | [Buka Eloquent & Query](/laravel/eloquent.md)       |
| **Inertia & React**      | `useForm` lengkap, `router`, `usePage`, `props`, React Hooks, serta array method JavaScript asli.                    | [Buka Inertia & React](/laravel/inertia.md)         |
| **Strings**              | Helper `Str` dan _Fluent Strings_ (`Str::of()` / `str()`).                                                           | [Buka Strings](/laravel/strings.md)                 |
| **Perintah Artisan**     | Kumpulan perintah terminal Artisan yang sering dipakai sehari-hari.                                                  | [Buka Perintah Artisan](/laravel/artisan.md)        |
