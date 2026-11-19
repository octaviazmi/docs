# MedicFo — ARCHITECTURE

Peta arsitektur & struktur folder MedicFo Backend API (Go + Fiber, Clean Architecture).

## Teknologi

| Komponen | Teknologi |
| --- | --- |
| Bahasa | Go 1.22+ |
| HTTP Framework | Fiber |
| Database Relasional | PostgreSQL (pgx pool) |
| Database Dokumen | MongoDB (official mongo-go-driver) |
| Background Job | Redis + Asynq |
| Autentikasi | JWT (access 15m, refresh 7d) + Bcrypt cost 12 |
| Dokumentasi API | Swagger OpenAPI (swaggo) |
| Deployment | Docker multi-stage + docker-compose |

## Pola Arsitektur

**Clean Architecture** dengan dependency mengarah ke dalam:

```
route  →  service  →  repository
            ↓
          model (dibagikan ke semua layer)
```

Aturan dependency:

1. **`route`** hanya menerima HTTP, memvalidasi input DTO, memanggil `service`, membungkus response dengan envelope. Tidak ada logika bisnis di sini.
2. **`service`** memuat aturan bisnis murni (validasi kuota, alokasi nomor antrean, ownership check RBAC, penulisan outbox) dan mengorkestrasi pemanggilan repository. Tidak mengenal HTTP maupun detail SQL.
3. **`repository`** memuat query SQL (pgx), query Mongo, dan interface `DBTX` agar bisa di-swap/tetest. Satu-satunya layer yang tahu cara data disimpan.
4. **`model`** struct entity + DTO request/response + BSON tags — boleh diimport semua layer, tidak mengimport layer lain.
5. **`middleware`, `helper`, `config`, `database`** adalah cross-cutting: JWT manager, RBAC permission, rate limiter, validator, response envelope, koneksi DB. Tidak memuat logika bisnis.
6. Dilarang: `route` memanggil `repository` langsung; `service` mengakses `*fiber.Ctx`; istilah controller/handler dipakai di kode maupun penamaan file.

## Polyglot Persistence

| Store | Dipakai untuk | Alasan |
| --- | --- | --- |
| PostgreSQL | users, roles/permissions, doctors, schedules, appointments, outbox, notifications | Transaksi ACID, locking (optimistic/pessimistic), outbox pattern |
| MongoDB | medical_records, doctor_reviews | Dokumen bersarang fleksibel (resep, lab results, replies), aggregation pipeline |
| Redis | antrean job Asynq | Background worker pengingat jadwal & email konfirmasi |

Konsistensi antara PostgreSQL dan worker dijamin **Transactional Outbox Pattern**: event ditulis ke tabel `outbox` dalam transaksi yang sama dengan booking; *outbox relay* membaca dengan `SELECT ... FOR UPDATE SKIP LOCKED` dan melempar job ke Asynq secara idempoten (`UNIQUE outbox_id` di tabel `notifications`).

## Struktur Folder

```
hospital-backend/
├── app/
│   ├── model/          # Struct entity, DTO request/response, BSON tags
│   ├── repository/     # Query SQL (pgx), MongoDB repository, interface DBTX
│   └── service/        # Aturan bisnis murni + orkestrasi service
├── config/             # Konfigurasi app, env, logger (slog)
├── database/           # Inisialisasi PgxPool & MongoClient
├── helper/             # Validator, JWT Manager, Security, Response Envelope
├── middleware/         # Auth JWT, RBAC Permission, Rate Limiter
├── route/              # Routing Fiber & pemetaan endpoint
├── migrations/         # Script migration SQL (*.sql)
├── docs/               # Hasil swag init (generated OpenAPI)
├── docker-compose.yml  # Orchestration multi-container
├── Dockerfile          # Multi-stage build Go app
└── main.go             # Dependency Injection & Bootstrapping
```

### Aturan penempatan file per fitur

Satu fitur (mis. booking antrean) menyentuh maksimal 4 lokasi:

```
app/model/appointment.go       → entity + DTO
app/repository/appointment_repository.go
app/service/appointment_service.go
route/appointment_route.go     → daftarkan di main.go
```

Background worker (FT-07) berada di proses terpisah (`cmd/worker` atau goroutine di main) dan hanya berkomunikasi lewat tabel `outbox` + Redis — tidak mengimport service HTTP.

## Concurrency & Keandalan

| Masalah | Solusi | Lokasi |
| --- | --- | --- |
| Overbooking saat serentak | Atomic UPDATE `WHERE booked_count < quota` atau `SELECT ... FOR UPDATE` | service + repository |
| Lost update kuota oleh admin | Optimistic locking kolom `version` | service + repository |
| Nomor antrean loncat/ganda | Transaksi atomik + `UNIQUE (schedule_id, appointment_date, queue_number)` | repository |
| Job ganda saat worker restart | Idempotensi via `UNIQUE outbox_id` | worker + notifications |
| Error terpusat | Panic-recovery fail-closed di middleware + mapping error service → envelope | middleware + helper |
