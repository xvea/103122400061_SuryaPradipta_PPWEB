# Dokumentasi Praktikum Modul 07: AJAX dan Konsumsi API

Dokumentasi ini berisi panduan menjalankan aplikasi latihan praktikan untuk **Soal 01** (XMLHttpRequest & Fetch API) dan **Soal 02** (React, Axios GET/POST, & Cleanup) pada paket `Paket_Praktikum_AJAX`.

## 1. Prasyarat Lingkungan

- **Node.js 18 atau lebih baru** (disarankan Node.js LTS).
- Browser modern (Chrome, Edge, atau Firefox).
- Tidak memerlukan `npm install`, database eksternal, atau XAMPP karena server mock dan seluruh pustaka (`react`, `react-dom`, `axios`, `babel`) sudah tersedia secara lokal di dalam paket.
- Koneksi internet hanya diperlukan jika menguji sumber API eksternal **JSONPlaceholder** pada Soal 01.

## 2. Struktur Folder Proyek

```text
Paket_Praktikum_AJAX/
├── JALANKAN.bat
├── server.cjs
├── vendor/
│   ├── axios.min.js
│   ├── babel.min.js
│   ├── react-dom.development.js
│   └── react.development.js
└── latihan-praktikan/
    ├── README.md
    ├── LAPORAN_HASIL_UJI.md
    ├── soal-01/
    │   ├── index.html
    │   ├── app.js
    │   └── pengumuman.txt
    └── soal-02/
        ├── index.html
        └── app.jsx
```

## 3. Langkah Menjalankan Server Lokal

> **Penting:** Jangan membuka berkas HTML secara langsung melalui protokol `file://` karena request AJAX (`XMLHttpRequest`, `Fetch`, dan `Axios`) membutuhkan server HTTP serta endpoint mock `/api/users`.

### Cara 1: Menggunakan `JALANKAN.bat` (Windows)
1. Buka folder `Paket_Praktikum_AJAX`.
2. Klik dua kali berkas `JALANKAN.bat`.
3. Terminal akan otomatis menjalankan `node server.cjs --open` dan membuka browser.

### Cara 2: Menggunakan Terminal (Windows / macOS / Linux)
1. Buka terminal di dalam folder `Paket_Praktikum_AJAX`.
2. Jalankan perintah:
   ```sh
   node server.cjs
   ```
3. Jika port `3007` sedang dipakai, gunakan port lain (misalnya `3008`):
   - **PowerShell:** `$env:PORT=3008; node server.cjs`
   - **Command Prompt:** `set PORT=3008 && node server.cjs`
4. Biarkan terminal tetap terbuka selama praktikum berlangsung. Tekan `Ctrl+C` untuk menghentikan server.

## 4. URL Akses di Browser

Setelah server berjalan pada `http://127.0.0.1:3007`, buka masing-masing soal melalui URL berikut:

- **Soal 01 (XHR & Fetch API):**  
  `http://127.0.0.1:3007/latihan-praktikan/soal-01/`
- **Soal 02 (React & Axios):**  
  `http://127.0.0.1:3007/latihan-praktikan/soal-02/`
