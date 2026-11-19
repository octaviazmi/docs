**PROGRAM STUDI D4 TEKNIK INFORMATIKA — FAKULTAS VOKASI**
**UNIVERSITAS AIRLANGGA**

# MODUL PRAKTIKUM PERTEMUAN 2

# REST API & HTTP Deep Dive

# Praktikum Pemrograman Backend Lanjut

| Komponen | Keterangan |
| --- | --- |
| Alokasi waktu | 100 menit sesi laboratorium + 100 menit kerja mandiri |
| Luaran | REST API dengan metode, status, header, dan query string yang dipakai secara tepat |
| Bentuk tugas | PDF laporan + repositori GitHub |

### Tujuan Pembelajaran

Setelah mengikuti praktikum ini, mahasiswa diharapkan mampu:

1. Membaca dan menjelaskan isi request dan response HTTP secara mentah

2. Memilih metode HTTP yang tepat berdasarkan sifat safe dan idempotent

3. Membedakan PUT dan PATCH serta menerapkan keduanya secara benar

4. Memilih status HTTP yang sesuai dengan situasi, bukan sekadar 200 dan 500

5. Merancang URL sumber daya dan query string untuk penyaringan, pengurutan, pencarian, dan paginasi

6. Membangun REST API lengkap dengan Fiber, dari daftar sampai penghapusan data

---

## A. Landasan Teori

**Bagian ini sebaiknya dibaca sebelum sesi laboratorium dimulai.** Waktu di lab akan habis untuk menulis 
kode; penjelasan mengapa kode itu ditulis begitu ada di sini.

### 1. Dari Hello World Menuju REST API

Pada pertemuan 1 proyek latihan-fiber Anda berhenti di satu endpoint yang membalas Hello, World!. 
Pertemuan ini melanjutkan proyek yang sama sampai menjadi REST API utuh: menampilkan daftar, 
mengambil satu data, menambah, mengubah, dan menghapus.

Namun membuat API yang berfungsi sebenarnya tidak sulit. Yang membedakan API buatan pemula dan API 
yang layak dipakai orang lain hampir seluruhnya terletak pada hal-hal di sekitarnya: metode yang tepat, 
status yang jujur, header yang informatif, dan bentuk respons yang bisa diandalkan. Karena itu pertemuan 
ini bukan sekadar "membuat CRUD", melainkan membedah cara HTTP bekerja sambil membangunnya.

Data masih disimpan di memori. Setiap kali server dimatikan, seluruh data hilang. Masalah itu baru 
diselesaikan pada pertemuan 3.

### 2. Anatomi HTTP

HTTP sebenarnya hanya teks. Ketika Anda memanggil API, yang dikirim ke server berupa tulisan biasa, dan 
yang dikembalikan juga tulisan biasa. Semua framework, Fiber termasuk, hanyalah pembungkus di atas teks 
ini.

Berikut satu pertukaran nyata, ditangkap dengan curl -v:

> POST /api/v1/users HTTP/1.1          <-baris permintaan: metode, jalur, versi
> Host: localhost:3000                  <-mulai di sini: header permintaan
> User-Agent: curl/8.5.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 70
>                                        <-baris kosong: pemisah header dan body
{"username":"sari","email":"sari@example.com","password":"rahasia123"}
< HTTP/1.1 201 Created                   <-baris status: versi, kode, keterangan
< Date: Mon, 17 Aug 2026 09:29:05 GMT    <-mulai di sini: header respons
< Content-Type: application/json
< Content-Length: 173
< X-Request-Id: 1aae63cf-7575-47bb-a7b8-9d7af9278228
< Location: /api/v1/users/1
<                                        <-baris kosong
{"success":true,"message":"user berhasil dibuat","data":{ ... }}

Perhatikan bahwa body hanyalah bagian terakhir, dan sering bukan bagian terpenting. Status dan header 
sudah menyampaikan banyak hal sebelum body dibaca sama sekali.

#### Eksplorasi sendiri

**?**  Jalankan curl -v ke sebuah situs publik, misalnya https://go.dev. Header apa saja yang dikirim balik yang 
tidak muncul pada contoh di atas?

**?**  Apa gunanya header Content-Length, dan apa yang terjadi bila nilainya salah?

**?**  Cari tahu apa itu Transfer-Encoding: chunked dan kapan ia dipakai menggantikan Content-Length.

### 3. Metode HTTP: Safe dan Idempotent

Dua sifat ini menentukan metode mana yang tepat dipakai, dan keduanya jarang dijelaskan di tutorial.

Halaman 2 dari 20

---

• **Safe** berarti tidak mengubah apa pun di server. Aman diulang, aman di-cache, aman di-crawl mesin 
pencari.

• **Idempotent** berarti mengirim permintaan yang sama sekali atau seratus kali memberi hasil akhir yang 
sama. Penting sekali ketika jaringan buruk dan klien mengulang permintaan.

<table><thead><tr><th>Metode</th><th>Safe</th><th>Idempotent</th><th>Dipakai untuk</th></tr></thead><tbody><tr><td>GET</td><td>Ya</td><td>Ya</td><td>Mengambil data</td></tr><tr><td>HEAD</td><td>Ya</td><td>Ya</td><td>Sama seperti GET, tetapi hanya header tanpa body</td></tr><tr><td>OPTIONS</td><td>Ya</td><td>Ya</td><td>Menanyakan kemampuan endpoint</td></tr><tr><td>POST</td><td>Tidak</td><td>Tidak</td><td>Membuat sumber daya baru</td></tr><tr><td>PUT</td><td>Tidak</td><td>Ya</td><td>Mengganti seluruh isi sumber daya</td></tr><tr><td>PATCH</td><td>Tidak</td><td>Tidak selalu</td><td>Mengubah sebagian isi sumber daya</td></tr><tr><td>DELETE</td><td>Tidak</td><td>Ya</td><td>Menghapus sumber daya</td></tr></tbody></table>

#### Mengapa idempotensi penting secara praktis

Bayangkan aplikasi mobile mengirim POST untuk membuat pesanan, lalu koneksi putus sebelum responsnya 
sampai. Aplikasi tidak tahu apakah pesanannya berhasil. Bila ia mengulang, pelanggan bisa mendapat dua 
pesanan.

Kalau operasinya idempotent, mengulang tidak berbahaya. Karena POST tidak idempotent, sistem nyata 
menyiasatinya dengan idempotency key, sesuatu yang akan Anda temui lagi di pertemuan tentang transaksi.

### 4. PUT dan PATCH: Perbedaan yang Nyata

Anggap sumber daya sebagai formulir yang sudah terisi. PUT berarti membuang formulir lama dan 
menyerahkan formulir baru yang sudah lengkap. PATCH berarti mencoret satu baris pada formulir yang ada, 
sisanya dibiarkan.

Data awal:
{ "id": 1, "username": "sari", "email": "sari@mail.com", "is_active": true }
PUT /users/1  body: {"username":"sari_baru","email":"baru@mail.com","is_active":false}
Hasil: seluruh field diganti. Field yang TIDAK dikirim dianggap dikosongkan.
PATCH /users/1  body: {"is_active": false}
Hasil: hanya is_active yang berubah. username dan email tetap.

|  | PUT | PATCH |
| --- | --- | --- |
| Arti | Ganti seluruhnya | Ubah sebagian |
| Field wajib dikirim | Semua | Hanya yang ingin diubah |
| Tipe field di struct Go | Tipe biasa (string, bool) | Pointer (*string, *bool) |
| Idempotent | Ya | Tidak selalu |
| Bila field tidak dikirim | Dikosongkan | Dibiarkan apa adanya |

Halaman 3 dari 20

---

**Mengapa PATCH memerlukan pointer.** Bila field bertipe bool biasa, nilai false dan "tidak dikirim sama sekali" 
sama-sama terbaca sebagai false, sehingga server tidak bisa membedakannya. Dengan *bool, "tidak dikirim" 
menjadi nil dan "dikirim bernilai false" menjadi pointer ke false. Barulah keduanya dapat dibedakan. Inilah 
kegunaan pointer yang Anda pelajari di pertemuan 1, pada kasus yang sesungguhnya.

#### Eksplorasi sendiri

**?**  Cari tahu apa itu JSON Merge Patch dan JSON Patch (RFC 6902). Mana yang lebih mirip dengan cara PATCH 
pada modul ini bekerja?

**?**  Bagaimana cara mengosongkan sebuah field dengan PATCH, misalnya menghapus isi email? Apa yang 
membuatnya rumit?

**?**  Banyak tutorial memakai PUT untuk mengubah sebagian data. Menurut Anda mengapa kebiasaan itu 
begitu umum, dan apa akibatnya bagi pemakai API tersebut?

### 5. Status HTTP

Status adalah kalimat pertama yang diucapkan server. Klien, proxy, dan sistem pemantau membaca status 
sebelum menyentuh body. Karena itu status yang keliru membuat seluruh rantai di belakangnya ikut keliru.

| Kelompok | Arti umum |
| --- | --- |
| 2xx | Berhasil |
| 3xx | Perlu langkah tambahan, biasanya pengalihan |
| 4xx | Kesalahan ada di pihak klien |
| 5xx | Kesalahan ada di pihak server |

#### Yang sering dipakai pada REST API

<table><thead><tr><th>Status</th><th>Nama</th><th>Dipakai ketika</th></tr></thead><tbody><tr><td>200</td><td>OK</td><td>Permintaan berhasil dan ada isi yang dikirim</td></tr><tr><td>201</td><td>Created</td><td>Sumber daya baru berhasil dibuat. Sertakan header Location</td></tr><tr><td>204</td><td>No Content</td><td>Berhasil, tetapi memang tidak ada yang perlu dikirim. Umumnya DELETE</td></tr><tr><td>400</td><td>Bad Request</td><td>Permintaan salah bentuk, misalnya body bukan JSON yang sah</td></tr><tr><td>401</td><td>Unauthorized</td><td>Belum terautentikasi. Sebenarnya berarti "belum login"</td></tr><tr><td>403</td><td>Forbidden</td><td>Sudah dikenali, tetapi tidak berhak</td></tr><tr><td>404</td><td>Not Found</td><td>Sumber daya yang diminta tidak ada</td></tr><tr><td>405</td><td>Method Not Allowed</td><td>Jalurnya ada, tetapi metodenya tidak didukung</td></tr><tr><td>409</td><td>Conflict</td><td>Bertentangan dengan data yang ada, misalnya NIM ganda</td></tr><tr><td>415</td><td>Unsupported Media Type</td><td>Content-Type tidak didukung server</td></tr><tr><td>422</td><td>Unprocessable Entity</td><td>Bentuknya benar, tetapi isinya tidak lolos validasi</td></tr><tr><td>429</td><td>Too Many Requests</td><td>Klien mengirim terlalu banyak permintaan</td></tr></tbody></table>

Halaman 4 dari 20

---

| Status | Nama | Dipakai ketika |
| --- | --- | --- |
| 500 | Internal Server Error | Server gagal, dan bukan salah klien |

#### Tiga kesalahan yang paling sering terjadi

1. Menjawab 200 untuk segala hal dan menaruh keterangan gagal di dalam body. Akibatnya setiap klien wajib 
membaca body hanya untuk tahu berhasil atau tidak, dan sistem pemantau menganggap layanan sehat 
padahal semua permintaan gagal.

2. Menjawab 500 untuk kesalahan masukan pengguna. Status 5xx berarti "kami yang rusak", dan biasanya 
memicu peringatan kepada tim yang berjaga. Salah ketik dari pengguna tidak layak membangunkan siapa pun 
tengah malam.

3. Memakai 401 dan 403 secara terbalik. 401 berarti belum login; 403 berarti sudah login tetapi tidak berhak.

**Catatan tentang 400 dan 422.** Keduanya sama-sama menyalahkan klien. Bedanya: 400 dipakai ketika 
permintaannya tidak bisa dipahami sama sekali, misalnya JSON yang rusak, sedangkan 422 dipakai ketika 
permintaannya dipahami tetapi isinya tidak masuk akal, misalnya umur bernilai negatif. Sebagian tim memilih 
memakai 400 untuk keduanya; yang penting konsisten dan didokumentasikan.

### 6. Header yang Perlu Dikenal

| Header | Arah | Kegunaan |
| --- | --- | --- |
| Content-Type | Keduanya | Menyatakan format isi body, misalnya application/json |
| Accept | Permintaan | Format yang diinginkan klien sebagai balasan |
| Content-Length | Keduanya | Ukuran body dalam byte |
| Authorization | Permintaan | Membawa kredensial, misalnya Bearer . Dibahas di pertemuan 5 |
| Location | Respons | Alamat sumber daya yang baru dibuat, menemani status 201 |
| X-Request-Id | Respons | Penanda unik satu permintaan, sangat membantu saat menelusuri log |
| Cache-Control | Respons | Boleh atau tidaknya respons disimpan sementara oleh klien |
| Retry-After | Respons | Menemani 429 atau 503: kapan klien boleh mencoba lagi |

#### Eksplorasi sendiri

**?**  Apa fungsi header Accept, dan apa yang seharusnya dilakukan server bila klien meminta format yang tidak 
didukung?

**?**  Cari tahu apa itu preflight request pada CORS. Metode apa yang dipakai, dan header apa yang diperiksa 
browser?

**?**  Mengapa header khusus buatan sendiri lazim diawali X-, dan mengapa kebiasaan itu kini tidak lagi 
dianjurkan?

### 7. Merancang URL Sumber Daya

Aturan dasarnya satu kalimat: URL menyebut benda, metode HTTP menyebut perbuatan. Begitu ada kata 
kerja di dalam URL, biasanya ada metode yang salah dipilih.

---

| Kurang tepat | Lebih tepat |
| --- | --- |
| GET /getAllUsers | GET /users |
| POST /createUser | POST /users |
| POST /deleteUser/5 | DELETE /users/5 |
| GET /user/5/getPosts | GET /users/5/posts |
| GET /users?action=activate&amp;id=5 | PATCH /users/5 dengan body {"is_active": true} |

#### Kebiasaan yang layak diikuti

• Gunakan bentuk jamak untuk kumpulan: /users, bukan /user

• Susun hierarki bila memang ada kepemilikan: /users/5/posts/12

• Jangan menyusun hierarki lebih dari dua tingkat; setelah itu gunakan query string

• Cantumkan versi di awal jalur: /api/v1/users

• Gunakan huruf kecil dan tanda hubung bila perlu: /order-items, bukan /orderItems

**Path parameter atau query parameter?** Path dipakai untuk menunjuk satu benda tertentu (/users/5). Query 
dipakai untuk mengubah cara kumpulan benda ditampilkan (/users?page=2&sort=username). Ujilah dengan 
pertanyaan sederhana: bila bagian ini dihapus, apakah masih menunjuk sesuatu yang ada? Bila ya, itu query.

### 8. Query String: Menyaring, Mengurutkan, Mencari, dan Memenggal

Endpoint daftar tanpa paginasi adalah bom waktu. Selama data masih puluhan baris tidak terasa; ketika 
mencapai ratusan ribu, satu permintaan bisa menjatuhkan server.

```
GET /api/v1/users?page=2&limit=20&search=sari&sort=username&order=desc&is_active=true
```

| Parameter | Kegunaan | Nilai bawaan yang aman |
| --- | --- | --- |
| page | Halaman keberapa | 1 |
| limit | Berapa baris per halaman | 10, dengan batas atas 100 |
| search | Kata kunci pencarian | kosong |
| sort | Field pengurutan | id |
| order | Arah pengurutan | asc |
| filter (mis. is_active) | Penyaringan berdasarkan nilai field | tidak menyaring |

#### Dua hal yang wajib ada pada endpoint daftar

Pertama, batas atas untuk limit. Tanpa itu, siapa pun bisa mengirim ?limit=99999999 dan membuat server 
kehabisan memori. Ini bukan skenario hipotetis.

Kedua, daftar putih untuk parameter sort. Menerima nama field apa pun dari klien lalu menempelkannya ke 
query basis data adalah salah satu jalan paling mudah menuju SQL injection. Hari ini data Anda masih di 
memori sehingga belum berbahaya, tetapi kebiasaannya dibentuk sekarang, sebelum PostgreSQL masuk pada 
pertemuan 3.

Halaman 6 dari 20

---

Respons berbentuk daftar sebaiknya menyertakan informasi paginasi, agar klien dapat menggambar navigasi 
halaman tanpa menebak:

```
{
  "success": true,
  "message": "daftar user berhasil diambil",
  "data": [ ... ],
  "meta": { "page": 2, "limit": 20, "total": 137, "total_pages": 7 }
}
```

### 9. Bentuk Respons yang Konsisten

Satu bentuk respons untuk seluruh endpoint membuat klien tidak perlu menebak. Bentuk mana yang dipilih 
tidak terlalu penting; yang penting sama di semua tempat dan tertulis dalam dokumentasi.

```
// Berhasil
{ "success": true, "message": "...", "data": { ... } }

// Berhasil, berupa daftar
{ "success": true, "message": "...", "data": [ ... ], "meta": { ... } }

// Gagal biasa
{ "success": false, "message": "user tidak ditemukan" }

// Gagal validasi — sebutkan field mana yang bermasalah
{
  "success": false,
  "message": "validasi gagal",
  "errors": { "email": "format email tidak valid", "password": "minimal 8 karakter" }
}
```

Pesan kesalahan validasi yang menyebut field secara spesifik membuat aplikasi klien dapat menandai kolom 
yang salah pada formulir. Pesan "data tidak valid" tanpa keterangan memaksa pengguna menebak, dan itu 
terasa pada jumlah pengguna yang menyerah di tengah pengisian.

Halaman 7 dari 20

---

## B. Langkah Panduan

Buka kembali proyek latihan-fiber dari pertemuan 1. Sejauh ini isinya baru satu berkas main.go yang 
membalas Hello, World!. Proyek itulah yang akan tumbuh menjadi REST API pada pertemuan ini.

#### LANGKAH 1 — Mengintip HTTP Mentah

Jalankan dulu proyek pertemuan 1 Anda, lalu amati apa yang sebenarnya lalu-lalang:

go run main.go
# di terminal lain
curl -v http://localhost:3000

Tanda > adalah yang dikirim, tanda < adalah yang diterima. Opsi -v menampilkan keduanya, sedangkan -i
hanya menampilkan header respons. Catat status dan header yang Anda lihat sekarang, lalu bandingkan lagi 
setelah seluruh langkah selesai.

#### LANGKAH 2 — Menyiapkan Struktur Berkas dan Model

Menaruh seluruh kode di satu berkas akan cepat menjadi menyiksa. Di Go, satu paket boleh terdiri atas 
banyak berkas dalam satu folder, dan berkas-berkas itu saling melihat tanpa perlu import apa pun.

latihan-fiber/
├── go.mod
├── main.go       konfigurasi aplikasi, middleware, dan route
├── model.go      struct entitas, request, dan respons
├── helper.go     amplop respons dan pembacaan query string
└── handler.go    fungsi penangan tiap endpoint

Keempat berkas tetap diawali package main. Yang berubah hanyalah letak kode; pemisahan tanggung jawab 
yang sesungguhnya baru dimulai pada pertemuan 3.

▸ **model.go**

```go
package main

import "time"

type User struct {
    ID        int       `json:"id"`
    Username  string    `json:"username"`
    Email     string    `json:"email"`
    Password  string    `json:"-"`
    IsActive  bool      `json:"is_active"`
    CreatedAt time.Time `json:"created_at"`
}

// POST — semua field wajib
type CreateUserRequest struct {
    Username string `json:"username"`
    Email    string `json:"email"`
    Password string `json:"password"`
}

// PUT — ganti seluruh isi, jadi field bertipe biasa dan semuanya wajib
type ReplaceUserRequest struct {
    Username string `json:"username"`
```

Halaman 8 dari 20

---

```go
    Email    string `json:"email"`
    IsActive bool   `json:"is_active"`
}

// PATCH — ubah sebagian, jadi field bertipe pointer supaya bisa dibedakan
// antara "tidak dikirim" (nil) dan "dikirim bernilai kosong"
type PatchUserRequest struct {
    Username *string `json:"username,omitempty"`
    Email    *string `json:"email,omitempty"`
    IsActive *bool   `json:"is_active,omitempty"`
}

// Amplop baku untuk semua respons
type WebResponse struct {
    Success bool   `json:"success"`
    Message string `json:"message"`
    Data    any    `json:"data,omitempty"`
    Meta    *Meta  `json:"meta,omitempty"`
    Errors  any    `json:"errors,omitempty"`
}

type Meta struct {
    Page       int `json:"page"`
    Limit      int `json:"limit"`
    Total      int `json:"total"`
    TotalPages int `json:"total_pages"`
}

type ListQuery struct {
    Page     int
    Limit    int
    Search   string
    Sort     string
    Order    string
    IsActive *bool
}
```

#### Eksplorasi sendiri

**?**  Struct User punya tiga saudara: CreateUserRequest, ReplaceUserRequest, dan PatchUserRequest. 
Mengapa tidak dipakai satu struct saja untuk semuanya? Coba pikirkan apa yang terjadi bila klien mengirim 
{"id": 999} atau {"password": "x"} ke endpoint PATCH.

#### LANGKAH 3 — Helper: Status, Header, dan Query String

▸ **helper.go**

```go
package main

import (
    "strconv"
    "strings"

    "github.com/gofiber/fiber/v2"
)

func ok(c *fiber.Ctx, message string, data any) error {
    return c.Status(fiber.StatusOK).JSON(WebResponse{
        Success: true, Message: message, Data: data,
    })
}

func okList(c *fiber.Ctx, message string, data any, meta *Meta) error {
    return c.Status(fiber.StatusOK).JSON(WebResponse{
        Success: true, Message: message, Data: data, Meta: meta,
    })
```

Halaman 9 dari 20

---

```go
}

func created(c *fiber.Ctx, message string, data any, location string) error {
    c.Set("Location", location) // memberi tahu klien di mana sumber daya baru berada
    return c.Status(fiber.StatusCreated).JSON(WebResponse{
        Success: true, Message: message, Data: data,
    })
}

func noContent(c *fiber.Ctx) error {
    return c.SendStatus(fiber.StatusNoContent) // 204: berhasil, tanpa body
}

func fail(c *fiber.Ctx, status int, message string) error {
    return c.Status(status).JSON(WebResponse{Success: false, Message: message})
}

func failValidation(c *fiber.Ctx, errs map[string]string) error {
    return c.Status(fiber.StatusUnprocessableEntity).JSON(WebResponse{
        Success: false, Message: "validasi gagal", Errors: errs,
    })
}

// Daftar putih field yang boleh dipakai untuk mengurutkan.
var allowedSort = map[string]bool{
    "id": true, "username": true, "email": true, "created_at": true,
}

// parseListQuery membaca query string dan memberi nilai bawaan yang aman.
// Aturan pentingnya: masukan dari klien tidak pernah dipercaya begitu saja.
func parseListQuery(c *fiber.Ctx) ListQuery {
    q := ListQuery{
        Page:   c.QueryInt("page", 1),
        Limit:  c.QueryInt("limit", 10),
        Search: strings.TrimSpace(c.Query("search")),
        Sort:   c.Query("sort", "id"),
        Order:  strings.ToLower(c.Query("order", "asc")),
    }

    if q.Page < 1 {
        q.Page = 1
    }
    if q.Limit < 1 {
        q.Limit = 10
    }
    if q.Limit > 100 { // batas atas wajib ada
        q.Limit = 100
    }
    if !allowedSort[q.Sort] { // daftar putih, bukan daftar hitam
        q.Sort = "id"
    }
    if q.Order != "desc" {
        q.Order = "asc"
    }

    if raw := c.Query("is_active"); raw != "" {
        if v, err := strconv.ParseBool(raw); err == nil {
            q.IsActive = &v
        }
    }

    return q
}
```

#### LANGKAH 4 — Handler: Daftar, Ambil Satu, dan Tambah

▸ **handler.go — bagian 1: penyimpanan dan bantuan**
package main

Halaman 10 dari 20

---

```go
import (
    "sort"
    "strconv"
    "strings"
    "time"

    "github.com/gofiber/fiber/v2"
)

var users []User
var nextID = 1

func findUserIndex(id int) int {
    for i := range users {
        if users[i].ID == id {
            return i
        }
    }
    return -1
}

// cocokPencarian memeriksa apakah kata kunci muncul di username atau email.
func cocokPencarian(u User, kata string) bool {
    kata = strings.ToLower(kata)
    return strings.Contains(strings.ToLower(u.Username), kata) ||
        strings.Contains(strings.ToLower(u.Email), kata)
}

func paramID(c *fiber.Ctx) (int, bool) {
    id, err := strconv.Atoi(c.Params("id"))
    if err != nil || id < 1 {
        return 0, false
    }
    return id, true
}
```

▸ handler.go — bagian 2: daftar dengan saring, urut, dan penggal

```go
func listUsers(c *fiber.Ctx) error {
    q := parseListQuery(c)

    // 1) Saring
    hasil := []User{}
    for _, u := range users {
        if q.IsActive != nil && u.IsActive != *q.IsActive {
            continue
        }
        if q.Search != "" && !cocokPencarian(u, q.Search) {
            continue
        }
        hasil = append(hasil, u)
    }

    // 2) Urutkan
    sort.SliceStable(hasil, func(i, j int) bool {
        var lebihKecil bool
        switch q.Sort {
        case "username":
            lebihKecil = hasil[i].Username < hasil[j].Username
        case "email":
            lebihKecil = hasil[i].Email < hasil[j].Email
        case "created_at":
            lebihKecil = hasil[i].CreatedAt.Before(hasil[j].CreatedAt)
        default:
            lebihKecil = hasil[i].ID < hasil[j].ID
        }
        if q.Order == "desc" {
            return !lebihKecil
        }
        return lebihKecil
    })
```

Halaman 11 dari 20

---

```go
    // 3) Potong sesuai halaman
    total := len(hasil)
    totalPages := (total + q.Limit - 1) / q.Limit
    mulai := (q.Page - 1) * q.Limit
    if mulai > total {
        mulai = total
    }
    akhir := mulai + q.Limit
    if akhir > total {
        akhir = total
    }

    return okList(c, "daftar user berhasil diambil", hasil[mulai:akhir], &Meta{
        Page: q.Page, Limit: q.Limit, Total: total, TotalPages: totalPages,
    })
}

▸ handler.go — bagian 3: ambil satu dan tambah baru

  func getUser(c *fiber.Ctx) error {
      id, valid := paramID(c)
      if !valid {
          return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
      }

      i := findUserIndex(id)
      if i == -1 {
          return fail(c, fiber.StatusNotFound, "user tidak ditemukan")
      }

      return ok(c, "user ditemukan", users[i])
  }

  func createUser(c *fiber.Ctx) error {
      var req CreateUserRequest
      if err := c.BodyParser(&req); err != nil {
          return fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
      }

      errs := map[string]string{}
      req.Username = strings.TrimSpace(req.Username)
      req.Email = strings.TrimSpace(req.Email)

      if req.Username == "" {
          errs["username"] = "wajib diisi"
      }
      if !strings.Contains(req.Email, "@") {
          errs["email"] = "format email tidak valid"
      }
      if len(req.Password) < 8 {
          errs["password"] = "minimal 8 karakter"
      }
      for _, u := range users {
          if strings.EqualFold(u.Username, req.Username) {
              errs["username"] = "sudah dipakai"
          }
      }
      if len(errs) > 0 {
          return failValidation(c, errs)
      }

      baru := User{
          ID:        nextID,
          Username:  req.Username,
          Email:     req.Email,
          Password:  req.Password,
          IsActive:  true,
          CreatedAt: time.Now(),
      }
      users = append(users, baru)
      nextID++

      return created(c, "user berhasil dibuat", baru,
```

Halaman 12 dari 20

---

```
        "/api/v1/users/"+strconv.Itoa(baru.ID))
}
```

#### LANGKAH 5 — Handler: PUT, PATCH, dan DELETE

Bagian inilah inti pertemuan ini. Perhatikan bahwa perbedaan PUT dan PATCH bukan sekadar nama metode, 
melainkan perbedaan perilaku yang dapat dibuktikan.

```go
▸ handler.go — bagian 4

  // PUT mengganti SELURUH isi. Field yang tidak dikirim dianggap dikosongkan,
  // karena itu semuanya wajib ada.
  func replaceUser(c *fiber.Ctx) error {
      id, valid := paramID(c)
      if !valid {
          return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
      }

      i := findUserIndex(id)
      if i == -1 {
          return fail(c, fiber.StatusNotFound, "user tidak ditemukan")
      }

      var req ReplaceUserRequest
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

      users[i].Username = req.Username
      users[i].Email = req.Email
      users[i].IsActive = req.IsActive

      return ok(c, "user berhasil diganti seluruhnya", users[i])
  }

  // PATCH hanya mengubah field yang benar-benar dikirim.
  func patchUser(c *fiber.Ctx) error {
      id, valid := paramID(c)
      if !valid {
          return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
      }

      i := findUserIndex(id)
      if i == -1 {
          return fail(c, fiber.StatusNotFound, "user tidak ditemukan")
      }

      var req PatchUserRequest
      if err := c.BodyParser(&req); err != nil {
          return fail(c, fiber.StatusBadRequest, "body harus berupa JSON yang valid")
      }

      if req.Username == nil && req.Email == nil && req.IsActive == nil {
          return fail(c, fiber.StatusBadRequest, "tidak ada field yang diubah")
      }

      if req.Username != nil {
```

Halaman 13 dari 20

---

```go
        if strings.TrimSpace(*req.Username) == "" {
            return failValidation(c, map[string]string{"username": "tidak boleh kosong"})
        }
        users[i].Username = *req.Username
    }
    if req.Email != nil {
        if !strings.Contains(*req.Email, "@") {
            return failValidation(c, map[string]string{"email": "format email tidak valid"})
        }
        users[i].Email = *req.Email
    }
    if req.IsActive != nil {
        users[i].IsActive = *req.IsActive
    }

    return ok(c, "user berhasil diperbarui sebagian", users[i])
}

func deleteUser(c *fiber.Ctx) error {
    id, valid := paramID(c)
    if !valid {
        return fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }

    i := findUserIndex(id)
    if i == -1 {
        return fail(c, fiber.StatusNotFound, "user tidak ditemukan")
    }

    users = append(users[:i], users[i+1:]...)

    return noContent(c) // 204: berhasil, dan memang tidak ada yang perlu dikirim
}
```

#### LANGKAH 6 — Main: Middleware, Header, dan Route

Berkas main.go pertemuan 1 diganti seluruhnya. Endpoint Hello, World! tetap dipertahankan agar Anda bisa 
membandingkan respons yang polos dengan respons yang sudah rapi.

▸ **main.go**

```go
package main

import (
    "fmt"
    "log"
    "strings"
    "time"

    "github.com/gofiber/fiber/v2"
    "github.com/gofiber/fiber/v2/middleware/cors"
    "github.com/gofiber/fiber/v2/middleware/logger"
    "github.com/gofiber/fiber/v2/middleware/requestid"
)

var metodeBerbody = map[string]bool{
    fiber.MethodPost:  true,
    fiber.MethodPut:   true,
    fiber.MethodPatch: true,
}

// requireJSON menolak request berisi body yang Content-Type-nya bukan JSON.
// Status yang tepat untuk kasus ini adalah 415, bukan 400.
func requireJSON(c *fiber.Ctx) error {
    if metodeBerbody[c.Method()] {
        ct := c.Get("Content-Type")
        if !strings.HasPrefix(ct, fiber.MIMEApplicationJSON) {
            return fail(c, fiber.StatusUnsupportedMediaType,
```

Halaman 14 dari 20

---

```go
                "Content-Type harus application/json")
        }
    }
    return c.Next()
}

func main() {
    app := fiber.New(fiber.Config{
        AppName: "Praktikum Backend Lanjut - Pertemuan 2",
        ErrorHandler: func(c *fiber.Ctx, err error) error {
            status := fiber.StatusInternalServerError
            pesan := "terjadi kesalahan pada server"
            if e, ok := err.(*fiber.Error); ok {
                status = e.Code
                pesan = e.Message
            }
            return fail(c, status, pesan)
        },
    })

    // Middleware global — urutan pemasangan menentukan urutan eksekusi
    app.Use(requestid.New())
    app.Use(logger.New(logger.Config{
        Format: "[${time}] ${locals:requestid} ${method} ${path} ${status} ${latency}\n",
    }))
    app.Use(cors.New())

    app.Get("/", func(c *fiber.Ctx) error {
        return c.SendString("Hello, World!")
    })

    api := app.Group("/api/v1")

    api.Get("/health", func(c *fiber.Ctx) error {
        return ok(c, "server berjalan", fiber.Map{"timestamp": time.Now()})
    })

    // requireJSON dipasang khusus pada grup ini, bukan global
    u := api.Group("/users", requireJSON)
    u.Get("/", listUsers)
    u.Get("/:id", getUser)
    u.Post("/", createUser)
    u.Put("/:id", replaceUser)
    u.Patch("/:id", patchUser)
    u.Delete("/:id", deleteUser)

    // Endpoint yang tidak dikenal
    app.Use(func(c *fiber.Ctx) error {
        return fail(c, fiber.StatusNotFound, "endpoint tidak ditemukan")
    })

    fmt.Println("Server berjalan di http://localhost:3000")
    log.Fatal(app.Listen(":3000"))
}
```

**Middleware global atau per grup?**
requireJSON sengaja dipasang pada grup /users, bukan secara global. Bila dipasang global, endpoint yang kelak 
menerima unggahan berkas (Content-Type: multipart/form-data) akan ikut tertolak.
Kebiasaan yang baik: pasang secara global hanya yang benar-benar berlaku untuk semua, sisanya pasang di 
tempat yang membutuhkannya.

**Perhatikan perintah menjalankannya berubah.** Karena sekarang ada lebih dari satu berkas, go run main.go
tidak lagi cukup dan akan gagal dengan pesan undefined. Gunakan go run . agar seluruh berkas di folder 
ikut dikompilasi.

Halaman 15 dari 20

---

<table><tr><td>LANGKAH 7 — Menguji dan Mengamati</td></tr></table>

```shell
go run .

# 1. Buat user
curl -i -X POST localhost:3000/api/v1/users -H "Content-Type: application/json" \
  -d '{"username":"johndoe","email":"john@example.com","password":"rahasia123"}'

# Tambahkan dua user lagi dengan username berbeda, lalu:

# 2. Paginasi dan pengurutan
curl "localhost:3000/api/v1/users?page=1&limit=2&sort=username&order=desc"

# 3. Pencarian dan penyaringan
curl "localhost:3000/api/v1/users?search=an&is_active=true"

# 4. PUT — seluruh field wajib
curl -X PUT localhost:3000/api/v1/users/1 -H "Content-Type: application/json" \
  -d '{"username":"john_baru","email":"jb@example.com","is_active":false}'

# 5. PUT tanpa email
curl -X PUT localhost:3000/api/v1/users/1 -H "Content-Type: application/json" \
  -d '{"username":"john_baru"}'

# 6. PATCH — hanya sebagian
curl -X PATCH localhost:3000/api/v1/users/1 -H "Content-Type: application/json" \
  -d '{"is_active":true}'

# 7. Tanpa Content-Type
curl -i -X POST localhost:3000/api/v1/users -d '{"username":"x"}'

# 8. Hapus
curl -i -X DELETE localhost:3000/api/v1/users/2
```

#### Yang seharusnya Anda dapatkan

| No | Status | Yang perlu diperhatikan |
| --- | --- | --- |
| 1 | 201 | Ada header Location berisi /api/v1/users/1, dan header X-Request-Id |
| 2 | 200 | Ada bagian meta berisi page, limit, total, dan total_pages |
| 3 | 200 | Jumlah data ikut menyusut, dan meta.total mengikuti hasil penyaringan |
| 4 | 200 | Seluruh field berubah sesuai yang dikirim |
| 5 | 422 | Ditolak karena PUT mewajibkan seluruh field |
| 6 | 200 | Hanya is_active yang berubah; username dan email tetap |
| 7 | 415 | Ditolak sebelum body dibaca sama sekali |
| 8 | 204 | Tanpa body sama sekali — perhatikan tidak ada JSON yang dikembalikan |

#### Eksplorasi sendiri

**?**  Kirim ?limit=99999 dan ?sort=passwordadmin. Apa yang dilakukan server, dan bagian kode mana yang 
mencegahnya?

Halaman 16 dari 20

---

**?**  Coba metode yang tidak didaftarkan, misalnya HEAD atau OPTIONS ke /api/v1/users. Status apa yang 
dikembalikan Fiber, dan dari mana asalnya?

**?**  Ubah urutan pemasangan middleware: letakkan logger sebelum requestid. Apa yang terjadi pada keluaran 
lognya, dan mengapa?

**?**  Endpoint mana saja pada API Anda yang idempotent? Buktikan dengan menjalankan permintaan yang 
sama tiga kali dan membandingkan keadaan akhirnya.

---

## C. Tugas Mandiri

Pada tugas pertemuan 1 Anda sudah membuat struct Student beserta method-nya. Sekarang struct itu naik 
pangkat menjadi entitas sebuah REST API. Tugas dikerjakan sendiri; Anda boleh mencari referensi dari mana 
pun, tetapi harus mampu menjelaskan setiap baris kode yang Anda kumpulkan.

### 1. Entitas dan Struktur Berkas

• Buat proyek baru bernama api-students, atau lanjutkan pada folder terpisah dari latihan-fiber

• Pecah kode menjadi main.go, model.go, helper.go, dan handler.go

• Gunakan struct Student dari tugas pertemuan 1 (ID, Name, Grade, IsActive), lalu tambahkan field NIM 
sebagai penanda unik

• Buat struct request terpisah untuk POST, PUT, dan PATCH sebagaimana dicontohkan pada Langkah 2

• Terapkan amplop respons yang sama untuk seluruh endpoint, termasuk yang gagal

### 2. Endpoint dan Metode HTTP

| Metode | Endpoint | Perilaku wajib |
| --- | --- | --- |
| GET | /api/v1/students | Daftar, dengan paginasi |
| GET | /api/v1/students/:id | Satu mahasiswa, atau 404 |
| POST | /api/v1/students | 201 disertai header Location |
| PUT | /api/v1/students/:id | Mengganti seluruh isi; seluruh field wajib dikirim |
| PATCH | /api/v1/students/:id | Mengubah sebagian; hanya field yang dikirim |
| DELETE | /api/v1/students/:id | 204 tanpa body |

Sertakan bukti pengujian yang menunjukkan perbedaan nyata antara PUT dan PATCH pada data yang sama: 
satu tangkapan layar sebelum, satu sesudah PUT, dan satu sesudah PATCH.

### 3. Query String

Endpoint daftar harus mendukung, dengan nilai bawaan yang aman:

• page dan limit, dengan batas atas limit yang Anda tentukan sendiri dan Anda jelaskan alasannya

• search pada nama mahasiswa, tidak membedakan huruf besar dan kecil

• sort dan order, dengan daftar putih field yang boleh diurutkan

• minimal satu filter berdasarkan nilai field, misalnya is_active atau rentang grade

• bagian meta berisi page, limit, total, dan total_pages

### 4. Status dan Header

Terapkan minimal enam status berbeda secara tepat, dan buktikan masing-masing dengan tangkapan layar 
yang memperlihatkan kode statusnya.

---

| Status | Situasi yang harus Anda buat |
| --- | --- |
| 200 | Pengambilan atau perubahan berhasil |
| 201 | Penambahan berhasil, disertai header Location |
| 204 | Penghapusan berhasil |
| 400 | Body bukan JSON yang sah, atau id bukan angka |
| 404 | Data tidak ditemukan |
| 409 | Bertentangan dengan data yang ada, misalnya NIM ganda |
| 415 | Content-Type bukan application/json |
| 422 | Validasi isi gagal, dengan rincian per field |

### 5. Dokumen Kontrak API

Tuliskan kontrak API Anda dalam satu tabel di berkas README.md. Kolom minimal: metode, endpoint, 
parameter, contoh body permintaan, status yang mungkin dikembalikan, dan contoh respons.

Bagian ini yang membuat API Anda dapat dipakai orang lain tanpa membaca kode. Pada pertemuan 13 tabel 
ini akan digantikan Swagger UI, tetapi menulisnya manual sekali membuat Anda paham apa yang sebenarnya 
dihasilkan Swagger.

### Ketentuan Pengumpulan

1. Laporan dikumpulkan dalam bentuk PDF dengan nama berkas Tugas2_NIM.pdf

2. Laporan memuat tangkapan layar pengujian setiap endpoint, potongan kode penting, dan penjelasan 
singkat untuk setiap bagian

3. Setiap tangkapan layar pengujian harus memperlihatkan status HTTP-nya, bukan hanya isi body

4. Seluruh kode diunggah ke repositori GitHub, dan tautannya dicantumkan pada halaman pertama 
laporan

5. Buatlah commit yang bertahap. Satu commit berisi seluruh pekerjaan tidak diterima

6. Cantumkan pula sumber bantuan yang Anda gunakan, termasuk alat bantu AI, beserta bagian mana 
yang dibantu

### Rujukan

• MDN HTTP — developer.mozilla.org/en-US/docs/Web/HTTP

• Daftar status HTTP — developer.mozilla.org/en-US/docs/Web/HTTP/Status

• RFC 9110, HTTP Semantics — rfc-editor.org/rfc/rfc9110

• Dokumentasi Fiber v2 — docs.gofiber.io

#### DISCLAIMER

---

Materi ini disusun oleh pengajar dan dibantu oleh Artificial Intelligence (AI) dalam proses penyempurnaan 
bahasa, struktur, format, dan kelengkapan penyajian. Substansi, akurasi, dan kesesuaian materi telah ditinjau 
dan menjadi tanggung jawab pengajar.