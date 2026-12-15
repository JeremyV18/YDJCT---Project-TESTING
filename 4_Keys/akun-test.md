# Akun Test (lokal)

Akun ini hanya untuk Planka yang berjalan di laptop masing-masing (`http://localhost:3000`). Bukan akun asli dan tidak bisa dipakai dari luar.

| Peran | Email / username | Password | Sumber |
|-------|------------------|----------|--------|
| Admin | `demo@demo.demo` / `demo` | `demo` | `docker-compose.yml` (DEFAULT_ADMIN_*) |
| User test (editor, viewer, outsider) | `editor<angka>@example.com`, dst. | `Planka#Test2026!` (editor diganti `Planka#Baru2026!` oleh USR-07) | Dibuat otomatis oleh Postman saat Run collection |

`<angka>` adalah `runId`, angka unik yang dibuat setiap kali collection dijalankan, sehingga setiap Run membuat user baru.

Jangan simpan password atau token asli di folder ini, karena repository bisa dilihat orang lain.
