# YDJCT - Project TESTING

Projek pengujian perangkat lunak (software testing) aplikasi **Planka**, aplikasi Kanban board open source untuk mengelola tugas tim (mirip Trello).

- **Aplikasi yang diuji:** [plankanban/planka](https://github.com/plankanban/planka)
- **Lingkungan pengujian:** Localhost (Docker), `http://localhost:3000`
- **Jenis pengujian:** Automated API testing dengan Postman

## Anggota Kelompok

| No | Nama | NIM | Modul yang dites |
|----|------|-----|------------------|
| 1 | _(isi nama)_ | _(isi NIM)_ | Auth (login, logout) |
| 2 | _(isi nama)_ | _(isi NIM)_ | Users |
| 3 | _(isi nama)_ | _(isi NIM)_ | Projects, Boards & hak akses |
| 4 | _(isi nama)_ | _(isi NIM)_ | Cards |
| 5 | _(isi nama)_ | _(isi NIM)_ | Lists, Attachments, Comments |

## Struktur Repository

```
YDJCT---Project-TESTING/
├── README.md                    # Penjelasan projek (file ini)
├── 1_Project/
│   └── test-scenario.xlsx       # Daftar lengkap 56 test scenario & hasilnya
├── 2_Src/
│   ├── Planka-Testing.postman_collection.json   # Automated test (Postman)
│   └── sample.txt               # File contoh untuk test upload (ATT-01)
├── 3_Docs/
│   ├── session_1.md             # Laporan progres minggu 1
│   ├── panduan-setup.md         # Cara menjalankan Planka & Postman dari nol
│   └── screenshots/             # Bukti hasil pengujian
├── 4_Keys/
│   └── akun-test.md             # Akun test lokal (bukan akun asli)
└── 5_plugins/
```

## Tentang Planka

Planka adalah aplikasi untuk mengatur pekerjaan dalam bentuk papan (board). Di dalam board ada kolom (list), dan di dalam list ada kartu (card) yang berisi tugas. Fitur yang diuji: login/logout, manajemen user, project, board, hak akses member (editor/viewer), list, card, lampiran, dan komentar.

## Cara Menjalankan

Panduan lengkap dari nol ada di [`3_Docs/panduan-setup.md`](3_Docs/panduan-setup.md). Ringkasnya:

1. Jalankan Planka dengan Docker: `docker compose up -d`, lalu buka `http://localhost:3000`
2. Buka Postman, **Import** file `2_Src/Planka-Testing.postman_collection.json`
3. Di request **ATT-01**, tab **Body**, pilih file `2_Src/sample.txt` untuk field `file`
4. Klik kanan collection → **Run collection** → **Run** (urutan request jangan diubah)

## Progres

| Minggu | Laporan | Scenario dijalankan |
|--------|---------|---------------------|
| 1 | [`3_Docs/session_1.md`](3_Docs/session_1.md) | 25 dari 56 |

## Hasil Pengujian Terakhir

| Status | Jumlah |
|--------|--------|
| Pass | _(isi)_ |
| Fail | _(isi)_ |
| Blocked | _(isi)_ |

Bukti pengujian ada di folder [`3_Docs/screenshots/`](3_Docs/screenshots/).
