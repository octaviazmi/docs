# MedicFo — TASK

Pembagian tugas per anggota. Aturan kerja (branch, commit, review) → CONVENTIONS.md. Peta folder & layer → ARCHITECTURE.md. Daftar endpoint & skema DB → API.md / DATABASE.md.

## Tim

| Anggota | Peran |
| --- | --- |
| Vicky | Git Master — pegang `main`, merge semua PR |
| Via | Anggota |
| Cindy | Anggota |
| Nadine | Anggota |

## Fase 0 — Fondasi (Vicky, kerjakan lebih dulu)

Sebelum mulai commit: buat repo **public**, undang Via/Cindy/Nadine sebagai collaborator (Langkah 1 & 4 PDF). Isi README = konten `medicfo-docs/CONTEXT.md` + `DATABASE.md` + tabel anggota di atas.
Semua fitur bergantung pada ini, jadi harus selesai & ter-merge sebelum anggota lain mulai.

Langsung ke `main` oleh Vicky (sebelum branch protection aktif):

| # | Commit (contoh micro commit) |
| --- | --- |
| 0.1 | `chore: init go module, .gitignore, and project structure` |
| 0.2 | `docs(readme): add system name, description, features, roles, database design, members, how to run` |

Setelah itu **branch protection diaktifkan** — sisa fase 0 lewat branch + PR (Vicky merge sendiri):

| # | Branch | Commit (contoh micro commit) |
| --- | --- | --- |
| 0.3 | `chore/foundation` | `chore(config): load env variables and logger` |
| 0.4 | `chore/foundation` | `feat(database): add postgres pool and mongo client init` |
| 0.8 | `chore/foundation` | `feat(helper): add response envelope and error mapping` |
| 0.5 | `feat/auth` | `feat(model): add user entity and auth DTOs` |
| 0.6 | `feat/auth` | `feat(middleware): add jwt auth and rbac permission check` |
| 0.7 | `feat/auth` | `feat(middleware): add rate limiter for auth endpoints (FT-02)` |
| 0.9 | `feat/auth` | `chore(migration): create users, roles, permissions tables` |
| 0.10 | `feat/auth` | `feat(service): add login and token rotation (FT-01)` |
| 0.11 | `feat/auth` | `feat(route): add auth routes and register to main` |

Urutan PR: `chore/foundation` → `feat/auth`. Fitur utuh yang membuktikan boilerplate jalan = FT-01 auth (login + register); fitur domain lain mulai di fase 1 oleh anggota masing-masing.

Definition of done fase 0: `go build ./...` sukses, register + login + token rotation jalan utuh, `.env.example` ada, branch protection aktif di `main`.

## Fase 1 — Paralel per anggota

Setelah fase 0 ter-merge: semua anggota `git pull main`, kerjakan fiturnya di branch sendiri, PR per kelompok fitur. Endpoint & skema yang butuh persetujuan sudah tertulis di API.md / DATABASE.md — ikuti itu, jangan mengubah kontrak tanpa setuju di PR.

### Via — fitur dokter & booking (PostgreSQL core)

| Fitur | Branch | Contoh commit |
| --- | --- | --- |
| FT-03 CRUD dokter + cursor pagination | `feat/doctors` | `feat(repository): add keyset paginated doctor query` |
| FT-04 jadwal & kuota (optimistic locking `version`) | `feat/doctors` | `feat(service): reject schedule update on version conflict` |
| FT-05 booking antrean (pessimistic lock, alokasi queue_number) | `feat/booking` | `feat(service): allocate queue number atomically` |
| FT-06 outbox event dalam transaksi booking | `feat/booking` | `feat(repository): insert outbox event in booking transaction` |

Migrasi yang dia buat: `doctor_schedules`, `appointments`, `outbox`.

**Status implementasi (4 Desember 2026):** FT-05 dan FT-06 telah diimplementasikan pada branch `feat/booking` dan diajukan melalui [PR #13](https://github.com/1Kafuu/MedicFo/pull/13). PR menunggu review dan merge oleh Git Master.

### Cindy — worker, laporan, deployment

| Fitur | Branch | Contoh commit |
| --- | --- | --- |
| FT-07 outbox relay + worker Asynq (pengingat H-1, idempoten) | `feat/worker` | `feat(worker): add outbox relay with skip locked` |
| FT-12 monitoring antrean & health check | `feat/worker` | `feat(route): add health endpoint for pg mongo redis` |
| FT-11 ekspor CSV/JSON (content negotiation) | `feat/export-docker` | `feat(route): serve csv when accept header is text/csv` |
| FT-14 Dockerfile multi-stage + docker-compose | `feat/export-docker` | `chore(docker): add compose for api worker pg mongo redis` |

Migrasi yang dia buat: `notifications`. Urutan: mulai FT-07 **setelah** PR `feat/booking` Via ter-merge (butuh tabel `outbox` + event).

### Nadine — MongoDB & dokumentasi API

| Fitur | Branch | Contoh commit |
| --- | --- | --- |
| FT-08 RME pasien (BSON, ownership check) | `feat/mongo-rme` | `feat(repository): add medical record mongo repository` |
| FT-09 ulasan & rating (unique index, replies, helpful) | `feat/mongo-rme` | `feat(repository): add unique doctor patient review index` |
| FT-10 agregasi analytics (`$facet`, `$group`) | `feat/mongo-rme` | `feat(service): add top diagnoses aggregation` |
| FT-13 anotasi Swagger semua endpoint + `swag init` | `feat/swagger` | `docs(route): add swagger annotations for review endpoints` |

## Urutan Merge (dikelola Vicky)

```
fase 0 (Vicky)
 └─ PR feat/doctors (Via)        ← bebas, langsung setelah fase 0
 └─ PR feat/mongo-rme (Nadine)   ← bebas, langsung setelah fase 0
     └─ PR feat/booking (Via)    ← setelah feat/doctors (pakai schedules)
         └─ PR feat/worker (Cindy) ← setelah feat/booking (pakai outbox)
         └─ PR feat/export-docker (Cindy) ← setelah feat/worker
 └─ PR feat/swagger (Nadine)     ← terakhir, anotasi semua endpoint yang sudah ada
```

## Checklist Anggota (tiap PR)

- [ ] Kode di layer yang benar (bisnis → `service`, query → `repository`, wiring → `route`)
- [ ] Response memakai envelope, error code sesuai API.md
- [ ] Endpoint dilindungi middleware auth/RBAC sesuai role di CONTEXT.md
- [ ] Perubahan skema lewat migration baru, `.env` tidak ter-commit
- [ ] Micro commit dengan pesan konvensi, bukan "update"
- [ ] `go build ./...` sukses sebelum push
