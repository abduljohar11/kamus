# Available Validation Rules

> Daftar lengkap aturan validasi Laravel: nama, kegunaan, dan contoh sintaks singkat.

---

## Booleans

| Rule              | Kegunaan                                                                                                       | Contoh Sintaks                          |
| :---------------- | :------------------------------------------------------------------------------------------------------------- | :-------------------------------------- |
| **`accepted`**    | Wajib bernilai `"yes"`, `"on"`, `1`, `"1"`, `true`, atau `"true"`. Cocok untuk persetujuan syarat & ketentuan. | `'terms' => 'accepted'`                 |
| **`accepted_if`** | Wajib bernilai _accepted_ jika field lain sama dengan nilai tertentu.                                          | `'terms' => 'accepted_if:is_new,true'`  |
| **`boolean`**     | Harus berupa nilai boolean (`true`, `false`, `1`, `0`, `"1"`, `"0"`).                                          | `'is_active' => 'boolean'`              |
| **`declined`**    | Wajib bernilai `"no"`, `"off"`, `0`, `"0"`, `false`, atau `"false"`.                                           | `'opt_out' => 'declined'`               |
| **`declined_if`** | Wajib bernilai _declined_ jika field lain sama dengan nilai tertentu.                                          | `'opt_out' => 'declined_if:role,admin'` |

---

## Strings

| Rule                    | Kegunaan                                                                                   | Contoh Sintaks                                 |
| :---------------------- | :----------------------------------------------------------------------------------------- | :--------------------------------------------- |
| **`active_url`**        | URL harus memiliki record DNS `A` atau `AAAA` yang valid.                                  | `'website' => 'active_url'`                    |
| **`alpha`**             | Hanya boleh berisi huruf (Unicode).                                                        | `'name' => 'alpha'`                            |
| **`alpha_dash`**        | Boleh huruf, angka, strip (`-`), dan garis bawah (`_`).                                    | `'slug' => 'alpha_dash'`                       |
| **`alpha_num`**         | Hanya boleh huruf dan angka.                                                               | `'username' => 'alpha_num'`                    |
| **`ascii`**             | Hanya boleh berisi karakter ASCII (7-bit).                                                 | `'code' => 'ascii'`                            |
| **`confirmed`**         | Harus punya field pasangan berakhiran `_confirmation` yang nilainya sama.                  | `'password' => 'confirmed'`                    |
| **`current_password`**  | Wajib cocok dengan password user yang sedang login.                                        | `'old_password' => 'current_password'`         |
| **`different`**         | Nilainya harus berbeda dari field lain yang ditentukan.                                    | `'new_pass' => 'different:old_pass'`           |
| **`doesnt_start_with`** | Tidak boleh diawali salah satu nilai yang ditentukan.                                      | `'username' => 'doesnt_start_with:admin,root'` |
| **`doesnt_end_with`**   | Tidak boleh diakhiri salah satu nilai yang ditentukan.                                     | `'file' => 'doesnt_end_with:.exe,.bat'`        |
| **`email`**             | Harus berupa format alamat email yang valid.                                               | `'email' => 'email'`                           |
| **`ends_with`**         | Wajib diakhiri salah satu nilai yang ditentukan.                                           | `'email' => 'ends_with:@gmail.com'`            |
| **`enum`**              | Nilai harus cocok dengan salah satu case pada PHP Enum.                                    | `'type' => [new Enum(CategoryType::class)]`    |
| **`hex_color`**         | Harus berupa kode warna heksadesimal yang valid (`#fff`, `#2563eb`).                       | `'color' => 'hex_color'`                       |
| **`in`**                | Nilai harus ada di dalam daftar yang diberikan.                                            | `'status' => 'in:aktif,nonaktif'`              |
| **`ip`**                | Harus berupa alamat IP yang valid (`ipv4` atau `ipv6` juga tersedia).                      | `'ip_address' => 'ip'`                         |
| **`json`**              | Harus berupa string JSON yang valid.                                                       | `'payload' => 'json'`                          |
| **`lowercase`**         | Semua karakter string harus huruf kecil.                                                   | `'username' => 'lowercase'`                    |
| **`mac_address`**       | Harus berupa alamat MAC yang valid.                                                        | `'mac' => 'mac_address'`                       |
| **`max`**               | Panjang maksimal karakter untuk string.                                                    | `'description' => 'max:500'`                   |
| **`min`**               | Panjang minimal karakter untuk string.                                                     | `'password' => 'min:8'`                        |
| **`not_in`**            | Nilai tidak boleh ada di dalam daftar yang diberikan.                                      | `'username' => 'not_in:admin,root'`            |
| **`regex`**             | Harus cocok dengan pola _regular expression_.                                              | `'phone' => ['regex:/^[0-9]+$/']`              |
| **`not_regex`**         | Tidak boleh cocok dengan pola _regular expression_.                                        | `'name' => ['not_regex:/[0-9]/']`              |
| **`same`**              | Nilainya harus sama persis dengan field lain yang ditentukan.                              | `'pin_confirm' => 'same:pin'`                  |
| **`size`**              | Panjang string harus tepat sejumlah nilai tertentu.                                        | `'otp' => 'size:6'`                            |
| **`starts_with`**       | Wajib diawali salah satu nilai yang ditentukan.                                            | `'phone' => 'starts_with:08,62'`               |
| **`string`**            | Harus bertipe data string.                                                                 | `'name' => 'string'`                           |
| **`uppercase`**         | Semua karakter string harus huruf besar.                                                   | `'code' => 'uppercase'`                        |
| **`url`**               | Harus berupa format URL yang valid.                                                        | `'link' => 'url'`                              |
| **`ulid`**              | Harus berupa ULID (_Universally Unique Lexicographically Sortable Identifier_) yang valid. | `'id' => 'ulid'`                               |
| **`uuid`**              | Harus berupa UUID yang valid.                                                              | `'id' => 'uuid'`                               |

---

## Numbers

| Rule                 | Kegunaan                                                                 | Contoh Sintaks                      |
| :------------------- | :----------------------------------------------------------------------- | :---------------------------------- |
| **`between`**        | Nilai angka harus berada di antara `min` dan `max` (inklusif).           | `'age' => 'between:18,60'`          |
| **`decimal`**        | Harus berupa angka dengan jumlah digit desimal tertentu.                 | `'rate' => 'decimal:0,2'`           |
| **`different`**      | Angka harus berbeda dari nilai field lain.                               | `'price' => 'different:cost'`       |
| **`digits`**         | Harus berupa angka dengan jumlah digit tepat sejumlah nilai tertentu.    | `'pin' => 'digits:6'`               |
| **`digits_between`** | Jumlah digit angka harus berada di rentang tertentu.                     | `'phone' => 'digits_between:10,13'` |
| **`gt`**             | _Greater Than_ — harus lebih besar dari nilai field lain.                | `'sell_price' => 'gt:buy_price'`    |
| **`gte`**            | _Greater Than Or Equal_ — harus lebih besar atau sama dengan field lain. | `'max' => 'gte:min'`                |
| **`integer`**        | Harus berupa bilangan bulat (tanpa desimal).                             | `'stock' => 'integer'`              |
| **`lt`**             | _Less Than_ — harus lebih kecil dari nilai field lain.                   | `'discount' => 'lt:price'`          |
| **`lte`**            | _Less Than Or Equal_ — harus lebih kecil atau sama dengan field lain.    | `'min' => 'lte:max'`                |
| **`max`**            | Nilai angka maksimal.                                                    | `'qty' => 'max:100'`                |
| **`max_digits`**     | Jumlah digit angka tidak boleh lebih dari batas tertentu.                | `'code' => 'max_digits:10'`         |
| **`min`**            | Nilai angka minimal.                                                     | `'price' => 'min:0'`                |
| **`min_digits`**     | Jumlah digit angka minimal.                                              | `'code' => 'min_digits:4'`          |
| **`multiple_of`**    | Harus kelipatan dari angka tertentu.                                     | `'nominal' => 'multiple_of:1000'`   |
| **`numeric`**        | Harus berupa angka (bulat maupun desimal).                               | `'weight' => 'numeric'`             |
| **`same`**           | Nilainya harus sama dengan angka pada field lain.                        | `'confirm_pin' => 'same:pin'`       |
| **`size`**           | Nilai angka harus tepat sama dengan nilai tertentu.                      | `'level' => 'size:1'`               |

---

## Arrays

| Rule                 | Kegunaan                                                                  | Contoh Sintaks                              |
| :------------------- | :------------------------------------------------------------------------ | :------------------------------------------ |
| **`array`**          | Harus bertipe array (bisa sekaligus membatasi key yang diizinkan).        | `'items' => 'array:id,qty'`                 |
| **`array_keys`**     | Memastikan array memiliki key tertentu (opsional/terbatas).               | `'meta' => 'array'`                         |
| **`between`**        | Jumlah elemen array berada di antara `min` dan `max`.                     | `'tags' => 'between:1,5'`                   |
| **`contains`**       | Array wajib mengandung nilai tertentu.                                    | `'roles' => 'array\|contains:admin'`        |
| **`doesnt_contain`** | Array tidak boleh mengandung nilai tertentu.                              | `'roles' => 'array\|doesnt_contain:banned'` |
| **`distinct`**       | Semua elemen di dalam array harus unik (tidak boleh duplikat).            | `'ids.*' => 'distinct'`                     |
| **`in_array`**       | Nilai harus ada di dalam array field lain.                                | `'pick' => 'in_array:options.*'`            |
| **`in_array_keys`**  | Array harus memiliki minimal salah satu key yang ditentukan.              | `'config' => 'in_array_keys:host,port'`     |
| **`list`**           | Array harus berindeks berurutan mulai dari `0` (bukan associative array). | `'items' => 'list'`                         |
| **`max`**            | Jumlah elemen array maksimal.                                             | `'tags' => 'max:5'`                         |
| **`min`**            | Jumlah elemen array minimal.                                              | `'tags' => 'min:1'`                         |
| **`size`**           | Jumlah elemen array harus tepat sejumlah nilai tertentu.                  | `'coords' => 'size:2'`                      |

---

## Dates

| Rule                  | Kegunaan                                                   | Contoh Sintaks                               |
| :-------------------- | :--------------------------------------------------------- | :------------------------------------------- |
| **`after`**           | Tanggal harus setelah tanggal atau field lain.             | `'end_date' => 'after:start_date'`           |
| **`after_or_equal`**  | Tanggal harus setelah atau sama dengan tanggal/field lain. | `'start_date' => 'after_or_equal:today'`     |
| **`before`**          | Tanggal harus sebelum tanggal atau field lain.             | `'birth_date' => 'before:today'`             |
| **`before_or_equal`** | Tanggal harus sebelum atau sama dengan tanggal/field lain. | `'start_date' => 'before_or_equal:end_date'` |
| **`date`**            | Harus berupa tanggal yang valid menurut `strtotime`.       | `'created_at' => 'date'`                     |
| **`date_equals`**     | Tanggal harus sama persis dengan nilai yang diberikan.     | `'event_date' => 'date_equals:2026-12-30'`   |
| **`date_format`**     | Harus sesuai format tanggal PHP yang ditentukan.           | `'dob' => 'date_format:Y-m-d'`               |
| **`different`**       | Tanggal harus berbeda dari field tanggal lain.             | `'alt_date' => 'different:main_date'`        |
| **`timezone`**        | Harus berupa nama _timezone_ PHP yang valid.               | `'tz' => 'timezone'`                         |

---

## Files

| Rule             | Kegunaan                                                                   | Contoh Sintaks                                       |
| :--------------- | :------------------------------------------------------------------------- | :--------------------------------------------------- |
| **`between`**    | Ukuran file (KB) berada di antara `min` dan `max`.                         | `'doc' => 'between:10,2048'`                         |
| **`dimensions`** | Membatasi dimensi piksel gambar (`min_width`, `max_height`, `ratio`, dll). | `'icon' => 'dimensions:min_width=100,max_width=512'` |
| **`encoding`**   | Memastikan file memiliki _encoding_ karakter tertentu.                     | `'csv' => [File::types(['csv'])->encoding('utf-8')]` |
| **`extensions`** | Memeriksa ekstensi nama file yang diunggah.                                | `'file' => 'extensions:jpg,png'`                     |
| **`file`**       | Input harus berupa file yang berhasil diunggah.                            | `'attachment' => 'file'`                             |
| **`image`**      | Harus berupa file gambar (`jpg`, `jpeg`, `png`, `bmp`, `gif`, `webp`).     | `'icon' => 'image'`                                  |
| **`max`**        | Ukuran maksimal file dalam **kilobyte (KB)**.                              | `'icon' => 'max:2048'`                               |
| **`min`**        | Ukuran minimal file dalam **kilobyte (KB)**.                               | `'doc' => 'min:10'`                                  |
| **`mimetypes`**  | Memvalidasi MIME type asli dari isi file.                                  | `'video' => 'mimetypes:video/mp4'`                   |
| **`mimes`**      | Memvalidasi MIME type berdasarkan ekstensi file.                           | `'icon' => 'mimes:jpg,jpeg,png,webp'`                |
| **`size`**       | Ukuran file harus tepat sejumlah nilai tertentu (KB).                      | `'doc' => 'size:512'`                                |

---

## Database

| Rule         | Kegunaan                                                            | Contoh Sintaks                            |
| :----------- | :------------------------------------------------------------------ | :---------------------------------------- |
| **`exists`** | Nilai harus ada di dalam tabel dan kolom database tertentu.         | `'category_id' => 'exists:categories,id'` |
| **`unique`** | Nilai belum pernah ada (unik) di tabel dan kolom database tertentu. | `'code' => 'unique:products,code'`        |

---

## Utilities

| Rule                         | Kegunaan                                                                  | Contoh Sintaks                                       |
| :--------------------------- | :------------------------------------------------------------------------ | :--------------------------------------------------- |
| **`any_of`**                 | Lolos jika minimal salah satu daftar rule terpenuhi.                      | `'login' => Rule::anyOf(['email', 'alpha_dash'])`    |
| **`bail`**                   | Berhenti memeriksa rule berikutnya pada field itu begitu satu rule gagal. | `'name' => 'bail\|required\|string'`                 |
| **`exclude`**                | Mengecualikan field dari data hasil `validated()`.                        | `'token' => 'exclude'`                               |
| **`exclude_if`**             | Mengecualikan field jika field lain sama dengan nilai tertentu.           | `'note' => 'exclude_if:is_hidden,true'`              |
| **`exclude_unless`**         | Mengecualikan field kecuali field lain sama dengan nilai tertentu.        | `'code' => 'exclude_unless:type,PRABAYAR'`           |
| **`exclude_with`**           | Mengecualikan field jika field lain ada.                                  | `'manual' => 'exclude_with:auto_id'`                 |
| **`exclude_without`**        | Mengecualikan field jika field lain tidak ada.                            | `'sub_id' => 'exclude_without:parent_id'`            |
| **`filled`**                 | Jika field dikirim (ada di request), nilainya tidak boleh kosong.         | `'name' => 'filled'`                                 |
| **`missing`**                | Field sama sekali tidak boleh ada di dalam data request.                  | `'role' => 'missing'`                                |
| **`missing_if`**             | Field tidak boleh ada jika field lain sama dengan nilai tertentu.         | `'discount' => 'missing_if:type,HELPER'`             |
| **`missing_unless`**         | Field tidak boleh ada kecuali field lain sama dengan nilai tertentu.      | `'prefix' => 'missing_unless:type,prefix'`           |
| **`missing_with`**           | Field tidak boleh ada jika salah satu field lain ada.                     | `'a' => 'missing_with:b,c'`                          |
| **`missing_with_all`**       | Field tidak boleh ada jika semua field lain ada.                          | `'a' => 'missing_with_all:b,c'`                      |
| **`nullable`**               | Mengizinkan nilai field berupa `null`.                                    | `'description' => 'nullable\|string'`                |
| **`present`**                | Field wajib ada di request, tetapi nilainya boleh kosong.                 | `'description' => 'present'`                         |
| **`present_if`**             | Field wajib ada (boleh kosong) jika field lain bernilai tertentu.         | `'note' => 'present_if:status,rejected'`             |
| **`present_unless`**         | Field wajib ada kecuali field lain bernilai tertentu.                     | `'note' => 'present_unless:status,ok'`               |
| **`present_with`**           | Field wajib ada jika salah satu field lain ada.                           | `'note' => 'present_with:a,b'`                       |
| **`present_with_all`**       | Field wajib ada jika semua field lain ada.                                | `'note' => 'present_with_all:a,b'`                   |
| **`prohibited`**             | Field tidak boleh ada atau harus kosong.                                  | `'is_admin' => 'prohibited'`                         |
| **`prohibited_if`**          | Field dilarang ada/diisi jika field lain bernilai tertentu.               | `'price' => 'prohibited_if:type,HELPER'`             |
| **`prohibited_if_accepted`** | Field dilarang ada/diisi jika field lain bernilai _accepted_.             | `'reason' => 'prohibited_if_accepted:agree'`         |
| **`prohibited_if_declined`** | Field dilarang ada/diisi jika field lain bernilai _declined_.             | `'note' => 'prohibited_if_declined:agree'`           |
| **`prohibited_unless`**      | Field dilarang ada/diisi kecuali field lain bernilai tertentu.            | `'fee' => 'prohibited_unless:type,PASCABAYAR'`       |
| **`prohibits`**              | Jika field ini ada, field lain yang disebut tidak boleh ada.              | `'is_free' => 'prohibits:price'`                     |
| **`required`**               | Field wajib ada dan tidak boleh kosong.                                   | `'name' => 'required'`                               |
| **`required_if`**            | Wajib diisi jika field lain sama dengan nilai tertentu.                   | `'code' => 'required_if:type,PRABAYAR'`              |
| **`required_if_accepted`**   | Wajib diisi jika field lain bernilai _accepted_.                          | `'signature' => 'required_if_accepted:agree'`        |
| **`required_if_declined`**   | Wajib diisi jika field lain bernilai _declined_.                          | `'reason' => 'required_if_declined:agree'`           |
| **`required_unless`**        | Wajib diisi kecuali field lain sama dengan nilai tertentu.                | `'price' => 'required_unless:type,HELPER'`           |
| **`required_with`**          | Wajib diisi jika salah satu field lain ada.                               | `'last_name' => 'required_with:first_name'`          |
| **`required_with_all`**      | Wajib diisi jika semua field lain ada.                                    | `'zip' => 'required_with_all:city,state'`            |
| **`required_without`**       | Wajib diisi jika salah satu field lain tidak ada.                         | `'email' => 'required_without:phone'`                |
| **`required_without_all`**   | Wajib diisi jika semua field lain tidak ada.                              | `'email' => 'required_without_all:phone,username'`   |
| **`required_array_keys`**    | Array wajib memiliki semua key yang ditentukan.                           | `'config' => 'array\|required_array_keys:host,port'` |
| **`sometimes`**              | Hanya jalankan validasi jika field tersebut ada di dalam data request.    | `'icon' => 'sometimes\|string'`                      |
