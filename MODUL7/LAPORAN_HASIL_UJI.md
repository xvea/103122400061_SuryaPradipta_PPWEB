# Laporan Hasil Uji Praktikum Modul 07: AJAX dan Konsumsi API

## A. Tabel Hasil Aktual Pengujian

| No | Soal | Skenario Pengujian | Hasil yang Diharapkan | Hasil Aktual (Berdasarkan Implementasi Kode) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Soal 01 | Muat pengumuman, lalu ubah isi file `pengumuman.txt` dan muat lagi. | Isi `<pre>` menampilkan teks `pengumuman.txt` terbaru tanpa me-reload halaman dan tanpa menghapus state lokal. | Request `GET pengumuman.txt` via `XMLHttpRequest` berhasil (`readyState === 4`, `status === 200`). Status berubah menjadi `"Pengumuman berhasil dimuat."` dan elemen `<pre id="isi-pengumuman">` menampilkan isi terbaru secara dinamis. |
| 2 | Soal 01 | Ubah sementara URL pengumuman menjadi `hilang.txt` (uji error 404), lalu dikembalikan ke `pengumuman.txt`. | Muncul pesan error 404 yang jelas dan tombol kembali aktif; setelah dikembalikan, pengumuman termuat normal. | Saat URL diubah ke `hilang.txt`, server mengembalikan HTTP `404`. Blok `else if (xhr.status === 404)` menampilkan `"Gagal memuat: berkas pengumuman.txt tidak ditemukan (404)."` dengan kelas `is-error`, dan tombol `Muat pengumuman` kembali aktif. Setelah dikembalikan ke `pengumuman.txt`, data termuat normal. |
| 3 | Soal 01 | Ambil Mock lokal (`/api/users?delay=1500`) sambil mengetik catatan dan mengklik tombol `Tambah hitungan` tiga kali. | Saat request berjalan 1,5 detik, tombol `Ambil peserta` nonaktif, tetapi catatan dan tombol `Tambah hitungan` tetap bisa digunakan. | Selama `fetch('/api/users?delay=1500')` menunggu response, `btnAmbilPeserta.disabled = true` aktif, sementara `textarea#catatan-praktikan` dan `btnTambahHitungan` tetap responsif (hitungan bertambah menjadi `3` dan catatan utuh). Setelah selesai, 3 peserta (`Budi Santoso`, `Siti Rahma`, `Andi Pratama`) tampil. |
| 4 | Soal 01 | Pilih API eksternal (`JSONPlaceholder`) dan kirim request. | Jika online, tampil maksimal 3 pengguna pertama; jika offline/gagal, muncul pesan saran tanpa mengubah pilihan sumber otomatis. | `fetch('https://jsonplaceholder.typicode.com/users')` memotong hasil dengan `.slice(0, 3)` dan menampilkan 3 pengguna pertama beserta nama sumber. Jika gagal, blok `catch` menampilkan pesan error beserta saran memeriksa koneksi internet atau memilih sumber Mock lokal secara manual. |
| 5 | Soal 02 | Buka halaman pertama kali, lalu klik tombol `Muat ulang`. | Saat halaman dibuka, `useEffect` otomatis memuat skenario `berhasil`; klik `Muat ulang` memicu request GET ulang. | Pada mount awal, `useEffect` menjalankan `axios.get('/api/users?delay=1000', { timeout: 5000, signal })` dan menampilkan 3 peserta. Klik `Muat ulang` menaikkan `reloadCount` sehingga `useEffect` kembali berjalan dan memuat ulang daftar peserta. |
| 6 | Soal 02 | Uji skenario `Data kosong` (`/api/users?mode=empty&delay=1000`) dan `Error HTTP` (`/api/users?mode=error&delay=1000`). | Skenario kosong membersihkan daftar lama dan menampilkan pesan kosong; skenario error menampilkan pesan HTTP 503. | Pada `kosong`, `response.data` berupa `[]`, `setUsers([])` dan `setIsEmptyGet(true)` menampilkan `"Data peserta kosong (0 peserta ditemukan)."`. Pada `error`, server membalas HTTP `503` dan `catch` menampilkan `"Error HTTP 503: Simulasi server bermasalah."`. |
| 7 | Soal 02 | Uji skenario `Timeout` (`/api/users?delay=2500` dengan batas `700 ms`), lalu kembali ke skenario `Berhasil`. | Request gagal sebelum 2500 ms dengan pesan timeout; saat kembali ke `Berhasil`, daftar peserta pulih normal. | Axios membatalkan request pada `700 ms` dengan `err.code === 'ECONNABORTED'` dan menampilkan `"Request melebihi batas waktu (700 ms). Silakan coba lagi atau pilih skenario lain."`. Saat berpindah ke `berhasil`, daftar 3 peserta kembali tampil normal. |
| 8 | Soal 02 | Ganti pilihan skenario saat request sebelumnya masih berjalan. | Request lama dibatalkan/diabaikan sehingga tidak menimpa hasil skenario terbaru (bebas race condition). | Fungsi cleanup `useEffect` menjalankan `isActive = false` dan `controller.abort()`. Response atau error dari request lama diabaikan (`ERR_CANCELED`), sehingga hanya hasil skenario aktif terakhir yang ditampilkan. |
| 9 | Soal 02 | Kirim formulir pendaftaran dengan data `Rina Praktikan` dan `rina@example.com`. | Request POST ke `/api/users` mengembalikan HTTP `201`, `id: 101`, `simulated: true`, tanpa menimpa daftar GET. | `axios.post('/api/users', { name: 'Rina Praktikan', email: 'rina@example.com' })` mengembalikan status `201`, `id: 101`, `name: Rina Praktikan`, `email: rina@example.com`, `simulated: true`, dan pesan `"Simulasi berhasil, data tidak disimpan."` di area terpisah. Daftar peserta GET tetap utuh. |
| 10 | Soal 02 | Kirim formulir dengan nama hanya spasi atau format email tidak valid. | Pengiriman ditolak di sisi klien dan muncul pesan validasi perbaikan. | `e.preventDefault()` mencegah reload. Jika `name.trim()` kosong, tampil `"Nama wajib diisi dan tidak boleh hanya berisi spasi."`. Jika format email tidak cocok dengan regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, tampil `"Masukkan alamat email yang valid (contoh: nama@domain.com)."`. |

---

## B. Penjelasan Singkat Alur & Konsep Teknis

### 1. Alur `XMLHttpRequest` (Soal 01)
- **Event Pemicu:** Klik pada tombol `#btn-muat-pengumuman` memicu event listener `click`.
- **Pengiriman Request:** Membuat instance `new XMLHttpRequest()`, memanggil `xhr.open('GET', 'pengumuman.txt', true)` (mode asinkron), lalu `xhr.send()`.
- **Pengecekan Status & Response:** Pada `xhr.onreadystatechange`, kode memeriksa `xhr.readyState === 4` (request selesai). Jika `xhr.status === 200`, isi `xhr.responseText` diambil. Jika `404` atau error jaringan (`xhr.onerror`), pesan gagal ditampilkan.
- **Perubahan DOM:** Saat menunggu, tombol dinonaktifkan (`disabled = true`) dan `#status-pengumuman` menampilkan status loading. Setelah selesai, tombol diaktifkan kembali, status diperbarui (`is-success` atau `is-error`), dan isi pengumuman ditampilkan di `<pre id="isi-pengumuman">`.

### 2. Alur `Fetch API` & Bukti Interaksi Asinkron (Soal 01)
- **Alur `fetch()`:** Saat tombol `#btn-ambil-peserta` diklik, `fetch(url)` dijalankan secara asinkron dengan `async/await`.
- **Pemeriksaan & Parsing:** Kode memeriksa `if (!response.ok)` sebelum memanggil `await response.json()` agar error HTTP (seperti 404/500) langsung dilempar ke blok `catch`. Data array kemudian dipotong maksimal 3 item menggunakan `.slice(0, 3)` dan dirender ke `#daftar-peserta`.
- **Bukti Non-Blocking:** Karena `fetch()` berjalan secara asinkron, thread utama UI tetap bebas. Pengguna tetap dapat mengetik di `textarea#catatan-praktikan`, menekan tombol `Tambah hitungan` hingga angka bertambah, dan melihat `Waktu halaman pertama dibuka` tanpa terblokir maupun ter-reset.

### 3. Alur `Axios GET & POST` (Soal 02)
- **Axios GET:** Dipanggil di dalam `useEffect` menggunakan `axios.get(config.url, { timeout: config.timeout, signal: controller.signal })`. Konfigurasi `timeout` membatasi waktu tunggu (misalnya `700 ms` pada skenario Timeout), sedangkan `signal` dari `AbortController` membatalkan request yang sedang berjalan jika skenario berubah.
- **Axios POST:** Pada `handleSubmit`, `e.preventDefault()` mencegah reload halaman, lalu `axios.post('/api/users', { name: trimmedName, email: trimmedEmail })` mengirim payload JSON setelah lolos validasi klien.
- **Penanganan `try / catch / finally`:** Blok `try` memproses response sukses, `catch` membedakan pembatalan (`ERR_CANCELED`), timeout (`ECONNABORTED`), dan error HTTP (`err.response`), sedangkan `finally` memastikan state loading (`loadingGet` / `loadingPost`) selalu kembali `false` agar kontrol UI pulih.

### 4. Peran `useState` dan `useEffect` pada React (Soal 02)
- **`useState`:** Menyimpan seluruh state komponen, yaitu pilihan `scenario`, pemicu `reloadCount`, daftar `users`, status `loadingGet`, `errorGet`, `isEmptyGet`, input form (`name`, `email`), serta status `loadingPost`, `errorPost`, dan `postResult`.
- **`useEffect`:** Menjalankan `fetchUsers()` secara otomatis saat komponen pertama kali di-mount dan setiap kali `scenario` atau `reloadCount` berubah. Fungsi cleanup yang dikembalikan `useEffect` (`isActive = false; controller.abort();`) membatalkan request lama agar tidak terjadi *race condition*.

---

## C. Lampiran Bukti Pengujian

- ![1](./ss/ScreenShot%20Tool%20-20261127103739.png)
- ![2](./ss/ScreenShot%20Tool%20-20261127103930.png)
- ![3](./ss/ScreenShot%20Tool%20-20261127103930.png)
- ![4](./ss/ScreenShot%20Tool%20-20261127103940.png)
