# MedicFo — CONTEXT

Ringkasan sistem: apa, untuk siapa, entitas apa, alur utama. Detail teknis ada di ARCHITECTURE.md / DATABASE.md / API.md.

## Nama & Deskripsi

**MedicFo Backend API** — Sistem Manajemen & Rekam Medis Rumah Sakit (E-Healthcare Backend) berbasis Go (Fiber) + Clean Architecture. Menangani dua hal krusial:

1. Transaksi pendaftaran antrean berkonkurensi tinggi (anti-overbooking).
2. Pengelolaan rekam medis elektronik (RME) yang dinamis (MongoDB).

Polyglot Persistence: **PostgreSQL** (transaksional, ACID) + **MongoDB** (dokumen fleksibel) + **Redis** (background job).

## Role & Hak Akses (RBAC)

| Role | Bisa melakukan |
| --- | --- |
| `admin` | Kelola akun dokter, jadwal & kuota, lihat & ekspor laporan, monitoring antrean & kesehatan sistem |
| `doctor` | Lihat & update antrean pasiennya, tulis RME (baca semua), balas ulasan pasien, lihat laporan |
| `receptionist` | Verifikasi kedatangan pasien, update status antrean, ekspor rekap antrean harian |
| `patient` | Booking & batalkan antrean, baca RME miliknya sendiri, buat ulasan dokter, lihat notifikasi |

Ownership check berlaku: `patient` hanya boleh membaca RME / appointment miliknya; `doctor` boleh membaca semua RME. Detail permission per endpoint → API.md.

## Entitas Utama

```
users (semua akun, punya role)
 └─ doctors (profil medis, 1-to-1 dengan users ber-role doctor)
      └─ doctor_schedules (jadwal hari/jam + kuota + version)
           └─ appointments (booking pasien, queue_number, status)
 └─ outbox (event domain → worker)
      └─ notifications (audit pengiriman, UNIQUE outbox_id)
```

MongoDB:

```
medical_records  → RME pasien (diagnosis, vital signs, resep, lab) + aggregation laporan
doctor_reviews   → ulasan + rating + replies bersarang (1 pasien 1 ulasan per dokter)
```

## Status Appointment

```
booked → checked_in → completed
   └──→ cancelled (oleh pasien)
```

Transisi dikontrol oleh role (`patient`: booked→cancelled; `receptionist`/`doctor`: checked_in/completed).

## Alur Utama — Booking Antrean

1. Pasien login, pilih dokter → lihat jadwal dengan kuota tersisa.
2. Pasien booking tanggal tertentu → dalam **satu transaksi**: kunci baris jadwal (`SELECT ... FOR UPDATE`), cek `booked_count < quota`, alokasi `queue_number`, insert appointment, increment `booked_count`.
3. Event `appointment.created` ditulis ke tabel `outbox` **dalam transaksi yang sama**.
4. Outbox relay (background) membaca `outbox` dengan `SKIP LOCKED`, melempar job ke Asynq/Redis.
5. Worker mengirim email/SMS pengingat H-1, mencatat hasil di `notifications` (idempoten via `UNIQUE outbox_id`).

Jalur lain: admin mengubah kuota jadwal (optimistic locking `version`); dokter mengisi RME di MongoDB setelah pasien `checked_in`; pasien mengisi ulasan (unique index mencegah dobel).

## Daftar Fitur (FT-01..FT-14)

| ID | Fitur | Role | Teknologi kunci |
| --- | --- | --- | --- |
| FT-01 | Autentikasi & token rotation | Publik, all roles | JWT access 15m, refresh 7d, Bcrypt 12 |
| FT-02 | Keamanan endpoint & rate limiting | Publik | Rate limiter IP, error fail-closed |
| FT-03 | Manajemen dokter & spesialisasi | Admin (tulis), all (baca) | Keyset cursor pagination |
| FT-04 | Jadwal & kuota praktik | Admin | Optimistic locking (`version`) |
| FT-05 | Booking antrean | Patient | Pessimistic lock / atomic UPDATE |
| FT-06 | Transactional outbox event | Internal | Outbox pattern |
| FT-07 | Worker & notifikasi | Internal | Redis + Asynq, idempoten |
| FT-08 | RME (rekam medis) | Doctor (tulis), patient (baca milik) | MongoDB + BSON |
| FT-09 | Ulasan & rating dokter | Patient (tulis), doctor (balas), publik (baca) | Unique index, `$push`/`$inc` atomik |
| FT-10 | Agregasi analytics | Doctor, admin | Mongo aggregation `$facet`, `$group` |
| FT-11 | Ekspor laporan CSV/JSON | Admin, receptionist | Content negotiation `Accept: text/csv` |
| FT-12 | Monitoring queue & health check | Admin | Asynq Inspector, health PG/Mongo/Redis |
| FT-13 | Dokumentasi API Swagger | Publik, developer | swaggo (`swag init`) |
| FT-14 | Containerized deployment | DevOps | Docker multi-stage + compose |

Pembagian kerja fitur per anggota → TASK.md.
