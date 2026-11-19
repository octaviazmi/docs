# MedicFo — CONVENTIONS

Konvensi kerja tim: Git workflow, commit, penamaan, response envelope. Ikut aturan PDF Panduan Tugas Kelompok.

## Git Workflow

- Repo **public**, dibuat oleh Git Master (Vicky) yang juga mengundang anggota sebagai collaborator.
- **Branch protection aktif di `main`** — diaktifkan segera setelah commit awal (0.1 init, 0.2 README); semua perubahan setelahnya wajib lewat Pull Request, termasuk sisa fase 0.
- **Hanya Git Master yang merge** ke `main`, setelah review: kode sesuai layer (ARCHITECTURE.md), bisa di-build, sesuai konvensi di bawah.
- Merge pakai opsi **Create a merge commit** (bukan Squash) agar micro commit tiap anggota tetap terlihat di *Insights → Contributors*.
- Email Git di laptop harus sama dengan email akun GitHub.
- Setelah PR ter-merge, semua anggota `git pull` di `main` sebelum lanjut bekerja.

### Branch

| Anggota | Branch | Isi |
| --- | --- | --- |
| Vicky | `main` (commit langsung) | init proyek, `.gitignore`, README (commit 0.1 & 0.2) |
| Vicky | `chore/foundation` | config, database, response envelope (fase 0) |
| Vicky | `feat/auth` | JWT, RBAC, rate limiter, migration users, FT-01, FT-02 (fase 0) |
| Via | `feat/doctors` | FT-03, FT-04 |
| Via | `feat/booking` | FT-05, FT-06 |
| Cindy | `feat/worker` | FT-07, FT-12 |
| Cindy | `feat/export-docker` | FT-11, FT-14 |
| Nadine | `feat/mongo-rme` | FT-08, FT-09 |
| Nadine | `feat/swagger` | FT-10, FT-13 |

Kembalikan branch sesuai fitur: satu branch = satu kelompok kecil fitur yang bisa direview jalan.

## Micro Commit

Satu commit = **satu perubahan kecil yang bisa dijelaskan satu kalimat**. Format conventional commits:

```
<type>(<scope>): <deskripsi singkat bahasa Inggris>
```

| Type | Kapan |
| --- | --- |
| `feat` | menambah fitur/endpoint/logika baru |
| `fix` | perbaikan bug |
| `refactor` | pindah/mubah kode tanpa mengubah perilaku |
| `docs` | dokumentasi (README, ERD, Swagger anotasi) |
| `chore` | config, dependency, setup, migration |
| `test` | menambah/memperbaiki test |

Scope = nama file/folder yang disentuh (`model`, `repository`, `service`, `route`, `middleware`, `config`, `migration`, `docker`).

Contoh:

| Kurang baik | Baik |
| --- | --- |
| update | `feat(service): add queue number allocation` |
| upload semua file | `feat(model): add Appointment entity and DTOs` |
| fix | `fix(service): reject booking when quota is full` |
| revisi final | `docs(readme): add database design` |

## Penamaan

| Objek | Konvensi | Contoh |
| --- | --- | --- |
| Tabel & kolom PostgreSQL | snake_case, tabel jamak | `doctor_schedules.booked_count` |
| Collection & field MongoDB | snake_case, collection jamak | `medical_records.vital_signs` |
| Struct Go | PascalCase | `AppointmentService` |
| Field JSON | camelCase | `queueNumber` |
| Field BSON | snake_case | `queue_number` |
| File Go | snake_case sesuai layer | `appointment_service.go` |
| Env variable | UPPER_SNAKE | `POSTGRES_DSN` |

## Response Envelope

Semua endpoint mengembalikan `WebResponse` baku dari Modul 2 praktikum:

```json
// sukses
{ "success": true, "message": "appointment created", "data": { "...": "..." }, "meta": null, "errors": null }

// gagal (fail-closed)
{ "success": false, "message": "", "data": null, "meta": null,
  "errors": { "code": "QUOTA_EXCEEDED", "detail": "doctor schedule quota is full" } }
```

- `meta` hanya diisi pada endpoint list (paginasi): `{ page, limit, total, total_pages }`.
- Error di-*centralize*: service mengembalikan error domain (`helper.AppError`), satu mapping di helper yang menerjemahkan ke envelope + HTTP status.
- Error internal (DB down, panic) tidak pernah membocorkan detail ke client — hanya `INTERNAL_ERROR` + log server.
- HTTP status: `200/201` sukses, `400` validasi, `401` belum login, `403` bukan pemilik/permission kurang, `404` tidak ada, `409` konflik (kuota penuh, double review), `429` kena rate limit, `500` internal.

## Isolasi Repo

- **Repo `medicfo/` tidak boleh tahu isi `medicfo-docs/`** dalam bentuk apa pun:
  - tidak ada import, path file, link, atau konfigurasi yang menunjuk ke `../medicfo-docs`;
  - tidak ada komentar kode, pesan commit, judul/deskripsi PR, issue, atau nama file yang menyebut `medicfo-docs`, `TASK.md`, `API.md`, `CONVENTIONS.md`, `DATABASE.md`, nama modul praktikum, atau dokumen lain di luar repo;
  - konteks design/keputusan cukup hidup di dokumen tim — yang masuk repo hanya kode dan `README.md`.
- Repo harus bisa di-build, di-test, dan dijalankan berdiri sendiri tanpa folder `medicfo-docs/`.
- `medicfo-docs/` hanyalah dokumen kerja tim. Konten yang perlu tampil di repo (README, contoh ERD) disalin ke dalam repo, bukan di-link keluar.
- Git Master menolak PR yang melanggar aturan isolasi ini.

## Review Checklist (dipakai Git Master saat review PR)

- [ ] Logika bisnis ada di `service`, bukan di `route`/`repository`
- [ ] Tidak ada query SQL di luar `repository`
- [ ] Response memakai envelope seragam
- [ ] Endpoint baru terlindungi middleware auth/RBAC sesuai tabel role di CONTEXT.md
- [ ] Perubahan skema DB lewat file migration baru (bukan edit migration lama)
- [ ] Repo tidak merefer ke `medicfo-docs/` (path/link/import) — build & run berdiri sendiri
- [ ] Build sukses (`go build ./...`), tidak ada `.env` ter-commit
