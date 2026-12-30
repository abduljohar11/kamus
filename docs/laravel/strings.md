# Strings (`Str`)

> Ringkasan helper manipulasi string di Laravel menggunakan `Illuminate\Support\Str` maupun gaya _fluent_ `Str::of(...)`.

## Import dulu

```php
use Illuminate\Support\Str;

```

---

## 1. Membuat & Mengubah Format

| Method                                  | Kegunaan                                                | Contoh Sintaks                                                 |
| --------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------- |
| **`Str::slug()`**                       | Mengubah teks menjadi format URL ramah (_slug_).        | `Str::slug('Pulsa Telkomsel 10K');` // `'pulsa-telkomsel-10k'` |
| **`Str::camel()`**                      | Mengubah ke format `camelCase`.                         | `Str::camel('foo_bar');` // `'fooBar'`                         |
| **`Str::snake()`**                      | Mengubah ke format `snake_case`.                        | `Str::snake('fooBar');` // `'foo_bar'`                         |
| **`Str::kebab()`**                      | Mengubah ke format `kebab-case`.                        | `Str::kebab('fooBar');` // `'foo-bar'`                         |
| **`Str::studly()`**                     | Mengubah ke format `StudlyCase` / `PascalCase`.         | `Str::studly('foo_bar');` // `'FooBar'`                        |
| **`Str::title()`**                      | Kapitalisasi huruf pertama setiap kata.                 | `Str::title('selamat datang');` // `'Selamat Datang'`          |
| **`Str::headline()`**                   | Mengubah `snake_case` / `camelCase` jadi judul rapi.    | `Str::headline('product_type');` // `'Product Type'`           |
| **`Str::lower()` / `Str::upper()`**     | Mengubah semua huruf ke kecil / besar.                  | `Str::upper('halo');` // `'HALO'`                              |
| **`Str::ucfirst()` / `Str::lcfirst()`** | Kapital / kecilkan huruf pertama saja.                  | `Str::ucfirst('laravel');` // `'Laravel'`                      |
| **`Str::ascii()`**                      | Mengubah karakter aksen/non-ASCII ke ASCII terdekat.    | `Str::ascii('û');` // `'u'`                                    |
| **`Str::plural()` / `Str::singular()`** | Mengubah kata bahasa Inggris ke bentuk jamak / tunggal. | `Str::plural('product');` // `'products'`                      |

---

## 2. Pengecekan (Return `true` / `false`)

| Method                                | Kegunaan                                                 | Contoh Sintaks                                     |
| ------------------------------------- | -------------------------------------------------------- | -------------------------------------------------- |
| **`Str::contains()`**                 | Cek apakah string mengandung kata tertentu (bisa array). | `Str::contains('Halo dunia', 'dunia');` // `true`  |
| **`Str::containsAll()`**              | Cek apakah mengandung **semua** kata yang diberikan.     | `Str::containsAll('a b c', ['a', 'c']);` // `true` |
| **`Str::startsWith()`**               | Cek apakah diawali teks tertentu.                        | `Str::startsWith('081234', '08');` // `true`       |
| **`Str::endsWith()`**                 | Cek apakah diakhiri teks tertentu.                       | `Str::endsWith('icon.png', '.png');` // `true`     |
| **`Str::is()`**                       | Cek kecocokan pola dengan wildcard `*`.                  | `Str::is('admin/*', 'admin/products');` // `true`  |
| **`Str::isJson()`**                   | Cek apakah string berupa JSON yang valid.                | `Str::isJson('{"ok":true}');` // `true`            |
| **`Str::isUuid()` / `Str::isUlid()`** | Cek apakah string berupa UUID / ULID valid.              | `Str::isUuid($id);`                                |
| **`Str::isUrl()`**                    | Cek apakah string berupa URL valid.                      | `Str::isUrl('https://laravel.com');` // `true`     |
| **`Str::length()`**                   | Menghitung jumlah karakter (aman untuk multibyte/UTF-8). | `Str::length('Laravel');` // `7`                   |

---

## 3. Memotong, Mengganti & Membersihkan

| Method                                           | Kegunaan                                                          | Contoh Sintaks                                          |
| ------------------------------------------------ | ----------------------------------------------------------------- | ------------------------------------------------------- |
| **`Str::limit()`**                               | Memotong string sesuai batas karakter.                            | `Str::limit('Teks sangat panjang...', 10);`             |
| **`Str::words()`**                               | Memotong string sesuai batas jumlah kata.                         | `Str::words('Satu dua tiga empat', 2);`                 |
| **`Str::after()` / `Str::afterLast()`**          | Ambil teks **setelah** kemunculan pertama / terakhir.             | `Str::afterLast('App\Models\User', '\\');` // `'User'`  |
| **`Str::before()` / `Str::beforeLast()`**        | Ambil teks **sebelum** kemunculan pertama / terakhir.             | `Str::before('user@mail.com', '@');` // `'user'`        |
| **`Str::between()`**                             | Ambil teks di antara dua penanda.                                 | `Str::between('This is [test]', '[', ']');` // `'test'` |
| **`Str::replace()`**                             | Mengganti semua kemunculan teks.                                  | `Str::replace('lama', 'baru', $text);`                  |
| **`Str::replaceFirst()` / `Str::replaceLast()`** | Mengganti kemunculan pertama / terakhir saja.                     | `Str::replaceFirst('a', 'b', 'aba');` // `'bba'`        |
| **`Str::remove()`**                              | Menghapus karakter / kata tertentu.                               | `Str::remove('e', 'Peter Piper');`                      |
| **`Str::squish()`**                              | Menghapus spasi berlebih di awal, akhir, dan tengah.              | `Str::squish('  halo   dunia  ');` // `'halo dunia'`    |
| **`Str::trim()`**                                | Menghapus spasi/karakter di awal & akhir.                         | `Str::trim('  halo  ');` // `'halo'`                    |
| **`Str::mask()`**                                | Menyembunyikan sebagian karakter (cocok untuk no HP/email).       | `Str::mask('081234567890', '*', 4, 4);`                 |
| **`Str::padLeft()` / `Str::padRight()`**         | Menambah karakter pengisi di kiri / kanan.                        | `Str::padLeft('5', 4, '0');` // `'0005'`                |
| **`Str::start()` / `Str::finish()`**             | Pastikan teks diawali / diakhiri karakter tertentu (tidak ganda). | `Str::start('users', '/');` // `'/users'`               |
| **`Str::substr()`**                              | Memotong string berdasarkan posisi index.                         | `Str::substr('Laravel', 0, 4);` // `'Lara'`             |

---

## 4. Random, ID & Token

| Method                | Kegunaan                                            | Contoh Sintaks          |
| --------------------- | --------------------------------------------------- | ----------------------- |
| **`Str::random()`**   | Membuat string acak sesuai panjang yang diinginkan. | `Str::random(16);`      |
| **`Str::password()`** | Membuat password acak yang kuat.                    | `Str::password(12);`    |
| **`Str::uuid()`**     | Membuat UUID v4 baru.                               | `(string) Str::uuid();` |
| **`Str::ulid()`**     | Membuat ULID baru (terurut berdasarkan waktu).      | `(string) Str::ulid();` |

---

## 5. Gaya Fluent (`Str::of()`)

Bisa menggabungkan banyak method secara berurutan (chaining) tanpa menulis variabel berulang:

```php
$slug = Str::of('  Pulsa Telkomsel 10.000  ')
    ->squish()
    ->lower()
    ->replace('.', '')
    ->slug('-');
// Hasil: 'pulsa-telkomsel-10000'

```
