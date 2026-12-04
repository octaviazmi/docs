# MedicFo — API

Daftar endpoint + contoh request/response. Base URL: `http://localhost:8080/api/v1`.

Semua response memakai envelope (CONVENTIONS.md). Auth: `Authorization: Bearer <access_token>`. Route didaftarkan di `route/`, logika di `app/service`.

## Auth (FT-01, FT-02) — publik

| Method | Path | Role |
| --- | --- | --- |
| POST | `/auth/register` | publik (pasien) |
| POST | `/auth/login` | publik |
| POST | `/auth/refresh` | publik (refresh token) |
| POST | `/auth/logout` | semua (revoke refresh token) |

```json
// POST /auth/login — request
{ "email": "budi@mail.com", "password": "secret123" }

// 200
{ "success": true, "message": "login success",
  "data": { "accessToken": "eyJhb...", "refreshToken": "d8f2...", "expiresIn": 900 },
  "errors": null }

// 401
{ "success": false, "message": "",
  "data": null, "errors": { "code": "INVALID_CREDENTIALS", "detail": "email or password is wrong" } }

// 429 (rate limiter per-IP, endpoint auth saja)
{ "success": false, "message": "", "data": null,
  "errors": { "code": "RATE_LIMITED", "detail": "too many attempts, try again later" } }
```

## Doctors (FT-03) — cursor pagination

| Method | Path | Role |
| --- | --- | --- |
| POST | `/doctors` | admin |
| PATCH | `/doctors/:id` | admin |
| GET | `/doctors` | semua |
| GET | `/doctors/:id` | semua |

```json
// GET /doctors?limit=10&cursor=MTcwOTQxNzYwMHw1  (cursor = base64(created_at|id))
// 200
{ "success": true, "message": "ok",
  "data": { "items": [
    { "id": 5, "name": "dr. Sinta", "specialization": "Cardiology", "phone": "0812..." }
  ],
  "nextCursor": "MTcwOTQxNzY1MHw3", "hasMore": true },
  "errors": null }
```

Keyset pagination: `WHERE (created_at, id) < ($cursor) ORDER BY created_at DESC, id DESC LIMIT $limit`.

## Schedules (FT-04) — admin

| Method | Path | Role |
| --- | --- | --- |
| POST | `/schedules` | admin |
| PATCH | `/schedules/:id` | admin (optimistic locking `version`) |
| GET | `/schedules?doctor_id=&date=` | semua |
| GET | `/schedules/:id` | semua |

```json
// PATCH /schedules/12 — request (kirim version yang terbaca)
{ "dayOfWeek": 1, "startTime": "08:00", "endTime": "12:00",
  "quota": 20, "version": 3 }

// 409 bila version basi (lost update)
{ "success": false, "message": "", "data": null,
  "errors": { "code": "VERSION_CONFLICT", "detail": "schedule was modified, reload and retry" } }
```

## Appointments (FT-05, FT-06) — patient, doctor, receptionist

Semua endpoint memerlukan JWT dan permission sesuai role.

| Method | Path | Role / permission |
| --- | --- | --- |
| POST | `/appointments` | patient — `appointment:create` |
| GET | `/appointments/me` | patient — `appointment:read` |
| GET | `/appointments?schedule_id=&date=` | doctor/receptionist — `appointment:read`; minimal satu filter wajib diisi |
| DELETE | `/appointments/:id` | pasien pemilik, status harus `booked` — `appointment:cancel` |
| PATCH | `/appointments/:id/status` | doctor/receptionist — `appointment:status` |

```json
// POST /appointments — request
{ "scheduleId": 12, "appointmentDate": "2026-12-07" }

// 201 — contoh response appointment
{ "success": true, "message": "appointment created",
  "data": { "id": 98, "patientId": 21, "scheduleId": 12,
            "appointmentDate": "2026-12-07", "queueNumber": 7,
            "status": "booked", "createdAt": "2026-12-04T10:00:00Z" },
  "errors": null }

// 409 bila kuota tanggal tersebut habis
{ "success": false, "message": "", "data": null,
  "errors": { "code": "QUOTA_EXCEEDED", "detail": "doctor schedule quota is full" } }

// DELETE /appointments/98 — hanya pemilik, status booked
// 200: message "appointment cancelled"; data berisi appointment berstatus cancelled.

// PATCH /appointments/98/status — request oleh doctor/receptionist
{ "status": "checked_in" }   // booked -> checked_in -> completed
```

Pembatalan mengembalikan satu slot kuota untuk jadwal dan tanggal terkait. Pasien tidak dapat membatalkan appointment milik pasien lain atau appointment yang bukan berstatus `booked`.

### Outbox Event (FT-06) — internal

Setelah booking berhasil, event `appointment.created` ditulis ke tabel `outbox` dalam transaksi yang sama dengan reservasi kuota dan pembuatan appointment. Payload menggunakan field snake_case untuk kontrak worker:

```json
{
  "appointment_id": 98,
  "user_id": 21,
  "schedule_id": 12,
  "appointment_date": "2026-12-07",
  "queue_number": 7,
  "patient_name": "budi",
  "doctor_name": "dr. Sinta"
}
```

## Medical Records (FT-08) — MongoDB

| Method | Path | Role |
| --- | --- | --- |
| POST | `/medical-records` | doctor |
| PATCH | `/medical-records/:id` | doctor |
| GET | `/medical-records/patient/:id` | patient (hanya miliknya — ownership check), doctor |
| GET | `/medical-records/appointment/:id` | doctor, patient (pemilik) |

```json
// POST /medical-records — request
{ "appointmentId": 98, "patientId": 21,
  "diagnosis": "Hypertension", "symptoms": ["headache", "dizziness"],
  "vitalSigns": { "bloodPressure": "140/90", "temp": 36.8, "heartRate": 88 },
  "prescriptions": [ { "medicineName": "Amlodipine", "dosage": "1x10mg", "notes": "after meal" } ],
  "labResults": [ { "testName": "CBC", "result": "normal", "fileUrl": "https://..." } ] }

// 201
{ "success": true, "message": "medical record created",
  "data": { "id": "678a1f2b3c...", "doctorName": "dr. Sinta" }, "errors": null }

// 403 bila patient membaca RME orang lain
{ "success": false, "message": "", "data": null,
  "errors": { "code": "FORBIDDEN", "detail": "you can only read your own medical records" } }
```

## Reviews (FT-09) — MongoDB

| Method | Path | Role |
| --- | --- | --- |
| POST | `/doctors/:id/reviews` | patient (unique 1 per pasien per dokter) |
| POST | `/reviews/:id/replies` | doctor |
| POST | `/reviews/:id/helpful` | patient (toggle, `$addToSet` + `$inc` atomik) |
| GET | `/doctors/:id/reviews` | publik |

```json
// POST /doctors/5/reviews — request
{ "rating": 5, "comment": "Sangat sabar dan jelas.", "tags": ["ramah", "teliti"] }

// 409 bila sudah pernah mengulas (unique index doctor_id+patient_id)
{ "success": false, "message": "", "data": null,
  "errors": { "code": "DUPLICATE_REVIEW", "detail": "you already reviewed this doctor" } }

// POST /reviews/678a.../replies — request
{ "body": "Terima kasih atas feedbacknya." }
```

## Analytics (FT-10) — Mongo aggregation

| Method | Path | Role |
| --- | --- | --- |
| GET | `/reports/top-diagnoses?limit=10&from=&to=` | doctor, admin |
| GET | `/reports/doctor-ratings` | doctor, admin (`$facet` distribusi bintang + rata-rata) |

```json
// 200
{ "success": true, "message": "ok",
  "data": { "items": [ { "diagnosis": "Hypertension", "count": 42 } ] }, "errors": null }
```

## Reports & Export (FT-11) — content negotiation

| Method | Path | Role |
| --- | --- | --- |
| GET | `/reports/appointments?date=` | admin, receptionist |

Header `Accept: application/json` → envelope JSON; `Accept: text/csv` → file CSV (`Content-Type: text/csv`, `Content-Disposition: attachment`).

```csv
queue_number,patient_name,doctor_name,status,checked_in_at
7,Budi,dr. Sinta,completed,2025-01-20T09:14:00Z
```

## Monitoring (FT-12) — admin

| Method | Path | Role |
| --- | --- | --- |
| GET | `/admin/queue` | admin (outbox pending count, worker stats) |
| GET | `/health` | publik (status PG, Mongo, Redis) |

```json
// 200
{ "success": true, "message": "ok",
  "data": { "postgres": "up", "mongo": "up", "redis": "up", "outboxPending": 3 },
  "errors": null }
```

## Notifications (FT-07) — patient

| Method | Path | Role |
| --- | --- | --- |
| GET | `/notifications/mine` | patient |

## Swagger (FT-13)

Dokumentasi interaktif: `GET /swagger/index.html` (hasil `swag init`, file di `docs/`). Semua endpoint di atas wajib punya anotasi swaggo di route.

## Health & error umum

- Semua 404 → `{ "errors": { "code": "NOT_FOUND" } }`.
- Token kadaluarsa → `401 TOKEN_EXPIRED`; tanpa token → `401 UNAUTHORIZED`.
- Daftar `errors.code` yang dijanjikan sistem: `INVALID_CREDENTIALS, RATE_LIMITED, VERSION_CONFLICT, QUOTA_EXCEEDED, FORBIDDEN, DUPLICATE_REVIEW, NOT_FOUND, TOKEN_EXPIRED, UNAUTHORIZED, INTERNAL_ERROR`.
