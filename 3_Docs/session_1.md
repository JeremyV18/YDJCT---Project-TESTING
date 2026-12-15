# Laporan Progres Minggu 1

**Tanggal:** _(isi tanggal)_
**Aplikasi yang diuji:** Planka (Kanban board, self-hosted)
**Lingkungan:** Windows + Docker Desktop, Planka di `http://localhost:3000`
**Tools:** Docker Desktop, Postman (aplikasi desktop)

## 1. Yang Dikerjakan Minggu Ini

1. Memilih aplikasi yang diuji: Planka ([github.com/plankanban/planka](https://github.com/plankanban/planka))
2. Menyusun **56 test scenario** dari fitur dan daftar endpoint API Planka (`server/config/routes.js`), lengkap dengan tipe (positive/negative/edge), prioritas (P1–P3), precondition, langkah, dan expected result. File: [`1_Project/test-scenario.xlsx`](../1_Project/test-scenario.xlsx)
3. Menjalankan Planka di laptop menggunakan Docker
4. Membuat **automated API test** di Postman untuk 25 scenario tahap pertama (5 per anggota). File: [`2_Src/Planka-Testing.postman_collection.json`](../2_Src/Planka-Testing.postman_collection.json)
5. Menjalankan seluruh test dengan **Run collection** dan mencatat hasilnya

## 2. Pembagian Tugas

| Anggota | Modul | Test scenario minggu 1 |
|---------|-------|------------------------|
| 1 | Auth | AUTH-01, AUTH-02, AUTH-03, AUTH-10, AUTH-11 |
| 2 | Users | USR-01, USR-02, USR-04, USR-06, USR-07 |
| 3 | Projects & Boards | PRJ-01, PRJ-02, BRD-02, BRD-03, BRD-04 |
| 4 | Cards | CRD-01, CRD-02, CRD-03, CRD-05, CRD-07 |
| 5 | Lists, Attachments, Comments | LST-01, ATT-01, ATT-02, CMT-01, CMT-02 |

## 3. Cara Kerja Automated Test

Setiap test scenario dibuat sebagai satu request di Postman, berisi:

- **Method + URL**, misalnya `POST {{baseUrl}}/api/access-tokens` untuk login
- **Body**, data yang dikirim, misalnya email dan password
- **Header Authorization**, token user yang dipakai (admin, editor, viewer, atau user luar)
- **Script pengecekan** (tab Scripts → Post-response) sesuai expected result, misalnya:

```javascript
pm.test("Status code 401", () => {
  pm.response.to.have.status(401);
});
```

Request yang namanya diawali **SETUP** hanya menyiapkan data (login, membuat user, board, list), bukan test scenario. Token dan ID hasil setiap request disimpan ke variabel collection supaya bisa dipakai request berikutnya.

## 4. Penyesuaian Scenario

| Scenario awal | Diganti / disesuaikan | Alasan |
|---------------|------------------------|--------|
| AUTH-08 (login 2FA) | AUTH-02 (login pakai username) | Butuh kode TOTP dari aplikasi authenticator, tidak bisa otomatis di Postman |
| RT-01 (realtime) | CMT-02 (edit komentar user lain) | Realtime harus dicek dengan 2 browser, bukan lewat API |
| CRD-07 (drag & drop) | Diuji lewat API: card dipindah dengan mengubah `listId` | Drag & drop adalah aksi UI; hasilnya sama dengan update `listId` di API |

## 5. Hasil Pengujian

Screenshot hasil Run collection: `screenshots/` _(tambahkan nama file)_

| ID | Scenario | Expected | Hasil |
|----|----------|----------|-------|
| AUTH-01 | Login sukses pakai email | 200 + token | _(Pass/Fail)_ |
| AUTH-02 | Login sukses pakai username | 200 + token | _(Pass/Fail)_ |
| AUTH-03 | Login dengan password salah | 401 | _(Pass/Fail)_ |
| AUTH-10 | Logout menghapus token | 200, token lama 401 | _(Pass/Fail)_ |
| AUTH-11 | Akses endpoint tanpa token | 401 | _(Pass/Fail)_ |
| USR-01 | Admin membuat user baru | 200 | _(Pass/Fail)_ |
| USR-02 | Email sudah dipakai | 409 | _(Pass/Fail)_ |
| USR-04 | Format username salah | 400 | _(Pass/Fail)_ |
| USR-06 | Non-admin membuat user | 403 | _(Pass/Fail)_ |
| USR-07 | Ganti password sendiri | 200, password lama ditolak | _(Pass/Fail)_ |
| PRJ-01 | Admin membuat project | 200 | _(Pass/Fail)_ |
| PRJ-02 | Board User membuat project | 403 | _(Pass/Fail)_ |
| BRD-02 | Menambah member editor | 200, editor bisa buat card | _(Pass/Fail)_ |
| BRD-03 | Viewer membuat card | 403 | _(Pass/Fail)_ |
| BRD-04 | Bukan member mengakses board | 404 | _(Pass/Fail)_ |
| CRD-01 | Membuat card valid | 200 | _(Pass/Fail)_ |
| CRD-02 | Card tanpa nama | 400 | _(Pass/Fail)_ |
| CRD-03 | Nama card 1024 / 1025 karakter | 200 / 400 | _(Pass/Fail)_ |
| CRD-05 | Set due date & selesai | 200 | _(Pass/Fail)_ |
| CRD-07 | Pindah card ke list lain | 200, card di list B | _(Pass/Fail)_ |
| LST-01 | Membuat list | 200 | _(Pass/Fail)_ |
| ATT-01 | Upload lampiran | 200 | _(Pass/Fail)_ |
| ATT-02 | Download lampiran tanpa login | Ditolak | _(Pass/Fail)_ |
| CMT-01 | Tambah, edit, hapus komentar sendiri | 200 | _(Pass/Fail)_ |
| CMT-02 | Edit komentar user lain | Ditolak (403/404) | _(Pass/Fail)_ |

**Total:** _(isi)_ Pass, _(isi)_ Fail, _(isi)_ Blocked

## 6. Bug / Temuan

| ID Bug | Scenario | Deskripsi | Tingkat |
|--------|----------|-----------|---------|
| _(isi)_ | _(isi)_ | _(isi)_ | _(High/Medium/Low)_ |

_Jika tidak ada bug, tulis: "Tidak ditemukan bug pada pengujian minggu ini."_

## 7. Kendala

- Docker di Windows membutuhkan fitur **Virtual Machine Platform** dan **WSL** yang harus diaktifkan dulu lewat PowerShell (Run as administrator)
- Postman versi web tidak bisa mengakses `localhost`, sehingga harus memakai Postman versi desktop
- Login pertama user baru di Planka meminta persetujuan **Terms**; ditangani otomatis oleh script di Postman

## 8. Rencana Minggu Depan

- Menjalankan scenario sisanya (31 scenario berjadwal "Minggu depan" di test scenario)
- Menambah request Postman untuk scenario baru
- Memperbaiki script test jika ada expected result yang perlu disesuaikan
