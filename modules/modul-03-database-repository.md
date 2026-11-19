**PROGRAM STUDI D4 TEKNIK INFORMATIKA — FAKULTAS VOKASI**
**UNIVERSITAS AIRLANGGA**

# MODUL PRAKTIKUM PERTEMUAN 3

# Database & Repository Pattern

# Praktikum Pemrograman Backend Lanjut

| Komponen | Keterangan |
| --- | --- |
| Alokasi waktu | 100 menit sesi laboratorium + 100 menit kerja mandiri |
| Luaran | REST API yang datanya tersimpan permanen di PostgreSQL melalui pola repository |
| Bentuk tugas | PDF laporan + repositori GitHub |

### Tujuan Pembelajaran

Setelah mengikuti praktikum ini, mahasiswa diharapkan mampu:

1. Merancang skema tabel dan menjalankan migrasi pada PostgreSQL

2. Menghubungkan aplikasi Go ke basis data melalui connection pool

3. Menulis query yang aman terhadap SQL injection menggunakan parameter

4. Menerapkan pola repository dengan interface sebagai kontrak penyimpanan data

5. Menerjemahkan error basis data menjadi status HTTP yang tepat

6. Memindahkan penyaringan, pengurutan, dan paginasi dari memori ke sisi basis data

---

## A. Landasan Teori

**Bagian ini sebaiknya dibaca sebelum sesi laboratorium dimulai.** Waktu di lab akan habis untuk menulis 
kode; penjelasan mengapa kode itu ditulis begitu ada di sini.

### 1. Mengapa Data Harus Keluar dari Memori

Sampai pertemuan 2, seluruh data Anda hidup di dalam sebuah slice. Cukup untuk belajar, tetapi ada tiga 
masalah yang tidak bisa diperbaiki dengan cara apa pun selama datanya masih di memori.

| Masalah | Akibatnya |
| --- | --- |
| Data hilang saat server dimatikan | Setiap kali Anda menekan Ctrl+C, seluruh isi API kembali kosong |
| Data tidak dapat dibagi antarproses | Menjalankan dua salinan aplikasi berarti dua kumpulan data yang berbeda |
| Seluruh data harus muat di RAM | Satu juta baris berarti satu juta baris di memori, terus-menerus |

Basis data menyelesaikan ketiganya sekaligus. Sebagai gantinya, aplikasi Anda kini punya ketergantungan 
pada proses lain yang bisa mati, lambat, atau menolak koneksi. Sebagian besar isi pertemuan ini adalah cara 
menghadapi kenyataan tersebut dengan rapi.

### 2. Driver dan Connection Pool

Go tidak tahu apa-apa tentang PostgreSQL. Yang menerjemahkan perintah Go menjadi protokol PostgreSQL 
adalah driver. Mata kuliah ini memakai pgx, driver yang paling banyak dipakai untuk PostgreSQL di Go.

Yang lebih penting daripada drivernya adalah cara koneksinya dikelola. Membuka koneksi baru ke basis data 
itu mahal: ada jabat tangan jaringan, autentikasi, dan penyiapan sesi. Bila setiap permintaan HTTP membuka 
koneksinya sendiri, sebagian besar waktu terbuang hanya untuk membuka dan menutup.

Connection pool menyelesaikannya dengan menyediakan sejumlah koneksi yang sudah terbuka. Analogi 
yang cukup dekat adalah loket bank: nasabah datang silih berganti, tetapi jumlah loket tetap. Bila semua 
loket sibuk, nasabah berikutnya menunggu antrean, bukan membangun loket baru.

| Pengaturan | Artinya | Bila salah |
| --- | --- | --- |
| MaxConns | Jumlah koneksi terbanyak yang boleh terbuka | Terlalu besar membuat basis data kewalahan; terlalu kecil membuat permintaan mengantre |
| MinConns | Jumlah koneksi yang selalu disiapkan | Terlalu kecil membuat lonjakan trafik terasa lambat di awal |
| MaxConnLifetime | Umur maksimum satu koneksi sebelum diganti | Koneksi yang terlalu tua rawan putus tanpa pemberitahuan |
| MaxConnIdleTime | Berapa lama koneksi menganggur sebelum ditutup | Menahan sumber daya basis data tanpa perlu |

#### Eksplorasi sendiri

**?**  Berapa nilai max_connections pada PostgreSQL Anda? Jalankan SHOW max_connections; di psql. Apa yang 
terjadi bila lima aplikasi masing-masing membuka pool berisi 50 koneksi?

**?**  Cari tahu perbedaan pgx yang dipakai langsung dengan pgx yang dipakai lewat database/sql. Apa yang 
hilang dan apa yang didapat pada masing-masing cara?

---

### 3. SQL yang Aman: Parameter, Bukan Sambungan Teks

Ini bagian terpenting pada pertemuan ini. Perhatikan dua baris berikut, yang tampak mengerjakan hal yang 
sama.

```sql
// BERBAHAYA — nilai dari klien disambung langsung ke teks SQL
sql := "SELECT * FROM users WHERE username = '" + username + "'"

// AMAN — nilai dikirim terpisah sebagai parameter
r.pool.Query(ctx, "SELECT * FROM users WHERE username = $1", username)
```

Bila seorang pengguna mengisi kolom username dengan teks ' OR 1=1 --, maka pada versi pertama perintah 
yang benar-benar dijalankan basis data berubah menjadi perintah yang mengembalikan seluruh baris. 
Dengan sedikit kreativitas, teknik yang sama dapat dipakai untuk membaca tabel lain atau menghapus data.

Pada versi kedua, basis data menerima perintah dan nilainya secara terpisah. Apa pun isi nilai tersebut, ia 
diperlakukan sebagai data, bukan sebagai bagian dari perintah. Inilah yang disebut query berparameter, dan 
tidak ada alasan untuk tidak memakainya.

#### Satu tempat yang tidak bisa diparameterkan

Nama kolom pada ORDER BY tidak dapat dikirim sebagai parameter — basis data hanya menerima parameter 
di posisi nilai, bukan di posisi nama objek. Artinya nama kolom terpaksa disisipkan sebagai teks.
Di sinilah *whitelist* yang Anda buat pada pertemuan 2 berubah dari kebiasaan baik menjadi pertahanan yang 
sesungguhnya. Nilai sort dari klien tidak pernah dipakai langsung; ia hanya dipakai sebagai kunci untuk mencari 
nama kolom di dalam daftar yang Anda tentukan sendiri.

### 4. Skema Tabel dan Migrasi

Struktur tabel adalah kode juga, dan karena itu harus ikut tersimpan di repositori. Berkas SQL yang berisi 
perintah pembuatan dan perubahan tabel disebut migrasi. Tanpa migrasi, satu-satunya cara rekan Anda 
menyiapkan basis data adalah bertanya kepada Anda.

```sql
CREATE TABLE IF NOT EXISTS users (
    id         SERIAL       PRIMARY KEY,
    username   VARCHAR(50)  NOT NULL,
    email      VARCHAR(255) NOT NULL,
    password   VARCHAR(255) NOT NULL,
    is_active  BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Keunikan username tanpa membedakan huruf besar dan kecil
CREATE UNIQUE INDEX IF NOT EXISTS users_username_lower_key
    ON users (LOWER(username));
```

**Batasan di basis data lebih kuat daripada pemeriksaan di aplikasi.** Pada pertemuan 2, keunikan username 
dijaga dengan perulangan yang memeriksa seluruh isi slice. Cara itu punya celah: bila dua permintaan datang 
pada saat yang hampir bersamaan, keduanya bisa lolos pemeriksaan sebelum salah satunya sempat 
menyimpan. Batasan UNIQUE di basis data tidak punya celah itu, karena basis datalah yang memutuskan 
siapa yang lebih dulu.

Halaman 3 dari 20

---

#### Eksplorasi sendiri

**?**  Mengapa indeks uniknya dibuat pada LOWER(username), bukan langsung pada kolom username? Coba 
keduanya, lalu masukkan "Andi" dan "andi".

**?**  Apa beda TIMESTAMPTZ dengan TIMESTAMP? Mana yang sebaiknya dipakai untuk created_at, dan 
mengapa?

**?**  Cari tahu apa itu golang-migrate atau goose. Masalah apa yang mereka selesaikan yang tidak dapat 
diselesaikan berkas SQL yang dijalankan manual?

### 5. Pola Repository

Pola repository memisahkan pertanyaan "apa yang ingin saya lakukan pada data" dari "bagaimana caranya 
data itu disimpan". Yang pertama ditulis sebagai interface, yang kedua sebagai implementasi.

```
// KONTRAK — tidak ada satu pun kata SQL atau postgres di sini
type UserRepository interface {
    FindAll(ctx context.Context, q model.ListQuery) ([]model.User, int, error)
    FindByID(ctx context.Context, id int) (model.User, error)
    Create(ctx context.Context, u model.User) (model.User, error)
    Update(ctx context.Context, u model.User) (model.User, error)
    Delete(ctx context.Context, id int) error
}

// IMPLEMENTASI — di sinilah SQL hidup
type userPostgresRepository struct {
    pool *pgxpool.Pool
}
```

#### Pemisahan ini memberi tiga hal sekaligus:

• Handler tidak perlu tahu datanya disimpan di mana. Mengganti PostgreSQL dengan MongoDB pada 
pertemuan 10 tidak mengubah satu baris pun di handler

• SQL berkumpul di satu tempat, sehingga mudah ditinjau ketika ada masalah kinerja atau keamanan

• Pengujian menjadi mungkin tanpa basis data sungguhan, karena interface dapat digantikan tiruan. Ini 
yang membuat pertemuan 12 dapat dikerjakan

**Ingat kembali interface implisit dari pertemuan 1.** Struct userPostgresRepository tidak pernah menyebut 
bahwa ia memenuhi UserRepository. Ia dianggap memenuhi semata-mata karena method-nya cocok. Inilah 
pemakaian sungguhan dari konsep yang waktu itu terasa abstrak.

**Arah ketergantungan**
handler → repository (interface) → model
Panah hanya boleh mengalir satu arah. Repository tidak boleh mengenal fiber.Ctx, dan model tidak boleh 
mengenal apa pun. Bila suatu saat Anda tergoda mengimpor Fiber di dalam paket repository, itu tanda ada 
tanggung jawab yang salah tempat.

### 6. Menerjemahkan Error Basis Data

Basis data berbicara dengan bahasanya sendiri. Bila error itu diteruskan apa adanya ke klien, dua hal buruk 
terjadi: klien menerima pesan yang tidak dapat ditindaklanjuti, dan Anda membocorkan struktur internal 
sistem kepada siapa pun yang mau mencoba.

Halaman 4 dari 20

---

Karena itu repository menerjemahkan error milik driver menjadi error miliknya sendiri, lalu handler 
menerjemahkannya lagi menjadi status HTTP.

| Yang terjadi di basis data | Error repository | Status HTTP |
| --- | --- | --- |
| Query tidak mengembalikan basis (pgx.ErrNoRows) | ErrNotFound | 404 Not Found |
| Pelanggaran UNIQUE (kode PostgreSQL 23505) | ErrDuplicate | 409 Conflict |
| DELETE atau UPDATE tidak mengenai baris mana pun | ErrNotFound | 404 Not Found |
| Koneksi putus, sintaks salah, dan lainnya | diteruskan apa adanya | 500 Internal Server Error |

**Perhatikan rantainya:** pgx.ErrNoRows adalah urusan driver, ErrNotFound adalah urusan aplikasi Anda, dan 
404 adalah urusan HTTP. Tiga lapisan, tiga bahasa, dan masing-masing hanya bicara dengan tetangganya.

#### Eksplorasi sendiri

**?**  Cari daftar kode error PostgreSQL. Selain 23505, kode 23503 dan 23502 sangat sering muncul. Apa artinya 
masing-masing, dan status HTTP apa yang pantas untuk keduanya?

**?**  Apa yang terjadi bila pesan error mentah dari basis data dikirim ke klien? Coba bayangkan pesan seperti 
pq: relation "users" does not exist di tangan orang yang sedang mencari celah.

### 7. Menyaring dan Memenggal di Sisi Basis Data

Pada pertemuan 2, endpoint daftar mengambil seluruh data lalu menyaring, mengurutkan, dan 
memenggalnya di dalam Go. Cara itu bekerja karena datanya hanya beberapa baris. Dengan basis data 
sungguhan, cara itu berubah menjadi salah.

|  | Pertemuan 2 (di memori) | Pertemuan 3 (di basis data) |
| --- | --- | --- |
| Menyaring | Perulangan di Go | Klausa WHERE |
| Mencari | strings.Contains | ILIKE |
| Mengurutkan | sort.SliceStable | ORDER BY |
| Memenggal | Mengiris slice | LIMIT dan OFFSET |
| Menghitung total | len(hasil) | SELECT COUNT(*) |
| Data yang berpindah | Seluruh tabel masuk ke memori | Hanya satu halaman |

Baris terakhir adalah alasan sesungguhnya. Bila tabel berisi lima ratus ribu baris dan klien hanya meminta 
sepuluh, mengambil semuanya ke memori berarti memindahkan lima ratus ribu baris melalui jaringan untuk 
membuang 499.990 di antaranya.

**Perhatikan bahwa total dihitung dengan query terpisah.** Setelah LIMIT diterapkan, jumlah baris yang 
kembali tidak lagi mencerminkan jumlah seluruhnya, sehingga meta.total memerlukan SELECT COUNT(*) 
dengan syarat penyaringan yang sama persis.

---

### 8. Context dan Batas Waktu

Setiap operasi basis data pada modul ini menerima sebuah context. Fungsinya satu: memberi batas waktu, 
sehingga query yang menggantung tidak menahan koneksi selamanya.

```go
ctx, cancel := context.WithTimeout(c.UserContext(), 5*time.Second)
defer cancel()

users, total, err := h.repo.FindAll(ctx, q)
```

Tanpa batas waktu, satu query lambat akan memegang koneksinya sampai selesai. Bila hal itu terjadi pada 
banyak permintaan sekaligus, seluruh isi pool habis dan aplikasi berhenti melayani siapa pun, meskipun 
sebenarnya tidak ada yang rusak. Pembahasan context yang lebih dalam menunggu pertemuan tentang 
konkurensi.

---

## B. Langkah Panduan

Lanjutkan proyek latihan-fiber dari pertemuan 2. Mulai pertemuan ini, kode tidak lagi menumpuk di satu 
folder: sebagian pindah ke paketnya sendiri.

latihan-fiber/
├── app/
│   ├── model/
│   │   └── user.go            struct entitas, request, dan respons
│   └── repository/
│       └── user_repository.go kontrak dan implementasi akses data
├── config/
│   └── env.go                 memuat variabel environment
├── database/
│   └── postgres.go            koneksi dan connection pool
├── migrations/
│   └── 001_create_users.sql   skema tabel
├── .env                       konfigurasi lokal (JANGAN di-commit)
├── .env.example               contoh isian untuk rekan Anda
├── main.go
├── handler.go
└── helper.go

Berkas main.go, handler.go, dan helper.go untuk sementara masih berada di folder utama. Ketiganya baru 
dipindahkan ke tempatnya masing-masing pada pertemuan 4, ketika arsitektur berlapis dibahas secara utuh.

#### LANGKAH 1 — Menyiapkan Basis Data dan Tabel

Buat basis data kosong terlebih dahulu:

psql -U postgres -c "CREATE DATABASE praktikum_backend;"

Lalu buat berkas migrasi:

▸ **migrations/001_create_users.sql**

```sql
CREATE TABLE IF NOT EXISTS users (
    id         SERIAL       PRIMARY KEY,
    username   VARCHAR(50)  NOT NULL,
    email      VARCHAR(255) NOT NULL,
    password   VARCHAR(255) NOT NULL,
    is_active  BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Keunikan username tanpa membedakan huruf besar dan kecil.
-- Inilah yang menggantikan pemeriksaan manual di pertemuan 2.
CREATE UNIQUE INDEX IF NOT EXISTS users_username_lower_key
    ON users (LOWER(username));

CREATE INDEX IF NOT EXISTS users_email_lower_idx
    ON users (LOWER(email));
```

Jalankan, lalu periksa hasilnya:

psql -U postgres -d praktikum_backend -f migrations/001_create_users.sql
psql -U postgres -d praktikum_backend -c "\d users"

#### LANGKAH 2 — Konfigurasi Environment

Halaman 7 dari 20

---

Kata sandi basis data tidak boleh ditulis di dalam kode. Nilai yang berbeda antara komputer Anda dan server 
disimpan di berkas .env, dan berkas itu tidak pernah masuk ke Git.

go get github.com/joho/godotenv

```
▸.env

  APP_PORT=3000

  DB_HOST=localhost
  DB_PORT=5432
  DB_USER=postgres
  DB_PASSWORD=isi_kata_sandi_anda
  DB_NAME=praktikum_backend
  DB_SSLMODE=disable
  DB_MAX_CONNS=10
```

Salin berkas tersebut menjadi .env.example, lalu kosongkan seluruh nilainya. Berkas contoh inilah yang dicommit, sehingga rekan Anda tahu variabel apa saja yang perlu diisi tanpa pernah melihat kata sandi Anda.

**▸.gitignore**

.env

▸ **config/env.go**

```go
  package config
  import (
      "log"
      "os"
      "strconv"
      "github.com/joho/godotenv"
  )
  // LoadEnv memuat variabel dari berkas .env ke environment proses.
  // Bila berkasnya tidak ada, aplikasi tetap jalan memakai environment sistem.
  func LoadEnv() {
      if err := godotenv.Load(); err != nil {
          log.Println("peringatan: berkas .env tidak ditemukan, memakai environment sistem")
      }
  }
  // GetEnv mengambil nilai environment. Bila kosong, kembalikan nilai bawaan.
  func GetEnv(key, fallback string) string {
      if value, ok := os.LookupEnv(key); ok && value != "" {
          return value
      }
      return fallback
  }
  // GetEnvInt sama seperti GetEnv, tetapi hasilnya berupa int.
  func GetEnvInt(key string, fallback int) int {
      value, ok := os.LookupEnv(key)
      if !ok || value == "" {
          return fallback
      }
      parsed, err := strconv.Atoi(value)
      if err != nil {
          log.Printf("peringatan: %s bukan angka (%q), memakai bawaan %d", key, value, fallback)
          return fallback
      }
      return parsed
  }
```

Halaman 8 dari 20

---

**Sekali bocor, selamanya bocor**
Berkas .env yang telanjur ter-commit ke repositori publik harus dianggap bocor permanen. Menghapusnya 
pada commit berikutnya tidak menghapus jejaknya di riwayat Git, dan robot pemindai kredensial di GitHub 
bekerja dalam hitungan detik.
Biasakan memeriksa keluaran git status sebelum melakukan commit. Bila .env muncul di sana, berarti 
.gitignore Anda belum benar.

#### LANGKAH 3 — Koneksi dan Connection Pool

go get github.com/jackc/pgx/v5

▸ **database/postgres.go**

```go
package database

import (
    "context"
    "fmt"
    "time"

    "github.com/jackc/pgx/v5/pgxpool"

    "latihan-fiber/config"
)

// NewPool membuat connection pool ke PostgreSQL.
//
// Pool, bukan koneksi tunggal: server melayani banyak permintaan sekaligus,
// sedangkan membuka koneksi baru untuk setiap permintaan sangat mahal.
// Pool menyediakan sejumlah koneksi siap pakai yang dipinjam lalu dikembalikan.
func NewPool(ctx context.Context) (*pgxpool.Pool, error) {
    dsn := fmt.Sprintf(
        "postgres://%s:%s@%s:%s/%s?sslmode=%s",
        config.GetEnv("DB_USER", "postgres"),
        config.GetEnv("DB_PASSWORD", ""),
        config.GetEnv("DB_HOST", "localhost"),
        config.GetEnv("DB_PORT", "5432"),
        config.GetEnv("DB_NAME", "praktikum_backend"),
        config.GetEnv("DB_SSLMODE", "disable"),
    )

    cfg, err := pgxpool.ParseConfig(dsn)
    if err != nil {
        return nil, fmt.Errorf("konfigurasi database tidak valid: %w", err)
    }

    cfg.MaxConns = int32(config.GetEnvInt("DB_MAX_CONNS", 10))
    cfg.MinConns = 2
    cfg.MaxConnLifetime = time.Hour
    cfg.MaxConnIdleTime = 30 * time.Minute

    pool, err := pgxpool.NewWithConfig(ctx, cfg)
    if err != nil {
        return nil, fmt.Errorf("gagal membuat pool: %w", err)
    }

    // Ping memastikan kredensial benar dan server memang dapat dihubungi.
    // Tanpa ini, kesalahan baru ketahuan saat permintaan pertama masuk.
    pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()

    if err := pool.Ping(pingCtx); err != nil {
        pool.Close()
        return nil, fmt.Errorf("gagal terhubung ke database: %w", err)
```

Halaman 9 dari 20

---

}
return pool, nil
}

#### Eksplorasi sendiri

**?**  Ganti DB_PASSWORD dengan nilai yang salah, lalu jalankan aplikasi. Pesan apa yang muncul, dan pada 
detik keberapa Anda mengetahuinya? Bandingkan dengan bila baris Ping dihapus.

**?**  Cari tahu apa arti sslmode=disable dan mengapa nilai itu tidak boleh dipakai ketika aplikasi berjalan di 
server sungguhan.

#### LANGKAH 4 — Model Pindah ke Paket Sendiri

Paket repository memerlukan struct User, sedangkan repository berada di paket yang berbeda dari main. 
Satu paket tidak dapat mengimpor paket main, sehingga model harus pindah lebih dulu.

Pindahkan seluruh isi model.go ke app/model/user.go, ganti baris pertamanya menjadi package model, lalu 
hapus model.go yang lama. Setelah itu setiap penyebutan User di berkas lain berubah menjadi model.User.

▸ **app/model/user.go — tambahan di bagian akhir**
// Offset menghitung berapa baris yang dilewati untuk halaman ini.
// Perhitungan ini pindah ke sini karena kini dipakai langsung oleh SQL.
func (q ListQuery) Offset() int {
return (q.Page -1) * q.Limit
}

**Jangan lupa menyesuaikan helper.go.** Berkas itu masih memakai WebResponse, Meta, dan ListQuery, yang 
sekarang berada di paket model. Tambahkan import "latihan-fiber/app/model", lalu ubah setiap 
penyebutannya menjadi model.WebResponse, model.Meta, dan model.ListQuery.

#### LANGKAH 5 — Repository: Kontrak dan Implementasi

▸ **app/repository/user_repository.go — bagian 1: kontrak**

package repository
import (
"context"
"errors"
"fmt"
"github.com/jackc/pgx/v5"
"github.com/jackc/pgx/v5/pgconn"
"github.com/jackc/pgx/v5/pgxpool"
"latihan-fiber/app/model"
)
// Sentinel error: error milik lapisan repository, bukan error milik pgx.
// Lapisan atas cukup mengenal dua ini dan tidak perlu tahu basis datanya apa.
var (
ErrNotFound  = errors.New("data tidak ditemukan")
ErrDuplicate = errors.New("data sudah ada")
)

Halaman 10 dari 20

---

```go
  // UserRepository adalah KONTRAK penyimpanan data user.
  // Perhatikan: tidak ada satu pun kata "SQL" atau "postgres" di sini.
  type UserRepository interface {
      FindAll(ctx context.Context, q model.ListQuery) ([]model.User, int, error)
      FindByID(ctx context.Context, id int) (model.User, error)
      Create(ctx context.Context, u model.User) (model.User, error)
      Update(ctx context.Context, u model.User) (model.User, error)
      Delete(ctx context.Context, id int) error
  }

  // kolomUrut adalah daftar putih: pemetaan dari nilai yang boleh dikirim klien
  // ke nama kolom yang sebenarnya. ORDER BY tidak dapat memakai parameter,
  // sehingga nama kolom terpaksa disisipkan sebagai teks. Daftar putih inilah
  // satu-satunya hal yang mencegah SQL injection di titik ini.
  var kolomUrut = map[string]string{
      "id":         "id",
      "username":   "username",
      "email":      "email",
      "created_at": "created_at",
  }

  type userPostgresRepository struct {
      pool *pgxpool.Pool
  }

  // NewUserRepository mengembalikan interface, bukan struct konkret.
  func NewUserRepository(pool *pgxpool.Pool) UserRepository {
      return &userPostgresRepository{pool: pool}
  }

▸ app/repository/user_repository.go — bagian 2: daftar

  // buildFilter menyusun bagian WHERE beserta argumennya.
  // Nilai dari klien SELALU menjadi argumen ($1, $2, ...), tidak pernah
  // disambung langsung ke dalam teks SQL.
  func buildFilter(q model.ListQuery) (string, []any) {
      where := " WHERE 1 = 1"
      args := []any{}

      if q.Search != "" {
          where += fmt.Sprintf(" AND (username ILIKE $%d OR email ILIKE $%d)",
              len(args)+1, len(args)+1)
          args = append(args, "%"+q.Search+"%")
      }

      if q.IsActive != nil {
          where += fmt.Sprintf(" AND is_active = $%d", len(args)+1)
          args = append(args, *q.IsActive)
      }

      return where, args
  }

  func (r *userPostgresRepository) FindAll(
      ctx context.Context, q model.ListQuery,
  ) ([]model.User, int, error) {
      where, args := buildFilter(q)

      // 1) Hitung total sebelum dipenggal, untuk keperluan meta.
      var total int
      err := r.pool.QueryRow(ctx, "SELECT COUNT(*) FROM users"+where, args...).Scan(&total)
      if err != nil {
          return nil, 0, fmt.Errorf("menghitung user: %w", err)
      }

      // 2) Ambil satu halaman saja. Penyaringan, pengurutan, dan pemenggalan
      //    dikerjakan basis data, bukan oleh Go.
      arah := "ASC"
      if q.Order == "desc" {
          arah = "DESC"
      }

      sqlText := fmt.Sprintf(
```

Halaman 11 dari 20

---

```go
        `SELECT id, username, email, password, is_active, created_at
         FROM users%s
         ORDER BY %s %s
         LIMIT $%d OFFSET $%d`,
        where, kolomUrut[q.Sort], arah, len(args)+1, len(args)+2,
    )
    args = append(args, q.Limit, q.Offset())

    rows, err := r.pool.Query(ctx, sqlText, args...)
    if err != nil {
        return nil, 0, fmt.Errorf("mengambil daftar user: %w", err)
    }
    defer rows.Close()

    hasil := []model.User{}
    for rows.Next() {
        var u model.User
        if err := rows.Scan(&u.ID, &u.Username, &u.Email, &u.Password,
            &u.IsActive, &u.CreatedAt); err != nil {
            return nil, 0, fmt.Errorf("membaca baris user: %w", err)
        }
        hasil = append(hasil, u)
    }
    if err := rows.Err(); err != nil {
        return nil, 0, fmt.Errorf("membaca hasil query: %w", err)
    }

    return hasil, total, nil
}
```

Baris defer rows.Close() wajib ada. Selama rows belum ditutup, koneksi yang dipakainya belum kembali 
ke pool. Melupakannya beberapa kali saja sudah cukup untuk menghabiskan seluruh isi pool, dan gejalanya 
adalah aplikasi yang tiba-tiba berhenti melayani tanpa pesan kesalahan apa pun.

▸ **app/repository/user_repository.go — bagian 3: satu baris**

```go
  func (r *userPostgresRepository) FindByID(
      ctx context.Context, id int,
  ) (model.User, error) {
      var u model.User
      err := r.pool.QueryRow(ctx,
          `SELECT id, username, email, password, is_active, created_at
           FROM users WHERE id = $1`, id,
      ).Scan(&u.ID, &u.Username, &u.Email, &u.Password, &u.IsActive, &u.CreatedAt)
      if err != nil {
          // pgx.ErrNoRows diterjemahkan menjadi error milik kita sendiri.
          if errors.Is(err, pgx.ErrNoRows) {
              return model.User{}, ErrNotFound
          }
          return model.User{}, fmt.Errorf("mengambil user: %w", err)
      }
      return u, nil
  }
  func (r *userPostgresRepository) Create(
      ctx context.Context, u model.User,
  ) (model.User, error) {
      // RETURNING membuat id dan created_at hasil buatan basis data
      // langsung ikut kembali, tanpa perlu query kedua.
      err := r.pool.QueryRow(ctx,
          `INSERT INTO users (username, email, password, is_active)
           VALUES ($1, $2, $3, $4)
           RETURNING id, created_at`,
          u.Username, u.Email, u.Password, u.IsActive,
      ).Scan(&u.ID, &u.CreatedAt)
      if err != nil {
          if isUniqueViolation(err) {
```

Halaman 12 dari 20

---

```go
            return model.User{}, ErrDuplicate
        }
        return model.User{}, fmt.Errorf("menyimpan user: %w", err)
    }

    return u, nil
}

func (r *userPostgresRepository) Update(
    ctx context.Context, u model.User,
) (model.User, error) {
    // RETURNING mengembalikan baris hasil perubahan dalam satu perjalanan,
    // sehingga field yang tidak ikut diubah (created_at) tetap terisi benar.
    err := r.pool.QueryRow(ctx,
        `UPDATE users SET username = $1, email = $2, is_active = $3
         WHERE id = $4
         RETURNING id, username, email, password, is_active, created_at`,
        u.Username, u.Email, u.IsActive, u.ID,
    ).Scan(&u.ID, &u.Username, &u.Email, &u.Password, &u.IsActive, &u.CreatedAt)

    if err != nil {
        // Tidak ada baris yang dikembalikan berarti id-nya memang tidak ada.
        if errors.Is(err, pgx.ErrNoRows) {
            return model.User{}, ErrNotFound
        }
        if isUniqueViolation(err) {
            return model.User{}, ErrDuplicate
        }
        return model.User{}, fmt.Errorf("memperbarui user: %w", err)
    }

    return u, nil
}

func (r *userPostgresRepository) Delete(ctx context.Context, id int) error {
    tag, err := r.pool.Exec(ctx, `DELETE FROM users WHERE id = $1`, id)
    if err != nil {
        return fmt.Errorf("menghapus user: %w", err)
    }

    // Perintah berhasil dijalankan, tetapi tidak ada baris yang terkena.
    // Artinya id-nya memang tidak ada.
    if tag.RowsAffected() == 0 {
        return ErrNotFound
    }

    return nil
}

// isUniqueViolation memeriksa apakah error berasal dari pelanggaran
// batasan UNIQUE. Kode 23505 adalah kode resmi PostgreSQL untuk itu.
func isUniqueViolation(err error) bool {
    var pgErr *pgconn.PgError
    if errors.As(err, &pgErr) {
        return pgErr.Code == "23505"
    }
    return false
}
```

#### LANGKAH 6 — Handler Memakai Repository

Handler tidak lagi memakai variabel global. Kebutuhannya, yaitu repository, disuntikkan dari luar. Fungsifungsi yang tadinya berdiri sendiri kini menjadi method dari sebuah struct.

▸ **handler.go — bagian 1: struktur dan pemetaan error**
package main

Halaman 13 dari 20

---

```go
import (
    "errors"
    "strconv"
    "strings"

    "github.com/gofiber/fiber/v2"

    "latihan-fiber/app/model"
    "latihan-fiber/app/repository"
)

type UserHandler struct {
    repo repository.UserRepository
}

// Perhatikan tipe parameternya: INTERFACE, bukan struct konkret.
// Handler tidak tahu dan tidak perlu tahu datanya disimpan di mana.
func NewUserHandler(repo repository.UserRepository) *UserHandler {
    return &UserHandler{repo: repo}
}

// terjemahkanError memetakan error milik repository menjadi status HTTP.
// Satu tempat untuk seluruh handler, agar pemetaannya tidak tercecer.
func terjemahkanError(c *fiber.Ctx, err error, pesanUmum string) error {
    switch {
    case errors.Is(err, repository.ErrNotFound):
        return fail(c, fiber.StatusNotFound, "user tidak ditemukan")
    case errors.Is(err, repository.ErrDuplicate):
        return fail(c, fiber.StatusConflict, "username sudah dipakai")
    default:
        return fail(c, fiber.StatusInternalServerError, pesanUmum)
    }
}
```

▸ **handler.go — bagian 2: daftar, ambil satu, tambah**

```go
func (h *UserHandler) List(c *fiber.Ctx) error {
    ctx, cancel := reqCtx(c)
    defer cancel()

    q := parseListQuery(c)

    users, total, err := h.repo.FindAll(ctx, q)
    if err != nil {
        return fail(c, fiber.StatusInternalServerError, "gagal mengambil data user")
    }

    totalPages := 0
    if q.Limit > 0 {
        totalPages = (total + q.Limit - 1) / q.Limit
    }

    return okList(c, "daftar user berhasil diambil", users, &model.Meta{
        Page: q.Page, Limit: q.Limit, Total: total, TotalPages: totalPages,
    })
}

func (h *UserHandler) Get(c *fiber.Ctx) error {
    ctx, cancel := reqCtx(c)
    defer cancel()

    id, valid := paramID(c)
    if !valid {
        return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }

    user, err := h.repo.FindByID(ctx, id)
    if err != nil {
        return terjemahkanError(c, err, "gagal mengambil data user")
    }

    return ok(c, "user ditemukan", user)
```

Halaman 14 dari 20

---

```go
  }
  func (h *UserHandler) Create(c *fiber.Ctx) error {
      ctx, cancel := reqCtx(c)
      defer cancel()
      var req model.CreateUserRequest
      if err := c.BodyParser(&req); err != nil {
          return fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
      }
      req.Username = strings.TrimSpace(req.Username)
      req.Email = strings.TrimSpace(req.Email)
      errs := map[string]string{}
      if req.Username == "" {
          errs["username"] = "wajib diisi"
      }
      if !strings.Contains(req.Email, "@") {
          errs["email"] = "format email tidak valid"
      }
      if len(req.Password) < 8 {
          errs["password"] = "minimal 8 karakter"
      }
      if len(errs) > 0 {
          return failValidation(c, errs)
      }
      // Keunikan username TIDAK diperiksa dengan SELECT lebih dulu.
      // Basis data sudah menjaminnya lewat UNIQUE INDEX, dan pemeriksaan
      // manual justru menyisakan celah bila dua permintaan datang bersamaan.
      baru, err := h.repo.Create(ctx, model.User{
          Username: req.Username,
          Email:    req.Email,
          Password: req.Password,
          IsActive: true,
      })
      if err != nil {
          return terjemahkanError(c, err, "gagal menyimpan user")
      }
      return created(c, "user berhasil dibuat", baru,
          "/api/v1/users/"+strconv.Itoa(baru.ID))
  }
▸ handler.go — bagian 3: PUT, PATCH, DELETE
  func (h *UserHandler) Replace(c *fiber.Ctx) error {
      ctx, cancel := reqCtx(c)
      defer cancel()
      id, valid := paramID(c)
      if !valid {
          return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
      }
      var req model.ReplaceUserRequest
      if err := c.BodyParser(&req); err != nil {
          return fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
      }
      errs := map[string]string{}
      if strings.TrimSpace(req.Username) == "" {
          errs["username"] = "wajib diisi pada PUT"
      }
      if !strings.Contains(req.Email, "@") {
          errs["email"] = "wajib diisi dan berformat email pada PUT"
      }
      if len(errs) > 0 {
          return failValidation(c, errs)
      }
      hasil, err := h.repo.Update(ctx, model.User{
                                             Halaman 15 dari 20
```

---

```go
        ID: id, Username: req.Username, Email: req.Email, IsActive: req.IsActive,
    })
    if err != nil {
        return terjemahkanError(c, err, "gagal memperbarui user")
    }

    return ok(c, "user berhasil diganti seluruhnya", hasil)
}

func (h *UserHandler) Patch(c *fiber.Ctx) error {
    ctx, cancel := reqCtx(c)
    defer cancel()

    id, valid := paramID(c)
    if !valid {
        return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }

    var req model.PatchUserRequest
    if err := c.BodyParser(&req); err != nil {
        return fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
    }

    if req.Username == nil && req.Email == nil && req.IsActive == nil {
        return fail(c, fiber.StatusBadRequest, "tidak ada field yang diubah")
    }

    // PATCH = baca dulu, ubah seperlunya, lalu simpan kembali.
    // Repository cukup punya satu Update; perbedaan PUT dan PATCH
    // diputuskan di lapisan ini, bukan di lapisan penyimpanan.
    saatIni, err := h.repo.FindByID(ctx, id)
    if err != nil {
        return terjemahkanError(c, err, "gagal mengambil data user")
    }

    if req.Username != nil {
        if strings.TrimSpace(*req.Username) == "" {
            return failValidation(c, map[string]string{"username": "tidak boleh kosong"})
        }
        saatIni.Username = *req.Username
    }
    if req.Email != nil {
        if !strings.Contains(*req.Email, "@") {
            return failValidation(c, map[string]string{"email": "format email tidak valid"})
        }
        saatIni.Email = *req.Email
    }
    if req.IsActive != nil {
        saatIni.IsActive = *req.IsActive
    }

    hasil, err := h.repo.Update(ctx, saatIni)
    if err != nil {
        return terjemahkanError(c, err, "gagal memperbarui user")
    }

    return ok(c, "user berhasil diperbarui sebagian", hasil)
}

func (h *UserHandler) Delete(c *fiber.Ctx) error {
    ctx, cancel := reqCtx(c)
    defer cancel()

    id, valid := paramID(c)
    if !valid {
        return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }

    if err := h.repo.Delete(ctx, id); err != nil {
        return terjemahkanError(c, err, "gagal menghapus user")
    }
```

Halaman 16 dari 20

---

```javascript
    return noContent(c)
}
```

Tambahkan pula fungsi pembatas waktu di helper.go:

```javascript
▶ helper.go – tambahan

// reqCtx memberi batas waktu untuk setiap operasi basis data.
// Tanpa batas waktu, satu query yang menggantung dapat menahan koneksi
// selamanya dan lama-lama menghabiskan seluruh isi pool.
func reqCtx(c *fiber.Ctx) (context.Context, context.CancelFunc) {
    return context.WithTimeout(c.UserContext(), 5*time.Second)
}
```

LANGKAH 7 — Perakitan dan Pengujian

```
main.go - bagian yang berubah
```

```javascript
func main() {
    // 1. Konfigurasi
    config.LoadEnv()

    // 2. Koneksi basis data
    pool, err := database.NewPool(context.Back)
    if err != nil {
        log.Fatal("database: %v", err)
    }
    defer pool.Close()

    // 3. Perakitan: pool -> repository -> hand
    userRepository := repository.NewUserReposi
    userHandler := NewUserHandler(userReposi)

// 4. Aplikasi (bagian ini sama seperti per
app := fiber.New(fiber.Config{ /* ... */ })
app.Use(requestid.New())
app.Use(logger.New( /* ... */ ))
app.Use(cors.New())

api := app.Group("/api/v1")

api.Get("/health", func(c *fiber.Ctx) error
    ctx, cancel := context.WithTimeout(c.U
    defer cancel()

    // Kesehatan layanan kini ikut bergantian
    if err := pool.Ping(ctx); err != nil {
        return fail(c, fiber.StatusService
            "database tidak dapat dihubung
    }
    return ok(c, "server dan database berj
})

u := api.Group("/users", requireJSON)
u.Get("/", userHandler.List)
u.Get("/:id", userHandler.Get)
u.Post("/", userHandler.Create)
u.Put("/:id", userHandler.Replace)
u.Patch("/:id", userHandler.Patch)
u.Delete("/:id", userHandler.Delete)

port := config.GetEnv("APP_PORT", "3000")
log.Fatal(app.Listen(":" + port))
}
```

```java
round())

taller
history(pool)
y)

temuan 2)

{
    userContext(), 2*time.Second)

    ng pada basis data.

    unavailable,
    "")
}

lan", nil)
```

go

Halaman 17 dari 20 go run .

#### Yang seharusnya Anda dapatkan

| Coba ini | Status | Yang perlu diperhatikan |
| --- | --- | --- |
| GET /api/v1/health | 200 | Kini ikut memeriksa basis data, bukan hanya server |
| POST user baru | 201 | id dan created_at berasal dari basis data, bukan dari Go |
| POST username yang sama, beda huruf besar | 409 | Ditolak oleh UNIQUE INDEX pada LOWER(username) |
| GET daftar dengan ?limit=2&amp;page=2 | 200 | meta.total berasal dari SELECT COUNT(*) |
| GET dengan ?sort=password;DROP TABLE users | 200 | Diabaikan dan kembali ke id — daftar putih bekerja |
| PUT ke id yang tidak ada | 404 | Berasal dari pgx.ErrNoRows, bukan dari pemeriksaan manual |
| DELETE dua kali pada id yang sama | 204 lalu 404 | RowsAffected bernilai nol pada percobaan kedua |
| Matikan server, jalankan lagi, GET daftar | 200 | Data masih ada. Inilah tujuan seluruh pertemuan ini |

#### Eksplorasi sendiri

**?**  Matikan layanan PostgreSQL, lalu panggil /api/v1/health dan salah satu endpoint user. Status apa yang 
muncul pada masing-masing, dan apakah menurut Anda itu sudah tepat?

**?**  Jalankan EXPLAIN ANALYZE pada query daftar Anda lewat psql. Apakah indeks dipakai? Apa yang berubah 
bila indeks pada LOWER(email) dihapus?

**?**  Isi tabel dengan sepuluh ribu baris memakai generate_series, lalu bandingkan waktu tanggap ?limit=10 
dengan cara pertemuan 2 yang mengambil semuanya lebih dulu.

**?**  Apa yang terjadi bila baris defer rows.Close() dihapus, lalu endpoint daftar dipanggil berulang-ulang 
dengan cepat?

---

## C. Tugas Mandiri

Pindahkan API mahasiswa (students) yang Anda buat pada tugas pertemuan 2 dari memori ke PostgreSQL. 
Seluruh perilaku HTTP-nya tidak boleh berubah; yang berubah hanya tempat datanya disimpan.

### 1. Skema dan Migrasi

• Buat berkas migrations/001_create_students.sql berisi tabel students

• Kolom minimal: id, nim, name, grade, is_active, created_at, dengan tipe dan batasan yang Anda pilih 
sendiri

• NIM wajib unik. Jelaskan di laporan mengapa keunikan itu lebih baik dijaga basis data daripada oleh 
kode Go

• Tambahkan minimal satu indeks selain kunci primer, dan jelaskan alasannya

### 2. Konfigurasi dan Koneksi

• Simpan seluruh kredensial di .env, dan pastikan berkas itu tidak ikut ter-commit

• Sertakan .env.example berisi nama variabel dengan nilai kosong

• Buat database/postgres.go yang membangun connection pool dan melakukan Ping

• Endpoint /health harus ikut memeriksa kondisi basis data

### 3. Repository

• Buat interface StudentRepository berisi minimal lima method: FindAll, FindByID, Create, Update, dan 
Delete

• Buat implementasinya untuk PostgreSQL pada app/repository/student_repository.go

• Seluruh nilai dari klien wajib dikirim sebagai parameter query, bukan disambung ke teks SQL

• Sediakan sentinel error ErrNotFound dan ErrDuplicate

• Tidak boleh ada satu pun penyebutan fiber di dalam paket repository

### 4. Query di Sisi Basis Data

Penyaringan, pencarian, pengurutan, dan paginasi yang pada pertemuan 2 dikerjakan di dalam Go harus 
dipindahkan seluruhnya ke SQL.

| Kemampuan | Harus memakai |
| --- | --- |
| Pencarian pada nama | ILIKE |
| Penyaringan berdasarkan nilai field | Klausa WHERE dengan parameter |
| Pengurutan | ORDER BY dengan daftar putih kolom |
| Paginasi | LIMIT dan OFFSET |
| meta.total | SELECT COUNT(*) dengan syarat penyaringan yang sama |

### 5. Status HTTP dari Error Basis Data

Halaman 19 dari 20

---

Buktikan dengan tangkapan layar bahwa API Anda mengembalikan:

| Status | Situasi yang harus Anda buat |
| --- | --- |
| 404 | GET, PUT, PATCH, atau DELETE pada id yang tidak ada di tabel |
| 409 | Menambah atau mengubah data sehingga NIM menjadi ganda |
| 503 atau 500 | Layanan PostgreSQL dimatikan, lalu API dipanggil |

Untuk status terakhir, jelaskan di laporan status mana yang menurut Anda paling tepat dan mengapa. Tidak 
ada satu jawaban benar; yang dinilai adalah alasannya.

**Sertakan pula di README.md:** skema tabel Anda, cara menyiapkan basis data dari nol, dan daftar variabel 
environment yang diperlukan. Anggap pembacanya adalah rekan sekelas yang baru mengklona repositori 
Anda dan tidak bisa bertanya kepada Anda.

### Ketentuan Pengumpulan

1. Laporan dikumpulkan dalam bentuk PDF dengan nama berkas Tugas3_NIM.pdf

2. Laporan memuat skema tabel, potongan kode repository, tangkapan layar pengujian, dan penjelasan 
singkat untuk setiap bagian

3. Setiap tangkapan layar pengujian harus memperlihatkan status HTTP-nya

4. Seluruh kode diunggah ke repositori GitHub, dan tautannya dicantumkan pada halaman pertama 
laporan

5. Berkas .env tidak boleh ikut ter-commit. Sertakan .env.example sebagai gantinya

6. Buatlah commit yang bertahap. Satu commit berisi seluruh pekerjaan tidak diterima

7. Cantumkan pula sumber bantuan yang Anda gunakan, termasuk alat bantu AI, beserta bagian mana 
yang dibantu

### Rujukan

• Dokumentasi pgx — pkg.go.dev/github.com/jackc/pgx/v5

• Dokumentasi PostgreSQL — postgresql.org/docs

• Daftar kode error PostgreSQL — postgresql.org/docs/current/errcodes-appendix.html

• Dokumentasi Fiber v2 — docs.gofiber.io