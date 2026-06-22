
# Praktikum 10 REST API
## NAMA: Albhani Fadillah Haryady
## NIM: 312410130



### Tujuan
1. Memahami konsep dasar API dan RESTful.
2. Membuat REST API menggunakan Framework CodeIgniter 4.

### Teori Singkat
REST (Representational State Transfer) adalah arsitektur API yang menggunakan prinsip REST Server (penyedia data) dan REST Client (peminta data) melalui HTTP request dengan format response JSON.

### Langkah-langkah

#### 1. Membuat REST Controller
Membuat file `app/Controllers/Post.php` yang extend `ResourceController` dengan 5 method utama.

| Method | Fungsi |
|--------|--------|
| `index()` | Menampilkan semua data |
| `create()` | Menambahkan data baru |
| `show($id)` | Menampilkan data spesifik |
| `update($id)` | Mengubah data |
| `delete($id)` | Menghapus data |

#### 2. Mendaftarkan Route Resource
```php
$routes->resource('post');
```
Satu baris ini otomatis menghasilkan semua endpoint CRUD (GET, POST, PUT, DELETE).
#### 3. cek routes
![1](gambar/1.png)

#### GET
![1](gambar/2.png)
![1](gambar/3.png)
#### PUT
![1](gambar/4.png)
#### Post
![1](gambar/5.png)
#### DELETE
![1](gambar/6.png)