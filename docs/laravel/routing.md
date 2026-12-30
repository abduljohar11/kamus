# Routing

> Ringkasan berdasarkan dokumentasi resmi **Laravel 13.x** (`routes/web.php` & `routes/api.php`).

## Import dulu

```php
use Illuminate\Support\Facades\Route;

```

---

## Daftar Lengkap HTTP Route Methods

Ketujuh method di bawah ini adalah **HTTP verbs** yang menentukan tujuan/aksi dari sebuah request yang masuk ke Laravel:

```php
Route::get($uri,$callback);
Route::post($uri,$callback);
Route::put($uri,$callback);
Route::patch($uri,$callback);
Route::delete($uri,$callback);
Route::options($uri,$callback);
Route::query($uri,$callback);

```

| Method                 | Kegunaan Utama                                                               | Contoh Kasus                                                                              |
| ---------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **`Route::get()`**     | **Mengambil / menampilkan data.** Tidak boleh mengubah data di database.     | Buka halaman dashboard, daftar kategori, atau detail produk.                              |
| **`Route::post()`**    | **Membuat / mengirim data baru.** Biasanya dari form submit.                 | Tambah produk baru, simpan kategori baru, proses login.                                   |
| **`Route::put()`**     | **Mengubah / mengganti seluruh data** pada record yang sudah ada.            | Update profil lengkap di mana semua kolom dikirim ulang.                                  |
| **`Route::patch()`**   | **Mengubah sebagian data** (hanya field yang berubah saja).                  | Toggle status `is_active`, atau edit nama dan urutan saja tanpa menyentuh icon.           |
| **`Route::delete()`**  | **Menghapus data.**                                                          | Hapus kategori atau hapus produk.                                                         |
| **`Route::options()`** | **Menanyakan method apa saja yang diizinkan** oleh server untuk sebuah URL.  | Pengecekan otomatis oleh browser (_preflight request_ / CORS). Jarang ditulis manual.     |
| **`Route::query()`**   | **Pencarian / pengambilan data dengan _request body_.** (HTTP verb `QUERY`). | Mengirim filter query kompleks (seperti JSON) lewat body tanpa menumpuk parameter di URL. |

### Perbedaan Praktis & Catatan Penting Laravel 13

- **`GET` vs `POST`:** `GET` untuk baca/tampil (parameter terlihat di URL seperti `?page=2`), `POST` untuk kirim/simpan (data berada di body request).
- **`PUT` vs `PATCH`:** Gunakan `PUT` jika mengirim ulang **semua** field form untuk menimpa data lama. Gunakan `PATCH` jika hanya mengirim **field yang berubah saja** (misalnya lewat `router.patch()` di Inertia).
- **`OPTIONS` & `QUERY`:** Di aplikasi web biasa, `Route::options()` hampir tidak pernah ditulis manual karena sudah ditangani middleware CORS Laravel. Sementara `Route::query()` di grup middleware `web` **tetap terkena proteksi CSRF**.

### Mendaftarkan Banyak Verb Sekaligus (`match` & `any`)

```php
// Menangani beberapa verb tertentu
Route::match(['get', 'post'], '/', function () {
    // ...
});

// Menangani semua HTTP verb (termasuk QUERY)
Route::any('/', function () {
    // ...
});

```

> **Urutan route penting:** Jika ada beberapa route dengan URI yang sama, definisikan `get`, `post`, `put`, `patch`, `delete`, `options`, dan `query` **sebelum** `any`, `match`, dan `redirect` agar request dicocokkan dengan route yang benar.

---

## Perlindungan CSRF

Semua form HTML yang mengarah ke route `POST`, `PUT`, `PATCH`, atau `DELETE` di dalam `routes/web.php` wajib menyertakan field CSRF token (jika memakai Blade):

```html
<form method="POST" action="/profile">@csrf ...</form>
```

---

## File Route Default (`bootstrap/app.php`)

- **`routes/web.php`** — untuk antarmuka web (otomatis memakai middleware group `web`: session & CSRF).
- **`routes/api.php`** — stateless API (middleware group `api` dengan prefix otomatis `/api`). Diaktifkan dengan:

```bash
php artisan install:api

```

- Mengubah prefix API atau menambah file route khusus dilakukan di `bootstrap/app.php`:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',
    apiPrefix: 'api/admin',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    then: function () {
        Route::middleware('api')
            ->prefix('webhooks')
            ->group(base_path('routes/webhooks.php'));
    },
)

```

---

## Redirect & View Routes

```php
// Default status code 302
Route::redirect('/here', '/there');

// Custom status code
Route::redirect('/here', '/there', 301);

// Permanen (301)
Route::permanentRedirect('/here', '/there');

// Langsung render Blade view tanpa controller
Route::view('/welcome', 'welcome');
Route::view('/welcome', 'welcome', ['name' => 'Taylor']);

```

> **Parameter terlarang (_reserved_):**
>
> - `Route::redirect`: jangan pakai `{destination}` atau `{status}`.
> - `Route::view`: jangan pakai `{view}`, `{data}`, `{status}`, atau `{headers}`.

---

## Dependency Injection di Route

Service container Laravel otomatis menyuntikkan class yang di-_type-hint_ di callback:

```php
use Illuminate\Http\Request;

Route::get('/users', function (Request $request) {
    // ...
});

```

---

## Melihat Daftar Route (Artisan)

```bash
# Lihat semua route
php artisan route:list

# Tampilkan middleware & nama grupnya
php artisan route:list -v

# Ekspansi isi middleware group
php artisan route:list -vv

# Filter berdasarkan URI
php artisan route:list --path=api

# Sembunyikan route bawaan package vendor
php artisan route:list --except-vendor

# Hanya tampilkan route dari package vendor
php artisan route:list --only-vendor

```
