# MedicFo — DATABASE

Rancangan skema database. PostgreSQL (relasional, ACID) + MongoDB (dokumen).

ERD:
- Kode Mermaid: [DATABASE.ERD.mmd](./DATABASE.ERD.mmd) — render di [mermaid.live](https://mermaid.live) atau `mmdc -i DATABASE.ERD.mmd -o DATABASE.ERD.png`.
- PNG (untuk README repo): [DATABASE.ERD.png](./DATABASE.ERD.png) ← TODO: export dari mermaid, lalu salin ke root repo `medicfo/`.

Migration: file SQL bernomor di `migrations/` (`001_init.sql`, `002_...sql`). Perubahan skema lewat file migration baru, tidak pernah edit migration yang sudah ter-merge.

## PostgreSQL

### `users` — akun & autentikasi

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| id | BIGSERIAL PK | |
| username | VARCHAR UNIQUE | index untuk lookup login |
| email | VARCHAR UNIQUE | index untuk lookup login |
| password | VARCHAR | hash Bcrypt cost 12 |
| role | VARCHAR FK → `roles.name` | `admin`/`doctor`/`receptionist`/`patient` |
| is_active | BOOL | soft-disable akun |
| created_at | TIMESTAMPTZ | |

### `roles` — master role RBAC

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| name | VARCHAR PK | `admin` / `doctor` / `receptionist` / `patient` |
| description | TEXT | |

### `permissions` — master permission

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| name | VARCHAR PK | contoh: `appointment:create`, `medical_record:write` |
| description | TEXT | |

### `role_permissions` — pemetaan role ↔ permission

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| role_name | VARCHAR PK, FK → `roles.name` | composite PK `(role_name, permission_name)` |
| permission_name | VARCHAR PK, FK → `permissions.name` | dimuat ke memori sebagai permission set saat autentikasi JWT |

### `doctors` — profil medis

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| id | SERIAL PK | |
| user_id | INT FK → `users.id` UNIQUE | 1-to-1 dengan users ber-role doctor |
| name | VARCHAR | |
| specialization | VARCHAR | |
| phone | VARCHAR | |

### `doctor_schedules` — jadwal & kuota

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| id | SERIAL PK | |
| doctor_id | INT FK → `doctors.id` | |
| day_of_week | SMALLINT | 0=Minggu … 6=Sabtu |
| start_time / end_time | TIME | jam praktik |
| quota | INT | kuota harian |
| booked_count | INT | di-increment saat booking, `CHECK (booked_count <= quota)` |
| version | INT | optimistic locking admin (mulai 0, +1 tiap update) |

### `appointments` — booking antrean

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| id | BIGSERIAL PK | |
| patient_id | INT FK → `users.id` | |
| schedule_id | INT FK → `doctor_schedules.id` | |
| appointment_date | DATE | tanggal kunjungan |
| queue_number | INT | dialokasi atomik dalam transaksi |
| status | VARCHAR | `booked` / `checked_in` / `completed` / `cancelled` |
| created_at | TIMESTAMPTZ | |

`UNIQUE (schedule_id, appointment_date, queue_number)` — menjamin nomor antrean per jadwal per hari unik. Saat insert: `SELECT ... FOR UPDATE` baris schedule → cek `booked_count < quota` → insert → `booked_count + 1`, semua dalam **satu transaksi**.

### `outbox` — event domain (Transactional Outbox Pattern)

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| id | BIGSERIAL PK | |
| event_type | VARCHAR | mis. `appointment.created` |
| payload | JSONB | isi event |
| created_at | TIMESTAMPTZ | |
| published_at | TIMESTAMPTZ NULL | NULL = belum terkirim |

Di-insert **dalam transaksi yang sama** dengan booking. Outbox relay membaca dengan `SELECT ... FOR UPDATE SKIP LOCKED WHERE published_at IS NULL`, kirim job ke Asynq, set `published_at`. Index: `outbox_pub_idx (published_at)`.

### `notifications` — audit pengiriman worker

| Kolom | Tipe | Catatan |
| --- | --- | --- |
| id | BIGSERIAL PK | |
| outbox_id | BIGINT UNIQUE FK → `outbox.id` | idempotensi consumer: job ganda ditolak DB |
| user_id | FK → `users.id` | penerima |
| channel | VARCHAR | `email` / `sms` |
| subject / body | VARCHAR / TEXT | |
| sent_at | TIMESTAMPTZ | |

## MongoDB

### `medical_records` — RME pasien

| Field | Tipe |
| --- | --- |
| _id | ObjectId |
| appointment_id / patient_id / doctor_id / doctor_name | Number / String |
| diagnosis | String |
| symptoms | Array of String |
| vital_signs | Object (`blood_pressure`, `temp`, `heart_rate`) |
| prescriptions | Array of Object (`medicine_name`, `dosage`, `notes`) |
| lab_results | Array of Object (`test_name`, `result`, `file_url`) |
| created_at | ISODate |

Index: `{ patient_id: 1, created_at: -1 }`, `{ doctor_id: 1 }`, `{ appointment_id: 1 }`. Pembacaan RME pasien dilindungi ownership check di service. Aggregation (FT-10): `$unwind symptoms` → `$group` → `$sort` → `$limit` untuk 10 diagnosis terbanyak.

### `doctor_reviews` — ulasan & rating

| Field | Tipe |
| --- | --- |
| _id | ObjectId |
| doctor_id / patient_id | Number |
| patient_username | String |
| rating | Number 1–5 |
| comment | String |
| tags | Array of String |
| replies | Array of Object (`_id`, `user_id`, `body`, `created_at`) |
| helpful_count | Number |
| helpful_by | Array of Number |
| created_at | ISODate |

`UNIQUE Index { doctor_id: 1, patient_id: 1 }` — 1 pasien hanya 1 ulasan per dokter (error `DUPLICATE_REVIEW`). Index `{ doctor_id: 1, rating: -1 }`. Operasi atomik: `$push` untuk balasan; `$addToSet` + `$inc` untuk helpful (toggle). Aggregation `$facet` untuk distribusi & rata-rata rating.

## Decision — kenapa dipisah dua DB

| Data | DB | Alasan |
| --- | --- | --- |
| users, jadwal, appointment, outbox, RBAC | PostgreSQL | ACID, locking baris, constraint unik & CHECK |
| RME, ulasan | MongoDB | dokumen bersarang fleksibel (resep, lab, replies), pipeline agregasi |
