##### PROGRAM STUDI D4 TEKNIK INFORMATIKA — FAKULTAS VOKASI UNIVERSITAS AIRLANGGA

# MODUL PRAKTIKUM PERTEMUAN 5

# Authentication & Security

# Praktikum Pemrograman Backend Lanjut

| Komponen | Keterangan |
| --- | --- |
| Alokasi waktu | 100 menit sesi laboratorium + 100 menit kerja mandiri |
| Luaran | API yang mewajibkan login, memakai JWT, dan menyimpan password dalam bentuk hash |
| Bentuk tugas | PDF laporan + repository GitHub |

### Tujuan Pembelajaran

Setelah mengikuti praktikum ini, mahasiswa diharapkan mampu:

1. Membedakan authentication dan authorization beserta status HTTP yang tepat untuk keduanya

2. Menyimpan password secara aman menggunakan hash function yang dirancang untuk password

3. Menjelaskan anatomi JSON Web Token dan batas jaminan yang diberikannya

4. Menerapkan alur login, access token, refresh token, dan logout

5. Membangun middleware yang memeriksa token dan melindungi endpoint

6. Mengenali dan menutup kerentanan umum pada authentication: brute force, user enumeration, 
algorithm confusion, dan mass assignment

---

## A. Landasan Teori

**Bagian ini sebaiknya dibaca sebelum sesi laboratorium dimulai.** Materi keamanan lebih menuntut 
pemahaman daripada mengetik: satu baris yang salah paham dapat membuka seluruh sistem.

### 1. Sesuatu yang Harus Diakui Lebih Dulu

Sampai pertemuan 4, API Anda menyimpan password persis seperti yang dikirim pemakai. Siapa pun yang 
dapat membaca table users — administrator database, rekan satu tim, atau penyerang yang berhasil masuk 
— langsung memperoleh password seluruh pemakai.

Kerugiannya melampaui satu aplikasi. Banyak orang memakai password yang sama di beberapa layanan, 
sehingga kebocoran satu database berubah menjadi kebocoran akun e-mail, marketplace, dan perbankan 
mereka. Inilah sebabnya insiden semacam ini selalu menjadi berita.

Pertemuan ini memperbaiki hal tersebut, sekaligus menutup pintu yang selama ini terbuka lebar: sampai 
sekarang siapa pun dapat memanggil seluruh endpoint Anda tanpa perlu mengaku sebagai siapa pun.

#### Password lama tidak dapat diselamatkan

Hash function bersifat satu arah. Password yang tersimpan sebagai teks apa adanya tidak bisa "diubah menjadi 
hash yang benar" tanpa mengetahui bahwa nilai itu memang password aslinya — dan begitu Anda 
menyimpannya sebagai hash, Anda tetap tidak boleh mempercayainya karena nilainya sudah terlanjur pernah 
terbaca.

Pada sistem sungguhan, langkah yang benar setelah kebocoran adalah memaksa seluruh pemakai mengganti 
password. Pada praktikum ini, cukup kosongkan table users dan daftar ulang.

### 2. Authentication dan Authorization

Dua istilah ini sering tertukar, padahal keduanya menjawab pertanyaan yang berbeda dan memakai status 
HTTP yang berbeda.

|  | Authentication | Authorization |
| --- | --- | --- |
| Pertanyaan | Siapa Anda? | Apakah Anda boleh melakukan ini? |
| Terjadi | Sekali di awal, lalu dibawa lewat token | Setiap kali resource diakses |
| Gagal menjadi | 401 Unauthorized | 403 Forbidden |
| Arti kegagalan | Belum login, atau token tidak sah | Sudah dikenali, tetapi tidak berhak |
| Dibahas pada | Pertemuan 5 (ini) | Pertemuan 6 |

**Catatan penamaan yang menyesatkan.** Status 401 bernama "Unauthorized", padahal artinya 
"unauthenticated". Penamaan itu keliru sejak awal dan tidak pernah diperbaiki karena sudah terlanjur 
dipakai di seluruh dunia. Yang benar-benar berarti "tidak berhak" adalah 403.

### 3. Mengapa Password Harus Di-hash

Tiga istilah berikut sering dianggap sama, padahal ketiganya berbeda tujuan. Kekeliruan memilih di antara 
ketiganya adalah salah satu kesalahan keamanan paling sering pada aplikasi buatan pemula.

---

| Teknik | Dapat dikembalikan? | Tujuan | Untuk password? |
| --- | --- | --- | --- |
| Encoding (base64, hex) | Ya, tanpa kunci | Mengubah bentuk agar aman dikirim | Tidak sama sekali |
| Encryption (AES) | Ya, dengan kunci | Menyembunyikan isi tetapi tetap perlu dibaca | Tidak — kuncinya bisa ikut bocor |
| Hashing (bcrypt, argon2) | Tidak | Membuktikan kecocokan tanpa menyimpan nilai asli | Ya |

Server sebenarnya tidak perlu mengetahui password Anda. Yang perlu diketahuinya hanyalah apakah yang 
Anda ketikkan sekarang sama dengan yang Anda ketikkan waktu mendaftar. Hash function menjawab 
pertanyaan itu tanpa pernah menyimpan jawabannya.

#### Mengapa bukan SHA-256

SHA-256 juga hash function satu arah, tetapi ia dirancang untuk cepat. Kartu grafis modern dapat menghitung 
miliaran SHA-256 per detik, sehingga menebak password satu per satu menjadi murah. Password bukan 
tempat yang tepat untuk kecepatan.

bcrypt dirancang sebaliknya: sengaja lambat, dan tingkat kelambatannya dapat diatur lewat cost factor. Nilai 
cost 12 berarti proses internalnya diulang 2 pangkat 12 kali. Bagi pemakai yang login sekali, tambahan waktu 
itu tidak terasa; bagi penyerang yang mencoba jutaan kemungkinan, tambahan itu menentukan.

#### Salt

Bila dua pemakai kebetulan memakai password yang sama, hash keduanya tidak boleh sama — kalau sama, 
penyerang cukup memecahkan satu untuk mendapat keduanya, dan tabel hash yang sudah dihitung 
sebelumnya (rainbow table) dapat dipakai langsung.

Salt adalah nilai acak yang dicampurkan sebelum hashing. bcrypt membuat salt sendiri dan menyimpannya 
di dalam hasil hash, sehingga Anda tidak perlu mengurus column tambahan. Perhatikan bentuk keluarannya:

$2a$12$LQv3c1yqBWVHxkd0LHAkCOYz6TtxMQJqhN8/LewJPHyDVSIQBLbPy
│   │  └─ salt (22 karakter) + hash (31 karakter)
│   └──── cost factor: 12
└──────── varian algoritma bcrypt

#### Eksplorasi sendiri

**?**  Daftarkan dua user dengan password yang sama persis, lalu lihat column password keduanya di database. 
Mengapa hasilnya berbeda?

**?**  Cari tahu apa itu Argon2id dan mengapa ia sering disebut sebagai pengganti bcrypt. Apa yang 
membuatnya lebih tahan terhadap serangan berbasis GPU?

**?**  Ukur waktu login memakai cost 10, 12, dan 14. Berapa lipat perbedaannya, dan pada nilai berapa pemakai 
mulai merasa terganggu?

### 4. Session atau Token

Setelah pemakai berhasil login, server perlu mengingat siapa dia pada request berikutnya. Ada dua cara besar 
untuk itu.

---

|  | Session di server | Token (JWT) |
| --- | --- | --- |
| Yang dikirim ke client | ID sesi yang tidak bermakna | Data identitas beserta tanda tangannya |
| Server menyimpan | Seluruh data sesi | Tidak menyimpan apa pun untuk access token |
| Mencabut akses | Mudah: hapus sesinya | Sulit: token tetap sah sampai kedaluwarsa |
| Menambah server baru | Perlu penyimpanan sesi bersama | Tidak perlu penyesuaian |
| Cocok untuk | Aplikasi web tradisional | API yang dipakai banyak jenis client |

Mata kuliah ini memakai token karena API Anda akan dipanggil dari berbagai client. Tetapi baris ketiga pada 
tabel di atas adalah kelemahan nyata yang tidak boleh diabaikan, dan bagian 6 menjelaskan cara 
mengatasinya.

### 5. Anatomi JSON Web Token

JWT adalah teks panjang yang terdiri atas tiga bagian, dipisahkan tanda titik. Ketiganya di-encode dengan 
base64url.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 . eyJ1c2VybmFtZSI6InNhcmkiLC4uLn0 . 4f2a...
header payload signature

Header yang sudah di-decode:
{ "alg": "HS256", "typ": "JWT" }

Payload yang sudah di-decode:
{
  "username": "sari",
  "role": "user",
  "sub": "1",
  "iss": "praktikum-backend",
  "iat": 1757200000,
  "exp": 1757200900
}
```

#### JWT bukan enkripsi

Payload hanya di-encode, bukan dienkripsi. Siapa pun yang memegang token dapat membacanya dengan satu 
perintah base64 — tidak perlu kunci, tidak perlu alat khusus. Buktikan sendiri pada Langkah 8.

Karena itu JANGAN PERNAH menaruh password, nomor kartu, atau data pribadi apa pun di dalam payload. 
Yang dijamin JWT hanyalah bahwa isinya tidak berubah sejak ditandatangani, bukan bahwa isinya rahasia.

#### Claim baku yang perlu dikenal

| Claim | Kepanjangan | Isinya |
| --- | --- | --- |
| sub | subject | Identitas pemilik token, biasanya user id |
| iss | issuer | Siapa yang menerbitkan token |
| aud | audience | Untuk siapa token ini ditujukan |
| exp | expiration time | Kapan token berhenti berlaku |
| iat | issued at | Kapan token diterbitkan |
| nbf | not before | Token belum berlaku sebelum waktu ini |

Halaman 4 dari 27

---

| Claim | Kepanjangan | Isinya |
| --- | --- | --- |
| jti | JWT ID | Penanda unik token, dipakai untuk pencabutan |

**Signature adalah inti keamanannya.** Ia dihitung dari header, payload, dan secret yang hanya diketahui 
server. Bila seseorang mengubah satu huruf pada payload — misalnya role dari user menjadi admin —
signature tidak lagi cocok dan server menolaknya. Selama secret tidak bocor, token tidak dapat dipalsukan.

### 6. Access Token dan Refresh Token

Kelemahan token sudah disebut di bagian 4: setelah diterbitkan, ia tetap sah sampai kedaluwarsa, dan server 
tidak punya cara mudah membatalkannya. Bila token dicuri, pencurinya bebas memakai selama masa berlaku 
itu.

Menyingkat masa berlaku menyelesaikan masalah keamanan tetapi menciptakan masalah kenyamanan: 
pemakai harus login ulang setiap sepuluh menit. Jalan keluarnya adalah memakai dua token dengan peran 
berbeda.

|  | Access token | Refresh token |
| --- | --- | --- |
| Bentuk | JWT yang ditandatangani | String acak biasa |
| Masa berlaku | Pendek: 15 menit | Panjang: 7 hari |
| Dipakai untuk | Setiap request ke endpoint terlindungi | Hanya untuk meminta access token baru |
| Disimpan server? | Tidak | Ya, dalam bentuk hash |
| Dapat dicabut? | Tidak, sampai kedaluwarsa | Ya, seketika |
| Dikirim lewat | Header Authorization | Body request ke /auth/refresh |

**Mengapa refresh token disimpan sebagai hash.** Alasannya sama persis dengan password: bila isi table 
refresh_tokens bocor, penyerang hanya memperoleh hash, bukan token yang dapat langsung dipakai. Di sini 
SHA-256 sudah memadai — tidak perlu bcrypt — karena tokennya dibuat acak sepanjang 32 byte, bukan 
buatan manusia yang mudah ditebak.

**Rotasi.** Setiap kali refresh token dipakai, ia langsung dicabut dan diganti yang baru. Dengan begitu satu 
refresh token hanya berguna sekali. Bila token yang sudah dipakai muncul lagi, itu tanda kuat bahwa ada dua 
pihak yang memegangnya — dan sistem sungguhan menanggapinya dengan mencabut seluruh token milik 
pemakai tersebut.

### 7. Alur Lengkap

REGISTER
client ──► POST /auth/register {username, email, password}
│
├─ validasi
├─ password di-hash dengan bcrypt
└─ simpan user (role selalu "user", ditentukan server)
client ◄── 201 Created
LOGIN
client ──► POST /auth/login {username, password}
│
├─ cari user; bila tidak ada, tetap jalankan hash palsu
├─ bandingkan password dengan hash

Halaman 5 dari 27

---

├─ buat access token  (JWT, 15 menit)
└─ buat refresh token (acak, 7 hari, hash-nya disimpan)
client ◄── 200 {access_token, refresh_token, expires_in}
REQUEST BIASA
client ──► GET /users     Authorization: Bearer <access_token>
│
├─ middleware memeriksa signature dan exp
└─ identitas disimpan di Locals
client ◄── 200
ACCESS TOKEN KEDALUWARSA
client ◄── 401 "access token kedaluwarsa"
client ──► POST /auth/refresh {refresh_token}
├─ cari hash-nya di database, pastikan aktif
├─ cabut yang lama (rotasi)
└─ terbitkan pasangan token baru
client ◄── 200 {access_token, refresh_token}
LOGOUT
client ──► POST /auth/logout {refresh_token}
└─ tandai refresh token sebagai dicabut
client ◄── 200

### 8. Kerentanan yang Harus Anda Kenali

Seluruh baris pada tabel berikut akan Anda tutup sendiri pada Bagian B. Bacalah dulu supaya Anda tahu 
sedang menutup apa.

| Kerentanan | Cara kerjanya | Penutupnya |
| --- | --- | --- |
| Algorithm confusion | Penyerang mengirim token ber-alg "none" atau menukar algoritma agar signature tidak diperiksa | Periksa method tanda tangan secara eksplisit di dalam keyfunc |
| Secret lemah | Secret pendek atau tertebak dapat dipakai membuat token palsu | Minimal 32 karakter acak, disimpan di environment, aplikasi menolak menyala bila kosong |
| Brute force | Ribuan percobaan password per menit ke endpoint login | Rate limiter per alamat IP, jawab 429 disertai Retry-After |
| User enumeration | Pesan atau waktu tanggap berbeda antara "username tidak ada" dan "password salah" | Pesan yang sama persis, ditambah pemeriksaan hash palsu agar waktunya serupa |
| Mass assignment | Client menyisipkan "role":"admin" pada request pendaftaran | Role ditentukan server, dan struct request tidak memuat field role |
| Password bocor lewat response | Field password ikut terkirim pada JSON balasan | Tag json:"-" pada struct entitas |
| Token tidak dapat dicabut | Token curian tetap sah sampai kedaluwarsa | Access token berumur pendek, refresh token dapat dicabut |
| Payload terlalu besar | Satu request berukuran ratusan MB menghabiskan memori server | BodyLimit pada konfigurasi Fiber |
| CORS terlalu longgar | Semua origin diizinkan memanggil API yang memakai token | Daftar origin yang diizinkan diatur lewat environment |

**Satu hal yang tidak dapat ditutup dari sisi kode**

Halaman 6 dari 27

---

Seluruh perlindungan di atas menjadi tidak berarti bila token dikirim lewat HTTP biasa: siapa pun yang berada 
di jaringan yang sama dapat membacanya begitu saja. Autentikasi berbasis token mensyaratkan HTTPS, tanpa 
kecuali.

Pada praktikum ini Anda bekerja di localhost sehingga masalah itu tidak muncul. Begitu aplikasi dipasang di 
server, HTTPS menjadi syarat pertama, bukan penyempurnaan.

### 9. Di Mana Client Menyimpan Token

Pertanyaan ini di luar kendali backend, tetapi Anda perlu memahaminya karena keputusan client 
menentukan serangan mana yang mungkin terjadi. Tidak ada pilihan yang aman tanpa syarat.

| Tempat penyimpanan | Rentan terhadap | Catatan |
| --- | --- | --- |
| localStorage | XSS — script asing dapat membacanya | Paling mudah dipakai, paling sering dipilih, dan paling sering disesali |
| Cookie httpOnly + Secure + SameSite | CSRF, bila SameSite tidak diatur | Tidak dapat dibaca JavaScript; perlu perlindungan CSRF tambahan |
| Memori aplikasi saja | Hilang setiap halaman dimuat ulang | Paling aman, paling merepotkan pemakai |

Yang penting dipahami: bila aplikasi Anda punya celah XSS, tidak ada tempat penyimpanan yang 
menyelamatkan Anda. Cookie httpOnly memang tidak dapat dibaca script, tetapi script yang berjalan di 
halaman Anda tetap dapat mengirim request atas nama pemakai. Menutup XSS lebih penting daripada 
memilih tempat penyimpanan.

### 10. Batas Pertemuan Ini

Authentication adalah bidang yang luas. Berikut hal-hal yang sengaja belum dibahas, agar Anda tahu bahwa 
yang Anda buat belum lengkap:

• Verifikasi e-mail dan pemulihan password yang terlupa

• Multi-factor authentication (kode sekali pakai, aplikasi authenticator)

• OAuth 2.0 dan OpenID Connect — login memakai akun Google atau kampus

• Perlindungan CSRF, yang baru diperlukan bila token dipindah ke cookie

• Pencatatan percobaan login yang mencurigakan dan penguncian akun

• Pengelolaan secret di server produksi, misalnya lewat secret manager

Authorization — memutuskan siapa boleh melakukan apa — dibahas tuntas pada pertemuan 6. Karena itu 
column role sudah disiapkan pada pertemuan ini, tetapi belum dipakai untuk membatasi apa pun.

---

## B. Langkah Panduan

Lanjutkan project latihan-fiber dari pertemuan 4. Struktur folder tidak berubah; yang bertambah adalah 
beberapa file baru di dalam folder yang sudah ada.

latihan-fiber/
├── app/
│   ├── model/user.go          (+ field Role)
│   ├── model/auth.go          BARU —
│   ├── repository/user_repository.go   (+ FindByUsername)
│   ├── repository/token_repository.go  BARU —
│   ├── service/auth_rules.go  BARU —
│   └── service/auth_service.go BARU —
├── helper/security.go         BARU —
├── helper/jwt.go              BARU —
├── helper/context.go BARU —
├── middleware/auth.go         BARU —
├── migrations/002_auth.sql    BARU
└── route, config, main.go     (menyesuaikan)

request dan response autentikasi
refresh token
business rules murni
register, login, refresh, logout
hashing password dan token acak
membuat dan memeriksa JWT
membaca identitas dari Locals
RequireAuth dan rate limiter

#### LANGKAH 1 — Migration dan Pembersihan Data Lama

go get github.com/golang-jwt/jwt/v5
go get golang.org/x/crypto/bcrypt

```sql
▸ migrations/002_auth.sql

  -- Role disiapkan sekarang, tetapi baru dipakai untuk mengatur hak akses
  -- pada pertemuan 6.
  ALTER TABLE users
      ADD COLUMN IF NOT EXISTS role VARCHAR(20) NOT NULL DEFAULT 'user';

  -- Refresh token disimpan sebagai HASH, bukan nilai aslinya.
  -- Alasannya sama seperti password: bila isi table ini bocor, penyerang
  -- tetap tidak memiliki token yang dapat dipakai.
  CREATE TABLE IF NOT EXISTS refresh_tokens (
      id         BIGSERIAL   PRIMARY KEY,
      user_id    INTEGER     NOT NULL REFERENCES users(id) ON DELETE CASCADE,
      token_hash TEXT        NOT NULL UNIQUE,
      expires_at TIMESTAMPTZ NOT NULL,
      revoked_at TIMESTAMPTZ,
      created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
  );

  CREATE INDEX IF NOT EXISTS refresh_tokens_user_id_idx
      ON refresh_tokens (user_id);
```

psql -U postgres -d praktikum_backend -f migrations/002_auth.sql
--Password lama berupa teks apa adanya dan tidak dapat diselamatkan.
psql -U postgres -d praktikum_backend -c "TRUNCATE users RESTART IDENTITY CASCADE;"

**Perhatikan ON DELETE CASCADE pada foreign key.** Ketika sebuah user dihapus, seluruh refresh token 
miliknya ikut terhapus. Tanpa itu, table akan menyimpan token milik user yang sudah tidak ada — dan itu 
bukan sekadar kotor, tetapi juga menyisakan kredensial yang tidak berpemilik.

Tambahkan pula field Role pada struct User:

▸ **app/model/user.go — perubahan**

type User struct {
ID        int       `json:"id"`
Username  string    `json:"username"`
Email     string    `json:"email"`

Halaman 8 dari 27

---

Password  string `json:"-"`      // tetap: tidak pernah keluar sebagai JSON
Role      string    `json:"role"`   // BARU
IsActive  bool      `json:"is_active"`
CreatedAt time.Time `json:"created_at"`
}

Sesuaikan pula seluruh query pada user_repository.go agar ikut membaca dan menulis column role, dan 
tambahkan method FindByUsername yang akan dipakai saat login.

▸ **app/repository/user_repository.go — tambahan**

```go
// FindByUsername dipakai saat login. Pencocokan tidak membedakan
// huruf besar dan kecil, sama seperti unique index-nya.
func (r *userPostgresRepository) FindByUsername(
    ctx context.Context, username string,
) (model.User, error) {
    var u model.User

    err := r.pool.QueryRow(ctx,
        `SELECT id, username, email, password, role, is_active, created_at
         FROM users WHERE LOWER(username) = LOWER($1)`, username,
    ).Scan(&u.ID, &u.Username, &u.Email, &u.Password, &u.Role,
        &u.IsActive, &u.CreatedAt)

    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return model.User{}, ErrNotFound
        }
        return model.User{}, fmt.Errorf("mengambil user: %w", err)
    }

    return u, nil
}
```

#### LANGKAH 2 — Secret dan Konfigurasi

Buat secret acak, jangan mengarangnya sendiri:

openssl rand -hex 32

**▸.env — tambahan**

```
JWT_SECRET=tempel-hasil-openssl-rand-hex-32-di-sini
JWT_ISSUER=praktikum-backend
JWT_ACCESS_TTL_MINUTES=15
JWT_REFRESH_TTL_DAYS=7
ALLOWED_ORIGINS=http://localhost:5173
```

#### Secret adalah kunci seluruh sistem

Siapa pun yang mengetahui JWT_SECRET dapat membuat token atas nama siapa pun, termasuk administrator. 
Karena itu file .env tidak boleh ter-commit, dan secret di komputer Anda harus berbeda dari secret di server.
Bila secret pernah bocor, menggantinya adalah satu-satunya perbaikan — dan efek sampingnya seluruh 
pemakai tersuruh login ulang, karena token lama seketika tidak lagi sah.

**LANGKAH 3 — helper: Hashing Password dan Token Acak**

▸ **helper/security.go**

package helper

Halaman 9 dari 27 import (
"crypto/rand"
"crypto/sha256"
"encoding/hex"
"golang.org/x/crypto/bcrypt"
)
// bcryptCost menentukan berapa kali proses hashing diulang secara internal.
// Semakin besar, semakin lambat pula percobaan menebak password satu per satu.
// Nilai 12 adalah kompromi yang lazim: cukup lambat bagi penyerang,
// masih cukup cepat untuk sekali login.
const bcryptCost = 12
// dummyHash dipakai ketika username tidak ditemukan, agar waktu tanggap
// login tetap mirip dengan kasus password salah. Tanpa ini, selisih waktu
// respons membocorkan username mana yang terdaftar (timing attack).
var dummyHash = []byte("$2a$12$abcdefghijklmnopqrstuuLKa3Bt1TCmU/6zvhZ8x4nq1yBiuGvS")
// HashPassword mengubah password menjadi hash yang tidak dapat dikembalikan.
// bcrypt menyisipkan salt acak ke dalam hasilnya, sehingga dua user dengan
// password sama tetap menghasilkan hash yang berbeda.
func HashPassword(plain string) (string, error) {
hashed, err := bcrypt.GenerateFromPassword([]byte(plain), bcryptCost)
if err != nil {
return "", err
}
return string(hashed), nil
}
// VerifyPassword membandingkan password dengan hash-nya.
func VerifyPassword(hash, plain string) bool {
return bcrypt.CompareHashAndPassword([]byte(hash), []byte(plain)) == nil
}
// VerifyDummyPassword sengaja membuang waktu seperti VerifyPassword,
// dipakai ketika username tidak ditemukan.
func VerifyDummyPassword(plain string) {
_ = bcrypt.CompareHashAndPassword(dummyHash, []byte(plain))
}
// RandomToken menghasilkan string acak yang aman secara kriptografis.
// math/rand TIDAK boleh dipakai untuk keperluan ini karena hasilnya
// dapat diperkirakan bila seed-nya diketahui.
func RandomToken(numBytes int) (string, error) {
buf := make([]byte, numBytes)
if _, err := rand.Read(buf); err != nil {
return "", err
}
return hex.EncodeToString(buf), nil
}
// SHA256Hex dipakai untuk menyimpan refresh token dalam bentuk hash.
// bcrypt tidak dipakai di sini karena token sudah acak dan panjang,
// sehingga tidak perlu diperlambat seperti password buatan manusia.
func SHA256Hex(value string) string {
sum := sha256.Sum256([]byte(value))
return hex.EncodeToString(sum[:])
}

#### LANGKAH 4 — helper: Membuat dan Memeriksa JWT

JWTManager menerima secret dari luar, bukan membacanya sendiri dari config. Bila package helper 
mengimpor config, akan terbentuk import cycle karena config sudah mengimpor route yang mengimpor 
service yang mengimpor helper.

▸ **helper/jwt.go**

Halaman 10 dari 27

---

```javascript
package helper

import (
    "errors"
    "fmt"
    "strconv"
    "time"

    "github.com/golang-jwt/jwt/v5"

    "latihan-fiber/app/model"
)

var (
    ErrInvalidToken = errors.New("token tidalh",
    ErrExpiredToken = errors.New("token sudah")
)

// accessClaims adalah isi access token. Sela
// ditambahkan username dan role agar middlew
// menanyakannya ke database pada setiap requ
type accessClaims struct {
    Username string `json:"username"`
    Role      string `json:"role"`
    jwt.RegisteredClaims
}

type JWTManager struct {
    secret     []byte
    issuer     string
    accessTTL time.Duration
}

func NewJWTManager(secret, issuer string, acc
    return &JWTManager{secret: []byte(secret)}
}

func (m *JWTManager) AccessTTL() time.Duration

// GenerateAccess membuat access token berumum
func (m *JWTManager) GenerateAccess(u model.U
    now := time.Now()

    claims := accessClaims{
        Username: u.Username,
        Role:     u.Role,
        RegisteredClaims: jwt.RegisteredClaim(
            Subject:   strconv.Itoa(u.ID),
            Issuer:    m.issuer,
            IssuedAt:  jwt.NewNumericDate(now)
            ExpiresAt: jwt.NewNumericDate(now
        },
    }

    token := jwt.NewWithClaims(jwt.SigningMet
    return token.SignedString(m.secret)
}

// Parse memeriksa tanda tangan dan masa berl
// lalu mengembalikan identitas yang dibawan
func (m *JWTManager) Parse(tokenString string
    claims := &accessClaims{}

    token, err := jwt.ParseWithClaims(tokenSt
        func(t *jwt.Token) (any, error) {
            // PEMERIKSAAN WAJIB: pastikan a
            // Tanpa baris ini, penyerang dap
            // atau menukar algoritma, dan ta
            if _, ok := t.Method.(*jwt.Signin
                return nil, fmt.Errorf("algor
```

```java
valid")
kedaluwarsa")


n field bawaan JWT,
re tidak perlu
st.


ssTTL time.Duration) *JWTManager {
issuer: issuer, accessTTL: accessTTL}


{ return m.accessTTL }

pendek.
er) (string, error) {

}


{

Add(m.accessTTL),

modHS256, claims)


ku token,

.
(model.AuthUser, error) {

ing, claims,

oritmanya memang yang kita pilih.
t mengirim token ber-alg "none"
da tangannya akan lolos.
MethodHMAC); !ok {
tma tidak diharapkan: %v", t.Header["alg"]
```

Halaman 11 dari 27

---

```javascript
        return m.secret,
    },
    jwt.WithIssuer(m.iss
    jwt.WithExpirationRe
)

if err != nil {
    if errors.Is(err, jw
        return model.Aut
    }
    return model.AuthUse
}

if !token.Valid {
    return model.AuthUse
}

userID, err := strconv.A
if err != nil {
    return model.AuthUse
}

return model.AuthUser{
    UserID:   userID,
    Username: claims.User
    Role:     claims.Role
}, nil
}
```

````
```json
nil

user),
required(),
```

```json
ErrTokenExpired) {
  inUser{}, ErrExpiredToken
}

{}, ErrInvalidToken

{}, ErrInvalidToken

coi(claims.Subject)

{}, ErrInvalidToken
```

```json
urname,
e,
```
````

Tambahkan pula cara membaca identitas dari dalam request:

```
> helper/context.go
```

```javascript
package helper

import (
    "github.com/gofiber/fiber/v2"

    "latihan-fiber/app/model"
)

// LocalsAuthUser adalah kunci penyimpan context request. Dibuat sebagai antara tempat menyimpan dan tempat const LocalsAuthUser = "authUser"

func CurrentUser(c *fiber.Ctx) (model user, ok := c.Locals(LocalsAuthUser), return user, ok)
}
```

```
impanan identitas pemakai di dalam
konstanta agar tidak ada salah ketik
at membaca.

model.AuthUser, bool) {
User).(model.AuthUser)
```

## LANGKAH 5 — model dan repository untuk Refresh Token

- app/model/auth.go

```java
package model

import "time"

type RegisterRequest struct {
    Username string `json:"username"`
    Email     string `json:"email"`
    Password string `json:"password"`
    // Perhatikan: TIDAK ADA field Role di sini. Bila ada, siapa pun
    // dapat mendaftar sebagai admin (kerentanan mass assignment).
}

type LoginRequest struct {
```

Halaman 12 dari 27

---

```java
    Username string `json:"username"`
    Password string `json:"password"`
}

type RefreshRequest struct {
    RefreshToken string `json:"refresh_token"`
}

type TokenPair struct {
    AccessToken  string `json:"access_token"`
    RefreshToken string `json:"refresh_token"`
    TokenType    string `json:"token_type"`
    ExpiresIn    int     `json:"expires_in"` // detik
}

// RefreshToken adalah row pada table refresh_tokens.
// Perhatikan: yang disimpan TokenHash, bukan tokennya sendiri.
type RefreshToken struct {
    ID        int64
    UserID    int
    TokenHash string
    ExpiresAt time.Time
    RevokedAt *time.Time
    CreatedAt time.Time
}

// AuthUser adalah identitas yang dibawa access token.
// Isinya sengaja minimal: hanya yang benar-benar diperlukan middleware.
type AuthUser struct {
    UserID    int     `json:"user_id"`
   Username string `json:"username"`
    Role      string `json:"role"`
}
```

- app/repository/token_repository.go

package repository

```go
package repository

import (
    "context"
    "errors"
    "fmt"

    "github.com/jackc/pgx/v5"
    "github.com/jackc/pgx/v5/pgxpool"

    "latihan-fiber/app/model"
)

type TokenRepository interface {
    Save(ctx context.Context, t model.RefreshToken)
    FindActive(ctx context.Context, tokenHash string)
    Revoke(ctx context.Context, tokenHash string)
    RevokeAllForUser(ctx context.Context, userID)
}

type tokenPostgresRepository struct {
    pool *pgxpool.Pool
}

func NewTokenRepository(pool *pgxpool.Pool) Token {
    return &tokenPostgresRepository{pool: pool}
}

func (r *tokenPostgresRepository) Save(ctx context,
    _, err := r.pool.Exec(ctx,
        `INSERT INTO refresh_tokens (user_id, tok
            VALUES ($1, $2, $3)`,
        t.UserID, t.TokenHash, t.ExpiresAt,
    )
    if err != nil {
        return fmt.Errorf("menyimpan refresh tok
```

```python
) error
(ng) (model.RefreshToken, error)
error
nt) error


repository {

.Context, t model.RefreshToken) error

n_hash, expires_at)


: %w", err)
```

Halaman 13 dari 27

---

```go
    }
    return nil
}

// FindActive hanya mengembalikan token yang belum dicabut DAN belum
// kedaluwarsa. Kedua syarat itu dikerjakan database, bukan di Go,
// agar tidak ada jalur yang terlewat.
func (r *tokenPostgresRepository) FindActive(
    ctx context.Context, tokenHash string,
) (model.RefreshToken, error) {
    var t model.RefreshToken

    err := r.pool.QueryRow(ctx,
        `SELECT id, user_id, token_hash, expires_at, revoked_at, created_at
         FROM refresh_tokens
         WHERE token_hash = $1
           AND revoked_at IS NULL
           AND expires_at > NOW()`, tokenHash,
    ).Scan(&t.ID, &t.UserID, &t.TokenHash, &t.ExpiresAt, &t.RevokedAt, &t.CreatedAt)

    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return model.RefreshToken{}, ErrNotFound
        }
        return model.RefreshToken{}, fmt.Errorf("mengambil refresh token: %w", err)
    }

    return t, nil
}

func (r *tokenPostgresRepository) Revoke(ctx context.Context, tokenHash string) error {
    _, err := r.pool.Exec(ctx,
        `UPDATE refresh_tokens SET revoked_at = NOW()
         WHERE token_hash = $1 AND revoked_at IS NULL`, tokenHash,
    )
    if err != nil {
        return fmt.Errorf("mencabut refresh token: %w", err)
    }
    return nil
}

// RevokeAllForUser dipakai ketika password diganti atau ketika
// terdeteksi penyalahgunaan token.
func (r *tokenPostgresRepository) RevokeAllForUser(
    ctx context.Context, userID int,
) error {
    _, err := r.pool.Exec(ctx,
        `UPDATE refresh_tokens SET revoked_at = NOW()
         WHERE user_id = $1 AND revoked_at IS NULL`, userID,
    )
    if err != nil {
        return fmt.Errorf("mencabut seluruh refresh token user: %w", err)
    }
    return nil
}
```

#### LANGKAH 6 — service: Business Rules dan Alur Autentikasi

Seperti pertemuan 4, business rules murni ditulis lebih dulu di file terpisah agar dapat di-test tanpa server.

▸ **app/service/auth_rules.go**

package service
import (
"strings"
"unicode"
"latihan-fiber/app/model"

Halaman 14 dari 27

---

```go
)

const minPasswordLength = 8

func ValidateRegister(req model.RegisterRequest) map[string]string {
    errs := map[string]string{}

    username := strings.TrimSpace(req.Username)
    switch {
    case username == "":
        errs["username"] = "wajib diisi"
    case len(username) < 3:
        errs["username"] = "minimal 3 karakter"
    case !isValidUsername(username):
        errs["username"] = "hanya boleh huruf, angka, titik, dan garis bawah"
    }

    if !isValidEmail(req.Email) {
        errs["email"] = "format email tidak valid"
    }

    if msg := checkPasswordStrength(req.Password); msg != "" {
        errs["password"] = msg
    }

    return errs
}

// ValidateLogin hanya memeriksa kelengkapan, BUKAN kekuatan password.
// Aturan kekuatan tidak diberlakukan di sini karena password lama
// mungkin dibuat sebelum aturannya berubah.
func ValidateLogin(req model.LoginRequest) map[string]string {
    errs := map[string]string{}

    if strings.TrimSpace(req.Username) == "" {
        errs["username"] = "wajib diisi"
    }
    if req.Password == "" {
        errs["password"] = "wajib diisi"
    }

    return errs
}

func checkPasswordStrength(password string) string {
    if len(password) < minPasswordLength {
        return "minimal 8 karakter"
    }

    var hasLetter, hasDigit bool
    for _, r := range password {
        switch {
        case unicode.IsLetter(r):
            hasLetter = true
        case unicode.IsDigit(r):
            hasDigit = true
        }
    }

    if !hasLetter || !hasDigit {
        return "harus memuat huruf dan angka"
    }

    // Daftar ini sengaja sangat pendek. Sistem sungguhan memakai daftar
    // berisi jutaan password yang pernah bocor.
    weak := map[string]bool{
        "password1": true, "12345678": true, "qwerty123": true,
        "admin123": true, "password123": true,
    }
    if weak[strings.ToLower(password)] {
        return "password terlalu umum"
```

Halaman 15 dari 27

---

```go
    }

    return ""
}

func isValidUsername(username string) bool {
    for _, r := range username {
        if !unicode.IsLetter(r) && !unicode.IsDigit(r) && r != '.' && r != '_' {
            return false
        }
    }
    return true
}
```

▸ **app/service/auth_service.go — bagian 1: register dan login**

```go
  package service
  import (
      "context"
      "errors"
      "strconv"
      "strings"
      "time"
      "github.com/gofiber/fiber/v2"
      "latihan-fiber/app/model"
      "latihan-fiber/app/repository"
      "latihan-fiber/helper"
  )
  const refreshTokenBytes = 32
  type AuthService struct {
      users      repository.UserRepository
      tokens     repository.TokenRepository
      jwt        *helper.JWTManager
      refreshTTL time.Duration
  }
  func NewAuthService(
      users repository.UserRepository,
      tokens repository.TokenRepository,
      jwtManager *helper.JWTManager,
      refreshTTL time.Duration,
  ) *AuthService {
      return &AuthService{
          users: users, tokens: tokens, jwt: jwtManager, refreshTTL: refreshTTL,
      }
  }
  func (s *AuthService) Register(c *fiber.Ctx) error {
      ctx, cancel := helper.RequestContext(c)
      defer cancel()
      var req model.RegisterRequest
      if err := c.BodyParser(&req); err != nil {
          return helper.Fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
      }
      req.Username = strings.TrimSpace(req.Username)
      req.Email = strings.TrimSpace(req.Email)
      if errs := ValidateRegister(req); len(errs) > 0 {
          return helper.FailValidation(c, errs)
      }
      // Password DI-HASH sebelum menyentuh database. Nilai aslinya tidak
      // pernah disimpan, tidak pernah di-log, dan tidak pernah dikirim balik.
      hashed, err := helper.HashPassword(req.Password)
      if err != nil {
```

Halaman 16 dari 27

---

```go
        return helper.Fail(c, fiber.StatusInternalServerError, "gagal memproses password")
    }

    // Role selalu ditentukan server, tidak pernah diambil dari request.
    created, err := s.users.Create(ctx, model.User{
        Username: req.Username,
        Email:    req.Email,
        Password: hashed,
        Role:     "user",
        IsActive: true,
    })
    if err != nil {
        if errors.Is(err, repository.ErrDuplicate) {
            return helper.Fail(c, fiber.StatusConflict, "username sudah dipakai")
        }
        return helper.Fail(c, fiber.StatusInternalServerError, "gagal mendaftarkan user")
    }

    return helper.Created(c, "pendaftaran berhasil", created,
        "/api/v1/users/"+strconv.Itoa(created.ID))
}

func (s *AuthService) Login(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    var req model.LoginRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.Fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
    }

    if errs := ValidateLogin(req); len(errs) > 0 {
        return helper.FailValidation(c, errs)
    }

    user, err := s.users.FindByUsername(ctx, strings.TrimSpace(req.Username))
    if err != nil {
        // Username tidak ditemukan. Tetap jalankan pemeriksaan palsu agar
        // waktu tanggapnya mirip dengan kasus password salah, lalu jawab
        // dengan pesan yang SAMA PERSIS. Membedakan keduanya sama saja
        // dengan memberi tahu penyerang username mana yang terdaftar.
        helper.VerifyDummyPassword(req.Password)
        return helper.Fail(c, fiber.StatusUnauthorized, "username atau password salah")
    }

    if !helper.VerifyPassword(user.Password, req.Password) {
        return helper.Fail(c, fiber.StatusUnauthorized, "username atau password salah")
    }

    if !user.IsActive {
        return helper.Fail(c, fiber.StatusForbidden, "akun dinonaktifkan")
    }

    pair, err := s.issueTokenPair(ctx, user)
    if err != nil {
        return helper.Fail(c, fiber.StatusInternalServerError, "gagal membuat token")
    }

    return helper.Success(c, fiber.StatusOK, "login berhasil", pair)
}
```

▸ **app/service/auth_service.go — bagian 2: refresh, logout, me**

```go
func (s *AuthService) Refresh(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    var req model.RefreshRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.Fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
    }
```

Halaman 17 dari 27

---

```go
    if strings.TrimSpace(req.RefreshToken) == "" {
        return helper.Fail(c, fiber.StatusBadRequest, "refresh_token wajib diisi")
    }

    hash := helper.SHA256Hex(req.RefreshToken)

    stored, err := s.tokens.FindActive(ctx, hash)
    if err != nil {
        return helper.Fail(c, fiber.StatusUnauthorized,
            "refresh token tidak valid atau sudah kedaluwarsa")
    }

    user, err := s.users.FindByID(ctx, stored.UserID)
    if err != nil || !user.IsActive {
        return helper.Fail(c, fiber.StatusUnauthorized, "akun tidak dapat dipakai")
    }

    // ROTASI: token lama langsung dicabut dan diganti yang baru.
    // Bila token lama sempat dicuri, ia hanya berguna sekali.
    if err := s.tokens.Revoke(ctx, hash); err != nil {
        return helper.Fail(c, fiber.StatusInternalServerError, "gagal memperbarui token")
    }

    pair, err := s.issueTokenPair(ctx, user)
    if err != nil {
        return helper.Fail(c, fiber.StatusInternalServerError, "gagal membuat token")
    }

    return helper.Success(c, fiber.StatusOK, "token berhasil diperbarui", pair)
}

func (s *AuthService) Logout(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    var req model.RefreshRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.Fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
    }

    if strings.TrimSpace(req.RefreshToken) != "" {
        // Kegagalan mencabut tidak dilaporkan sebagai error ke client:
        // dari sudut pandang pemakai, logout harus selalu berhasil.
        _ = s.tokens.Revoke(ctx, helper.SHA256Hex(req.RefreshToken))
    }

    return helper.Success(c, fiber.StatusOK, "logout berhasil", nil)
}

func (s *AuthService) Me(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    authUser, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Fail(c, fiber.StatusUnauthorized, "belum terautentikasi")
    }

    user, err := s.users.FindByID(ctx, authUser.UserID)
    if err != nil {
        return helper.Fail(c, fiber.StatusUnauthorized, "user tidak ditemukan")
    }

    return helper.Success(c, fiber.StatusOK, "profil berhasil diambil", user)
}

// issueTokenPair membuat access token dan refresh token sekaligus.
func (s *AuthService) issueTokenPair(
    ctx context.Context, user model.User,
) (model.TokenPair, error) {
    accessToken, err := s.jwt.GenerateAccess(user)
```

Halaman 18 dari 27

---

```go
    if err != nil {
        return model.TokenPair{}, err
    }

    refreshToken, err := helper.RandomToken(refreshTokenBytes)
    if err != nil {
        return model.TokenPair{}, err
    }

    // Yang disimpan hash-nya, bukan tokennya.
    err = s.tokens.Save(ctx, model.RefreshToken{
        UserID:    user.ID,
        TokenHash: helper.SHA256Hex(refreshToken),
        ExpiresAt: time.Now().Add(s.refreshTTL),
    })
    if err != nil {
        return model.TokenPair{}, err
    }

    return model.TokenPair{
        AccessToken:  accessToken,
        RefreshToken: refreshToken,
        TokenType:    "Bearer",
        ExpiresIn:    int(s.jwt.AccessTTL().Seconds()),
    }, nil
}
```

**LANGKAH 7 — middleware: Penjaga Pintu dan Rate Limiter**

▸ **middleware/auth.go**

```go
package middleware

import (
    "errors"
    "strings"
    "time"

    "github.com/gofiber/fiber/v2"
    "github.com/gofiber/fiber/v2/middleware/limiter"

    "latihan-fiber/helper"
)

// RequireAuth memeriksa access token pada header Authorization.
// Bila tokennya sah, identitas pemakai disimpan di Locals agar dapat
// dibaca service tanpa memeriksa ulang.
func RequireAuth(jwtManager *helper.JWTManager) fiber.Handler {
    return func(c *fiber.Ctx) error {
        token, err := bearerToken(c)
        if err != nil {
            // WWW-Authenticate adalah header baku yang menyertai 401.
            c.Set("WWW-Authenticate", `Bearer realm="api"`)
            return helper.Fail(c, fiber.StatusUnauthorized,
                "header Authorization tidak ada atau salah bentuk")
        }

        authUser, err := jwtManager.Parse(token)
        if err != nil {
            c.Set("WWW-Authenticate", `Bearer realm="api"`)

            // Membedakan "kedaluwarsa" dari "tidak valid" aman dilakukan:
            // client memang perlu tahu kapan harus memanggil /auth/refresh.
            if errors.Is(err, helper.ErrExpiredToken) {
                return helper.Fail(c, fiber.StatusUnauthorized, "access token kedaluwarsa")
            }
            return helper.Fail(c, fiber.StatusUnauthorized, "access token tidak valid")
        }
```

Halaman 19 dari 27

---

```javascript
        c.Locals(helper.LocalsAuthUser, authUser)
        return c.Next()
    }
}

func bearerToken(c *fiber.Ctx) (string, error) {
    header := c.Get(fiber.HeaderAuthorization)
    if header == "" {
        return "", errors.New("header kosong")
    }

    parts := strings.SplitN(header, " ", 2)
    if len(parts) != 2 || !strings.EqualFold(part,
        return "", errors.New("format bukan Bearer"))
    }

    token := strings.TrimSpace(parts[1])
    if token == "" {
        return "", errors.New("token kosong")
    }

    return token, nil
}

// LoginRateLimiter membatasi jumlah percobaan lal
// Tanpa pembatasan ini, penyerang dapat mencoba
// (serangan brute force) tanpa hambatan apa pun
func LoginRateLimiter() fiber.Handler {
    return limiter.New(limiter.Config{
        Max:         5,
        Expiration: 1 * time.Minute,
        KeyGenerator: func(c *fiber.Ctx) string {
            return c.IP()
        },
        LimitReached: func(c *fiber.Ctx) error {
            c.Set("Retry-After", "60")
            return helper.Fail(c, fiber.StatusTo
                "terlalu banyak percobaan login,
        },
    })
}
```

```json
[s[0], "Bearer"] {
  "id": ""
}

gin dari satu alamat IP.
ribuan password per menit

ManyRequests,
coba lagi dalam satu menit'
```

Perketat pula CORS, karena API sekarang membawa token:

▶ middleware/middleware.go - perubahan

```javascript
func Register(app *fiber.App, logger *slog.Log)
    app.Use(requestid.New())
    app.Use(recover.New())
    app.Use(helmet.New())
    app.Use(corsPolicy(allowedOrigins)) // BE
    app.Use(RequestLogger(logger))
}

// corsPolicy membatasi origin yang boleh mem-
// cors.New() tanpa konfigurasi mengizinkan S
// latihan pertemuan 2, tetapi tidak untuk AP
func corsPolicy(allowedOrigins string) fiber.
    if strings.TrimSpace(allowedOrigins) == ""
        allowedOrigins = "http://localhost:51"
    }

return cors.New(cors.Config{
    AllowOrigins: allowedOrigins,
    AllowMethods: "GET,POST,PUT,PATCH,DEL",
    AllowHeaders: "Origin,Content-Type,Ac
})
}
logger, allowedOrigins string) {

JUBAH: tidak lagi cors.New()

aggil API.
MUA origin – cukup untuk
yang memakai token.
handler {
{
}
"
}

TE,OPTIONS",
cept,Authorization",
```

Halaman 20 dari 27

---

```
LANGKAH 8 route, main, dan Pengujian
```

Jumlah service bertambah, sehingga daftar parameter route.Register mulai panjang. Kumpulkan menjadi satu struct agar penambahan berikutnya tidak mengubah tanda tangan function.

```
route/route.go
```

```javascript
type Dependencies struct {
    Pool          *pgxpool.Pool
    JWT           *helper.JWTManager
    UserService  *service.UserService
    AuthService  *service.AuthService
}

func Register(app *fiber.App, deps Dependencies) {
    api := app.Group("/api/v1")

    // --- publik ---
    api.Get("/health", healthCheck(deps.Pool))

    // --- autentikasi ---
    auth := api.Group("/auth", middleware.RequireJSON)
    auth.Post("/register", deps.AuthService.Register)
    auth.Post("/login", middleware.LoginRateLimiter(), deps.AuthService.Login)
    auth.Post("/refresh", deps.AuthService.Refresh)
    auth.Post("/logout", deps.AuthService.Logout)
    auth.Get("/me", middleware.RequireAuth(deps.JWT), deps.AuthService.Me)

    // --- wajib membawa access token ---
    users := api.Group("/users",
        middleware.RequireJSON, middleware.RequireAuth(deps.JWT))
    users.Get("/", deps.UserService.List)
    users.Get("/:id", deps.UserService.Get)
    users.Post("/", deps.UserService.Create)
    users.Put("/:id", deps.UserService.Replace)
    users.Patch("/:id", deps.UserService.Patch)
    users.Delete("/:id", deps.UserService.Delete)
}
```

Pembagian di atas dapat dibaca sekilas: endpoint mana yang publik, mana yang untuk masuk, dan mana yang terkunci. Bila kelak seseorang bertanya "endpoint apa saja yang bisa diakses tanpa login", jawabannya cukup ditunjukkan dari file ini.

```
main.go - bagian yang berubah
```

```javascript
const minSecretLength = 32

func main() {
    config.LoadEnv()
    logger := config.NewLogger()

    // Rahasia diperiksa SEBELUM server menyala
    // daripada berjalan dengan token yang mu
    jwtSecret := config.GetEnv("JWT_SECRET",
    if len(jwtSecret) < minSecretLength {
        logger.Error("JWT_SECRET tidak diisi
            slog.Int("minimal_karakter", minS
            os.Exit(1)
    }

    pool, err := database.NewPool(context.Bad
    if err != nil {
        logger.Error("gagal terhubung ke data
            os.Exit(1)
    }
    defer pool.Close()

    jwtManager := helper.NewJWTManager(
```

```
a. Lebih baik gagal seketika
ah dipalsukan.
("")

tau terlalu pendek",
(cretLength))

ground()

case", slog.String("error", err.Error()))
```

Halaman 21 dari 27

---

```java
    jwtSecret,
    config.GetEnv("JWT_ISSUER", "praktikum-ba-
time.Duration(config.GetEnvInt("JWT_ACCES
)

userRepository := repository.NewUserRepositor
tokenRepository := repository.NewTokenReposit

userService := service.NewUserService(userRepo
authService := service.NewAuthService(
    userRepository, tokenRepository, jwtManag
time.Duration(config.GetEnvInt("JWT_REFRE
)

app := config.NewApp(logger, route.Dependenci
Pool:          pool,
JWT:           jwtManager,
UserService: userService,
AuthService: authService,
})

// ... sisanya sama seperti pertemuan 4
}
```

```json
{
  "end"),
  "TTL_MINUTES", 15))*time.Minute,

  (pool)
  try(pool)

  territory)

  ,
  "TTL_DAYS", 7))*24*time.Hour,

}
```

Tambahkan pula batas ukuran body pada konfigurasi Fiber:

```
- config/app.go - perubahan
```

```javascript
app := fiber.New(fiber.Config{
  AppName:        GetEnv("APP_NAM
  ErrorHandler:   newErrorHandler

  // Membatasi ukuran body menc
  // memori server (denial of s
  BodyLimit: 1 * 1024 * 1024, /

})
middleware.Register(app, logger,
```

```
", "Praktikum Backend Lanjut"),
(logger),

agah satu request besar menghabiskan
service yang paling murah dilakukan).
1 MB

setEnv("ALLOWED_ORIGINS", "")
```

## Menjalankan dan menguji

```shell
go mod tidy
go run .

B=http://localhost:3000/api/v1
J="Content-Type: application/json"

# 1. Daftar
curl -i -X POST $B/auth/register -H "$J" \
-d '{"username":"sari","email":"sari@example.com"}

# 2. Password lemah ditolak
curl -X POST $B/auth/register -H "$J" \
-d '{"username":"budi","email":"budi@example.com"}

# 3. Lihat isi database – password sudah ben
psql -U postgres -d praktikum_backend -c "S"

# 4. Akses tanpa token
curl -i $B/users

# 5. Login salah, lalu login dengan usernam
curl -X POST $B/auth/login -H "$J" -d '{"username":"sari"}'
curl -X POST $B/auth/login -H "$J" -d '{"username":"rahasi"}'

# 6. Login benar
curl -X POST $B/auth/login -H "$J" \
-d '{"username":"sari","password":"rahasi"}'
```

````sql
```json
file.com","password":"rahasia123}'
```

```json
file.com","password":"password1}'
```

upa hash
SELECT username, left(password,7) FROM users;"

yang tidak ada
urname":"sari","password":"salahsekali9}'
urname":"tidakada","password":"salahsekali9}'

123}'```
````

Halaman 22 dari 27

---

```shell
# 7. Pakai access token (ganti <TOKEN> dengan access_token dari langkah 6)
curl $B/auth/me   -H "Authorization: Bearer <TOKEN>"
curl $B/users     -H "Authorization: Bearer <TOKEN>"

# 8. Ubah satu huruf terakhir token, lalu coba lagi
curl -i $B/users  -H "Authorization: Bearer <TOKEN_YANG_DIUBAH>"

# 9. Refresh, lalu coba pakai refresh token lama sekali lagi
curl -X POST $B/auth/refresh -H "$J" -d '{"refresh_token":"<REFRESH>"}'
curl -X POST $B/auth/refresh -H "$J" -d '{"refresh_token":"<REFRESH>"}'

# 10. Brute force: enam kali login gagal berturut-turut
for i in 1 2 3 4 5 6; do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST $B/auth/login -H "$J" \
    -d '{"username":"sari","password":"salahsekali9"}'
done
```

#### Yang seharusnya Anda dapatkan

<table><thead><tr><th>No</th><th>Status</th><th>Yang perlu diperhatikan</th></tr></thead><tbody><tr><td>1</td><td>201</td><td>Response memuat data user, tetapi TIDAK memuat password</td></tr><tr><td>2</td><td>422</td><td>Ditolak sebagai "password terlalu umum"</td></tr><tr><td>3</td><td>—</td><td>Column password diawali $2a$12$ — itulah penanda bcrypt cost 12</td></tr><tr><td>4</td><td>401</td><td>Disertai header WWW-Authenticate: Bearer realm="api"</td></tr><tr><td>5</td><td>401</td><td>Kedua percobaan menghasilkan pesan yang SAMA PERSIS</td></tr><tr><td>6</td><td>200</td><td>Berisi access_token, refresh_token, token_type, dan expires_in 900</td></tr><tr><td>7</td><td>200</td><td>Endpoint yang tadinya 401 kini dapat diakses</td></tr><tr><td>8</td><td>401</td><td>"access token tidak valid" — signature tidak lagi cocok</td></tr><tr><td>9</td><td>200 lalu 401</td><td>Rotasi bekerja: refresh token lama hanya berguna sekali</td></tr><tr><td>10</td><td>401 × 5 lalu 429</td><td>Percobaan keenam ditolak, disertai header Retry-After</td></tr></tbody></table>

#### Membuktikan bahwa JWT bukan enkripsi

Ambil bagian tengah access token Anda (di antara dua tanda titik), lalu decode:

echo '<bagian_tengah_token>' | base64 -d 2>/dev/null; echo

Isi payload langsung terbaca tanpa kunci apa pun. Sekarang Anda paham mengapa data rahasia tidak boleh 
diletakkan di sana.

#### Eksplorasi sendiri

**?**  Ubah JWT_ACCESS_TTL_MINUTES menjadi 1, tunggu lewat satu menit, lalu pakai token lama. Pesan apa 
yang muncul, dan mengapa pesannya dibedakan dari "tidak valid"?

**?**  Jalankan server dengan JWT_SECRET yang berbeda, lalu pakai token yang diterbitkan sebelumnya. Apa 
yang terjadi, dan mengapa?

**?**  Coba kirim token yang header-nya diganti menjadi {"alg":"none"} dan tanpa signature. Cari tahu apa itu 
algorithm confusion, lalu tunjukkan baris kode mana yang menolaknya.

Halaman 23 dari 27

---

**?**  Bandingkan waktu tanggap login dengan username yang ada dan username yang tidak ada, memakai curl -
w "%{time_total}". Apakah selisihnya cukup kecil?
**?**  Kosongkan JWT_SECRET lalu jalankan aplikasi. Menurut Anda, mengapa gagal seketika lebih baik daripada 
memakai nilai bawaan?

---

## C. Tugas Mandiri

Tambahkan authentication ke API mahasiswa (students) milik Anda. Seluruh endpoint students harus 
tertutup bagi pemakai yang belum login.

### 1. Migration dan Hashing Password

• Buat migration yang menambahkan column role pada table users dan membuat table refresh_tokens

• Kosongkan data lama, lalu jelaskan di laporan mengapa password lama tidak dapat diselamatkan

• Simpan password memakai bcrypt dengan cost minimal 10; sebutkan cost yang Anda pilih dan 
alasannya

• Buktikan dengan screenshot isi table users bahwa password tersimpan sebagai hash

### 2. Register dan Login

| Metode | Endpoint | Perilaku wajib |
| --- | --- | --- |
| POST | /api/v1/auth/register | Validasi, hashing, role ditentukan server, 201 |
| POST | /api/v1/auth/login | Access token + refresh token, 401 bila gagal |
| POST | /api/v1/auth/refresh | Rotasi token, 401 bila token tidak aktif |
| POST | /api/v1/auth/logout | Mencabut refresh token |
| GET | /api/v1/auth/me | Profil pemakai yang sedang login |

• Aturan kekuatan password ditulis sebagai function murni di file terpisah, tanpa menyentuh fiber.Ctx

• Sertakan minimal tiga unit test untuk function tersebut beserta output go test

### 3. Melindungi Endpoint

• Buat middleware RequireAuth yang memeriksa access token dan menyimpan identitas ke Locals

• Seluruh endpoint students wajib membawa token; /health tetap publik

• Bedakan pesan untuk token kedaluwarsa dan token tidak valid, lalu jelaskan mengapa pembedaan itu 
aman dilakukan sedangkan pembedaan pada login tidak

### 4. Pengujian Keamanan

Buktikan dengan screenshot yang memperlihatkan status HTTP:

| Yang diuji | Hasil yang diharapkan |
| --- | --- |
| Akses endpoint students tanpa token | 401 disertai header WWW-Authenticate |
| Token yang diubah satu karakter | 401 |
| Token dengan header alg diganti menjadi none | 401 |
| Login dengan username yang tidak terdaftar | Pesan sama persis dengan kasus password salah |

Halaman 25 dari 27

---

| Yang diuji | Hasil yang diharapkan |
| --- | --- |
| Enam kali login gagal berturut-turut | 429 disertai header Retry-After |
| Mengirim "role":"admin" pada saat register | Role tetap "user" |
| Response register dan login | Tidak memuat field password |
| Memakai refresh token yang sudah dirotasi | 401 |

### 5. Analisis

Tuliskan di laporan, masing-masing paling banyak satu paragraf:

1. Bandingkan penyimpanan token pada localStorage dan pada cookie httpOnly. Mana yang akan Anda 
pilih untuk aplikasi ini, dan apa risiko yang Anda terima dengan pilihan itu?

2. Masa berlaku access token pada modul ini 15 menit. Apa yang berubah bila diperpanjang menjadi 24 
jam, dan apa yang berubah bila dipersingkat menjadi 1 menit?

3. Sebutkan satu kerentanan yang menurut Anda masih tersisa pada sistem Anda, beserta cara 
menutupnya. Menemukan kerentanan bernilai lebih tinggi daripada menyatakan sudah aman.

### Ketentuan Pengumpulan

1. Laporan dikumpulkan dalam bentuk PDF dengan nama file Tugas5_NIM.pdf

2. Laporan memuat skema table, potongan kode penting, screenshot pengujian, output go test, dan 
analisis pada bagian 5

3. Setiap screenshot pengujian harus memperlihatkan status HTTP-nya

4. Seluruh kode diunggah ke repository GitHub, dan tautannya dicantumkan pada halaman pertama 
laporan

5. File .env tidak boleh ter-commit. Sertakan .env.example, dan pastikan JWT_SECRET asli Anda tidak 
muncul di mana pun dalam laporan maupun repository

6. Buatlah commit yang bertahap. Satu commit berisi seluruh pekerjaan tidak diterima

7. Cantumkan pula sumber bantuan yang Anda gunakan, termasuk alat bantu AI, beserta bagian mana 
yang dibantu

### Catatan Penyusunan

Penyusunan modul ini dibantu oleh kecerdasan buatan (AI) pada tahap pengembangan ide, penyusunan 
kerangka pembahasan, dan perumusan penjelasan.

Seluruh materi kemudian dikurasi dan diverifikasi ulang oleh penyusun sebelum diedarkan: setiap contoh 
kode dikompilasi dan dijalankan, seluruh alur autentikasi diuji langsung terhadap PostgreSQL, dan setiap 
kerentanan yang disebutkan pada Bagian A dicoba serangannya untuk memastikan penutupnya benar-benar 
bekerja — termasuk percobaan token ber-alg "none" dan enam kali login gagal berturut-turut. Tanggung 
jawab atas isi modul sepenuhnya berada pada penyusun.

Praktik yang sama diharapkan dari Anda: AI boleh dipakai sebagai alat bantu, tetapi hasilnya wajib Anda 
periksa, Anda pahami, dan Anda pertanggungjawabkan sendiri. Pada materi keamanan, kebiasaan itu bukan sekadar soal kejujuran akademik — kode keamanan yang disalin tanpa dipahami adalah cara paling umum 
sebuah sistem menjadi rentan.

### Rujukan

• OWASP Top 10 dan OWASP API Security Top 10 — owasp.org

• OWASP Cheat Sheet Series, bagian Password Storage dan Authentication —
cheatsheetseries.owasp.org

• RFC 7519, JSON Web Token — rfc-editor.org/rfc/rfc7519

• RFC 6749, The OAuth 2.0 Authorization Framework — rfc-editor.org/rfc/rfc6749

• Dokumentasi golang-jwt — pkg.go.dev/github.com/golang-jwt/jwt/v5

• Dokumentasi bcrypt untuk Go — pkg.go.dev/golang.org/x/crypto/bcrypt

• Dokumentasi Fiber v2 — docs.gofiber.io