# Panduan Setup dari Nol

Untuk Windows 10/11 64-bit, RAM minimal 8 GB. Perkiraan waktu: 30–60 menit.

## 1. Yang perlu di-download

| No | Apa | Dari mana |
|----|-----|-----------|
| 1 | Docker Desktop | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) |
| 2 | Planka (ZIP) | [github.com/plankanban/planka](https://github.com/plankanban/planka) → **Code** → **Download ZIP** |
| 3 | Postman (aplikasi desktop, bukan versi web) | [postman.com/downloads](https://www.postman.com/downloads/) |
| 4 | Collection + sample.txt | Folder `2_Src/` di repo ini |

## 2. Install Docker Desktop

1. Buka PowerShell sebagai Administrator: Start → ketik `PowerShell` → klik kanan → **Run as administrator**
2. Aktifkan Virtual Machine Platform, lalu restart laptop jika diminta:
   ```
   Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -All
   ```
3. Setelah laptop menyala, buka lagi PowerShell sebagai Administrator, lalu install WSL:
   ```
   wsl --install
   ```
   Isi username dan password Ubuntu (bebas; saat mengetik password, tulisannya memang tidak terlihat), lalu ketik `exit`.
4. Jalankan installer Docker Desktop, centang **Use WSL 2 instead of Hyper-V**
5. Buka Docker Desktop, klik **Accept**, tunggu sampai tertulis **Engine running**

## 3. Setting Planka

1. Extract ZIP Planka, buka folder yang berisi `docker-compose.yml`
2. Buka `docker-compose.yml` dengan Notepad, cari `DEFAULT_ADMIN_EMAIL`
3. Hapus tanda `#` dan 1 spasi setelahnya pada 4 baris berikut, sehingga `-` sejajar dengan `#` baris lain:
   ```
         - DEFAULT_ADMIN_EMAIL=demo@demo.demo
         - DEFAULT_ADMIN_PASSWORD=demo
         - DEFAULT_ADMIN_NAME=Demo Demo
         - DEFAULT_ADMIN_USERNAME=demo
   ```
4. Simpan (Ctrl+S)

## 4. Menyalakan Planka

1. Di folder yang berisi `docker-compose.yml`, klik kolom alamat folder, ketik `cmd`, Enter
2. Jalankan:
   ```
   docker compose up -d
   ```
3. Buka `http://localhost:3000` di Chrome, login dengan `demo@demo.demo` / `demo`

## 5. Menjalankan test di Postman

1. Buka Postman desktop → **Import** (Ctrl+O) → pilih `2_Src/Planka-Testing.postman_collection.json`
2. Buka request **ATT-01 Upload lampiran** → tab **Body** → baris `file` → **Select Files** → pilih `sample.txt` → Ctrl+S
3. Klik **⋯** di samping collection **Planka Testing - Minggu 1** → **Run collection** → **Run**
4. Jangan ubah urutan request. Hijau = Pass, merah = Fail. Simpan screenshot hasilnya ke `3_Docs/screenshots/`

## 6. Menyalakan lagi nanti

1. Buka Docker Desktop, tunggu **Engine running**
2. Buka cmd di folder Planka → `docker compose up -d`
3. Buka `http://localhost:3000`, lalu lanjut di Postman

Mematikan Planka: `docker compose down`. Menghapus semua data: `docker compose down -v`.

## Masalah yang sering muncul

| Pesan | Solusi |
|-------|--------|
| Virtual Machine Platform is not enabled | Ulangi langkah 2.2, lalu restart laptop |
| The requested operation requires elevation | PowerShell belum **Run as administrator** |
| WSL not installed | Ulangi langkah 2.3, lalu klik **Restart** di Docker |
| Virtualization not enabled | Aktifkan virtualisasi di BIOS |
| no configuration file provided | cmd dibuka di folder yang salah |
| Error yaml saat `docker compose up -d` | Spasi di `docker-compose.yml` tidak lurus, cek langkah 3 |
| `localhost:3000` tidak terbuka | Tunggu 30 detik lalu refresh; pastikan Docker **Engine running** |
| Postman tidak bisa akses localhost | Pakai Postman **desktop**, bukan versi web |
| 403 Terms acceptance required di SETUP | Normal pada login pertama; script menyetujui Terms otomatis |
