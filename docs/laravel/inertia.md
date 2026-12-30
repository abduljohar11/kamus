# Inertia.js, React (TSX) & JavaScript Dasar

> Panduan praktis untuk menghubungkan Laravel dengan React (TSX) menggunakan Inertia.js, dilengkapi method React dan JavaScript asli yang paling sering dipakai sehari-hari.

---

## 1. Import Umum di React (TSX)

```tsx
import { useState, useEffect } from "react";
import { Head, Link, router, useForm, usePage } from "@inertiajs/react";
```

---

## 2. Inertia `useForm` (Lengkap)

`useForm` digunakan untuk menangani form, status loading, error validasi dari Laravel, hingga upload file.

### Semua Properti & Method `useForm`

| Properti / Method           | Kegunaan                                                         | Contoh Sintaks                                         |
| --------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------ |
| **`data`**                  | Objek berisi nilai semua field form saat ini.                    | `value={data.name}`                                    |
| **`setData(key, val)`**     | Mengubah nilai satu field (atau banyak field sekaligus).         | `setData('name', 'Pulsa')`                             |
| **`post(url, opts)`**       | Mengirim form dengan HTTP `POST` (tambah data).                  | `post('/products', { onSuccess: () => reset() })`      |
| **`put(url, opts)`**        | Mengirim form dengan HTTP `PUT` (update penuh).                  | `put(`/products/${id}`)`                               |
| **`patch(url, opts)`**      | Mengirim form dengan HTTP `PATCH` (update sebagian).             | `patch(`/products/${id}`)`                             |
| **`delete(url, opts)`**     | Mengirim request HTTP `DELETE`.                                  | `delete(`/products/${id}`)`                            |
| **`transform(fn)`**         | Mengubah bentuk data sesaat sebelum dikirim ke server.           | `transform((d) => ({ ...d, price: Number(d.price) }))` |
| **`processing`**            | `true` saat request sedang berjalan (untuk disable tombol).      | `<button disabled={processing}>Simpan</button>`        |
| **`errors`**                | Objek pesan error validasi dari Laravel.                         | `{errors.name && <p>{errors.name}</p>}`                |
| **`hasErrors`**             | `true` jika ada minimal satu error validasi.                     | `if (hasErrors) { ... }`                               |
| **`clearErrors()`**         | Menghapus semua error (atau field tertentu).                     | `clearErrors('name')`                                  |
| **`setError(key, msg)`**    | Menambahkan pesan error secara manual dari frontend.             | `setError('name', 'Wajib diisi')`                      |
| **`reset()`**               | Mengembalikan semua field (atau field tertentu) ke nilai awal.   | `reset('password')`                                    |
| **`resetAndClearErrors()`** | Mereset nilai form sekaligus menghapus error.                    | `resetAndClearErrors()`                                |
| **`isDirty`**               | `true` jika ada minimal satu field yang berubah dari nilai awal. | `{isDirty && <span>Belum disimpan</span>}`             |
| **`progress`**              | Objek progres upload file (`percentage` 0–100).                  | `{progress && <span>{progress.percentage}%</span>}`    |
| **`recentlySuccessful`**    | `true` selama ~2 detik setelah request sukses.                   | `{recentlySuccessful && <span>Tersimpan!</span>}`      |
| **`wasSuccessful`**         | `true` jika request terakhir berhasil.                           | `if (wasSuccessful) { ... }`                           |
| **`cancel()`**              | Membatalkan request form yang sedang berjalan.                   | `<button onClick={() => cancel()}>Batal</button>`      |

### Contoh Lengkap `useForm` + `transform` + Opsi Callback

```tsx
const {
  data,
  setData,
  post,
  processing,
  errors,
  reset,
  transform,
  recentlySuccessful,
} = useForm({
  name: "",
  price: "",
  is_active: true,
});

function handleSubmit(e: React.FormEvent) {
  e.preventDefault();

  // Ubah tipe data sebelum dikirim
  transform((current) => ({
    ...current,
    price: Number(current.price),
  }));

  post("/admin/products", {
    preserveScroll: true,
    onSuccess: () => reset(),
    onError: (err) => console.log("Error validasi:", err),
    onFinish: () => console.log("Request selesai"),
  });
}
```

---

## 3. Inertia `router` (Request Manual Tanpa Form)

Cocok untuk tombol aksi cepat (hapus, toggle status, filter pencarian, atau update beberapa field saja).

| Method                | Kegunaan                                          | Contoh Sintaks                                                 |
| --------------------- | ------------------------------------------------- | -------------------------------------------------------------- |
| **`router.get()`**    | Pindah halaman atau filter query (`?search=...`). | `router.get('/products', { search }, { preserveState: true })` |
| **`router.post()`**   | Kirim aksi `POST` tanpa `useForm`.                | `router.post('/products/sync')`                                |
| **`router.patch()`**  | Update sebagian field saja.                       | `router.patch(`/categories/${id}`, { name: 'Pulsa' })`         |
| **`router.delete()`** | Hapus data.                                       | `router.delete(`/categories/${id}`, { preserveScroll: true })` |
| **`router.reload()`** | Memuat ulang sebagian _props_ saja dari server.   | `router.reload({ only: ['products'] })`                        |

---

## 4. Inertia `usePage` & `<Link>`

| Fitur                      | Kegunaan                                                  | Contoh Sintaks                                                 |
| -------------------------- | --------------------------------------------------------- | -------------------------------------------------------------- |
| **`usePage()`**            | Mengambil shared props (`auth`, `flash`) dan `url` aktif. | `const { props, url } = usePage();`                            |
| **`<Head>`**               | Mengatur `<title>` dan tag `<meta>` halaman.              | `<Head title="Kelola Produk"/>`                                |
| **`<Link>`**               | Navigasi antar halaman tanpa _full reload_.               | `<Link href="/dashboard">Home</Link>`                          |
| **`<Link method="post">`** | Mengirim request selain `GET` dari tombol/link.           | `<Link href="/logout" method="post" as="button">Keluar</Link>` |

---

## 5. Konsep Inti React (Bawaan React)

### `props` (Mengirim Data Antar Komponen)

`props` adalah parameter yang dikirim dari komponen induk (atau dari `Inertia::render`) ke komponen anak:

```tsx
// Definisi tipe props dengan TypeScript
interface ProductCardProps {
  name: string;
  price: number;
  isActive?: boolean; // tanda ? artinya opsional
  onDelete: (id: number) => void; // mengirim fungsi/callback
}

// Menerima props dengan destructuring { ... }
export function ProductCard({
  name,
  price,
  isActive = true,
  onDelete,
}: ProductCardProps) {
  return (
    <div>
      <h3>{name}</h3>
      <p>Rp{price}</p>
      <button onClick={() => onDelete(1)}>Hapus</button>
    </div>
  );
}
```

### React Hooks yang Paling Sering Dipakai

| Hook            | Kegunaan                                                                                | Contoh Sintaks                                        |
| --------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **`useState`**  | Menyimpan state lokal (modal buka/tutup, teks pencarian, tab aktif).                    | `const [open, setOpen] = useState(false);`            |
| **`useEffect`** | Menjalankan kode saat komponen muncul atau saat nilai tertentu berubah.                 | `useEffect(() => { console.log(open); }, [open]);`    |
| **`useMemo`**   | Menyimpan hasil perhitungan berat agar tidak dihitung ulang tiap render.                | `const total = useMemo(() => items.length, [items]);` |
| **`useRef`**    | Mengakses elemen DOM langsung (misal fokus input) atau menyimpan nilai tanpa re-render. | `const inputRef = useRef<HTMLInputElement>(null);`    |

---

## 6. Method JavaScript Asli (Wajib Hafal untuk React TSX)

Semua ini adalah **bawaan asli JavaScript** (bukan React atau Inertia), digunakan untuk mengolah array dan objek sebelum ditampilkan ke JSX.

### Array Methods

| Method            | Kegunaan                                                                   | Contoh Sintaks                                              |
| ----------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **`.map()`**      | Mengubah setiap item array menjadi elemen baru (wajib pakai `key` di JSX). | `{items.map((item) => <li key={item.id}>{item.name}</li>)}` |
| **`.filter()`**   | Menyaring array dan hanya mengambil item yang memenuhi syarat.             | `const aktif = items.filter((item) => item.is_active);`     |
| **`.find()`**     | Mencari **1 item pertama** yang cocok (atau `undefined`).                  | `const selected = items.find((item) => item.id === 2);`     |
| **`.some()`**     | Cek apakah **minimal 1 item** memenuhi syarat (`true`/`false`).            | `const adaGratis = items.some((i) => i.price === 0);`       |
| **`.every()`**    | Cek apakah **semua item** memenuhi syarat (`true`/`false`).                | `const semuaAktif = items.every((i) => i.is_active);`       |
| **`.includes()`** | Cek apakah array mengandung nilai tertentu.                                | `[1, 2, 3].includes(2) // true`                             |
| **`.reduce()`**   | Menggabungkan seluruh isi array menjadi 1 nilai (misal total harga).       | `const total = items.reduce((sum, i) => sum + i.price, 0);` |
| **`.sort()`**     | Mengurutkan array (salin dulu dengan `[...arr]` agar tidak mutasi state).  | `[...items].sort((a, b) => a.urutan - b.urutan);`           |
| **`.length`**     | Menghitung jumlah item dalam array.                                        | `{items.length === 0 && <p>Belum ada data</p>}`             |

### Operator & Destructuring JavaScript yang Sering Dipakai di TSX

| Fitur                         | Kegunaan                                                                    | Contoh Sintaks                                   |
| ----------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------ |
| **Spread (`...`)**            | Menyalin/menggabungkan objek atau array tanpa mengubah yang asli.           | `setData({ ...data, name: 'Baru' });`            |
| **Destructuring**             | Membongkar isi objek atau array langsung ke variabel.                       | `const { id, name } = product;`                  |
| **Optional Chaining (`?.`)**  | Mengakses properti bertingkat tanpa error jika bernilai `null`/`undefined`. | `{user?.name}`                                   |
| **Nullish Coalescing (`??`)** | Memberi nilai cadangan jika sisi kiri `null` atau `undefined`.              | `{product.description ?? 'Tidak ada deskripsi'}` |
| **Ternary (`? :`)**           | Pengkondisian singkat di dalam JSX (`if / else`).                           | `{isActive ? 'Aktif' : 'Nonaktif'}`              |
| **Short-Circuit (`&&`)**      | Menampilkan elemen hanya jika kondisi bernilai `true`.                      | `{open && <Modal />}`                            |
