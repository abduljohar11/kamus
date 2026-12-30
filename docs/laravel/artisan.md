# Perintah Artisan

> Kumpulan perintah **CLI Artisan** Laravel yang paling sering digunakan saat pengembangan: generate file, database, route, cache, dan debugging.

---

## 1. Menjalankan Server & Debugging

| Perintah                        | Kegunaan                                                                     |
| :------------------------------ | :--------------------------------------------------------------------------- |
| `php artisan serve`             | Menjalankan server lokal (`http://127.0.0.1:8000`).                          |
| `php artisan serve --port=8080` | Menjalankan server lokal di port tertentu.                                   |
| `php artisan tinker`            | Membuka konsol interaktif PHP untuk tes model, query, atau helper langsung.  |
| `php artisan about`             | Melihat ringkasan info aplikasi (versi Laravel, PHP, cache, driver DB, dll). |
| `php artisan env`               | Menampilkan environment aktif saat ini (`local`, `production`, dll).         |
| `php artisan list`              | Menampilkan seluruh daftar perintah Artisan yang tersedia.                   |
| `php artisan help make:model`   | Melihat bantuan dan daftar opsi lengkap dari suatu perintah.                 |

---

## 2. Generate File (`make:*`)

| Perintah                                                          | Kegunaan                                                                                                 |
| :---------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| `php artisan make:model Product`                                  | Membuat file Model di `app/Models/`.                                                                     |
| `php artisan make:model Product -m`                               | Membuat Model sekaligus file Migration.                                                                  |
| `php artisan make:model Product -mfsc`                            | Membuat Model + Migration + Factory + Seeder + Controller.                                               |
| `php artisan make:model Product -mfsr`                            | Sama seperti di atas, tapi Controller bertipe _resource_.                                                |
| `php artisan make:model Product -a`                               | Membuat semua file terkait sekaligus (model, migration, factory, seeder, controller, request, policy).   |
| `php artisan make:controller ProductController`                   | Membuat Controller kosong.                                                                               |
| `php artisan make:controller ProductController --resource`        | Membuat Controller dengan method CRUD (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`). |
| `php artisan make:controller ShowDashboardController --invokable` | Membuat single-action controller (`__invoke`).                                                           |
| `php artisan make:request StoreProductRequest`                    | Membuat FormRequest untuk memisahkan aturan validasi.                                                    |
| `php artisan make:rule CategoryIcon`                              | Membuat custom validation rule di `app/Rules/`.                                                          |
| `php artisan make:middleware CheckRole`                           | Membuat class Middleware baru.                                                                           |
| `php artisan make:enum CategoryType`                              | Membuat PHP Enum di `app/Enums/`.                                                                        |
| `php artisan make:migration create_products_table`                | Membuat file Migration baru.                                                                             |
| `php artisan make:seeder ProductSeeder`                           | Membuat file Seeder untuk data awal.                                                                     |
| `php artisan make:factory ProductFactory`                         | Membuat Factory untuk data dummy/testing.                                                                |
| `php artisan make:policy ProductPolicy --model=Product`           | Membuat Policy otorisasi untuk model.                                                                    |
| `php artisan make:observer ProductObserver --model=Product`       | Membuat Observer untuk event siklus hidup model.                                                         |
| `php artisan make:scope ActiveScope`                              | Membuat Global Query Scope untuk model.                                                                  |

---

## 3. Database & Migration

| Perintah                                    | Kegunaan                                                                     |
| :------------------------------------------ | :--------------------------------------------------------------------------- |
| `php artisan migrate`                       | Menjalankan semua migration yang belum dieksekusi.                           |
| `php artisan migrate:status`                | Mengecek migration mana saja yang sudah/belum jalan.                         |
| `php artisan migrate:rollback`              | Membatalkan batch migration terakhir.                                        |
| `php artisan migrate:rollback --step=2`     | Membatalkan 2 file migration terakhir.                                       |
| `php artisan migrate:fresh`                 | Menghapus **semua tabel** lalu menjalankan ulang semua migration dari awal.  |
| `php artisan migrate:fresh --seed`          | `migrate:fresh` sekaligus langsung menjalankan `DatabaseSeeder`.             |
| `php artisan db:seed`                       | Menjalankan `DatabaseSeeder`.                                                |
| `php artisan db:seed --class=ProductSeeder` | Menjalankan satu class seeder tertentu saja.                                 |
| `php artisan model:show Product`            | Melihat struktur kolom, cast, dan relasi model langsung di terminal.         |
| `php artisan model:prune`                   | Menghapus data lama pada model yang memakai trait `Prunable`/`MassPrunable`. |

---

## 4. Routing & Storage

| Perintah                                 | Kegunaan                                                                                                              |
| :--------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| `php artisan route:list`                 | Menampilkan semua route beserta method, URI, nama, dan controllernya.                                                 |
| `php artisan route:list --path=admin`    | Memfilter daftar route yang mengandung kata `admin`.                                                                  |
| `php artisan route:list --name=products` | Memfilter daftar route berdasarkan nama route.                                                                        |
| `php artisan storage:link`               | Membuat symbolic link dari `public/storage` ke `storage/app/public` (wajib agar file upload bisa diakses di browser). |

---

## 5. Cache & Optimasi

Gunakan saat konfigurasi `.env`, route, atau view terasa tidak berubah, atau sebelum deploy:

| Perintah                     | Kegunaan                                                                               |
| :--------------------------- | :------------------------------------------------------------------------------------- |
| `php artisan optimize:clear` | **Sapujagat**: membersihkan semua cache sekaligus (config, route, view, event, cache). |
| `php artisan config:clear`   | Menghapus cache konfigurasi (`.env` / `config/`).                                      |
| `php artisan route:clear`    | Menghapus cache route.                                                                 |
| `php artisan view:clear`     | Menghapus cache compiled view.                                                         |
| `php artisan cache:clear`    | Menghapus cache aplikasi.                                                              |
| `php artisan optimize`       | Meng-cache config, route, event, dan view untuk performa _production_.                 |

---

## 6. Testing & Queue

| Perintah                                | Kegunaan                                                                         |
| :-------------------------------------- | :------------------------------------------------------------------------------- |
| `php artisan test`                      | Menjalankan semua test (Pest / PHPUnit).                                         |
| `php artisan test --filter=ProductTest` | Menjalankan file atau method test tertentu saja.                                 |
| `php artisan queue:work`                | Menjalankan worker antrean (_queue_) di terminal.                                |
| `php artisan queue:failed`              | Melihat daftar job yang gagal dieksekusi.                                        |
| `php artisan queue:retry all`           | Menjalankan ulang semua job yang gagal.                                          |
| `php artisan key:generate`              | Membuat `APP_KEY` baru di file `.env` (biasanya saat pertama kali setup proyek). |
