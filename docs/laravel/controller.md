# Controllers

> Ringkasan berdasarkan dokumentasi resmi **Laravel 13.x** (`app/Http/Controllers`).

---

## 1. Basic Controllers

Controller mengelompokkan logika penanganan request dalam satu class agar file route tetap rapi. Semua controller disimpan di direktori `app/Http/Controllers`.

```bash
php artisan make:controller UserController

```

Contoh penggunaan di `routes/web.php`:

```php
use App\Http\Controllers\UserController;

Route::get('/user/{id}', [UserController::class, 'show']);

```

---

## 2. Single Action Controllers

Jika sebuah aksi terlalu kompleks, dedikasikan satu class khusus yang hanya memiliki satu method `__invoke`.

```bash
php artisan make:controller ProvisionServer --invokable

```

Pendaftaran di route tidak perlu menyebutkan nama method:

```php
use App\Http\Controllers\ProvisionServer;

Route::post('/server', ProvisionServer::class);

```

---

## 3. Controller Middleware

Middleware bisa dipasang langsung pada route:

```php
Route::get('/profile', [UserController::class, 'show'])->middleware('auth');

```

Atau didefinisikan di dalam class controller dengan mengimplementasikan interface **`HasMiddleware`** dan method `static middleware()`:

```php
namespace App\Http\Controllers;

use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class UserController implements HasMiddleware
{
    public static function middleware(): array
    {
        return [
            'auth',
            new Middleware('log', only: ['index']),
            new Middleware('subscribed', except: ['store']),
        ];
    }
}

```

---

## 4. Resource Controllers

Membuat seluruh aksi CRUD standar dalam satu perintah Artisan:

```bash
# Resource controller standar
php artisan make:controller PhotoController --resource

# Sekaligus type-hint Model (Route Model Binding)
php artisan make:controller PhotoController --model=Photo --resource

# Sekaligus membuat FormRequest untuk store & update
php artisan make:controller PhotoController --model=Photo --resource --requests

# Khusus API (tanpa method create & edit)
php artisan make:controller PhotoController --api

```

### Pendaftaran di `routes/web.php`

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\PostController;

// Satu resource
Route::resource('photos', PhotoController::class);

// Banyak resource sekaligus
Route::resources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);

// Banyak resource yang mendukung soft-deleted models
Route::softDeletableResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);

```

### Daftar Aksi Resource Controller

| Verb            | URI                    | Action    | Route Name       |
| --------------- | ---------------------- | --------- | ---------------- |
| **`GET`**       | `/photos`              | `index`   | `photos.index`   |
| **`GET`**       | `/photos/create`       | `create`  | `photos.create`  |
| **`POST`**      | `/photos`              | `store`   | `photos.store`   |
| **`GET`**       | `/photos/{photo}`      | `show`    | `photos.show`    |
| **`GET`**       | `/photos/{photo}/edit` | `edit`    | `photos.edit`    |
| **`PUT/PATCH`** | `/photos/{photo}`      | `update`  | `photos.update`  |
| **`DELETE`**    | `/photos/{photo}`      | `destroy` | `photos.destroy` |

---

## 5. Kustomisasi Resource Route

### Partial Resource Routes (`only` & `except`)

```php
Route::resource('photos', PhotoController::class)->only([
    'index', 'show',
]);

Route::resource('photos', PhotoController::class)->except([
    'create', 'store', 'update', 'destroy',
]);

```

### API Resource Routes

Otomatis mengecualikan route HTML `create` dan `edit`:

```php
Route::apiResource('photos', PhotoController::class);

Route::apiResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);

```

### Nested Resources

Gunakan notasi titik (`.`) untuk resource bersarang, misalnya komentar milik sebuah foto (`/photos/{photo}/comments/{comment}`):

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class);

```

### Customizing Missing Model (`missing`)

Secara default Laravel mengembalikan `404` jika model tidak ditemukan. Gunakan `missing()` untuk mengubahnya (misal redirect):

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::resource('photos', PhotoController::class)
    ->missing(function (Request $request) {
        return Redirect::route('photos.index');
    });

```

### Soft Deleted Models (`withTrashed`)

Mengizinkan _implicit model binding_ mengambil data yang sudah di-_soft delete_:

```php
// Untuk show, edit, dan update
Route::resource('photos', PhotoController::class)->withTrashed();

// Hanya untuk aksi tertentu
Route::resource('photos', PhotoController::class)->withTrashed(['show']);

```
