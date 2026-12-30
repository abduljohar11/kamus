# Database: Query Builder

> Ringkasan 16 bagian **Query Builder** Laravel: nama method, kegunaan, dan contoh sintaks singkat.

## Import dulu

```php
use Illuminate\Support\Facades\DB;

```

---

## 1. Introduction

Query Builder menyediakan antarmuka yang _fluent_ untuk membuat dan menjalankan query database dengan proteksi **PDO parameter binding** terhadap SQL injection.

> **Catatan keamanan:** Nama kolom dan operator SQL tetap harus divalidasi jika berasal dari input pengguna.

---

## 2. Running Database Queries

| Method              | Kegunaan                                                                     | Contoh Sintaks                                                      |
| ------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **`get()`**         | Mengambil semua baris hasil query (`Collection` berisi objek `stdClass`).    | `DB::table('users')->get();`                                        |
| **`first()`**       | Mengambil 1 baris pertama (atau `null` jika tidak ada).                      | `DB::table('users')->where('id', 1)->first();`                      |
| **`firstOrFail()`** | Sama seperti `first()`, tapi melempar `RecordNotFoundException` jika kosong. | `DB::table('users')->where('id', 1)->firstOrFail();`                |
| **`value()`**       | Mengambil 1 nilai kolom saja dari baris pertama.                             | `DB::table('users')->where('id', 1)->value('email');`               |
| **`soleValue()`**   | Mengambil 1 nilai kolom dan memastikan hanya ada tepat 1 baris hasil.        | `DB::table('users')->where('code', 'A1')->soleValue('name');`       |
| **`pluck()`**       | Mengambil array/collection berisi nilai satu kolom (bisa dengan key).        | `DB::table('users')->pluck('name', 'id');`                          |
| **`exists()`**      | Mengecek apakah minimal ada 1 baris yang cocok (`true`/`false`).             | `DB::table('users')->where('email', $e)->exists();`                 |
| **`doesntExist()`** | Kebalikan dari `exists()`.                                                   | `DB::table('users')->where('email', $e)->doesntExist();`            |
| **`chunk()`**       | Memproses data dalam potongan kecil (hemat memori).                          | `DB::table('users')->orderBy('id')->chunk(100, fn ($rows) => ...);` |
| **`chunkById()`**   | Seperti `chunk()`, tapi aman jika ada update data saat proses iterasi.       | `DB::table('users')->chunkById(100, fn ($rows) => ...);`            |
| **`lazy()`**        | Streaming hasil satu per satu menggunakan _PHP generator_.                   | `DB::table('users')->orderBy('id')->lazy();`                        |
| **`lazyById()`**    | Streaming hasil satu per satu berdasarkan `id` (aman saat update).           | `DB::table('users')->lazyById();`                                   |

### Aggregates

| Method        | Kegunaan                   | Contoh Sintaks                         |
| ------------- | -------------------------- | -------------------------------------- |
| **`count()`** | Menghitung jumlah baris.   | `DB::table('products')->count();`      |
| **`max()`**   | Mengambil nilai tertinggi. | `DB::table('products')->max('price');` |
| **`min()`**   | Mengambil nilai terendah.  | `DB::table('products')->min('price');` |
| **`avg()`**   | Menghitung rata-rata.      | `DB::table('products')->avg('price');` |
| **`sum()`**   | Menjumlahkan nilai kolom.  | `DB::table('orders')->sum('total');`   |

---

## 3. Select Statements

| Method            | Kegunaan                                                       | Contoh Sintaks                                                      |
| ----------------- | -------------------------------------------------------------- | ------------------------------------------------------------------- |
| **`select()`**    | Menentukan kolom apa saja yang diambil (mendukung alias `as`). | `DB::table('users')->select('name', 'email as user_email')->get();` |
| **`addSelect()`** | Menambahkan kolom tambahan ke query `select()` yang sudah ada. | `$query->addSelect('age')->get();`                                  |
| **`distinct()`**  | Menghilangkan baris duplikat pada hasil query.                 | `DB::table('categories')->select('icon')->distinct()->get();`       |

---

## 4. Raw Expressions

| Method                              | Kegunaan                                                            | Contoh Sintaks                                          |
| ----------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------- |
| **`DB::raw()`**                     | Menyisipkan ekspresi SQL mentah.                                    | `DB::raw('count(*) as user_count')`                     |
| **`selectRaw()`**                   | Menulis ekspresi SQL mentah di bagian `SELECT` (mendukung binding). | `->selectRaw('price * ? as price_with_tax', [1.11])`    |
| **`whereRaw()` / `orWhereRaw()`**   | Menulis kondisi SQL mentah di bagian `WHERE`.                       | `->whereRaw('price > IF(state = "TX", ?, 100)', [200])` |
| **`havingRaw()` / `orHavingRaw()`** | Menulis kondisi SQL mentah di bagian `HAVING`.                      | `->havingRaw('SUM(price) > ?', [2500])`                 |
| **`orderByRaw()`**                  | Mengurutkan dengan ekspresi SQL mentah.                             | `->orderByRaw('updated_at - created_at DESC')`          |
| **`groupByRaw()`**                  | Mengelompokkan dengan ekspresi SQL mentah.                          | `->groupByRaw('city, state')`                           |

---

## 5. Joins

| Method                                    | Kegunaan                                                       | Contoh Sintaks                                               |
| ----------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------ |
| **`join()`**                              | Inner join antar tabel.                                        | `->join('contacts', 'users.id', '=', 'contacts.user_id')`    |
| **`leftJoin()`**                          | Left join (ambil semua baris tabel kiri).                      | `->leftJoin('posts', 'users.id', '=', 'posts.user_id')`      |
| **`rightJoin()`**                         | Right join (ambil semua baris tabel kanan).                    | `->rightJoin('posts', 'users.id', '=', 'posts.user_id')`     |
| **`crossJoin()`**                         | Cross join (kombinasi semua baris).                            | `->crossJoin('colors')`                                      |
| **`joinSub()` / `leftJoinSub()`**         | Join dengan hasil subquery.                                    | `->joinSub($latestPosts, 'latest_posts', fn ($join) => ...)` |
| **`joinLateral()` / `leftJoinLateral()`** | Lateral join subquery (PostgreSQL, MySQL 8.0.14+, SQL Server). | `->joinLateral($latestPosts, 'latest_posts')`                |

---

## 6. Unions

| Method           | Kegunaan                                              | Contoh Sintaks                      |
| ---------------- | ----------------------------------------------------- | ----------------------------------- |
| **`union()`**    | Menggabungkan dua query dan menghapus baris duplikat. | `$first->union($second)->get();`    |
| **`unionAll()`** | Menggabungkan dua query tanpa menghapus duplikat.     | `$first->unionAll($second)->get();` |

---

## 7. Basic Where Clauses

| Method                                     | Kegunaan                                                       | Contoh Sintaks                                        |
| ------------------------------------------ | -------------------------------------------------------------- | ----------------------------------------------------- |
| **`where()`**                              | Kondisi dasar (`=`, `>`, `<`, `like`, dll).                    | `->where('status', 'aktif')`                          |
| **`orWhere()`**                            | Kondisi logika `OR`.                                           | `->orWhere('name', 'Admin')`                          |
| **`whereNot()` / `orWhereNot()`**          | Menegasi (membalik) kondisi `WHERE`.                           | `->whereNot(fn ($q) => $q->where('price', '>', 100))` |
| **`whereAny()`**                           | Cocok jika **salah satu** kolom memenuhi kondisi (`OR`).       | `->whereAny(['name', 'email'], 'like', "%{$s}%")`     |
| **`whereAll()`**                           | Cocok jika **semua** kolom memenuhi kondisi (`AND`).           | `->whereAll(['name', 'title'], 'like', "%{$s}%")`     |
| **`whereNone()`**                          | Cocok jika **tidak ada satu pun** kolom yang memenuhi kondisi. | `->whereNone(['name', 'desc'], 'like', '%spam%')`     |
| **`whereLike()` / `whereNotLike()`**       | Pencarian pola `LIKE` (case-insensitive default).              | `->whereLike('name', '%pulsa%')`                      |
| **`whereNull()` / `whereNotNull()`**       | Cek kolom bernilai `NULL` atau tidak `NULL`.                   | `->whereNull('parent_id')`                            |
| **`whereIn()` / `whereNotIn()`**           | Cek nilai ada / tidak ada dalam array.                         | `->whereIn('id', [1, 2, 3])`                          |
| **`whereBetween()` / `whereNotBetween()`** | Cek nilai berada di dalam / luar rentang.                      | `->whereBetween('price', [1000, 5000])`               |
| **`whereBetweenColumns()`**                | Cek sebuah kolom berada di antara dua kolom lain.              | `->whereBetweenColumns('val', ['min', 'max'])`        |
| **`whereValueBetween()`**                  | Cek sebuah nilai berada di antara dua kolom.                   | `->whereValueBetween(100, ['min', 'max'])`            |
| **`whereColumn()`**                        | Membandingkan nilai antar dua kolom.                           | `->whereColumn('updated_at', '>', 'created_at')`      |
| **`whereJsonContains()`**                  | Cek apakah kolom JSON mengandung nilai tertentu.               | `->whereJsonContains('options->lang', 'id')`          |
| **`whereJsonDoesntContain()`**             | Kebalikan dari `whereJsonContains()`.                          | `->whereJsonDoesntContain('options->lang', 'en')`     |
| **`whereJsonContainsKey()`**               | Cek apakah key tertentu ada di dalam kolom JSON.               | `->whereJsonContainsKey('options->theme')`            |
| **`whereJsonLength()`**                    | Cek panjang array di dalam kolom JSON.                         | `->whereJsonLength('options->tags', '>', 1)`          |

### Logical Grouping

Gunakan closure untuk membuat tanda kurung `(...)` agar logika `AND` dan `OR` tidak tertukar:

```php
DB::table('users')
    ->where('active', true)
    ->where(function ($query) {$query->where('role', 'admin')
              ->orWhere('role', 'editor');
    })
    ->get();

```

---

## 8. Advanced Where Clauses

| Method                                      | Kegunaan                                                       | Contoh Sintaks                                                        |
| ------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------- |
| **`whereExists()`**                         | Filter baris yang memiliki hasil pada subquery `EXISTS`.       | `->whereExists(fn ($q) => $q->select(DB::raw(1))->from('orders')...)` |
| **`whereFullText()` / `orWhereFullText()`** | Pencarian _full-text_ pada kolom yang memiliki index fulltext. | `->whereFullText('bio', 'developer')`                                 |
| **`whereVectorSimilarTo()`**                | Pencarian kemiripan vektor (pgvector / PostgreSQL).            | `->whereVectorSimilarTo('embedding', $vec, minSimilarity: 0.4)`       |
| **`selectVectorDistance()`**                | Menghitung jarak vektor sebagai kolom hasil.                   | `->selectVectorDistance('embedding', $vec, as: 'distance')`           |
| **`whereVectorDistanceLessThan()`**         | Filter jarak vektor di bawah batas tertentu.                   | `->whereVectorDistanceLessThan('embedding', $vec, 0.5)`               |
| **`orderByVectorDistance()`**               | Mengurutkan hasil berdasarkan jarak vektor terdekat.           | `->orderByVectorDistance('embedding', $vec)`                          |

---

## 9. Ordering, Grouping, Limit and Offset

| Method                             | Kegunaan                                             | Contoh Sintaks                                        |
| ---------------------------------- | ---------------------------------------------------- | ----------------------------------------------------- |
| **`orderBy()` / `orderByDesc()`**  | Mengurutkan hasil (`asc` / `desc`).                  | `->orderByDesc('created_at')`                         |
| **`latest()` / `oldest()`**        | Urutkan terbaru / terlama (default `created_at`).    | `->latest()`                                          |
| **`inRandomOrder()`**              | Mengurutkan hasil secara acak.                       | `->inRandomOrder()`                                   |
| **`inOrderOf()`**                  | Mengurutkan berdasarkan urutan nilai array tertentu. | `->inOrderOf('status', ['urgent', 'open', 'closed'])` |
| **`reorder()` / `reorderDesc()`**  | Menghapus urutan sebelumnya dan mengganti yang baru. | `->reorderDesc('id')`                                 |
| **`groupBy()`**                    | Mengelompokkan baris berdasarkan kolom.              | `->groupBy('category_id')`                            |
| **`having()` / `havingBetween()`** | Filter hasil setelah `groupBy()`.                    | `->having('total', '>', 1000)`                        |
| **`limit()` / `take()`**           | Membatasi jumlah baris yang diambil.                 | `->limit(10)`                                         |
| **`offset()` / `skip()`**          | Melewati sejumlah baris pertama.                     | `->offset(20)->limit(10)`                             |

---

## 10. Conditional Clauses (`when`)

Menambahkan kondisi query secara dinamis tanpa menulis banyak blok `if`:

```php
$search =$request->input('search');

$products = DB::table('products')
    ->when($search, function ($query,$search) {
        $query->whereLike('name', "\%{$search}%");
    }, function ($query) {
        // Opsional: dijalankan jika kondisi falsy
        $query->orderBy('name');
    })
    ->get();

```

---

## 11. Insert Statements

| Method                 | Kegunaan                                                         | Contoh Sintaks                                                                     |
| ---------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **`insert()`**         | Menyimpan satu atau banyak baris sekaligus.                      | `DB::table('users')->insert(['email' => 'a@b.com']);`                              |
| **`insertOrIgnore()`** | Insert data dan abaikan jika terjadi error duplikat.             | `DB::table('users')->insertOrIgnore([...]);`                                       |
| **`insertGetId()`**    | Insert data lalu langsung mengembalikan auto-increment `id`.     | `$id = DB::table('users')->insertGetId([...]);`                                    |
| **`insertUsing()`**    | Insert data dari hasil subquery `SELECT`.                        | `DB::table('archive')->insertUsing(['id'], $subQuery);`                            |
| **`upsert()`**         | Insert baru, atau update kolom tertentu jika key unik sudah ada. | `DB::table('flights')->upsert($rows, uniqueBy: ['departure'], update: ['price']);` |

---

## 12. Update Statements

| Method                                    | Kegunaan                                                 | Contoh Sintaks                                                                 |
| ----------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **`update()`**                            | Memperbarui baris yang cocok dengan `where()`.           | `DB::table('users')->where('id', 1)->update(['active' => 1]);`                 |
| **`updateOrInsert()`**                    | Update jika data cocok, atau insert baru jika belum ada. | `DB::table('users')->updateOrInsert(['email' => 'a@b.com'], ['name' => 'A']);` |
| **`increment()` / `decrement()`**         | Menambah / mengurangi nilai kolom angka.                 | `DB::table('products')->increment('stock', 5);`                                |
| **`incrementEach()` / `decrementEach()`** | Menambah / mengurangi beberapa kolom angka sekaligus.    | `DB::table('stats')->incrementEach(['views' => 1, 'hits' => 1]);`              |

### Updating JSON Columns

Gunakan operator panah `->` untuk mengubah nilai di dalam kolom JSON:

```php
DB::table('users')
    ->where('id', 1)
    ->update(['options->enabled' => true]);

```

---

## 13. Delete Statements

```php
// Hapus baris tertentu dengan where
DB::table('products')->where('id', 10)->delete();

// Hapus semua baris (hati-hati!)
DB::table('logs')->delete();

```

---

## 14. Pessimistic Locking

Digunakan di dalam **database transaction** untuk mencegah _race condition_ (misalnya saat memotong saldo atau stok):

| Method                     | Kegunaan                                                           | Contoh Sintaks                                    |
| -------------------------- | ------------------------------------------------------------------ | ------------------------------------------------- |
| **`sharedLock()`**         | Lock baca: data tidak bisa diubah transaksi lain sampai commit.    | `->where('id', 1)->sharedLock()->first()`         |
| **`lockForUpdate()`**      | Lock eksklusif: data tidak bisa diubah maupun dibaca lock lain.    | `->where('id', 1)->lockForUpdate()->first()`      |
| **`lockForNoKeyUpdate()`** | Lock lebih ringan khusus PostgreSQL (tidak memblokir foreign key). | `->where('id', 1)->lockForNoKeyUpdate()->first()` |

---

## 15. Reusable Query Components

| Method       | Kegunaan                                                                  | Contoh Sintaks                                                    |
| ------------ | ------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **`tap()`**  | Menerapkan objek filter/query ke builder tanpa memutus chaining.          | `DB::table('flights')->tap(new DestinationFilter($dest))->get();` |
| **`pipe()`** | Mengeksekusi objek komponen dan mengembalikan hasilnya (misal paginator). | `DB::table('flights')->pipe(new PaginatePipe);`                   |

---

## 16. Debugging

| Method             | Kegunaan                                                                | Contoh Sintaks                                      |
| ------------------ | ----------------------------------------------------------------------- | --------------------------------------------------- |
| **`dump()`**       | Menampilkan SQL dan array _bindings_ tanpa menghentikan eksekusi.       | `DB::table('users')->where('id', 1)->dump();`       |
| **`dd()`**         | Menampilkan SQL dan _bindings_, lalu menghentikan eksekusi.             | `DB::table('users')->where('id', 1)->dd();`         |
| **`dumpRawSql()`** | Menampilkan SQL utuh (nilai binding sudah disubstitusi) tanpa berhenti. | `DB::table('users')->where('id', 1)->dumpRawSql();` |
| **`ddRawSql()`**   | Menampilkan SQL utuh lalu menghentikan eksekusi.                        | `DB::table('users')->where('id', 1)->ddRawSql();`   |
