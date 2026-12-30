# Eloquent: Getting Started

> Ringkasan 12 bagian **Eloquent ORM** Laravel: konvensi model, query, CRUD, soft delete, scope, hingga event.

---

## 1. Introduction

Eloquent adalah **ORM (Object-Relational Mapper)** bawaan Laravel di mana setiap tabel database memiliki satu class **Model** untuk berinteraksi dengan data (CRUD) secara intuitif.

---

## 2. Generating Model Classes

| Perintah Artisan                                 | Kegunaan                                                                         |
| :----------------------------------------------- | :------------------------------------------------------------------------------- |
| `php artisan make:model Product`                 | Membuat model saja di `app/Models/Product.php`.                                  |
| `php artisan make:model Product -m`              | Model + migration.                                                               |
| `php artisan make:model Product -mfsc`           | Model + migration + factory + seeder + controller.                               |
| `php artisan make:model Product -mfs --resource` | Model + migration + factory + seeder + resource controller.                      |
| `php artisan make:model Product -a`              | Semua sekaligus (migration, factory, seeder, policy, controller, form requests). |
| `php artisan model:show Product`                 | Melihat struktur kolom, cast, dan relasi model di terminal.                      |

---

## 3. Eloquent Model Conventions

### Konvensi Dasar

| Pengaturan             | Kegunaan                                                                                         | Contoh di Model                                               |
| :--------------------- | :----------------------------------------------------------------------------------------------- | :------------------------------------------------------------ |
| **Table Name**         | Default jamak `snake_case` dari nama class (`AirTrafficController` → `air_traffic_controllers`). | `protected $table = 'my_products';`                           |
| **Primary Key**        | Default kolom `id` auto-increment integer.                                                       | `protected $primaryKey = 'code';`                             |
| **Non-Incrementing**   | Matikan auto-increment jika primary key bukan angka.                                             | `public $incrementing = false;` atau `#[WithoutIncrementing]` |
| **Key Type**           | Ubah tipe primary key (default `int`).                                                           | `protected $keyType = 'string';`                              |
| **Timestamps**         | Default memakai `created_at` dan `updated_at`.                                                   | `public $timestamps = false;` atau `#[WithoutTimestamps]`     |
| **Date Format**        | Ubah format penyimpanan tanggal ke database.                                                     | `protected $dateFormat = 'U';`                                |
| **Connection**         | Tentukan koneksi database khusus untuk model.                                                    | `protected $connection = 'sqlite';`                           |
| **Default Attributes** | Nilai default saat instance model dibuat.                                                        | `protected $attributes = ['is_active' => true];`              |

### UUID & ULID Keys

```php
use Illuminate\Database\Eloquent\Concerns\HasUuids;
// atau: use Illuminate\Database\Eloquent\Concerns\HasUlids;

class Product extends Model
{
    use HasUuids;

    // Opsional: jika selain kolom primary key juga pakai UUID
    public function uniqueIds(): array
    {
        return ['id', 'external_id'];
    }
}

```

### Configuring Eloquent Strictness (`AppServiceProvider`)

```php
use Illuminate\Database\Eloquent\Model;

public function boot(): void
{
    // Aktifkan proteksi di lokal/non-production
    Model::shouldBeStrict(! $this->app->isProduction());

    // Atau satu per satu:
    Model::preventLazyLoading();
    Model::preventSilentlyDiscardingAttributes();
}

```

---

## 4. Retrieving Models

| Method                      | Kegunaan                                                        | Contoh Sintaks                                               |
| --------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| **`all()`**                 | Mengambil semua baris tabel.                                    | `Product::all();`                                            |
| **`get()`**                 | Mengambil baris hasil query builder (`Collection`).             | `Product::where('is_active', true)->orderBy('name')->get();` |
| **`refresh()`**             | Memuat ulang atribut model dari database.                       | `$product->refresh();`                                       |
| **`refreshForUpdate()`**    | Memuat ulang atribut model sekaligus mengunci baris (_lock_).   | `$product->refreshForUpdate();`                              |
| **`chunk()`**               | Memproses data dalam potongan kecil (hemat memori).             | `Product::chunk(100, fn ($rows) => ...);`                    |
| **`chunkById()`**           | Seperti `chunk()`, tapi aman jika ada update selama iterasi.    | `Product::chunkById(100, fn ($rows) => ...);`                |
| **`lazy()` / `lazyById()`** | Iterasi data menggunakan `LazyCollection` (generator).          | `foreach (Product::lazy() as $product) { ... }`              |
| **`cursor()`**              | Menjalankan 1 query dengan PHP generator (paling hemat memori). | `foreach (Product::cursor() as $product) { ... }`            |

### Advanced Subqueries (`addSelect`)

```php
use App\Models\Destination;
use App\Models\Flight;

$destinations = Destination::addSelect([
    'last_flight' => Flight::select('name')
        ->whereColumn('destination_id', 'destinations.id')
        ->orderByDesc('arrived_at')
        ->limit(1),
])->get();

```

---

## 5. Retrieving Single Models / Aggregates

| Method                                                | Kegunaan                                                                  | Contoh Sintaks                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **`find()`**                                          | Ambil 1 model berdasarkan primary key (atau `null`).                      | `Product::find(1);`                                                 |
| **`findOrFail()`**                                    | Sama seperti `find()`, lempar `ModelNotFoundException` (404) jika kosong. | `Product::findOrFail(1);`                                           |
| **`findOr()`**                                        | Jalankan closure jika ID tidak ditemukan.                                 | `Product::findOr(1, fn () => ...);`                                 |
| **`first()`**                                         | Ambil baris pertama yang cocok (atau `null`).                             | `Product::where('active', 1)->first();`                             |
| **`firstOrFail()`**                                   | Sama seperti `first()`, lempar 404 jika kosong.                           | `Product::where('slug', $s)->firstOrFail();`                        |
| **`firstOr()`**                                       | Jalankan closure jika tidak ditemukan.                                    | `Product::where('id', 1)->firstOr(fn () => ...);`                   |
| **`firstWhere()`**                                    | Singkatan dari `where(...)->first()`.                                     | `Product::firstWhere('code', 'TSEL10');`                            |
| **`value()` / `valueOrFail()`**                       | Ambil 1 nilai kolom dari baris pertama.                                   | `Product::where('id', 1)->value('name');`                           |
| **`sole()` / `soleValue()`**                          | Pastikan hasil tepat 1 baris (gagal jika 0 atau lebih dari 1).            | `Product::where('code', 'A1')->sole();`                             |
| **`firstOrCreate()`**                                 | Cari data; jika tidak ada, langsung buat & simpan ke database.            | `Product::firstOrCreate(['code' => 'A1'], ['name' => 'Produk A']);` |
| **`firstOrNew()`**                                    | Cari data; jika tidak ada, buat instance baru di memori (belum disimpan). | `$p = Product::firstOrNew(['code' => 'A1']);`                       |
| **`count()` / `sum()` / `max()` / `min()` / `avg()`** | Fungsi agregat langsung dari model.                                       | `Product::where('active', 1)->count();`                             |

---

## 6. Inserting and Updating Models

### Inserts & Updates

```php
// Insert manual dengan save()
$product = new Product;
$product->name = 'Pulsa 10k';$product->save(); // atau saveOrFail()

// Insert massal (wajib definisikan $fillable di Model)$product = Product::create([
    'name' => 'Pulsa 10k',
    'price' => 11000,
]);

// Update satu model
$product->name = 'Pulsa 20k';$product->save();

// Update atau gagal
$product->updateOrFail(['price' => 21000]);

// Update massal dengan query
Product::where('is_active', false)->update(['price' => 0]);

// Update jika ada, atau buat baru jika belum ada
Product::updateOrCreate(
    ['code' => 'TSEL10'],
    ['name' => 'Telkomsel 10k', 'price' => 11000]
);

```

### Mass Assignment Protection (`$fillable` / `$guarded`)

```php
class Product extends Model
{
    // Daftar kolom yang BOLEH diisi lewat create() / update()
    protected $fillable = ['name', 'code', 'price', 'category_id'];

    // ATAU daftar kolom yang DILARANG diisi (jangan pakai keduanya bersamaan)
    // protected $guarded = ['id'];
}

```

### Examining Attribute Changes

| Method / Properti        | Kegunaan                                                                    |
| ------------------------ | --------------------------------------------------------------------------- |
| **`isDirty()`**          | `true` jika atribut sudah diubah sejak diambil dari DB (belum di-`save()`). |
| **`isClean()`**          | Kebalikan dari `isDirty()`.                                                 |
| **`wasChanged()`**       | `true` jika atribut berubah saat panggilan `save()` terakhir.               |
| **`wasRecentlyCreated`** | `true` jika model baru saja dibuat (`create()` / `firstOrCreate()`).        |
| **`getOriginal()`**      | Mengambil nilai asli atribut sebelum diubah.                                |
| **`getChanges()`**       | Mengambil daftar atribut yang berubah setelah `save()`.                     |
| **`getPrevious()`**      | Mengambil nilai atribut sebelumnya sebelum `save()` terakhir.               |

### Upserts

Insert banyak baris sekaligus, atau update kolom tertentu jika key unik sudah ada:

```php
Product::upsert(
    [
        ['code' => 'TSEL10', 'name' => 'Telkomsel 10k', 'price' => 11000],
        ['code' => 'XL10', 'name' => 'XL 10k', 'price' => 10500],
    ],
    uniqueBy: ['code'],
    update: ['price']
);

```

---

## 7. Deleting Models

| Method               | Kegunaan                                                    | Contoh Sintaks                 |
| -------------------- | ----------------------------------------------------------- | ------------------------------ |
| **`delete()`**       | Hapus instance model (atau query).                          | `$product->delete();`          |
| **`deleteOrFail()`** | Hapus dan lempar exception jika gagal.                      | `$product->deleteOrFail();`    |
| **`destroy()`**      | Hapus langsung berdasarkan primary key tanpa `find()` dulu. | `Product::destroy([1, 2, 3]);` |
| **`forceDelete()`**  | Hapus permanen (saat menggunakan `SoftDeletes`).            | `$product->forceDelete();`     |
| **`forceDestroy()`** | Hapus permanen berdasarkan primary key.                     | `Product::forceDestroy(1);`    |

### Soft Deleting (`SoftDeletes`)

Tambahkan trait `SoftDeletes` di model (butuh kolom `deleted_at` di migration):

```php
use Illuminate\Database\Eloquent\SoftDeletes;

class Product extends Model
{
    use SoftDeletes;
}

```

Query data yang sudah di-_soft delete_:

```php
Product::withTrashed()->get();   // Sertakan data yang sudah dihapus
Product::onlyTrashed()->get();   // Hanya data yang sudah dihapus
$product->restore();             // Kembalikan data yang terhapus$product->trashed();             // Cek apakah model sedang dalam status terhapus

```

---

## 8. Pruning Models

Membersihkan data lama secara berkala dengan trait `Prunable` atau `MassPrunable`:

```php
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\MassPrunable;

class Log extends Model
{
    use MassPrunable;

    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->subMonth());
    }
}

```

Jalankan lewat terminal atau jadwalkan di `routes/console.php`:

```bash
php artisan model:prune

```

---

## 9. Replicating Models

Mendudplikasi model yang sudah ada (belum tersimpan sampai memanggil `save()`):

```php
$copy =$product->replicate()->fill([
    'code' => 'TSEL10_COPY',
]);

$copy->save();

```

---

## 10. Query Scopes

### Local Scopes (`#[Scope]`)

```php
use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;

class Product extends Model
{
    #[Scope]
    protected function active(Builder $query): void
    {
        $query->where('is_active', true);
    }
}

// Pemakaian:
Product::active()->get();

```

### Global Scopes (`Scope` Interface & `#[ScopedBy]`)

```bash
php artisan make:scope ActiveScope

```

Pasang di model dengan atribut `#[ScopedBy([ActiveScope::class])]`, dan lewati jika perlu dengan:

```php
Product::withoutGlobalScope(ActiveScope::class)->get();
Product::withoutGlobalScopes()->get();
Product::withoutGlobalScopesExcept([ActiveScope::class])->get();

```

### Pending Attributes (`withAttributes`)

Menambahkan filter query sekaligus nilai default otomatis saat membuat model lewat scope tersebut:

```php
$drafts = Post::withAttributes(['status' => 'draft'])->get();

```

---

## 11. Comparing Models

Memastikan dua instance merujuk ke record yang sama (primary key, nama tabel, dan koneksi database sama):

```php
if ($post->is($anotherPost)) {
    // Sama
}

if ($post->isNot($anotherPost)) {
    // Berbeda
}

```

---

## 12. Events

Siklus hidup event Eloquent: `retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `trashed`, `forceDeleting`, `forceDeleted`, `restoring`, `restored`, `replicating`.

### Observers

```bash
php artisan make:observer ProductObserver --model=Product

```

Pasang observer langsung di model dengan atribut `#[ObservedBy]`:

```php
use App\Observers\ProductObserver;
use Illuminate\Database\Eloquent\Attributes\ObservedBy;

#[ObservedBy([ProductObserver::class])]
class Product extends Model
{
    // ...
}

```

### Muting Events (Menjalankan tanpa memicu event)

```php
Product::withoutEvents(function () {
    Product::findOrFail(1)->delete();
});

// Atau versi singkat pada satu model:
$product->saveQuietly();
$product->deleteQuietly();$product->forceDeleteQuietly();

```
