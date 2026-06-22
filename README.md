# Laporan Praktikum 11: Single Page Application (SPA) Menggunakan VueJS 3

Repository ini dibuat untuk memenuhi tugas mata kuliah Pemrograman Web 2. Praktikum ini berfokus pada integrasi arsitektur frontend modern menggunakan **VueJS 3** untuk mengonsumsi data dari RESTful API (backend CodeIgniter 4) secara dinamis tanpa melakukan reload halaman penuh (*Single Page Application*).

## Tujuan Praktikum
1. Mahasiswa mampu memahami konsep dasar interaksi data melalui API.
2. Mahasiswa mampu memahami arsitektur dan komponen dasar Framework VueJS.
3. Mahasiswa mampu membuat antar muka halaman depan (Frontend) menggunakan Framework VueJS 3.

---

## Konsep Dasar VueJS & Arsitektur SPA

**VueJS** adalah sebuah progressive framework JavaScript yang berfokus pada pembangunan *user interface* (UI) web agar lebih interaktif dan reaktif. Fokus utamanya berada pada *view layer*, sehingga sangat mudah diintegrasikan dengan pustaka lain atau sistem backend yang sudah ada.

### Fitur Utama VueJS:
* **Reactive Data Binding**: Perubahan data pada sisi JavaScript otomatis memperbarui tampilan HTML saat itu juga.
* **Component-Based Architecture**: Antarmuka aplikasi dipecah menjadi bagian-bagian kecil (komponen) yang terisolasi sehingga bisa digunakan kembali (*reusable*).
* **Virtual DOM**: Meningkatkan performa perenderaan antarmuka secara optimal dengan hanya memperbarui elemen DOM yang berubah saja.

---

## Langkah-Langkah Praktikum & Penjelasan

### 1. Persiapan Struktur Proyek Frontend
Sesuai instruksi, kita membuat sebuah direktori kerja baru bernama `lab8_vuejs` di dalam direktori server local (`htdocs`). Di dalam folder tersebut, kita menyiapkan struktur berkas HTML murni untuk memuat aplikasi VueJS via CDN (Content Delivery Network).

### 2. Implementasi Berkas Utama (`index.html`)
Berkas `index.html` ini bertindak sebagai satu-satunya halaman (*Single Page Application*) yang menginisialisasi VueJS 3, memanggil data ke backend REST API menggunakan fungsi `fetch()`, serta menangani interaksi CRUD (Create & Delete) data melalui komponen modal popup.

Berikut adalah implementasi kode lengkap pada **`index.html`**:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Daftar Artikel - VueJS API Client</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; background-color: #f4f4f9; }
        h1 { color: #333; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; background: #fff; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #4CAF50; color: white; }
        tr:nth-child(even) { background-color: #f2f2f2; }
        .btn { padding: 8px 12px; border: none; cursor: pointer; border-radius: 4px; text-decoration: none; display: inline-block; }
        .btn-primary { background-color: #008CBA; color: white; }
        .btn-danger { background-color: #f44336; color: white; }
        .modal { display: block; position: fixed; z-index: 1; left: 0; top: 0; width: 100%; height: 100%; overflow: auto; background-color: rgba(0,0,0,0.4); }
        .modal-content { background-color: #fefefe; margin: 15% auto; padding: 20px; border: 1px solid #888; width: 500px; border-radius: 8px; }
        .close { color: #aaa; float: right; font-size: 28px; font-weight: bold; cursor: pointer; }
        .close:hover { color: black; }
        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; margin-bottom: 5px; }
        .form-group input, .form-group textarea { width: 100%; padding: 8px; box-sizing: border-box; }
    </style>
</head>
<body>

    <div id="app">
        <h1>Daftar Artikel</h1>
        <button @click="showModal = true" class="btn btn-primary">Tambah Data</button>

        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Judul</th>
                    <th>Status</th>
                    <th>Aksi</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="artikel in daftarArtikel" :key="artikel.id">
                    <td>{{ artikel.id }}</td>
                    <td>
                        <strong>{{ artikel.judul }}</strong>
                        <p style="margin:5px 0 0 0; color:#666;"><small>{{ artikel.isi }}</small></p>
                    </td>
                    <td><span style="padding:4px 8px; background:#ddd; border-radius:4px;">{{ artikel.status || 'Publish' }}</span></td>
                    <td>
                        <button @click="hapusArtikel(artikel.id)" class="btn btn-danger">Hapus</button>
                    </td>
                </tr>
                <tr v-if="daftarArtikel.length === 0">
                    <td colspan="4" style="text-align: center;">Tidak ada data artikel tersedia.</td>
                </tr>
            </tbody>
        </table>

        <div v-if="showModal" class="modal">
            <div class="modal-content">
                <span @click="batalInput" class="close">&times;</span>
                <h3>Tambah Data Artikel</h3>
                <form @submit.prevent="simpanArtikel">
                    <div class="form-group">
                        <label>Judul</label>
                        <input type="text" v-model="form.judul" required placeholder="Masukkan judul artikel">
                    </div>
                    <div class="form-group">
                        <label>Isi Artikel</label>
                        <textarea v-model="form.isi" rows="5" required placeholder="Tuliskan isi konten artikel"></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary">Simpan</button>
                    <button type="button" @click="batalInput" class="btn btn-danger">Batal</button>
                </form>
            </div>
        </div>
    </div>

    <script src="[https://unpkg.com/vue@3/dist/vue.global.js](https://unpkg.com/vue@3/dist/vue.global.js)"></script>
    <script>
        const { createApp } = Vue;

        createApp({
            data() {
                return {
                    urlAPI: 'http://localhost:8080/post', // Sesuaikan URL REST API CodeIgniter 4 Anda
                    daftarArtikel: [],
                    showModal: false,
                    form: {
                        judul: '',
                        isi: ''
                    }
                }
            },
            mounted() {
                // Memanggil data pertama kali saat aplikasi di-render
                this.loadArtikel();
            },
            methods: {
                // 1. Ambil data dari REST API (HTTP GET)
                loadArtikel() {
                    fetch(this.urlAPI)
                        .then(response => response.json())
                        .then(data => {
                            this.daftarArtikel = data;
                        })
                        .catch(error => console.error("Gagal memuat data API:", error));
                },
                // 2. Kirim data artikel baru ke API (HTTP POST)
                simpanArtikel() {
                    fetch(this.urlAPI, {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json'
                        },
                        body: JSON.stringify(this.form)
                    })
                    .then(response => response.json())
                    .then(data => {
                        alert("Data artikel berhasil disimpan!");
                        this.loadArtikel(); // Refresh tabel data tanpa reload halaman
                        this.batalInput();   // Reset dan tutup form modal
                    })
                    .catch(error => console.error("Gagal menyimpan data:", error));
                },
                // 3. Hapus data artikel lewat API (HTTP DELETE)
                hapusArtikel(id) {
                    if (confirm("Apakah Anda yakin ingin menghapus data artikel ini?")) {
                        fetch(`${this.urlAPI}/${id}`, {
                            method: 'DELETE'
                        })
                        .then(response => response.json())
                        .then(data => {
                            alert("Data artikel berhasil dihapus!");
                            this.loadArtikel(); // Refresh tabel data
                        })
                        .catch(error => console.error("Gagal menghapus data:", error));
                    }
                },
                // Reset form inputan dan tutup modal
                batalInput() {
                    this.form.judul = '';
                    this.form.isi = '';
                    this.showModal = false;
                }
            }
        }).mount('#app');
    </script>
</body>
</html>
```

## 📷 Screenshot


### Tampilan Daftar Artikel Dengan VueJS

![Screenshot Daftar Artikel](gambar/daftar.png)

---


### Form Tambah Artikel

![Screenshot Form Tambah](gambar/tambah.png)

---
