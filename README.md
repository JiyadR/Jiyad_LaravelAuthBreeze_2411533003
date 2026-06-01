# Laravel Auth Breeze - Tugas Mandiri

Project ini dibuat untuk memenuhi tugas mandiri pada materi **Laravel Authentication & Breeze**.

Fitur yang dikembangkan pada project ini meliputi:

1. Menambahkan field **No. HP** pada form registrasi.
2. Menambahkan field **No. HP** pada halaman edit profil.
3. Membuat halaman **Admin** yang hanya dapat diakses oleh user dengan role `admin`.

---

## Fitur Tugas Mandiri

### Tugas 1 - Tambah Field No. HP

Pada tugas ini dilakukan penambahan kolom `no_hp` pada tabel `users`.

Fitur yang sudah dibuat:

- Menambahkan kolom `no_hp` pada tabel `users`.
- Menampilkan input `No. HP` pada form registrasi.
- Memberikan validasi:
  - wajib diisi,
  - hanya boleh angka,
  - minimal 10 karakter,
  - maksimal 15 karakter.
- Menampilkan data `No. HP` user pada halaman dashboard.

---

### Tugas 2 - Halaman Profil

Pada tugas ini dilakukan pengembangan pada halaman profil bawaan Laravel Breeze.

Fitur yang sudah dibuat:

- Menambahkan field `No. HP` pada halaman `/profile`.
- User dapat mengubah data `No. HP` melalui form edit profil.
- Data profil yang diperbarui akan tersimpan ke database.
- Perubahan `No. HP` dapat dilihat kembali pada halaman dashboard.

---

### Tugas 3 - Halaman Admin

Pada tugas ini dilakukan penambahan fitur role user.

Fitur yang sudah dibuat:

- Menambahkan kolom `role` pada tabel `users`.
- Role yang digunakan:
  - `user`
  - `admin`
- Membuat middleware `AdminMiddleware`.
- Membuat route `/admin`.
- Halaman `/admin` hanya dapat diakses oleh user dengan role `admin`.
- Halaman admin menampilkan daftar semua user.

---

## Persyaratan Sistem

Sebelum menjalankan project, pastikan sudah terinstal:

- PHP versi 8.2 atau lebih baru
- Composer
- Node.js dan npm
- MySQL / MariaDB
- XAMPP atau Laragon
- Git

---

## Cara Menjalankan Project di Local

### 1. Clone Repository

Jalankan perintah berikut:

```bash
git clone https://github.com/JiyadR/Jiyad_LaravelAuthBreeze_2411533003.git
```

Masuk ke folder project:

```bash
cd Jiyad_LaravelAuthBreeze_2411533003
```
---

### 2. Install Dependency Laravel

Jalankan perintah:

```bash
composer install
```

Perintah ini digunakan untuk menginstal dependency Laravel yang ada pada file `composer.json`.

---

### 3. Install Dependency Frontend

Jalankan perintah:

```bash
npm install
```

Perintah ini digunakan untuk menginstal dependency frontend yang dibutuhkan oleh Laravel Breeze dan Vite.

---

### 4. Buat File `.env`

Copy file `.env.example` menjadi `.env`.

Untuk Windows CMD:

```bash
copy .env.example .env
```

Untuk Git Bash / Linux / Mac:

```bash
cp .env.example .env
```

---

### 5. Generate Application Key

Jalankan perintah:

```bash
php artisan key:generate
```

Perintah ini digunakan untuk membuat application key Laravel pada file `.env`.

---

### 6. Buat Database

Buka phpMyAdmin, lalu buat database baru.

Contoh nama database:

```text
auth_demo
```

---

### 7. Konfigurasi Database di File `.env`

Buka file `.env`, lalu sesuaikan bagian database seperti berikut:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=auth_demo
DB_USERNAME=root
DB_PASSWORD=
```

Catatan:

- `DB_DATABASE` disesuaikan dengan nama database yang dibuat.
- Jika menggunakan XAMPP, biasanya username adalah `root` dan password dikosongkan.
- Pastikan MySQL sudah aktif sebelum menjalankan migration.

---

### 8. Jalankan Migration

Jalankan perintah:

```bash
php artisan migrate
```

Perintah ini akan membuat tabel-tabel yang dibutuhkan, termasuk tabel `users` yang sudah memiliki kolom tambahan:

- `no_hp`
- `role`

---

### 9. Jalankan Vite

Jalankan perintah:

```bash
npm run dev
```

Terminal ini jangan ditutup selama project dijalankan.

Perintah ini digunakan untuk menjalankan Vite agar tampilan Laravel Breeze, Tailwind, CSS, dan JavaScript dapat berjalan dengan baik.

---

### 10. Jalankan Server Laravel

Buka terminal baru, lalu jalankan:

```bash
php artisan serve
```

Setelah itu buka project melalui browser:

```text
http://127.0.0.1:8000
```

---

## Cara Menguji Fitur Tugas Mandiri

### Pengujian Tugas 1 - Registrasi dengan No. HP

1. Buka halaman register:

```text
http://127.0.0.1:8000/register
```

2. Isi form registrasi, termasuk field `No. HP`.

Contoh:

```text
Name: User Biasa
Email: user@gmail.com
No. HP: 081234567890
Password: 12345678
Confirm Password: 12345678
```

3. Klik tombol register.

4. Setelah berhasil register, user akan masuk ke halaman dashboard.

5. Pada halaman dashboard, pastikan data berikut tampil:

```text
Nama
Email
No. HP
```

Jika `No. HP` muncul di dashboard, maka Tugas 1 berhasil.

---

### Pengujian Validasi No. HP

Coba lakukan registrasi dengan No. HP yang tidak sesuai.

Contoh salah:

```text
abc123
```

atau:

```text
08123
```

Sistem seharusnya menampilkan pesan error karena No. HP hanya boleh angka dan minimal 10 karakter.

---

### Pengujian Tugas 2 - Update No. HP di Profile

1. Login ke aplikasi.

2. Buka halaman profile:

```text
http://127.0.0.1:8000/profile
```

3. Ubah data `No. HP`.

Contoh:

```text
089876543210
```

4. Klik tombol save.

5. Buka kembali halaman dashboard:

```text
http://127.0.0.1:8000/dashboard
```

6. Pastikan No. HP yang tampil sudah berubah sesuai data terbaru.

Jika No. HP berhasil diperbarui dan tampil di dashboard, maka Tugas 2 berhasil.

---

### Pengujian Tugas 3 - Halaman Admin

Secara default, user yang baru register memiliki role:

```text
user
```

Agar dapat mengakses halaman admin, salah satu user harus diubah role-nya menjadi:

```text
admin
```

---

## Cara Mengubah User Menjadi Admin

### Cara 1 - Melalui phpMyAdmin

1. Buka phpMyAdmin.
2. Pilih database project, misalnya:

```text
auth_demo
```

3. Buka tabel:

```text
users
```

4. Pilih salah satu user.
5. Klik edit.
6. Ubah kolom `role` dari:

```text
user
```

menjadi:

```text
admin
```

7. Simpan perubahan.

---

## Menguji Akses Admin

### 1. Login sebagai Admin

Login menggunakan akun yang role-nya sudah diubah menjadi `admin`.

Lalu buka halaman:

```text
http://127.0.0.1:8000/admin
```

Jika berhasil, maka akan tampil halaman admin berisi daftar semua user.

---

### 2. Login sebagai User Biasa

Logout dari akun admin.

Kemudian login menggunakan akun yang role-nya masih `user`.

Lalu coba buka:

```text
http://127.0.0.1:8000/admin
```

Jika muncul halaman:

```text
403 Forbidden
```

maka middleware admin berhasil berjalan.

Artinya, halaman `/admin` hanya dapat diakses oleh user dengan role `admin`.

---

## Route yang Digunakan untuk Pengujian

| Route | Fungsi |
|---|---|
| `/register` | Membuat akun baru |
| `/login` | Login user |
| `/dashboard` | Menampilkan dashboard user dan No. HP |
| `/profile` | Mengedit data profil user |
| `/admin` | Halaman admin untuk melihat daftar semua user |
| `/logout` | Logout dari aplikasi |

---

## Kesimpulan Pengujian

Kode ini berhasil menjalankan 3 tugas mandiri, yaitu:

1. User dapat melakukan registrasi dengan tambahan field `No. HP`.
2. User dapat mengubah data `No. HP` melalui halaman profile.
3. User dengan role `admin` dapat mengakses halaman `/admin`, sedangkan user biasa tidak dapat mengakses halaman tersebut.

Dengan demikian, fitur autentikasi Laravel Breeze sudah berhasil dikembangkan sesuai instruksi tugas mandiri.