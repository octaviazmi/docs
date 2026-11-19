# MODUL PRAKTIKUM PEMROGRAMAN BACKEND LANJUT

# Pertemuan 9 — Transactions & Concurrency

# EDISI PUZZLE — modul ini memuat kesalahan yang disengaja

| Program Studi | D4 Teknik Informatika — Fakultas Vokasi, Universitas Airlangga |
| --- | --- |
| Mata Kuliah | Praktikum Pemrograman Backend Lanjut (2 SKS) — Semester 5 |
| Alokasi Waktu | 100 menit praktikum terbimbing + 100 menit tugas mandiri |

### Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini, mahasiswa diharapkan mampu:

1. Menjelaskan race condition berpola baca–periksa–tulis (check-then-act), dan mengapa ia lolos dari 
pengujian satu per satu.

2. Menjelaskan sifat ACID dan menerapkan transaction di Go dengan pgx, termasuk pola defer Rollback.

3. Membedakan dan memilih tiga teknik pengendalian konkurensi: UPDATE bersyarat yang atomik, 
pessimistic locking (SELECT ... FOR UPDATE), dan optimistic locking (kolom version).

4. Menjelaskan perbedaan isolation level READ COMMITTED dan REPEATABLE READ beserta akibatnya 
bagi aplikasi.

5. Mengenali deadlock, menjelaskan penyebabnya, dan mencegahnya dengan urutan penguncian yang 
seragam.

6. Merancang repository yang dapat bekerja di luar maupun di dalam transaction melalui interface DBTX.

7. Membuktikan ada atau tidaknya race condition dengan uji beban serentak memakai goroutine, lalu 
menemukan dan memperbaiki kesalahan pada kode konkurensi.

#### Mengapa kita baru membutuhkan transaction sekarang

Sejak Modul 3, hampir setiap endpoint kita hanya menjalankan SATU SQL statement. Di PostgreSQL, satu 
statement selalu atomik dengan sendirinya — ia berhasil seluruhnya atau gagal seluruhnya. Itulah sebabnya 
sampai sekarang kita tidak pernah membutuhkan transaction.

KRS mengubah keadaan itu. Mendaftar kelas berarti dua perubahan: menambah jumlah peserta DAN mencatat 
pendaftaran. Pindah kelas berarti empat perubahan sekaligus. Dan pada hari pertama KRS dibuka, ratusan 
mahasiswa melakukannya pada detik yang sama.

## A. Landasan Teori

### A.1 Dua Mahasiswa, Satu Kursi Terakhir

Kelas Kecerdasan Buatan tinggal satu kursi. Andi dan Budi menekan tombol "Ambil" pada detik yang sama. 
Server melayani keduanya secara bersamaan, dan urutan kejadiannya bisa seperti ini:

| Waktu | Request Andi | Request Budi | Isi database |
| --- | --- | --- | --- |
| t1 | Baca sisa kursi: 1 |  | sisa 1 |
| t2 |  | Baca sisa kursi: 1 | sisa 1 |

---

| Waktu | Request Andi | Request Budi | Isi database |
| --- | --- | --- | --- |
| t3 | "Masih ada, daftarkan" |  |  |
| t4 |  | "Masih ada, daftarkan" |  |
| t5 | Tulis: Andi terdaftar, sisa 0 |  | Andi |
| t6 |  | Tulis: Budi terdaftar, sisa 0 | Andi, Budi — kelebihan satu |

Perhatikan bahwa aturan "jika sisa lebih dari nol, daftarkan" sama sekali tidak salah. **Yang salah adalah 
anggapan bahwa dunia tidak berubah di antara saat memeriksa dan saat menulis.** Pola ini disebut checkthen-act atau baca–periksa–tulis, dan merupakan sumber race condition paling umum di aplikasi web.

Ada kerugian kedua yang lebih halus. Pada t5 dan t6, keduanya menulis "sisa = 0" — angka yang dihitung dari 
bacaan lama. Seharusnya sisa menjadi −1 (dua orang mengambil dari satu kursi), tetapi satu pengurangan 
hilang begitu saja. Kerugian ini disebut *lost update:* dua perubahan terjadi, hanya satu yang tercatat.

### A.2 Mengapa Bug Ini Lolos dari Pengujian Biasa

Pada Langkah 4 Anda akan menulis versi naif dari endpoint pendaftaran, lalu mengujinya dengan dua cara. 
Hasil berikut adalah keluaran yang benar-benar diamati, dengan kelas berkuota 5:

| Cara menguji | Berhasil mendaftar | enrolled_count | Baris enrollments | Kesimpulan |
| --- | --- | --- | --- | --- |
| 7 mahasiswa bergiliran, satu per satu | 5 (sisanya ditolak) | 5 | 5 | Tampak benar |
| 60 mahasiswa serentak | 60 | 1 sampai 3 | 60 | Kelebihan 55 orang |

**Kode yang sama lulus sempurna pada uji pertama dan gagal total pada uji kedua.** Race condition hanya 
muncul ketika request benar-benar berjalan bersamaan. Di laptop pengembang hal itu hampir tidak pernah 
terjadi; di hari pertama KRS dibuka, hal itu terjadi setiap detik. Karena itu pertemuan ini dimulai dengan 
membangun alat yang mampu mengirim puluhan request pada saat yang sama.

### A.3 Transaction dan Sifat ACID

Bayangkan pindah kelas: keluar dari kelas A, lalu masuk ke kelas B. Bila server mati tepat di antara keduanya, 
mahasiswa sudah keluar dari A tetapi belum masuk ke B — ia kehilangan keduanya. Transaction mencegah 
keadaan setengah jadi semacam ini: sekumpulan perubahan diperlakukan sebagai satu kesatuan.

| Sifat | Artinya | Contoh pada KRS |
| --- | --- | --- |
| Atomicity | Semua perubahan terjadi, atau tidak satu pun | Pindah kelas: keluar dan masuk terjadi bersamaan, atau keduanya batal |
| Consistency | Data selalu berpindah dari satu keadaan sah ke keadaan sah lainnya | Jumlah peserta tidak pernah melebihi kuota (dijaga CHECK constraint) |

---

| Sifat | Artinya | Contoh pada KRS |
| --- | --- | --- |
| Isolation | Transaction yang berjalan bersamaan tidak saling mengganggu — sejauh isolation level yang dipilih | Lihat A.5: "sejauh" adalah kata yang penting |
| Durability | Setelah COMMIT, perubahan tetap tersimpan walau server mati | KRS yang sudah disimpan tidak hilang karena listrik padam |

#### Kesalahpahaman paling umum: "pakai transaction saja, masalah selesai"

Kami membungkus versi naif dari A.2 dengan transaction, tanpa mengubah apa pun selain itu, lalu 
menjalankan uji yang sama. Hasil tiga kali percobaan: 24, 50, dan 50 dari 60 mahasiswa tetap berhasil masuk 
ke kelas berkuota 5.

Mengapa? Pada isolation level bawaan PostgreSQL (READ COMMITTED), SELECT biasa tidak mengunci apa pun. 
Dua transaction tetap sama-sama dapat membaca "masih ada kursi", karena keduanya membaca sebelum 
yang lain menyimpan.

Transaction menjamin atomicity — semua atau tidak sama sekali. Transaction TIDAK otomatis menjamin bebas 
dari race condition. Untuk itu dibutuhkan salah satu dari tiga teknik pada A.4.

### A.4 Tiga Cara Mencegah Race Condition

#### Cara 1 — UPDATE bersyarat yang atomik

Gagasannya: jangan membaca lalu menulis. Suruh database memeriksa dan menulis dalam satu gerakan.

```sql
UPDATE courses SET enrolled_count = enrolled_count + 1
WHERE id = $1 AND enrolled_count < quota
RETURNING id, enrolled_count;
```

Analoginya mesin tiket otomatis: pemeriksaan "tiket masih ada?" dan pengeluaran tiket terjadi di dalam satu 
mesin yang sama, tidak ada celah di antaranya. PostgreSQL mengunci baris tersebut selama UPDATE berjalan. 
Request kedua harus menunggu, dan ketika gilirannya tiba, syarat WHERE diperiksa ulang terhadap nilai yang 
TERBARU. Bila kursi sudah habis, UPDATE tidak mengubah satu baris pun — dan itulah tanda "kelas penuh".

Cara ini paling sederhana dan paling cepat. Kelemahannya: hanya cocok bila seluruh aturan dapat ditulis 
dalam satu klausa WHERE.

#### Cara 2 — Pessimistic locking dengan SELECT ... FOR UPDATE

Gagasannya: kunci dulu, baru berpikir. Analoginya kamar pas di toko baju — yang sedang di dalam mengunci 
pintu, yang lain antre di luar sampai pintu dibuka. SELECT ... FOR UPDATE mengunci baris yang dibacanya 
sampai transaction selesai (COMMIT atau ROLLBACK).

Cara ini dibutuhkan ketika keputusan memerlukan pembacaan beberapa data lalu perhitungan di Go. 
Contohnya batas 24 SKS: kita harus menjumlahkan SKS seluruh kelas yang sudah diambil, lalu memutuskan. 
Aturan ini tidak dapat ditulis sebagai satu klausa WHERE pada tabel courses, karena datanya tersebar di 
banyak baris enrollments.

**Coba sendiri dengan dua terminal psql.** Jalankan perintah sesuai urutan waktu di kolom kiri:

```sql
-- t0  TERMINAL 1
BEGIN;
SELECT code, enrolled_count FROM courses WHERE code = 'IF399' FOR UPDATE;
```

---

```sql
--  code  | enrolled_count
-- -------+----------------
--  IF399 |              0

-- t1  TERMINAL 2  (perintah ini MENGGANTUNG — tidak ada keluaran)
BEGIN;
SELECT code, enrolled_count FROM courses WHERE code = 'IF399' FOR UPDATE;

-- t2  TERMINAL 1
UPDATE courses SET enrolled_count = enrolled_count + 1 WHERE code = 'IF399';
COMMIT;

-- t3  TERMINAL 2 seketika lepas dan membaca nilai TERBARU
--  code  | enrolled_count
-- -------+----------------
--  IF399 |              1
ROLLBACK;
```

Terminal 2 tidak membaca 0, melainkan 1 — nilai setelah terminal 1 menyimpan. Itulah yang membuat 
pemeriksaan sesudahnya aman: tidak ada yang dapat mengubah data di antara saat Anda memeriksa dan 
saat Anda menulis, karena semua yang lain sedang antre.

*Penting: kembalikan nilai IF399 ke 0 setelah percobaan ini dengan menjalankan skrip reset pada Langkah 1.*

#### Cara 3 — Optimistic locking dengan kolom version

Gagasannya: tidak mengunci apa pun, tetapi periksa saat menyimpan. Analoginya Google Docs atau Git: Anda 
bebas mengedit, lalu ketika menyimpan, sistem memeriksa apakah orang lain sudah menyimpan lebih dulu. 
Bila ya, simpanan Anda ditolak dan Anda diminta memuat ulang.

```sql
UPDATE courses SET quota = $1, version = version + 1
WHERE id = $2 AND version = $3;   -- $3 = version yang dilihat client
```

Cara ini cocok untuk perubahan oleh manusia yang membutuhkan waktu lama — misalnya admin membuka 
form ubah kuota, lalu ditinggal makan siang. Memakai pessimistic locking di sini berarti baris itu terkunci 
selama admin makan siang, dan seluruh pendaftaran ke kelas itu ikut tertahan.

| Teknik | Memegang kunci? | Saat terjadi bentrokan | Cocok untuk | Dipakai pada |
| --- | --- | --- | --- | --- |
| UPDATE bersyarat | Sesaat, selama UPDATE | UPDATE mengenai 0 baris | Aturan yang muat dalam satu WHERE | Kuota kelas |
| Pessimistic (FOR UPDATE) | Sampai transaction selesai | Yang datang belakangan menunggu | Keputusan yang butuh membaca banyak data | Batas SKS, pindah kelas |
| Optimistic (version) | Tidak | Yang menyimpan belakangan ditolak | Edit oleh manusia yang lama | Ubah kuota oleh admin |

### A.5 Isolation Level

Isolation level menentukan seberapa jauh sebuah transaction "melihat" perubahan yang dibuat transaction 
lain selama ia berjalan.

---

| Isolation level | Yang dilihat transaction | Konsekuensi |
| --- | --- | --- |
| READ COMMITTED (bawaan PostgreSQL) | Setiap pernyataan melihat data yang sudah di-commit saat pernyataan itu DIMULAI | Dua SELECT yang sama di dalam satu transaction bisa memberi hasil berbeda |
| REPEATABLE READ | Seluruh transaction melihat satu potret (snapshot) yang diambil di awal | Bila mencoba mengubah baris yang sudah diubah pihak lain, transaction ditolak |
| SERIALIZABLE | Hasil akhir dijamin sama dengan bila semua transaction dijalankan satu per satu | Paling aman, paling sering menolak transaction |

PostgreSQL tidak pernah melakukan dirty read — membaca data yang belum di-commit. Bila Anda meminta 
READ UNCOMMITTED, PostgreSQL memperlakukannya sebagai READ COMMITTED.

#### Coba sendiri dengan dua terminal psql:

```sql
-- ===== Percobaan 1: READ COMMITTED =====
-- TERMINAL 1
BEGIN;
SELECT quota FROM courses WHERE code = 'IF301';      -- 40
-- TERMINAL 2
UPDATE courses SET quota = 41 WHERE code = 'IF301';
-- TERMINAL 1
SELECT quota FROM courses WHERE code = 'IF301';      -- 41  <- berubah!
COMMIT;

-- ===== Percobaan 2: REPEATABLE READ =====
-- TERMINAL 1
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT quota FROM courses WHERE code = 'IF301';      -- 41
-- TERMINAL 2
UPDATE courses SET quota = 42 WHERE code = 'IF301';
-- TERMINAL 1
SELECT quota FROM courses WHERE code = 'IF301';      -- 41  <- tetap
UPDATE courses SET quota = quota + 1 WHERE code = 'IF301';
-- ERROR:  could not serialize access due to concurrent update
ROLLBACK;

-- TERMINAL 2: kembalikan seperti semula
UPDATE courses SET quota = 40 WHERE code = 'IF301';
```

Kesalahan pada percobaan 2 memiliki kode SQLSTATE 40001 (serialization failure). Ini bukan kesalahan 
program: ini cara PostgreSQL berkata "coba lagi". Aplikasi yang memakai isolation level di atas READ 
COMMITTED wajib siap mengulang transaction. Pada modul ini kita tetap memakai READ COMMITTED dan 
mengendalikan konkurensi secara eksplisit dengan teknik A.4, karena perilakunya lebih mudah diperkirakan. 
Meski begitu, TxManager pada Langkah 5 tetap siap mengulang bila kode 40001 muncul.

### A.6 Deadlock

Bayangkan dua mobil berhadapan di jembatan yang hanya muat satu lajur. Masing-masing menunggu yang 
lain mundur, dan tidak satu pun mau mundur. Itulah deadlock: dua transaction saling menunggu kunci yang 
dipegang lawannya.

#### Coba sendiri:

```sql
-- t0  TERMINAL 1
BEGIN;
UPDATE courses SET enrolled_count = enrolled_count WHERE code = 'IF101';
-- t0  TERMINAL 2
```

---

```sql
BEGIN;
UPDATE courses SET enrolled_count = enrolled_count WHERE code = 'IF102';

-- t1  TERMINAL 1  (menggantung: IF102 dipegang terminal 2)
UPDATE courses SET enrolled_count = enrolled_count WHERE code = 'IF102';

-- t2  TERMINAL 2  (menunggu IF101 yang dipegang terminal 1 -> lingkaran)
UPDATE courses SET enrolled_count = enrolled_count WHERE code = 'IF101';
-- ERROR:  deadlock detected
-- DETAIL:  Process 7858 waits for ShareLock on transaction 2265;
--          blocked by process 7853.
--          Process 7853 waits for ShareLock on transaction 2266;
--          blocked by process 7858.

-- terminal 1 seketika lepas. Akhiri keduanya:
ROLLBACK;   -- di terminal 1 dan terminal 2
```

PostgreSQL memeriksa deadlock setelah sebuah transaction menunggu selama deadlock_timeout
(bawaannya 1 detik), lalu membatalkan salah satunya dengan kode SQLSTATE 40P01. Database tidak macet 
selamanya — tetapi setiap deadlock berarti satu detik terbuang dan satu request gagal.

**Pencegahannya sederhana:** semua transaction mengambil kunci dengan urutan yang sama, misalnya selalu 
id terkecil lebih dulu. Bila kedua mobil sepakat bahwa yang dari utara selalu lewat lebih dulu, lingkaran 
tunggu tidak mungkin terbentuk.

Seberapa besar pengaruhnya? Kami menjalankan 20 pasang mahasiswa yang pindah kelas berlawanan arah 
secara serentak (40 request):

|  | Tanpa urutan kunci | Dengan urutan kunci |
| --- | --- | --- |
| Deadlock terdeteksi PostgreSQL | 4 sampai 12 per percobaan | 0 |
| Request berhasil | 4 sampai 15 dari 40 | 40 dari 40 |
| Waktu total | sekitar 5 detik | sekitar 70-80 milidetik |

Kegagalan tanpa urutan kunci jauh lebih banyak daripada jumlah deadlock-nya. Setiap deadlock membuat 
transaction menunggu 1 detik sambil memegang koneksi dari pool. Pool kita hanya berisi 10 koneksi, 
sehingga request lain bahkan tidak kebagian koneksi untuk memulai transaction, dan akhirnya terhenti oleh 
batas waktu 5 detik. Satu masalah kecil di dalam database menjalar menjadi kemacetan seluruh aplikasi.

### A.7 Transaction di dalam Clean Architecture

**Siapa yang membuka transaction?** Jawabannya: service, bukan repository. Hanya service yang tahu langkahlangkah mana yang harus berhasil bersama — "kurangi kelas lama, tambah kelas baru, catat pendaftaran". 
Bila setiap method repository membuka transaction-nya sendiri, setiap langkah menjadi transaction terpisah, 
dan atomicity antarlangkah hilang.

Masalahnya, repository kita selama ini terikat pada pool. Solusinya adalah interface DBTX. Analoginya colokan 
listrik universal: pool dan transaction sama-sama punya bentuk colokan yang sama — sama-sama memiliki 
method Exec, Query, dan QueryRow. Repository yang hanya mengenal "colokan" itu tidak perlu tahu sedang 
dicolokkan ke pool atau ke transaction. Method repo.WithTx(tx) menghasilkan salinan repository yang 
dicolokkan ke transaction tersebut.

---

#### Empat aturan emas transaction:

1. Sesingkat mungkin. Transaction memegang satu koneksi pool dan seluruh kunci yang diambilnya 
sampai selesai. Pool kita hanya berisi 10 koneksi.

2. Jangan memanggil layanan di luar database di dalam transaction — mengirim email, memanggil API 
lain. Selain lambat, tindakan itu tidak ikut dibatalkan saat ROLLBACK, dan bisa terjadi berulang kali bila 
transaction dicoba ulang.

3. Selalu ditutup, apa pun yang terjadi: COMMIT bila berhasil, ROLLBACK bila gagal. Transaction yang 
dibiarkan terbuka adalah koneksi yang hilang dari pool untuk selamanya.

4. Seluruh query di dalam satu transaction harus lewat transaction itu, bukan lewat pool. Query lewat 
pool berjalan di koneksi lain, di luar transaction — dan bisa tertahan oleh kunci milik transaction itu 
sendiri.

## B. Langkah Panduan

Lanjutkan proyek latihan-fiber dari Modul 7. Tidak ada dependency baru: seluruh kemampuan transaction 
sudah tersedia di pgx.

**B.0 Cara Berburu Kesalahan Konkurensi**

| Urutan | Yang dikerjakan | Mengapa |
| --- | --- | --- |
| 1. Dengarkan compiler | Jalankan go build ./... dan baca pesannya sampai selesai, termasuk nomor baris | Tiga kesalahan tumbang di sini. Perhatikan: baris yang ditunjuk compiler tidak selalu baris yang salah |
| 2. Bandingkan komentar dengan kode | Komentar di modul ini dijamin benar | Kode yang bertentangan dengan komentarnya adalah tersangka utama |
| 3. Bandingkan dengan Bagian A | Teori menyebut aturan tertentu: urutan kunci, siapa memakai pool, kapan kunci dipegang | Teori dan kode yang berbeda berarti kodenya yang salah |
| 4. Uji terhadap Bagian C — berulang kali | Jalankan setiap uji minimal tiga kali | Satu kali lolos bukan bukti apa pun untuk kode konkurensi |
| 5. Intip database secara langsung | Bandingkan enrolled_count dengan COUNT(*) baris enrollments; pantau pg_stat_activity | Gejala konkurensi sering hanya terlihat di database, tidak di response |

Kueri pemantau berikut menampilkan seluruh koneksi aplikasi yang sedang tidak menganggur. Jalankan di 
terminal terpisah ketika server terasa "macet":

```sql
SELECT pid, state, now() - xact_start AS lama, left(query, 60) AS query
FROM pg_stat_activity
WHERE datname = 'praktikum_backend' AND state <> 'idle';
```

**Satu petunjuk umum: bila server tiba-tiba berhenti melayani dan baru pulih setelah dijalankan ulang, 
jangan langsung menjalankannya ulang. Catat dulu apa yang terakhir Anda lakukan dan jalankan kueri 
pemantau di atas.** Kapan sebuah server "mati" adalah petunjuk yang sangat berharga.

---

**LANGKAH 1 — Skema Kelas dan KRS**

▸ **migrations/005_courses.sql**

```sql
-- Migration 005: kelas dan KRS
--   psql -U postgres -d praktikum_backend -f migrations/005_courses.sql

CREATE TABLE IF NOT EXISTS courses (
    id             SERIAL       PRIMARY KEY,
    code           VARCHAR(20)  NOT NULL UNIQUE,
    name           VARCHAR(120) NOT NULL,
    credits        SMALLINT     NOT NULL CHECK (credits BETWEEN 1 AND 6),
    quota          INTEGER      NOT NULL CHECK (quota > 0),
    enrolled_count INTEGER      NOT NULL DEFAULT 0,
    version        INTEGER      NOT NULL DEFAULT 1,
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),

    -- Jaring pengaman terakhir. Bila kode aplikasi benar, constraint ini
    -- TIDAK PERNAH terpicu. Bila suatu hari terpicu, artinya ada bug di
    -- kode kita — dan database menolak menyimpan keadaan yang mustahil.
    CONSTRAINT courses_enrolled_within_quota
        CHECK (enrolled_count >= 0 AND enrolled_count <= quota)
);

CREATE TABLE IF NOT EXISTS enrollments (
    id         BIGSERIAL   PRIMARY KEY,
    course_id  INTEGER     NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    user_id    INTEGER     NOT NULL REFERENCES users(id)   ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Satu mahasiswa hanya boleh terdaftar satu kali di kelas yang sama.
    CONSTRAINT enrollments_course_user_unique UNIQUE (course_id, user_id)
);

CREATE INDEX IF NOT EXISTS enrollments_user_idx ON enrollments (user_id);

INSERT INTO courses (code, name, credits, quota) VALUES
    ('IF101', 'Pemrograman Backend Lanjut', 3, 40),
    ('IF102', 'Basis Data Lanjut',          3, 40),
    ('IF301', 'Kecerdasan Buatan',          3, 40),
    ('IF302', 'Keamanan Informasi',         3, 40),
    ('IF303', 'Komputasi Awan',             3, 40),
    ('IF304', 'Data Mining',                3, 40),
    ('IF305', 'Pemrograman Mobile',         3, 40),
    ('IF306', 'Interaksi Manusia Komputer', 3, 40),
    ('IF307', 'Sistem Terdistribusi',       3, 40),
    ('IF308', 'Visi Komputer',              3, 40),
    ('IF309', 'Pemrosesan Bahasa Alami',    3, 40),
    ('IF310', 'Manajemen Proyek TI',        3, 40),
    ('IF399', 'Kelas Rebutan',              3, 5)
ON CONFLICT (code) DO NOTHING;

INSERT INTO permissions (name, description) VALUES
    ('course:manage', 'Mengubah kuota dan data kelas')
ON CONFLICT (name) DO NOTHING;

INSERT INTO role_permissions (role_name, permission_name) VALUES
    ('admin', 'course:manage')
ON CONFLICT DO NOTHING;
```

Tiga keputusan perancangan yang perlu dipahami:

• **UNIQUE (course_id, user_id).** Aturan "satu mahasiswa hanya sekali di kelas yang sama" dijaga 
database. Dua request ganda yang datang bersamaan tidak mungkin sama-sama berhasil, sepintar apa 
pun urutan kejadiannya.

---

• **Kolom enrolled_count.** Secara teori jumlah peserta dapat dihitung dengan COUNT(*). Kolom ini 
disimpan karena UPDATE bersyarat (A.4, cara 1) membutuhkan sebuah kolom untuk dibandingkan 
dengan quota. Konsekuensinya: kolom ini WAJIB selalu sama dengan jumlah baris enrollments. 
Menjaga kesamaan itu adalah tugas transaction.

• **CHECK constraint sebagai jaring pengaman.** Bila kode aplikasi benar, constraint ini tidak pernah 
terpicu. Bila terpicu, artinya ada bug di kode kita — dan database menolak menyimpan keadaan yang 
mustahil. Karena itu pelanggarannya kita perlakukan sebagai 500, bukan 409.

▸ **migrations/006_seed_loadtest.sql**

```sql
-- Migration 006: 60 akun mahasiswa untuk uji beban
-- HANYA untuk database praktikum. Jangan dijalankan di server sungguhan.
--
-- Kolom password diisi '!' — bukan hash bcrypt yang sah — sehingga akun
-- ini TIDAK MUNGKIN dipakai login. Alat uji beban membuat token sendiri.
INSERT INTO users (username, email, password, role)
SELECT 'mhs' || LPAD(g::TEXT, 3, '0'),
       'mhs' || LPAD(g::TEXT, 3, '0') || '@student.unair.ac.id',
       '!', 'user'
FROM generate_series(1, 60) AS g
ON CONFLICT DO NOTHING;
```

#### Jalankan keduanya:

psql -U postgres -d praktikum_backend -f migrations/005_courses.sql
psql -U postgres -d praktikum_backend -f migrations/006_seed_loadtest.sql

#### Skrip reset untuk uji beban

Setiap uji beban mengubah isi database. Sebelum mengulang sebuah uji, kembalikan keadaannya dengan 
skrip berikut. Simpan sebagai reset.sql di luar folder proyek:

```sql
DELETE FROM enrollments
WHERE user_id IN (SELECT id FROM users WHERE username LIKE 'mhs%');

UPDATE courses c
SET enrolled_count = (SELECT COUNT(*) FROM enrollments e WHERE e.course_id = c.id);
```

**Ini satu-satunya perintah DELETE pada modul ini, dan sengaja dibatasi pada akun mhs001 sampai mhs060.** 
Baris kedua menghitung ulang enrolled_count dari baris enrollments yang sebenarnya — sebuah pengingat 
bahwa penghitung adalah turunan, sedangkan baris enrollments adalah sumber kebenarannya.

psql -U postgres -d praktikum_backend -f reset.sql

#### LANGKAH 2 — DBTX, Model, dan Repository Bagian Baca

Kita mulai dari interface DBTX, karena repository kelas sejak awal dirancang agar dapat dipakai di dalam 
transaction (lihat A.7).

▸ **app/repository/dbtx.go**

package repository
import (
"context"
"errors"
"github.com/jackc/pgx/v5"
"github.com/jackc/pgx/v5/pgconn"
)

---

```javascript
// Kode SQLSTATE dari PostgreSQL yang perlu di
// Daftar lengkapnya ada di lampiran dokument
const (
    codeUniqueViolation        = "23505"
    codeSerializationFailure   = "40001"
    codeDeadlockDetected      = "40P01"
)

// DBTX adalah kemampuan minimum untuk menjal
//
// *pgxpool.Pool dan pgx.Tx sama-sama memenul
// repository yang hanya bergantung pada DBTX
// di dalam transaction tanpa mengubah satu
type DBTX interface {
    Exec(ctx context.Context, sql string, arg
    Query(ctx context.Context, sql string, arg
    QueryRow(ctx context.Context, sql string)
}

func pgErrorCode(err error) string {
    var pgErr *pgconn.PgError
    if errors.As(err, &pgErr) {
        return pgErr.Code
    }
    return ""
}
```

```
kenali aplikasi.
si PostgreSQL "Error Codes".

nkan query.

interface ini. Karena itu
dapat bekerja di luar maupun
ris pun query-nya.

...any) (pgconn.CommandTag, error)
s ...any) (pgx.Rows, error)
args ...any) pgx.Row
```

- app/model/course.go

```java
package model

import "time"

type Course struct {
    ID            int
    Code          string
    Name          string
    Credits       int
    Quota         int
    EnrolledCount int
    Version        int
    CreatedAt      time.T
}
```

```json
`json:"id"`
`json:"code"`
`json:"name"`
`json:"credits"`
`json:"quota"`
`json:"enrolled_count"`
`json:"version"`
me `json:"created_at"`
```

- app/repository/course_repository.go

package repository

```javascript
package Repository

import (
    "context"
    "errors"
    "fmt"

    "github.com/jackc/pgx/v5"

    "latihan-fiber/app/model"
)

type CourseRepository interface {
    // WithTx mengembalikan salinan repository y
    // query-nya di dalam transaction tx.
    WithTx(tx DBTX) CourseRepository

    FindAll(ctx context.Context) ([]model.Course,
    FindByID(ctx context.Context, id int) (model.
    FindByStudent(ctx context.Context, userID int)
}

const courseColumns = `id, code, name, credits,
```

```
g menjalankan seluruh

error)
course, error)
([]model.Course, error)

ota, enrolled_count, version, created_at`
```

---

```go
type coursePostgresRepository struct{ db DBTX }

// NewCourseRepository menerima DBTX. Pada main.go yang dikirim adalah
// pool, sehingga repository ini bekerja di luar transaction sampai
// WithTx dipanggil.
func NewCourseRepository(db DBTX) CourseRepository {
    return &coursePostgresRepository{db: db}
}

func (r *coursePostgresRepository) WithTx(tx DBTX) *coursePostgresRepository {
    return &coursePostgresRepository{db: tx}
}

func scanCourse(row pgx.Row) (model.Course, error) {
    var c model.Course
    err := row.Scan(&c.ID, &c.Code, &c.Name, &c.Credits, &c.Quota,
        &c.EnrolledCount, &c.Version, &c.CreatedAt)
    return c, err
}

func (r *coursePostgresRepository) collect(rows pgx.Rows, err error) ([]model.Course, error) {
    if err != nil {
        return nil, fmt.Errorf("mengambil daftar kelas: %w", err)
    }
    defer rows.Close()

    result := []model.Course{}
    for rows.Next() {
        c, err := scanCourse(rows)
        if err != nil {
            return nil, fmt.Errorf("membaca row kelas: %w", err)
        }
        result = append(result, c)
    }
    return result, rows.Err()
}

func (r *coursePostgresRepository) FindAll(ctx context.Context) ([]model.Course, error) {
    return r.collect(r.db.Query(ctx,
        "SELECT "+courseColumns+" FROM courses ORDER BY code"))
}

func (r *coursePostgresRepository) FindByID(ctx context.Context, id int) (model.Course, error) {
    c, err := scanCourse(r.db.QueryRow(ctx,
        "SELECT "+courseColumns+" FROM courses WHERE id = $1", id))
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return model.Course{}, ErrNotFound
        }
        return model.Course{}, fmt.Errorf("mengambil kelas: %w", err)
    }
    return c, nil
}

func (r *coursePostgresRepository) FindByStudent(ctx context.Context, userID int) ([]model.Course, 
error) {
    return r.collect(r.db.Query(ctx,
        `SELECT c.id, c.code, c.name, c.credits, c.quota, c.enrolled_count, c.version, c.created_at
         FROM courses c
         JOIN enrollments e ON e.course_id = c.id
         WHERE e.user_id = $1
         ORDER BY c.code`, userID))
}
```

Perhatikan bahwa struct repository menyimpan db DBTX, bukan pool *pgxpool.Pool seperti repository user. 
Seluruh query di bawahnya ditulis dengan r.db, sehingga tidak satu baris pun perlu diubah ketika repository 
dipindahkan ke dalam transaction.

---

<u>▸</u> <u><strong>app/service/course&#95;service.go</strong></u>

▸ app/service/course_service.go

```go
package service

import (
    "errors"

    "github.com/gofiber/fiber/v2"

    "latihan-fiber/app/repository"
    "latihan-fiber/helper"
)

type CourseService struct {
    courses repository.CourseRepository
}

func NewCourseService(courses repository.CourseRepository) *CourseService {
    return &CourseService{courses: courses}
}

// ---------- GET /courses ----------

func (s *CourseService) List(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    courses, err := s.courses.FindAll(ctx)
    if err != nil {
        return helper.Internal(err)
    }
    return helper.Success(c, fiber.StatusOK, "daftar kelas berhasil diambil", courses)
}

// ---------- GET /courses/mine ----------

func (s *CourseService) Mine(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }

    courses, err := s.courses.FindByStudent(ctx, current.UserID)
    if err != nil {
        return helper.Internal(err)
    }

    total := 0
    for _, course := range courses {
        total += course.Credits
    }
    return helper.Success(c, fiber.StatusOK, "KRS berhasil diambil", fiber.Map{
        "courses":       courses,
        "total_credits": total,
    })
}

// ---------- GET /courses/:id ----------

func (s *CourseService) Get(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    id, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id harus berupa angka positif")
    }
```

---

```go
    course, err := s.courses.FindByID(ctx, id)
    if err != nil {
        return translateCourseError(err)
    }
    return helper.Success(c, fiber.StatusOK, "kelas ditemukan", course)
}

func translateCourseError(err error) error {
    switch {
    case errors.Is(err, repository.ErrNotFound):
        return helper.NotFound("kelas tidak ditemukan")
    default:
        return helper.Internal(err)
    }
}
```

▸ **route/route.go — tambahkan di akhir fungsi Register**

```
// --- kelas dan KRS ---
courses := api.Group("/courses",
    middleware.RequireJSON,
    middleware.RequireAuth(deps.JWT))

// "/mine" didaftarkan SEBELUM "/:id". Fiber mencocokkan route sesuai
// urutan pendaftaran; bila dibalik, "mine" akan dianggap sebagai :id.
courses.Get("/", deps.CourseService.List)
courses.Get("/mine", deps.CourseService.Mine)
courses.Get("/:id", deps.CourseService.Get)
```

Tambahkan juga field CourseService *service.CourseService pada struct Dependencies.

▸ **main.go — tambahan**

```go
courseRepository := repository.NewCourseRepository(pool)

// ...

courseService := service.NewCourseService(courseRepository)

app := config.NewApp(logger, route.Dependencies{
    // ... field yang sudah ada ...
    CourseService: courseService,
})
```

Uji dengan token milik akun mana pun:

curl localhost:3000/api/v1/courses -H "Authorization: Bearer $TOKEN"
curl localhost:3000/api/v1/courses/mine -H "Authorization: Bearer $TOKEN"

#### LANGKAH 3 — Alat Uji Beban dengan Goroutine

Salin file tools/loadtest/main.go yang dibagikan dosen ke dalam proyek. Folder tools/ bukan bagian 
aplikasi: ia alat untuk membuktikan ada atau tidaknya race condition, dan tidak ikut di-deploy.

Inti alat ini adalah fungsi fire, yang menjalankan banyak pekerjaan secara serentak:

▸ **tools/loadtest/main.go — fungsi fire**

// fire menjalankan n pekerjaan secara serentak dan menghitung hasilnya.
//
// Setiap goroutine menunggu di depan "gerbang" start yang sama. Gerbang
// baru dibuka setelah SELURUH goroutine siap, sehingga request benar-benar
// berangkat hampir bersamaan — bukan bergiliran sesuai urutan dibuatnya.
func fire(n int, job func(i int) string) map[string]int {
var wg sync.WaitGroup
start := make(chan struct{})

---

```go
    results := make(chan string, n)

    for i := 0; i < n; i++ {
        wg.Add(1)
        go func(i int, out <-chan string) {
            defer wg.Done()
            <-start
            out <- job(i)
        }(i, results)
    }

    close(start) // buka gerbang
    wg.Wait()    // tunggu SEMUA goroutine selesai
    close(results)

    tally := map[string]int{}
    for r := range results {
        tally[r]++
    }
    return tally
}
```

Empat konsep Go yang bekerja bersama di sini:

| Konsep | Peran di fungsi fire | Analogi |
| --- | --- | --- |
| goroutine (go func) | Satu "mahasiswa" yang mengirim satu request | Satu pelari |
| channel start | Ditutup sekali dengan close(start); menutup channel membangunkan SEMUA yang sedang menunggu di <-start | Pistol tanda mulai: semua pelari sudah di garis start, lalu berangkat bersama |
| channel results | Tempat setiap goroutine menaruh hasilnya. Diberikapasitas n agar tidak ada goroutine yang tertahan saat menaruh | Kotak pengumpulan nomor dada di garis finis |
| sync.WaitGroup | wg.Add(1) sebelum goroutine dibuat, wg.Done() saat selesai, wg.Wait() menunggu semuanya | Panitia yang menghitung pelari yang sudah sampai |

**Mengapa butuh "pistol tanda mulai"?** Tanpa channel start, goroutine pertama sudah mengirim request 
bahkan sebelum goroutine terakhir selesai dibuat. Request-nya menjadi bergiliran, bukan serentak, dan race 
condition jauh lebih jarang muncul. Uji beban yang tidak serentak memberi rasa aman yang palsu.

Alat ini membuat token sendiri untuk ke-60 akun uji:

// Alat ini mencetak token sendiri karena ia memegang JWT_SECRET.
// Itulah sebabnya JWT_SECRET tidak boleh bocor: siapa pun yang
// memegangnya dapat mencetak token atas nama siapa saja.
token, err := jwtManager.GenerateAccessToken(u)
if err != nil {
return nil, err
}

Cara memakainya (server harus sedang berjalan di terminal lain):

# 60 mahasiswa berebut kelas IF399 (kuota 5)
go run ./tools/loadtest -mode crowd
# 10 mahasiswa, masing-masing mendaftar ke 12 kelas sekaligus (batas 24 SKS)
go run ./tools/loadtest -mode credits
# 20 pasang mahasiswa pindah kelas berlawanan arah (IF101 <-> IF102)

---

go run ./tools/loadtest -mode swap

Mode credits sengaja memakai sepuluh mahasiswa penyerang, bukan satu. Race condition bersifat untunguntungan: satu penyerang kadang kebetulan lolos tanpa memicu masalah. Dengan sepuluh penyerang, cukup 
satu saja yang melewati batas untuk membuktikan kodenya tidak aman.

#### LANGKAH 4 — VERSI NAIF — Saksikan Sendiri Masalahnya

**Kode pada langkah ini SENGAJA SALAH dan TIDAK termasuk sembilan kesalahan**
Tulis, jalankan, amati hasilnya, lalu biarkan. Seluruh method Enroll dan SetEnrolledCount di bawah ini akan 
diganti pada Langkah 6.

▸ **helper/errors.go — tambahan**

```go
// NewError dipakai bila sebuah kegagalan butuh kode yang lebih spesifik
// daripada kode umum di atas — misalnya COURSE_FULL alih-alih CONFLICT.
// Client dapat menampilkan pesan berbeda untuk "kelas penuh" dan "sudah
// terdaftar", padahal keduanya sama-sama 409.
func NewError(status int, code, message string) *AppError {
    return &AppError{Status: status, Code: code, Message: message}
}
```

▸ **app/repository/course_repository.go — tambahan**
Tambahkan var ErrCourseFull = errors.New("kuota kelas sudah penuh"), dua baris berikut pada 
interface, lalu implementasinya:

```go
    InsertEnrollment(ctx context.Context, courseID, userID int) error
    SetEnrolledCount(ctx context.Context, courseID, count int) error

func (r *coursePostgresRepository) InsertEnrollment(ctx context.Context, courseID, userID int) error 
{
    _, err := r.db.Exec(ctx,
        "INSERT INTO enrollments (course_id, user_id) VALUES ($1, $2)", courseID, userID)
    if err != nil {
        if pgErrorCode(err) == codeUniqueViolation {
            return ErrDuplicate
        }
        return fmt.Errorf("mencatat pendaftaran: %w", err)
    }
    return nil
}

// SetEnrolledCount — VERSI NAIF. Nilai baru dihitung di Go, lalu
// dituliskan menimpa nilai lama.
func (r *coursePostgresRepository) SetEnrolledCount(ctx context.Context, courseID, count int) error {
    _, err := r.db.Exec(ctx,
        "UPDATE courses SET enrolled_count = $1 WHERE id = $2", count, courseID)
    if err != nil {
        return fmt.Errorf("menyimpan jumlah peserta: %w", err)
    }
    return nil
}
```

▸ **app/service/course_service.go — VERSI NAIF**

```go
// ---------- POST /courses/:id/enroll ----------
// VERSI NAIF — SENGAJA SALAH. Hanya untuk disaksikan masalahnya, lalu
// diganti seluruhnya pada Langkah 6.

func (s *CourseService) Enroll(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()
```

---

```go
    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }

    courseID, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id harus berupa angka positif")
    }

    // 1. Baca
    course, err := s.courses.FindByID(ctx, courseID)
    if err != nil {
        return translateCourseError(err)
    }

    // 2. Periksa
    if course.EnrolledCount >= course.Quota {
        return translateCourseError(repository.ErrCourseFull)
    }

    // 3. Tulis
    if err := s.courses.InsertEnrollment(ctx, courseID, current.UserID); err != nil {
        return translateCourseError(err)
    }
    if err := s.courses.SetEnrolledCount(ctx, courseID, course.EnrolledCount+1); err != nil {
        return translateCourseError(err)
    }

    course.EnrolledCount++
    return helper.Created(c, "berhasil mendaftar kelas", course,
        "/api/v1/courses/"+strconv.Itoa(courseID))
}
```

Tambahkan dua case berikut pada translateCourseError, dan daftarkan route-nya:

```
    case errors.Is(err, repository.ErrCourseFull):
        return helper.NewError(fiber.StatusConflict, "COURSE_FULL", "kuota kelas sudah penuh")
    case errors.Is(err, repository.ErrDuplicate):
        return helper.NewError(fiber.StatusConflict, "ALREADY_ENROLLED", "Anda sudah terdaftar di 
kelas ini")

    courses.Post("/:id/enroll", deps.CourseService.Enroll)
```

#### Uji 1: bergiliran

Daftarkan tujuh akun berbeda ke IF399 satu per satu (pakai token dari alat uji, atau tulis skrip kecil). Yang 
diamati:

```
mhs001 -> 201   mhs002 -> 201   mhs003 -> 201   mhs004 -> 201
mhs005 -> 201   mhs006 -> 409 COURSE_FULL   mhs007 -> 409 COURSE_FULL
IF399  kuota=5  enrolled_count=5  baris=5
```

#### Uji 2: serentak

psql -U postgres -d praktikum_backend -f reset.sql
go run ./tools/loadtest -mode crowd
60 mahasiswa berebut kelas IF399 secara serentak...
hasil request:
201 OK                           60
waktu total : 76ms
IF399  kuota=5  enrolled_count=2  baris enrollments=60  -> TIDAK KONSISTEN

Kedua kerugian dari A.1 muncul bersamaan: 55 mahasiswa kelebihan (race condition), dan enrolled_count 
hanya bertambah sedikit karena hampir seluruh penambahan saling menimpa (lost update). Angka enrolled_count di komputer Anda mungkin berbeda — biasanya antara 1 dan 3 — tetapi kesimpulannya akan 
sama.

#### LANGKAH 5 — TxManager — Satu Pintu untuk Transaction

```go
▸  app/repository/tx.go

  package repository

  import (
      "context"
      "fmt"
      "math/rand/v2"
      "time"

      "github.com/jackc/pgx/v5"
      "github.com/jackc/pgx/v5/pgxpool"
  )

  // TxManager adalah satu-satunya tempat transaction dibuka dan ditutup.
  type TxManager struct {
      pool        *pgxpool.Pool
      maxAttempts int
  }

  func NewTxManager(pool *pgxpool.Pool) *TxManager {
      return &TxManager{pool: pool, maxAttempts: 3}
  }

  // WithTx menjalankan fn di dalam satu transaction.
  //
  // fn menerima DBTX, bukan pgx.Tx, supaya layer service tidak perlu
  // mengimpor pgx sama sekali.
  //
  // Bila fn mengembalikan error, seluruh perubahan dibatalkan. Bila fn
  // selesai tanpa error, seluruh perubahan disimpan sekaligus.
  //
  // Kegagalan karena deadlock (40P01) atau serialization failure (40001)
  // dicoba ulang otomatis. Konsekuensinya: fn BISA dijalankan lebih dari
  // sekali. Jangan pernah melakukan sesuatu di luar database di dalam fn —
  // mengirim email, memanggil API lain — karena tindakan itu tidak ikut
  // dibatalkan dan bisa terjadi berulang kali.
  func (m *TxManager) WithTx(ctx context.Context, fn func(tx pgx.Tx) error) error {
      var err error
      for attempt := 1; attempt <= m.maxAttempts; attempt++ {
          err = m.runOnce(ctx, fn)
          if !isRetryable(err) {
              return err
          }

          // Jeda singkat yang sedikit acak, agar dua transaction yang baru
          // saja bertabrakan tidak langsung bertabrakan lagi di detik yang sama.
          wait := time.Duration(attempt*20+rand.IntN(30)) * time.Millisecond
          select {
          case <-ctx.Done():
              return err
          case <-time.After(wait):
          }
      }
      return err
  }

  func (m *TxManager) runOnce(ctx context.Context, fn func(tx pgx.Tx) error) error {
      tx, err := m.pool.Begin(ctx)
      if err != nil {
          return fmt.Errorf("memulai transaction: %w", err)
      }

      // Rollback SELALU dijadwalkan. Setelah Commit berhasil, Rollback tidak
```

---

```javascript
// melakukan apa-apa (pgx mengemui)
// Tanpa baris ini, setiap kegagal
// yang terus memegang satu konek
if err := fn(tx); err != nil {
    return err
}

if err := tx.Commit(ctx); err != 
    return fmt.Error(f("commit trunk"))
return nil
}

func isRetryable(err error) bool {
    code := pgErrorCode(err)
    return code == codeSerialization
}
```

```cpp
halikan ErrTxClosed yang kita abaikan).
lan meninggalkan transaction terbuka
si dari pool – selamanya.


nil {
transaction: %w", err)


failure || code == codeDeadlockDetected
```

Satu hal yang tampak janggal: defer tx.Rollback(ctx) dipanggil bahkan ketika transaction berhasil. Ini disengaja dan merupakan pola baku di Go. Rollback setelah Commit tidak berbahaya — ia tidak melakukan apa pun. Keuntungannya: transaction pasti ditutup pada SEMUA jalur keluar, termasuk jalur error yang ditambahkan orang lain kelak dan termasuk panic.

```
- app/service/course_service.go - struct dan constructor
```

```go
type CourseService struct {
    courses repository.CourseRepository
    tx      *repository.TxManager
}

func NewCourseService(courses repository.CourseRepository, tx *repository.TxManager) *CourseService {
    return &CourseService{courses: courses, tx: tx}
}
```

```
main.go - perbarui
```

```javascript
courseRepository := repository.NewCourseRe
txManager := repository.NewTxManager(pool)

// ... (bagian lain tidak berubah) ...

courseService := service.NewCourseService()

app := config.NewApp(logger, route.Depende
    Pool:          pool,
    JWT:           jwtManager,
    Permissions:   permissions,
    UserService:   userService,
    AuthService:   authService,
    CourseService: courseService,
})
```

```json
repository(pool)

courseRepository, txManager)

cies{
```

## LANGKAH 6 — Mendaftar dan Membatalkan dengan Benar

Hapus method naif SetEnrolledCount dari interface errors.New("tidak terdaftar di kelas ini") pa interface:

an implementasinya. Tambahkan ErrNotEnrolled = daftar error repository, dan baris-baris berikut pada

```
LockStudent(ctx context.Context, userID int) error
SumCredits(ctx context.Context, userID int) (int, error)

IncrementEnrolled(ctx context.Context, courseID int) (model.Course, error)
DecrementEnrolled(ctx context.Context, courseID int) (model.Course, error)
```

---

```
DeleteEnrollment(ctx context.Context, courseID, userID int) error
```

```go
▸  app/repository/course_repository.go — method baru

  // LockStudent mengunci row milik satu mahasiswa sampai transaction selesai.
  //
  // Row users dipakai sebagai "gembok KRS": selama satu transaction memegang
  // kunci ini, transaction lain milik mahasiswa YANG SAMA harus antre.
  // Mahasiswa lain tidak terpengaruh, karena row yang dikunci berbeda.
  //
  // Tanpa FOR UPDATE, SELECT ini tidak mengunci apa pun dan pemeriksaan
  // batas SKS sesudahnya dapat diakali dengan request yang serentak.
  func (r *coursePostgresRepository) LockStudent(ctx context.Context, userID int) error {
      var id int
      err := r.db.QueryRow(ctx,
          "SELECT id FROM users WHERE id = $1", userID).Scan(&id)
      if err != nil {
          if errors.Is(err, pgx.ErrNoRows) {
              return ErrNotFound
          }
          return fmt.Errorf("mengunci data mahasiswa: %w", err)
      }
      return nil
  }

  func (r *coursePostgresRepository) SumCredits(ctx context.Context, userID int) (int, error) {
      var total int
      err := r.db.QueryRow(ctx,
          `SELECT COALESCE(SUM(c.credits), 0)
           FROM enrollments e
           JOIN courses c ON c.id = e.course_id
           WHERE e.user_id = $1`, userID).Scan(&total)
      if err != nil {
          return 0, fmt.Errorf("menghitung SKS: %w", err)
      }
      return total, nil
  }

  // IncrementEnrolled mengambil satu kursi secara ATOMIK.
  //
  // Pemeriksaan kuota dan penambahan jumlah peserta terjadi dalam satu
  // pernyataan UPDATE. PostgreSQL mengunci row tersebut selama UPDATE
  // berjalan, sehingga dua request yang datang bersamaan tidak mungkin
  // sama-sama melihat "masih ada satu kursi kosong".
  func (r *coursePostgresRepository) IncrementEnrolled(ctx context.Context, courseID int) 
  (model.Course, error) {
      c, err := scanCourse(r.db.QueryRow(ctx,
          `UPDATE courses SET enrolled_count = enrolled_count + 1
           WHERE id = $1 AND enrolled_count <= quota
           RETURNING `+courseColumns, courseID))
      if err == nil {
          return c, nil
      }
      if !errors.Is(err, pgx.ErrNoRows) {
          return model.Course{}, fmt.Errorf("menambah peserta: %w", err)
      }

      // Tidak ada row yang berubah. Dua kemungkinan: kelasnya tidak ada,
      // atau kelasnya ada tetapi sudah penuh. Bedakan keduanya.
      if _, findErr := r.FindByID(ctx, courseID); findErr != nil {
          return model.Course{}, findErr
      }
      return model.Course{}, ErrCourseFull
  }

  func (r *coursePostgresRepository) DecrementEnrolled(ctx context.Context, courseID int) 
  (model.Course, error) {
      c, err := scanCourse(r.db.QueryRow(ctx,
          `UPDATE courses SET enrolled_count = enrolled_count - 1
           WHERE id = $1
           RETURNING `+courseColumns, courseID))
      if err != nil {
          if errors.Is(err, pgx.ErrNoRows) {
```

---

```go
            return model.Course{}, ErrNotFound
        }
        return model.Course{}, fmt.Errorf("mengurangi peserta: %w", err)
    }
    return c, nil
}

// DeleteEnrollment menghapus pendaftaran, lalu MEMERIKSA apakah memang
// ada yang terhapus. DELETE yang tidak menemukan row bukan error menurut
// PostgreSQL — ia sukses dengan nol row. Bila tidak diperiksa, kode
// sesudahnya akan mengurangi jumlah peserta untuk pendaftaran yang
// sebenarnya tidak pernah ada.
func (r *coursePostgresRepository) DeleteEnrollment(ctx context.Context, courseID, userID int) error 
{
    _, err := r.db.Exec(ctx,
        "DELETE FROM enrollments WHERE course_id = $1 AND user_id = $2", courseID, userID)
    if err != nil {
        return fmt.Errorf("menghapus pendaftaran: %w", err)
    }
    return nil
}
```

▸ **app/service/course_rules.go**

```go
package service

// MaxCreditsPerSemester adalah batas SKS yang boleh diambil dalam satu KRS.
const MaxCreditsPerSemester = 24

// WithinCreditLimit adalah aturan murni: tidak menyentuh database dan
// tidak menyentuh Fiber, sehingga dapat diuji hanya dengan memanggilnya.
//
// Perhatikan bahwa aturan yang benar ini TIDAK cukup untuk menjamin
// batas SKS. Ia hanya menjawab benar bila angka "taken" yang diberikan
// kepadanya masih berlaku saat keputusan disimpan. Yang menjamin hal itu
// adalah kunci LockStudent, bukan fungsi ini.
func WithinCreditLimit(taken, adding int) bool {
    return taken+adding <= MaxCreditsPerSemester
}

// CreditsAfterSwap menghitung SKS setelah pindah kelas.
func CreditsAfterSwap(taken, leaving, joining int) int {
    return taken - leaving + joining
}
```

▸ **app/service/course_service.go — ganti Enroll seluruhnya**

// Kesalahan khusus layer service: aturan bisnis yang tidak diketahui
// repository.
var errCreditLimit = errors.New("batas SKS terlampaui")

```go
// ---------- POST /courses/:id/enroll ----------

func (s *CourseService) Enroll(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }

    courseID, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id harus berupa angka positif")
    }

    var enrolled model.Course

    err := s.tx.WithTx(ctx, func(tx repository.DBTX) error {
        // Seluruh query di bawah ini WAJIB memakai repo, bukan s.courses.
```

---

```go
        // s.courses terikat pada pool: query lewat s.courses berjalan di
        // luar transaction dan tidak ikut dibatalkan bila langkah
        // berikutnya gagal.
        repo := s.courses.WithTx(tx)

        // 1. Kunci KRS milik mahasiswa ini. Request lain dari mahasiswa
        //    yang SAMA harus menunggu sampai transaction ini selesai.
        if err := repo.LockStudent(ctx, current.UserID); err != nil {
            return err
        }

        // 2. Periksa batas SKS. Aman, karena tidak ada request lain milik
        //    mahasiswa ini yang dapat menambah SKS di antara pemeriksaan
        //    dan penyimpanan.
        course, err := repo.FindByID(ctx, courseID)
        if err != nil {
            return err
        }
        taken, err := repo.SumCredits(ctx, current.UserID)
        if err != nil {
            return err
        }
        if !WithinCreditLimit(taken, course.Credits) {
            return errCreditLimit
        }

        // 3. Ambil satu kursi secara atomik.
        enrolled, err = repo.IncrementEnrolled(ctx, courseID)
        if err != nil {
            return err
        }

        // 4. Catat pendaftarannya. Bila ternyata sudah terdaftar, error
        //    di sini membatalkan juga penambahan kursi pada langkah 3.
        return repo.InsertEnrollment(ctx, courseID, current.UserID)
    })
    if err != nil {
        return translateCourseError(err)
    }

    return helper.Created(c, "berhasil mendaftar kelas", enrolled,
        "/api/v1/courses/"+strconv.Itoa(courseID))
}
```

#### Mengapa urutannya seperti itu

| Langkah | Teknik | Yang dicegah |
| --- | --- | --- |
| 1. LockStudent | Pessimistic locking | Satu mahasiswa mengirim banyak request serentak untuk menembus batas SKS |
| 2. SumCredits lalu WithinCreditLimit | Keputusan di Go — aman karena langkah 1 | Melebihi 24 SKS |
| 3. IncrementEnrolled | UPDATE bersyarat atomik | Banyak mahasiswa berebut kursi terakhir |
| 4. InsertEnrollment | UNIQUE constraint | Terdaftar dua kali; sekaligus membatalkan langkah 3 lewat rollback |

Perhatikan langkah 4. Bila mahasiswa ternyata sudah terdaftar, kursi sudah terlanjur diambil pada langkah 3. 
Kita tidak perlu menulis kode untuk "mengembalikan kursi": error dari langkah 4 membuat seluruh 
transaction di-rollback, termasuk penambahan kursi tadi. Itulah atomicity yang bekerja untuk kita.

---

```javascript
// --------- DELETE /courses/:id/enroll ---------

func (s *CourseService) Drop(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum teraut")
    }

    courseID, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id harus berupa")
    }

    err := s.tx.WithTx(ctx, func(tx repository.D
        repo := s.courses.WithTx(tx)

        if err := repo.LockStudent(ctx, current,
            return err
        )
        if err := repo.DeleteEnrollment(ctx, cou
            return err
        )
        _, err := repo.DecrementEnrolled(ctx, co
            return err
    })
    if err != nil {
        return translateCourseError(err)
    }

    return helper.NoContent(c)
}
```

```c
{

ntikasi")

angka positif()

TX) error {

userID); err != nil {

seID, current.UserID); err != nil {

rseID)
```

Tambahkan dua case berikut pada translateCourseError, dan daftarkan route-nya:

```python
case errors.Is(err, repository.ErrNotEnrolled):
    return helper.NewError(fiber.StatusConflict, "NOT_E
tersebut")
case errors.Is(err, errCreditLimit):
    return helper.NewError(fiber.StatusConflict, "CREDI
"batas "+strconv.Itoa(MaxCreditsPerSemester)+"

courses.Delete("/:id/enroll", deps.CourseService.Drop)
```

```
ROLLED", "Anda tidak terdaftar di kelas

_LIMIT_EXCEEDED",
(KS terlampaui")
```

Terakhir, tambahkan "max_credits": MaxCreditsPerSemester pada response method Mine agar client tahu batasnya.

```
LANGKAH 7 — Pindah Kelas Tanpa Deadlock

- app/model/course.go - tambahan
```

```cpp
// SwapRequest dipakai endpoint pindah kelas: keluar dari satu kelas dan
// masuk ke kelas lain sebagai SATU tindakan yang tidak dapat dipecah.
type SwapRequest struct {
    FromCourseID int `json:"from_course_id" validate:"required,min=1"`
    ToCourseID   int `json:"to_course_id"  validate:"required,min=1"`
}
```

````
▶ app/repository/course_repository.go – method

```java
// LockCourses mengunci beberapa kelas sekaligus
// menaik, apa pun urutan argumennya.
//
// Urutan yang seragam inilah yang mencegah dead
```
````

```
baru (tambahkan juga ke interface)

SELALU dalam urutan id

ock: bila setiap
```

---

```go
// transaction mengambil kunci dengan urutan yang sama, tidak mungkin ada
// dua transaction yang saling menunggu kunci milik satu sama lain.
func (r *coursePostgresRepository) LockCourses(ctx context.Context, ids ...int) error {
    rows, err := r.db.Query(ctx,
        "SELECT id FROM courses WHERE id = ANY($1) ORDER BY id FOR UPDATE", ids)
    if err != nil {
        return fmt.Errorf("mengunci kelas: %w", err)
    }
    defer rows.Close()

    found := 0
    for rows.Next() {
        found++
    }
    if err := rows.Err(); err != nil {
        return fmt.Errorf("mengunci kelas: %w", err)
    }
    if found != len(ids) {
        return ErrNotFound
    }
    return nil
}
```

Parameter = ANY($1) menerima slice Go secara langsung; pgx mengubahnya menjadi array PostgreSQL. Satu 
parameter mewakili banyak nilai, dan tetap aman dari SQL injection.

<u>▸</u> <u><strong>app/service/course&#95;service.go — method baru Swap</strong></u>

▸ app/service/course_service.go — method baru Swap

```go
  // ----------POST /enrollments/swap ----------
  //
  // Pindah kelas adalah contoh terbaik mengapa transaction dibutuhkan:
  // keluar dari kelas lama dan masuk ke kelas baru harus terjadi
  // bersama-sama. Bila kelas baru ternyata penuh, mahasiswa harus TETAP
  // berada di kelas lamanya — bukan kehilangan keduanya.
  func (s *CourseService) Swap(c *fiber.Ctx) error {
      ctx, cancel := helper.RequestContext(c)
      defer cancel()
      current, ok := helper.CurrentUser(c)
      if !ok {
          return helper.Unauthorized("belum terautentikasi")
      }
      var req model.SwapRequest
      if err := c.BodyParser(&req); err != nil {
          return helper.BadRequest("body harus berupa JSON yang valid")
      }
      if errs := helper.ValidateStruct(req); errs != nil {
          return helper.Validation(errs)
      }
      if req.FromCourseID == req.ToCourseID {
          return helper.Validation(map[string]string{
              "to_course_id": "tidak boleh sama dengan from_course_id",
          })
      }
      var joined model.Course
      err := s.tx.WithTx(ctx, func(tx repository.DBTX) error {
          repo := s.courses.WithTx(tx)
          if err := repo.LockStudent(ctx, current.UserID); err != nil {
              return err
          }
          // Kunci KEDUA kelas lebih dulu, dalam urutan id menaik. Tanpa
          // langkah ini, mahasiswa A yang pindah 1 -> 2 dan mahasiswa B
          // yang pindah 2 -> 1 pada saat yang sama akan saling menunggu
```

---

```go
        // kunci milik satu sama lain: deadlock.
        if err := repo.LockCourses(ctx, req.FromCourseID, req.ToCourseID); err != nil {
            return err
        }

        from, err := repo.FindByID(ctx, req.FromCourseID)
        if err != nil {
            return err
        }
        to, err := repo.FindByID(ctx, req.ToCourseID)
        if err != nil {
            return err
        }
        taken, err := repo.SumCredits(ctx, current.UserID)
        if err != nil {
            return err
        }
        if CreditsAfterSwap(taken, from.Credits, to.Credits) > MaxCreditsPerSemester {
            return errCreditLimit
        }

        if err := repo.DeleteEnrollment(ctx, req.FromCourseID, current.UserID); err != nil {
            return err
        }
        if _, err := s.courses.DecrementEnrolled(ctx, req.FromCourseID); err != nil {
            return err
        }

        joined, err = repo.IncrementEnrolled(ctx, req.ToCourseID)
        if err != nil {
            return err
        }
        return repo.InsertEnrollment(ctx, req.ToCourseID, current.UserID)
    })
    if err != nil {
        return translateCourseError(err)
    }

    return helper.Success(c, fiber.StatusOK, "berhasil pindah kelas", joined)
}
```

```
▸  route/route.go — tambahan

      enrollments := api.Group("/enrollments",
          middleware.RequireJSON,
          middleware.RequireAuth(deps.JWT))
      enrollments.Post("/swap", deps.CourseService.Swap)
```

#### LANGKAH 8 — Optimistic Locking untuk Ubah Kuota

▸ **app/model/course.go — tambahan**
// UpdateQuotaRequest membawa version yang terakhir DILIHAT client.
// Perubahan hanya diterima bila version itu masih sama dengan yang ada
// di database — itulah inti optimistic locking.
type UpdateQuotaRequest struct {
Quota   int `json:"quota"   validate:"required,min=1,max=500"`
Version int `json:"version" validate:"required,min=1"`
}

```
▸  app/repository/course_repository.go — daftar error lengkap

  var (
      ErrCourseFull       = errors.New("kuota kelas sudah penuh")
      ErrNotEnrolled      = errors.New("tidak terdaftar di kelas ini")
      ErrVersionConflict  = errors.New("data sudah diubah pihak lain")
      ErrQuotaBelowFilled = errors.New("kuota lebih kecil dari jumlah peserta")
  )
```

---

▸ **app/repository/course_repository.go — method baru (tambahkan juga ke interface)**

```go
  // UpdateQuota menerapkan optimistic locking.
  //
  // Tidak ada kunci yang dipegang selama admin mengisi form. Sebagai gantinya,
  // UPDATE hanya berhasil bila version di database masih sama dengan version
  // yang dikirim client. Bila sudah berubah, berarti ada orang lain yang
  // menyimpan lebih dulu, dan perubahan ini ditolak alih-alih menimpanya.
  //
  // Syarat kuota tidak boleh lebih kecil dari jumlah peserta juga ditulis di
  // dalam WHERE, agar pemeriksaan dan perubahan terjadi dalam satu langkah.
  func (r *coursePostgresRepository) UpdateQuota(ctx context.Context, id, quota, version int) 
  (model.Course, error) {
      c, err := scanCourse(r.db.QueryRow(ctx,
          `UPDATE courses SET quota = $1
           WHERE id = $2 AND version = $3 AND $1 >= enrolled_count
           RETURNING `+courseColumns, quota, id, version))
      if err == nil {
          return c, nil
      }
      if !errors.Is(err, pgx.ErrNoRows) {
          return model.Course{}, fmt.Errorf("mengubah kuota: %w", err)
      }
      current, findErr := r.FindByID(ctx, id)
      if findErr != nil {
          return model.Course{}, findErr
      }
      if current.Version != version {
          return model.Course{}, ErrVersionConflict
      }
      return model.Course{}, ErrQuotaBelowFilled
  }
```

▸ **app/service/course_service.go — method baru UpdateQuota**

```go
// ---------- PATCH /courses/:id ----------
// Dijaga middleware dengan permission course:manage.

func (s *CourseService) UpdateQuota(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    id, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id harus berupa angka positif")
    }

    var req model.UpdateQuotaRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.BadRequest("body harus berupa JSON yang valid")
    }
    if errs := helper.ValidateStruct(req); errs != nil {
        return helper.Validation(errs)
    }

    // Satu pernyataan UPDATE saja, sehingga tidak perlu WithTx:
    // setiap pernyataan tunggal di PostgreSQL sudah atomik dengan sendirinya.
    updated, err := s.courses.UpdateQuota(ctx, id, req.Quota, req.Version)
    if err != nil {
        return translateCourseError(err)
    }
    return helper.Success(c, fiber.StatusOK, "kuota berhasil diubah", updated)
}
```

#### Bentuk akhir translateCourseError:

// translateCourseError memetakan kegagalan ke response.
//
// Seluruh kegagalan aturan bisnis memakai 409 dengan kode yang berbeda:
// permintaannya sah, tetapi keadaan data saat ini tidak mengizinkan.
// Yang tidak dikenali menjadi 500 — termasuk pelanggaran CHECK constraint,

---

```go
// karena constraint itu hanya terpicu bila kode kita sendiri yang salah.
func translateCourseError(err error) error {
    switch {
    case errors.Is(err, repository.ErrNotFound):
        return helper.NotFound("kelas tidak ditemukan")
    case errors.Is(err, repository.ErrCourseFull):
        return helper.NewError(fiber.StatusConflict, "COURSE_FULL", "kuota kelas sudah penuh")
    case errors.Is(err, repository.ErrDuplicate):
        return helper.NewError(fiber.StatusConflict, "ALREADY_ENROLLED", "Anda sudah terdaftar di 
kelas ini")
    case errors.Is(err, repository.ErrNotEnrolled):
        return helper.NewError(fiber.StatusConflict, "NOT_ENROLLED", "Anda tidak terdaftar di kelas 
tersebut")
    case errors.Is(err, errCreditLimit):
        return helper.NewError(fiber.StatusConflict, "CREDIT_LIMIT_EXCEEDED",
            "batas "+strconv.Itoa(MaxCreditsPerSemester)+" SKS terlampaui")
    case errors.Is(err, repository.ErrVersionConflict):
        return helper.NewError(fiber.StatusConflict, "VERSION_CONFLICT",
            "data kelas sudah diubah pihak lain, muat ulang lalu coba lagi")
    case errors.Is(err, repository.ErrQuotaBelowFilled):
        return helper.NewError(fiber.StatusConflict, "QUOTA_BELOW_ENROLLED",
            "kuota tidak boleh lebih kecil dari jumlah peserta saat ini")
    default:
        return helper.Internal(err)
    }
}
```

##### ▸ route/route.go — bentuk akhir bagian kelas

```go
    // --- kelas dan KRS ---
    courses := api.Group("/courses",
        middleware.RequireJSON,
        middleware.RequireAuth(deps.JWT))

    // "/mine" didaftarkan SEBELUM "/:id". Fiber mencocokkan route sesuai
    // urutan pendaftaran; bila dibalik, "mine" akan dianggap sebagai :id.
    courses.Get("/", deps.CourseService.List)
    courses.Get("/mine", deps.CourseService.Mine)
    courses.Get("/:id", deps.CourseService.Get)
    courses.Post("/:id/enroll", deps.CourseService.Enroll)
    courses.Delete("/:id/enroll", deps.CourseService.Drop)
    courses.Patch("/:id", middleware.RequirePermission(perms, "course:manage"), 
deps.CourseService.UpdateQuota)

    enrollments := api.Group("/enrollments",
        middleware.RequireJSON,
        middleware.RequireAuth(deps.JWT))
    enrollments.Post("/swap", deps.CourseService.Swap)
```

#### Jangan lupa: permission dibaca saat aplikasi menyala

Migration 005 menambahkan permission course:manage untuk admin. Seperti dibahas pada Modul 6, 
pemetaan role ke permission dibaca SEKALI saat aplikasi menyala. Jalankan ulang server setelah migration, 
atau admin pun akan ditolak dengan 403.

#### Eksplorasi sendiri

**?**  Setelah Langkah 5, coba bungkus VERSI NAIF dari Langkah 4 dengan s.tx.WithTx tanpa mengubah apa pun 
selain itu. Jalankan mode crowd tiga kali. Apakah hasilnya sesuai dengan klaim pada A.3?

**?**  Hapus sementara pemanggilan LockCourses pada Swap, lalu jalankan mode swap. Bandingkan jumlah 
deadlock dan waktu total dengan tabel pada A.6. Kembalikan setelahnya.

**?**  Ubah DB_MAX_CONNS di .env menjadi 2, jalankan mode crowd. Apa yang berubah pada waktu total? 
Mengapa hasilnya tetap konsisten?

**?**  Mengapa UpdateQuota tidak memakai WithTx? Apa yang berbeda dari Enroll?

---

**?**  Endpoint pindah kelas mengunci baris users milik mahasiswa. Apakah hal itu menghalangi mahasiswa LAIN 
mendaftar ke kelas yang sama pada saat yang sama? Buktikan dengan dua terminal psql.

## C. Spesifikasi Penerimaan

**Inilah sasaran yang harus dicapai kode Anda setelah seluruh kesalahan diperbaiki.** Seluruh keluaran di 
bawah adalah hasil yang benar-benar diamati pada versi yang sudah benar. Waktu total di komputer Anda 
akan berbeda; jumlah request dan status konsistensinya tidak boleh berbeda.

Jalankan skrip reset sebelum SETIAP uji beban, dan ulangi setiap uji beban minimal tiga kali.

#### C.1 Uji beban — banyak mahasiswa, satu kelas

60 mahasiswa berebut kelas IF399 secara serentak...
hasil request:
201 OK                           5
409 COURSE_FULL                  55
waktu total : 66ms
IF399  kuota=5  enrolled_count=5  baris enrollments=5  -> KONSISTEN

#### C.2 Uji beban — batas SKS

10 mahasiswa, masing-masing mendaftar ke 12 kelas 3 SKS secara serentak (batas 24 SKS)...
hasil request:
201 OK                           80
409 CREDIT_LIMIT_EXCEEDED        40
waktu total : 104ms
seluruh 10 mahasiswa <= 24 SKS -> KONSISTEN

#### C.3 Uji beban — pindah kelas berlawanan arah

20 pasang mahasiswa pindah kelas berlawanan arah secara serentak...
hasil request:
200 OK                           40
waktu total : 68ms
deadlock terdeteksi PostgreSQL selama uji: 0
IF101  kuota=40  enrolled_count=20  baris enrollments=20  -> KONSISTEN
IF102  kuota=40  enrolled_count=20  baris enrollments=20  -> KONSISTEN

#### C.4 Uji fungsional satu per satu

| Skenario | Hasil yang benar |
| --- | --- |
| Daftar ke kelas yang masih kosong | 201 |
| Daftar ke kelas yang sama sekali lagi | 409 ALREADY_ENROLLED; enrolled_count tidak berubah |
| Mahasiswa ke-6 mendaftar ke IF399 (kuota 5) | 409 COURSE_FULL — bukan 500 |
| Batalkan kelas yang tidak pernah diambil | 409 NOT_ENROLLED; enrolled_count kelas itu tidak berubah |
| Pindah ke kelas yang penuh | 409 COURSE_FULL, dan mahasiswa TETAP terdaftar di kelas asal |
| Pindah ke kelas yang masih kosong | 200 dalam waktu jauh di bawah 1 detik; kedua kelas konsisten |
| Pindah dengan from_course_id sama dengan to_course_id | 422 VALIDATION_ERROR |
| Admin ubah kuota dengan version terbaru | 200; version pada response naik 1 |
| Admin ubah kuota dengan version lama | 409 VERSION_CONFLICT |
| Admin menurunkan kuota di bawah jumlah peserta | 409 QUOTA_BELOW_ENROLLED |
| Mahasiswa mencoba mengubah kuota | 403 |

Contoh keluaran yang diamati:

# daftar dua kali
{"success":false,"code":"ALREADY_ENROLLED",
"message":"Anda sudah terdaftar di kelas ini", ...}
IF101 enrolled_count=1 baris=1
# pindah ke kelas penuh
{"success":false,"code":"COURSE_FULL","message":"kuota kelas sudah penuh", ...}
KRS mhs001 setelahnya : ['IF101']   <-tetap di kelas asal
# admin mengirim version lama
{"success":false,"code":"VERSION_CONFLICT",
"message":"data kelas sudah diubah pihak lain, muat ulang lalu coba lagi", ...}

#### C.5 Server tetap sehat setelah banyak kegagalan

Jalankan mode crowd tiga kali berturut-turut TANPA menjalankan ulang server dan tanpa reset di antaranya 
(total 175 request gagal). Setelah itu:

curl -o /dev/null -w '%{http_code} %{time_total}s' localhost:3000/api/v1/health
200 0.000634s
--kueri pemantau B.0 hanya menampilkan dirinya sendiri:
pid  | state  |   lama   |       query
-------+--------+----------+-------------------
14120 | active | 00:00:00 | SELECT pid, state, ...
(1 row)

Tidak boleh ada satu pun koneksi berstatus "idle in transaction" yang tertinggal. Kegagalan adalah hal biasa; 
kegagalan yang meninggalkan sisa adalah bug.

#### C.6 Log

| Kejadian | Yang harus tercatat |
| --- | --- |
| 409 apa pun (penuh, ganda, batas SKS, version) | WARN — msg "request_rejected" |
| Pelanggaran CHECK constraint courses_enrolled_within_quota | TIDAK PERNAH muncul. Bila muncul, ada bug di kode Anda |
| Error "context deadline exceeded" pada request yang wajar | TIDAK PERNAH muncul pada uji C.1 sampai C.4 |

#### C.7 Daftar periksa ringkas

---

| No | Perilaku yang harus benar |
| --- | --- |
| 1 | go build ./... dan go vet ./... berjalan tanpa pesan apa pun |
| 2 | Mode crowd: tepat 5 berhasil, 55 COURSE_FULL, KONSISTEN — tiga kali berturut-turut |
| 3 | Mode credits: tidak satu mahasiswa pun melebihi 24 SKS — tiga kali berturut-turut |
| 4 | Mode swap: 40 berhasil, 0 deadlock, KONSISTEN, waktu total di bawah 1 detik |
| 5 | Mahasiswa ke-6 di kelas berkuota 5 menerima 409, bukan 500 |
| 6 | Pendaftaran ganda menerima 409 dan enrolled_count tidak berubah |
| 7 | Membatalkan kelas yang tidak diambil menerima 409 dan enrolled_count tidak berubah |
| 8 | Pindah ke kelas penuh: 409, dan mahasiswa tetap di kelas asal |
| 9 | Pindah kelas yang sah selesai jauh di bawah 1 detik |
| 10 | Version lama ditolak 409; version pada response bertambah setiap kali kuota berhasil diubah |
| 11 | 175 kegagalan beruntun tanpa restart: health tetap 200, tidak ada "idle in transaction" |
| 12 | Pada setiap uji, enrolled_count selalu sama dengan jumlah baris enrollments |

## D. Tugas Mandiri

### D.1 Berita Acara Perbaikan (wajib, bobot terbesar)

Temukan dan perbaiki kesembilan kesalahan pada Bagian B. Laporkan dalam bentuk tabel, satu baris untuk 
setiap kesalahan, dengan kolom berikut:

| Kolom | Isi |
| --- | --- |
| Berkas dan baris | Lokasi persis kesalahannya — yang Anda ubah, bukan yang ditunjuk compiler |
| Jenis | Ditolak compiler, atau lolos compiler tetapi salah perilaku |
| Gejala | Untuk kesalahan compile: pesan compiler apa adanya. Untuk kesalahan perilaku: perintah dan keluaran yang keliru |
| Reprodusibilitas | Khusus kesalahan perilaku: berapa kali gejala muncul dari berapa kali percobaan, SEBELUM dan SESUDAH perbaikan |
| Akar masalah | MENGAPA baris itu salah, dikaitkan dengan konsep di Bagian A. Satu sampai tiga kalimat |
| Perbaikan dan bukti | Potongan kode sesudah diperbaiki, dan butir Bagian C yang kini terpenuhi |

#### Tiga batas yang berlaku untuk setiap perbaikan

Perbaikan Anda boleh berbeda dari yang disiapkan dosen, selama perilaku akhirnya memenuhi Bagian C dan 
Anda dapat menjelaskannya.

Perbaikan tidak boleh dilakukan dengan menghapus pemeriksaan, menghapus constraint, atau melonggarkan 
aturan. Membuat gejala hilang dengan cara itu dinilai nol untuk butir tersebut.

---

Menambah time.Sleep, mengurangi jumlah goroutine pada alat uji, atau menaikkan DB_MAX_CONNS bukan 
perbaikan. Itu hanya mengubah peluang munculnya gejala, bukan menghilangkan penyebabnya.

### D.2 Pembimbing Tugas Akhir untuk Entity students

Terapkan pola pertemuan ini pada entity students yang Anda kembangkan sejak Modul 3. Kasusnya: 
penetapan dosen pembimbing tugas akhir.

1. Buat migration berisi tabel supervisors (id, name, quota, supervised_count, version) dan supervisions 
(student_id, supervisor_id). Seorang mahasiswa hanya boleh memiliki SATU pembimbing; tentukan 
sendiri constraint yang menjamin hal itu di level database.

2. POST /supervisors/:id/assign dengan body {"student_id": ...}, dijaga permission baru (misalnya 
supervision:manage). Gunakan UPDATE bersyarat untuk kuota dan kunci baris students untuk 
mencegah satu mahasiswa ditetapkan ke dua pembimbing secara serentak.

3. POST /supervisions/switch untuk mengganti pembimbing. Wajib atomik — bila pembimbing baru 
penuh, mahasiswa tetap dengan pembimbing lama — dan wajib bebas deadlock.

4. PATCH /supervisors/:id untuk mengubah kuota dengan optimistic locking.

5. Seluruh repository memakai pola DBTX dan WithTx; seluruh transaction dibuka lewat TxManager.

### D.3 Bukti Uji Beban

Ubah salinan alat uji beban agar menyerang endpoint Anda. Minimal: 30 penetapan serentak ke seorang 
pembimbing berkuota 3 harus menghasilkan tepat 3 keberhasilan. Lampirkan keluaran tiga kali percobaan.

**Lampirkan pula SATU percobaan pembanding:** hapus sementara syarat kuota dari UPDATE Anda (atau 
kuncinya), jalankan uji yang sama, dan tunjukkan bahwa uji Anda MAMPU mendeteksi kesalahan itu. Uji yang 
tidak pernah gagal tidak membuktikan apa pun — bisa jadi ia memang tidak pernah menguji hal yang Anda 
kira. Kembalikan kodenya setelah percobaan.

### D.4 Analisis Singkat

Jawab dalam laporan, masing-masing satu paragraf, merujuk pada kode Anda sendiri:

1. Kuota pembimbing cukup dijaga UPDATE bersyarat, tetapi aturan "satu mahasiswa satu pembimbing" 
saat terjadi pergantian membutuhkan kunci tambahan. Jelaskan mengapa, dengan menunjuk baris 
kode Anda.

2. Seorang admin membuka form ubah kuota pembimbing, lalu meninggalkannya 30 menit sebelum 
menekan Simpan. Apa yang terjadi bila Anda memakai pessimistic locking untuk endpoint itu? Apa 
yang terjadi dengan optimistic locking?

3. WithTx dapat menjalankan fn lebih dari sekali. Seandainya di dalam fn Anda mengirim email 
pemberitahuan ke dosen pembimbing, apa saja yang dapat salah? Di mana seharusnya email itu 
dikirim?

## Ketentuan Pengumpulan

---

| Nama berkas | Tugas9_NIM.pdf |
| --- | --- |
| Isi laporan | Berita Acara Perbaikan (D.1) berisi sembilan baris, migration dan potongan kode penting D.2, keluaran uji beban D.3 termasuk percobaan pembanding, dan jawaban analisis D.4 |
| Kode sumber | Diunggah ke repository masing-masing; tautan dicantumkan pada halaman pertama laporan |
| Batas waktu | Sebelum praktikum pertemuan berikutnya dimulai |

#### Yang dinilai adalah pembuktian

Kode konkurensi yang benar dan kode konkurensi yang salah sering kali tampak hampir sama. Satu-satunya 
cara membedakannya adalah dengan pengujian yang mampu menunjukkan perbedaan itu.
Karena itu laporan dengan kode yang benar tetapi tanpa keluaran uji beban — terutama tanpa percobaan 
pembanding pada D.3 — akan dinilai rendah, seberapa pun rapi kodenya.

## Catatan Penyusunan

Penyusunan modul ini dibantu oleh AI untuk pengembangan ide, penyusunan struktur materi, dan penulisan 
draf awal. Seluruh isi — termasuk kode program, skema database, angka hasil pengujian, dan keluaran psql 
— telah dikurasi, dijalankan, dan diverifikasi ulang oleh dosen pengampu sebelum digunakan.

## Rujukan

• PostgreSQL 16 Documentation — 13.2 Transaction Isolation: 
https://www.postgresql.org/docs/16/transaction-iso.html

• PostgreSQL 16 Documentation — 13.3 Explicit Locking: https://www.postgresql.org/docs/16/explicitlocking.html

---

• PostgreSQL 16 Documentation — Appendix A. PostgreSQL Error Codes:

https://www.postgresql.org/docs/16/errcodes-appendix.html

• Dokumentasi pgx v5: https://pkg.go.dev/github.com/jackc/pgx/v5

• Dokumentasi package sync pada library standar Go: https://pkg.go.dev/sync

• Kleppmann, M. (2017). Designing Data-Intensive Applications, Bab 7: Transactions. O’Reilly Media.