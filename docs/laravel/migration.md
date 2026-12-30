# Database: Migrations

> Ringkasan 9 bagian **Migrations** Laravel: pembuatan file, struktur, perintah Artisan, tipe kolom, modifier, index, foreign key, dan event.

## Import dulu

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

```

---

## 1. Introduction

Migration adalah **version control untuk skema database**. Dengan facade `Schema`, kamu bisa membuat, mengubah, dan menghapus tabel/kolom yang konsisten di semua database yang didukung Laravel (SQLite, MySQL, MariaDB, PostgreSQL, SQL Server).

---

## 2. Generating Migrations

| Perintah Artisan                                                         | Kegunaan                                                                                  |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| `php artisan make:migration create_products_table`                       | Membuat file migration baru di `database/migrations/` dengan timestamp otomatis.          |
| `php artisan make:migration add_code_to_products_table --table=products` | Membuat migration untuk mengubah tabel yang sudah ada.                                    |
| `php artisan schema:dump`                                                | Menggabungkan (_squashing_) banyak migration menjadi satu file SQL di `database/schema/`. |
| `php artisan schema:dump --prune`                                        | Menggabungkan migration sekaligus menghapus file migration lama.                          |

---

## 3. Migration Structure

Setiap file migration memiliki dua method utama: `up()` untuk menjalankan perubahan, dan `down()` untuk membatalkannya.

```php
return new class extends Migration
{
    // Opsional: tentukan koneksi database khusus
    // protected $connection = 'sqlite';

    // Opsional: lewati migration secara kondisional
    public function shouldRun(): bool
    {
        return true;
    }

    public function up(): void
    {
        Schema::create('products', function (Blueprint $table) {$table->id();
            $table->string('name');$table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('products');
    }
};

```

---

## 4. Running Migrations

| Perintah Artisan                        | Kegunaan                                                                            |
| --------------------------------------- | ----------------------------------------------------------------------------------- |
| `php artisan migrate`                   | Menjalankan semua migration yang belum dieksekusi.                                  |
| `php artisan migrate --step`            | Menjalankan migration dalam batch terpisah per file.                                |
| `php artisan migrate --pretend`         | Melihat SQL yang akan dijalankan tanpa mengeksekusinya.                             |
| `php artisan migrate --isolated`        | Menjalankan migration secara terisolasi (pakai lock cache).                         |
| `php artisan migrate --force`           | Menjalankan migration di lingkungan _production_.                                   |
| `php artisan migrate:status`            | Melihat status migration mana saja yang sudah/belum jalan.                          |
| `php artisan migrate:rollback`          | Membatalkan batch migration terakhir.                                               |
| `php artisan migrate:rollback --step=3` | Membatalkan 3 migration terakhir.                                                   |
| `php artisan migrate:reset`             | Membatalkan **seluruh** migration.                                                  |
| `php artisan migrate:refresh`           | Rollback semua lalu jalankan ulang `migrate` (tambah `--seed` untuk seeder).        |
| `php artisan migrate:fresh`             | Hapus **semua tabel** lalu jalankan ulang `migrate` (tambah `--seed` untuk seeder). |

---

## 5. Tables

| Method                       | Kegunaan                                 | Contoh Sintaks                                                     |
| ---------------------------- | ---------------------------------------- | ------------------------------------------------------------------ |
| **`Schema::create()`**       | Membuat tabel baru.                      | `Schema::create('products', function (Blueprint $table) { ... });` |
| **`Schema::table()`**        | Mengubah tabel yang sudah ada.           | `Schema::table('products', function (Blueprint $table) { ... });`  |
| **`Schema::rename()`**       | Mengubah nama tabel.                     | `Schema::rename('from', 'to');`                                    |
| **`Schema::drop()`**         | Menghapus tabel (error jika tidak ada).  | `Schema::drop('products');`                                        |
| **`Schema::dropIfExists()`** | Menghapus tabel hanya jika tabelnya ada. | `Schema::dropIfExists('products');`                                |
| **`Schema::hasTable()`**     | Cek apakah tabel sudah ada.              | `Schema::hasTable('products')`                                     |
| **`Schema::hasColumn()`**    | Cek apakah kolom sudah ada di tabel.     | `Schema::hasColumn('products', 'price')`                           |
| **`Schema::hasIndex()`**     | Cek apakah index sudah ada di tabel.     | `Schema::hasIndex('products', ['code'])`                           |

---

## 6. Columns (Part 1): Tipe & Modifier

### Tipe Kolom yang Sering Dipakai

| Method                                                     | Tipe Database / Kegunaan                                  | Contoh Sintaks                             |
| ---------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------ |
| **`id()`**                                                 | Alias `bigIncrements('id')` (auto-increment primary key). | `$table->id();`                            |
| **`bigInteger()` / `integer()`**                           | Angka bulat besar / standar (`BIGINT` / `INT`).           | `$table->integer('price');`                |
| **`mediumInteger()` / `smallInteger()` / `tinyInteger()`** | Angka bulat ukuran menengah / kecil / sangat kecil.       | `$table->tinyInteger('order');`            |
| **`unsignedBigInteger()`**                                 | Angka bulat besar non-negatif (biasanya foreign key).     | `$table->unsignedBigInteger('parent_id');` |
| **`boolean()`**                                            | Nilai `true` / `false`.                                   | `$table->boolean('is_active');`            |
| **`string()`**                                             | Teks pendek (`VARCHAR`, default 255).                     | `$table->string('name', 100);`             |
| **`text()` / `mediumText()` / `longText()`**               | Teks panjang (`TEXT`, dll).                               | `$table->text('description');`             |
| **`tinyText()`**                                           | Teks sangat pendek (maks 255 byte).                       | `$table->tinyText('note');`                |
| **`binary()`**                                             | Data biner (`BLOB` / `VARBINARY`).                        | `$table->binary('photo');`                 |
| **`json()` / `jsonb()`**                                   | Kolom JSON.                                               | `$table->json('meta');`                    |
| **`uuid()` / `ulid()`**                                    | String UUID / ULID.                                       | `$table->uuid('external_id');`             |
| **`morphs()` / `uuidMorphs()` / `ulidMorphs()`**           | Pasangan kolom polymorphic (`*_id` & `*_type`).           | `$table->morphs('taggable');`              |
| **`timestamps()`**                                         | Kolom `created_at` dan `updated_at` otomatis.             | `$table->timestamps();`                    |
| **`softDeletes()`**                                        | Kolom `deleted_at` untuk fitur _soft delete_.             | `$table->softDeletes();`                   |
| **`rememberToken()`**                                      | Kolom `remember_token` (`VARCHAR(100) NULL`).             | `$table->rememberToken();`                 |

### Column Modifiers

| Modifier             | Kegunaan                                                                  | Contoh Sintaks                                       |
| -------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------- |
| **`->nullable()`**   | Mengizinkan nilai `NULL`.                                                 | `$table->string('icon')->nullable();`                |
| **`->default()`**    | Menentukan nilai default kolom.                                           | `$table->boolean('is_active')->default(true);`       |
| **`->after('col')`** | Menempatkan kolom baru setelah kolom tertentu (MySQL/MariaDB).            | `$table->string('code')->after('name');`             |
| **`->first()`**      | Menempatkan kolom baru di posisi paling awal (MySQL/MariaDB).             | `$table->string('code')->first();`                   |
| **`->comment()`**    | Menambahkan komentar deskripsi pada kolom.                                | `$table->integer('price')->comment('Dalam Rupiah');` |
| **`->unsigned()`**   | Menjadikan kolom angka non-negatif.                                       | `$table->integer('stock')->unsigned();`              |
| **`->instant()`**    | Menggunakan algoritma `INSTANT` MySQL agar tambah kolom tanpa _downtime_. | `$table->string('note')->nullable()->instant();`     |

---

## 7. Columns (Part 2): Ubah, Ganti Nama & Hapus

```php
Schema::table('products', function (Blueprint $table) {
    // Mengubah tipe/atribut kolom yang sudah ada (->change())
    $table->string('name', 150)->nullable()->change();

    // Mengganti nama kolom
    $table->renameColumn('desc', 'description');

    // Menghapus satu atau banyak kolom
    $table->dropColumn('old_column');$table->dropColumn(['col_a', 'col_b']);

    // Alias drop bawaan Laravel
    $table->dropTimestamps();$table->dropSoftDeletes();
    $table->dropRememberToken();$table->dropMorphs('taggable');
});

```

---

## 8. Indexes & Foreign Key Constraints

### Indexes

| Method                             | Kegunaan                                              | Contoh Sintaks                       |
| ---------------------------------- | ----------------------------------------------------- | ------------------------------------ |
| **`primary()`**                    | Menetapkan primary key (tunggal atau gabungan).       | `$table->primary(['id', 'code']);`   |
| **`unique()`**                     | Memastikan nilai kolom tidak ada yang duplikat.       | `$table->string('code')->unique();`  |
| **`index()`**                      | Menambah index biasa untuk mempercepat query `WHERE`. | `$table->index('category_id');`      |
| **`fullText()`**                   | Index pencarian _full-text_.                          | `$table->fullText('description');`   |
| **`spatialIndex()`**               | Index untuk kolom geometri/spasial.                   | `$table->spatialIndex('location');`  |
| **`renameIndex()`**                | Mengganti nama index.                                 | `$table->renameIndex('from', 'to');` |
| **`dropIndex()` / `dropUnique()`** | Menghapus index berdasarkan nama atau array kolom.    | `$table->dropUnique(['code']);`      |

### Foreign Key Constraints

```php
Schema::table('products', function (Blueprint $table) {
    // Cara singkat dengan foreignId + constrained
    $table->foreignId('category_id')
          ->constrained('categories')
          ->cascadeOnDelete()   // atau restrictOnDelete(), nullOnDelete(), noActionOnDelete()
          ->cascadeOnUpdate();

    // Foreign key opsional (nullable)
    $table->foreignId('parent_id')
          ->nullable()
          ->constrained('categories')
          ->nullOnDelete();

    // Menghapus foreign key
    $table->dropForeign(['category_id']);
});

```

---

## 9. Events

Laravel memicu event siklus hidup migration (mengimplementasikan `Illuminate\Contracts\Database\Events\MigrationEvent`):

- `MigrationsStarted` / `MigrationsEnded` — saat seluruh proses `migrate` mulai/selesai.
- `MigrationStarted` / `MigrationEnded` — saat satu file migration mulai/selesai.
- `MigrationFailed` — saat sebuah migration gagal.
- `NoPendingMigrations` — saat tidak ada migration baru yang perlu dijalankan.
- `DatabaseRefreshed` — saat `migrate:fresh` atau `migrate:refresh` selesai.
- `SchemaDumped` / `SchemaLoaded` — saat dump atau load file schema SQL.
