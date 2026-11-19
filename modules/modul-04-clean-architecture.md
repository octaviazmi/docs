**PROGRAM STUDI D4 TEKNIK INFORMATIKA — FAKULTAS VOKASI**
**UNIVERSITAS AIRLANGGA**

# MODUL PRAKTIKUM PERTEMUAN 4

# Clean Architecture

# Praktikum Pemrograman Backend Lanjut

| Komponen | Keterangan |
| --- | --- |
| Alokasi waktu | 100 menit sesi laboratorium + 100 menit kerja mandiri |
| Luaran | API pertemuan 3 yang telah direstrukturisasi ke dalam struktur berlapis baku mata kuliah |
| Bentuk tugas | PDF laporan + repositori GitHub |

### Tujuan Pembelajaran

Setelah mengikuti praktikum ini, mahasiswa diharapkan mampu:

1. Menjelaskan empat layer Clean Architecture beserta isi dan tanggung jawab masing-masing

2. Menjelaskan Dependency Rule dan cara batas antar-layer diseberangi

3. Membandingkan Clean Architecture dengan Hexagonal, Onion, dan arsitektur berlapis biasa

4. Memetakan struktur folder mata kuliah ini ke empat layer tersebut, termasuk bagian yang 
disederhanakan

5. Merestrukturisasi aplikasi yang sudah ada ke dalam struktur berlapis tanpa mengubah perilakunya

6. Mengenali tanda-tanda kebocoran layer dan memperbaikinya

---

## A. Landasan Teori

**Bagian ini sebaiknya dibaca sebelum sesi laboratorium dimulai.** Waktu di lab akan habis untuk 
memindahkan kode; penjelasan mengapa kode itu dipindahkan ada di sini.

### 1. Mengapa Arsitektur Diperlukan

Sampai pertemuan 3, API Anda berjalan dengan baik. Kodenya sekitar enam ratus baris dan masih dapat 
dipahami dalam sekali baca. Pertanyaannya: mengapa harus dipindah-pindahkan?

Jawabannya bukan hari ini, melainkan pertemuan-pertemuan berikutnya. Pada pertemuan 5 dan 6 akan 
masuk autentikasi dan otorisasi. Pada pertemuan 10 database kedua. Pada pertemuan 11 pekerjaan latar 
belakang. Pada pertemuan 12 pengujian otomatis. Setiap tambahan itu menempel pada kode yang sudah 
ada, dan struktur yang keliru membuat setiap tambahan lebih mahal daripada yang sebelumnya.

Arsitektur perangkat lunak pada dasarnya adalah keputusan tentang apa yang boleh mengetahui apa. 
Keputusan itu tampak sepele ketika programnya kecil, dan menjadi penentu ketika programnya besar.

#### Ujian sederhana untuk menilai arsitektur

Robert C. Martin mengusulkan satu pertanyaan: ketika Anda membuka sebuah proyek, apa yang pertama kali 
terlihat? Bila yang terlihat adalah nama framework, berarti arsitekturnya bercerita tentang tools. Bila yang 
terlihat adalah nama-nama masalah yang diselesaikan — pengguna, pesanan, pembayaran — berarti 
arsitekturnya bercerita tentang sistemnya sendiri.

Struktur mata kuliah ini berada di tengah: masih ada nama teknis seperti middleware dan route, tetapi inti 
sistemnya sudah terkumpul di dalam app/.

### 2. Empat Layer Clean Architecture

Clean Architecture menggambarkan sistem sebagai lingkaran-lingkaran sepusat. Semakin ke dalam, semakin 
abstrak dan semakin jarang berubah. Semakin ke luar, semakin teknis dan semakin sering berganti.

4. Frameworks & Drivers
Fiber, PostgreSQL, pgx, file log, Docker

3. Interface Adapters
Controller, Presenter, Gateway

2. Use Cases
Application business rules

1. Entities
Core business rules

Arah dependency kode → ke dalam

#### Layer 1 — Entities (Enterprise Business Rules)

Layer paling dalam berisi hal-hal yang tetap benar tanpa memandang aplikasinya. Sebuah mahasiswa punya 
NIM dan nama; nilai tidak boleh negatif; peminjaman buku punya tanggal kembali. Aturan semacam ini akan 
tetap berlaku andaikata sistemnya berupa aplikasi web, aplikasi desktop, atau bahkan file Excel.

---

Entities tidak boleh mengetahui apa pun: tidak tahu ada database, tidak tahu ada HTTP, tidak tahu framework 
apa yang dipakai. Bila Anda menghapus seluruh kode lain, layer ini masih dapat dikompilasi.

• **Di dunia Go:** struct entitas beserta method yang hanya bergantung pada dirinya sendiri.

• **Di struktur mata kuliah ini:** app/model/

#### Layer 2 — Use Cases (Application Business Rules)

Layer ini berisi alur kerja yang khas untuk aplikasi Anda: "mendaftarkan mahasiswa baru", "meminjam buku", 
"membatalkan pesanan". Ia mengatur urutan langkah dan memutuskan kapan sesuatu boleh atau tidak 
boleh terjadi.

Use case tahu tentang entities, tetapi tidak tahu siapa yang memanggilnya. Baginya tidak ada bedanya 
apakah permintaan datang dari REST API, dari command line interface, atau dari pekerjaan terjadwal.

• **Di dunia Go:** struct berisi orkestrasi yang menerima interface repository, bukan koneksi database.

• **Di struktur mata kuliah ini:** sebagian isi app/service/ — bagian yang berupa aturan, bukan bagian yang 
menyentuh fiber.Ctx.

#### Layer 3 — Interface Adapters (Penerjemah)

Layer ini menerjemahkan bentuk data dari dunia luar menjadi bentuk yang dimengerti use case, dan 
sebaliknya. Isinya tiga jenis penerjemah:

| Jenis | Tugasnya | Contoh nyata |
| --- | --- | --- |
| Controller | Mengubah permintaan masuk menjadi panggilan ke use case | Membaca JSON dari body, mengubahnya menjadi struct |
| Presenter | Mengubah hasil use case menjadi bentuk yang dikirim keluar | Menyusun response envelope dan memilih status HTTP |
| Gateway | Menerjemahkan kebutuhan penyimpanan menjadi perintah teknis | Implementasi repository yang menulis SQL |

Perhatikan bahwa implementasi repository berada di layer ini, sedangkan interface repository berada di layer 
use case. Pemisahan itu bukan kebetulan; alasannya dibahas pada bagian 4.

• **Di struktur mata kuliah ini:** app/repository/ (gateway), helper/ (presenter), dan sebagian app/service/ 
(controller).

#### Layer 4 — Frameworks & Drivers (Tools)

Layer terluar berisi segala sesuatu yang bisa diganti tanpa mengubah makna sistem: framework web, mesin 
database, logging library, file system, tools kontainerisasi. Robert C. Martin menyebut layer ini sebagai 
"detail" — bukan karena tidak penting, melainkan karena keputusan mengenainya seharusnya dapat ditunda 
dan diubah.

• **Di struktur mata kuliah ini:** config/, database/, middleware/, route/, dan main.go

#### Ringkasan keempatnya

---

| Layer | Isi | Boleh mengetahui | Frekuensi berubah |
| --- | --- | --- | --- |
| 1. Entities | Core business rules | Tidak ada | Sangat jarang |
| 2. Use Cases | Alur kerja aplikasi | Entities | Jarang |
| 3. Interface Adapters | Penerjemah masuk dan keluar | Use Cases, Entities | Sedang |
| 4. Frameworks &amp; Drivers | Tools dan infrastruktur | Semua layer di dalamnya | Sering |

### 3. Dependency Rule

Satu aturan menopang seluruh gambar di atas, dan hanya satu: dependency antar-kode hanya boleh 
mengarah ke dalam. Layer yang lebih dalam tidak boleh menyebut nama apa pun dari layer yang lebih luar.

Artinya dalam praktik Go: package app/model tidak boleh mengimpor apa pun dari proyek Anda; package 
app/repository boleh mengimpor app/model tetapi tidak boleh mengimpor route; dan tidak ada satu pun 
package di dalam app/ yang boleh mengimpor config.

<table><tr><td colspan="2">Jalur utama sebuah permintaan:</td></tr><tr><td colspan="2">route → service → repository → model</td></tr><tr><td colspan="2">Penunjang:</td></tr><tr><td colspan="2">middleware → helper → model</td></tr><tr><td colspan="2">config → route, middleware, service, helper</td></tr><tr><td colspan="2">database → config</td></tr><tr><td colspan="2">main.go → config, database, repository, service</td></tr><tr><td colspan="2">Tidak ada satu pun panah yang mengarah balik ke luar.</td></tr></table>

**Daftar lengkap: package mana boleh mengimpor package mana**

| Package | Boleh mengimpor dari proyek sendiri |
| --- | --- |
| app/model | (tidak ada) |
| app/repository | app/model |
| app/service | app/model, app/repository, helper |
| helper | app/model |
| middleware | helper |
| route | app/service, middleware, helper |
| config | app/service, route, middleware, helper |
| database | config |
| main.go | config, database, app/repository, app/service |

Go menegakkan sebagian aturan ini secara otomatis: dua package yang saling mengimpor akan ditolak 
kompilator dengan pesan import cycle not allowed. Karena itu, pelanggaran arsitektur pada Go sering 
ketahuan lebih awal dibanding bahasa lain. Namun kompilator hanya melarang lingkaran; ia tidak melarang panah yang mengarah ke arah yang salah selama tidak membentuk lingkaran. Bagian itu tetap tanggung 
jawab Anda.

### 4. Menyeberangi Batas Layer

Ada satu kejanggalan yang perlu diselesaikan. Use case perlu menyimpan data, sedangkan yang tahu cara 
menyimpan adalah layer di luarnya. Bukankah itu berarti layer dalam bergantung pada layer luar?

Jawabannya adalah dependency inversion (dependency inversion). Layer dalam mendefinisikan interface 
sesuai kebutuhannya sendiri, lalu layer luar yang menyesuaikan diri dengan interface tersebut.

Arah aliran kendali (siapa memanggil siapa):
service  ──────────────────►  repository PostgreSQL
Arah dependency kode (siapa menyebut nama siapa):
service  ──►  UserRepository (interface)  ◄──  repository PostgreSQL
Keduanya berlawanan. Itulah inti dependency inversion.

Pada kode Anda, interface UserRepository dideklarasikan di package repository bersama implementasinya. 
Secara Clean Architecture yang murni, interface itu seharusnya berada di package use case dan 
implementasinya di package adapter. Untuk mata kuliah ini keduanya digabung agar jumlah package tidak 
meledak — tetapi Anda perlu tahu bahwa itu adalah penyederhanaan, bukan bentuk kanoniknya.

#### Eksplorasi sendiri

**?**  Cari tahu apa itu Dependency Inversion Principle, huruf D pada SOLID. Bagaimana hubungannya dengan 
interface implisit di Go?

**?**  Bila interface UserRepository dipindah ke package service, apakah proyek masih dapat dikompilasi? Coba, 
lalu perhatikan apa yang berubah pada daftar import di setiap package.

### 5. Kerabat Dekat Clean Architecture

Clean Architecture bukan gagasan yang berdiri sendiri. Ia merangkum beberapa arsitektur yang lebih dulu 
ada, dan ketiganya sering tertukar dalam pembicaraan sehari-hari.

| Arsitektur | Penggagas | Gagasan utama | Bedanya |
| --- | --- | --- | --- |
| Layered / N-tier | Umum sejak lama | Presentasi, bisnis, data — bertumpuk dari atas ke bawah | Dependency mengalir ke bawah, sehingga layer bisnis tetap bergantung pada layer data |
| Hexagonal (Ports &amp; Adapters) | Alistair Cockburn | Inti aplikasi dikelilingi port; adapter menempel pada port | Tidak menomori layer; menekankan bahwa semua sisi luar setara |
| Onion | Jeffrey Palermo | Lingkaran sepusat dengan domain di tengah | Sangat mirip Clean; istilahnya berbeda |
| Clean | Robert C. Martin | Empat lingkaran dengan satu Dependency Rule | Merangkum ketiganya dan memberi nama pada setiap peran |

Perbedaan paling penting ada pada baris pertama. Pada arsitektur berlapis biasa, layer bisnis memanggil 
layer data dan karena itu bergantung padanya. Pada tiga arsitektur lainnya, dependency itu dibalik dengan 
interface. Itulah sebabnya kode Anda dapat diuji tanpa database, dan itulah yang membedakan "berlapis" 
dari "bersih".

Halaman 5 dari 24

---

### 6. Struktur yang Dipakai Mata Kuliah Ini

Berikut struktur baku yang dipakai untuk seluruh tugas, ujian, dan proyek akhir mata kuliah ini.

nama-proyek/
├── app/
│   ├── model/          struct/entitas dan bentuk request-response
│   ├── repository/     akses data: query ke database
│   └── service/        parsing data (fiber.Ctx) dan logika bisnis
├── config/
│   ├── app.go          membuat instance Fiber, middleware, register route
│   ├── env.go          memuat variabel environment dengan godotenv
│   └── logger.go log writer dan rotating log files
├── database/           koneksi ke database
├── helper/             fungsi bantuan yang dipakai lintas package
├── logs/               output file log (tidak di-commit)
├── middleware/         jwt, csrf, cors, helmet, dan sejenisnya
├── route/              pendaftaran route
├── .env                konfigurasi lokal (tidak di-commit)
└── main.go             titik masuk aplikasi

#### Pemetaan ke empat layer

| Layer Clean Architecture | Folder di struktur ini |
| --- | --- |
| 1. Entities | app/model/ |
| 2. Use Cases | app/service/ — bagian business rulesnya |
| 3. Interface Adapters | app/repository/ (gateway), helper/ (presenter), app/service/ — bagian yang menerima fiber.Ctx (controller) |
| 4. Frameworks &amp; Drivers | config/, database/, middleware/, route/, logs/, main.go |

### 7. Konsekuensi Penyederhanaan

Struktur di atas adalah penyederhanaan yang sengaja diambil, dan setiap penyederhanaan ada harganya. 
Anda perlu mengetahui harganya, bukan sekadar mengikuti strukturnya.

| Yang disederhanakan | Harganya |
| --- | --- |
| Controller digabung ke dalam service | Business rules menjadi terikat pada Fiber, sehingga sulit diuji tanpa membuat fiber.Ctx tiruan |
| Presenter dilebur menjadi helper | Pilihan status HTTP tersebar di service, tidak terkumpul di satu tempat |
| Interface repository disimpan bersama implementasinya | Layer use case secara teknis masih menyebut nama package adapter |
| Tidak ada package domain terpisah | Bila kelak ada business rules yang rumit, tempatnya belum jelas |

#### Mitigasi yang wajib Anda lakukan

Baris pertama pada tabel di atas adalah yang paling berdampak, dan akan menagih pada pertemuan 12 ketika 
pengujian otomatis dibahas. Karena itu mulai pertemuan ini berlaku satu aturan tambahan: business rules 
ditulis sebagai fungsi biasa yang menerima struct dan mengembalikan hasil, bukan sebagai kode yang 
menempel pada fiber.Ctx.

Method yang memegang fiber.Ctx hanya bertugas membaca permintaan, memanggil fungsi tersebut, lalu 
menyusun respons. Dengan begitu bagian yang paling perlu diuji tetap dapat diuji tanpa menyalakan server 
sama sekali.

Halaman 6 dari 24

---

### 8. Tanggung Jawab Setiap Folder

| Folder | Boleh berisi | Tidak boleh berisi |
| --- | --- | --- |
| app/model | Struct entitas, struct request dan response, tag json | Query database, logika bisnis, referensi ke Fiber |
| app/repository | Query, pemetaan baris ke struct, interface repository, sentinel error | Referensi ke fiber.Ctx, business rules, status HTTP |
| app/service | Parsing request, business rules, pemetaan error ke status HTTP | Query SQL langsung, pembuatan koneksi |
| config | Perakitan aplikasi, environment, konfigurasi logger | Business rules, query |
| database | Pembuatan dan pengelolaan koneksi serta pool | Query milik entitas tertentu |
| helper | Fungsi tanpa status yang dipakai lintas package | Dependency pada repository atau service |
| middleware | Fungsi middleware Fiber | Query database, business rules |
| route | Pemetaan URL ke method pada service | Logika bisnis, validasi, query |
| main.go | Urutan perakitan dan graceful shutdown | Handler, query, business rules |

### 9. Tanda Arsitektur Mulai Bocor

Kebocoran arsitektur jarang terjadi sekaligus. Ia menyelinap satu baris demi satu baris, biasanya karena 
sedang terburu-buru. Berikut tanda-tanda yang paling sering muncul, dan semuanya dapat diperiksa hanya 
dengan membaca daftar import.

| Tanda | Artinya |
| --- | --- |
| Package repository mengimpor gofiber | Layer penyimpanan mengetahui adanya HTTP |
| Kata SELECT atau INSERT muncul di app/service | Layer bisnis mengetahui adanya SQL |
| Package model mengimpor sesuatu dari proyek sendiri | Layer terdalam tidak lagi berdiri sendiri |
| File route berisi if dan validasi | Pemetaan URL merangkap sebagai pengambil keputusan |
| Package helper mengimpor repository | Fungsi bantuan berubah menjadi layer tersembunyi |
| main.go berisi handler | Titik masuk merangkap sebagai pelaksana |

**Cara memeriksanya cukup satu perintah.** Jalankan go list -deps atau sekadar membaca blok import setiap 
file. Bila ada nama package yang tidak seharusnya muncul, di situlah kebocorannya.

Halaman 7 dari 24

---

## B. Langkah Panduan

Pertemuan ini tidak menambah satu pun fitur. Seluruh perilaku API harus tetap persis sama seperti 
pertemuan 3; yang berubah hanya letak kodenya. Karena itu, cara terbaik menguji hasil pekerjaan Anda 
adalah menjalankan kembali seluruh pengujian pertemuan 3 dan memastikan hasilnya tidak berubah.

Kerjakan berurutan, dan lakukan commit setiap kali satu langkah selesai. Bila di tengah jalan proyek gagal 
dikompilasi, Anda punya titik kembali yang jelas.

#### LANGKAH 1 — Menyiapkan Kerangka Folder

mkdir -p app/service helper middleware route logs

Tambahkan folder logs ke .gitignore, karena isinya adalah keluaran, bukan kode:

**▸.gitignore**

.env
logs/

Folder app/model, app/repository, config, dan database sudah ada sejak pertemuan 3 dan tidak berubah 
sama sekali pada pertemuan ini.

#### LANGKAH 2 — helper: Presenter dan Pembaca Permintaan

Isi helper.go lama dipecah menjadi dua file berdasarkan perannya: yang menyusun respons keluar, dan yang 
membaca permintaan masuk.

▸ **helper/response.go**

```go
package helper

import (
    "github.com/gofiber/fiber/v2"

    "latihan-fiber/app/model"
)

func Success(c *fiber.Ctx, status int, message string, data any) error {
    return c.Status(status).JSON(model.WebResponse{
        Success: true, Message: message, Data: data,
    })
}

func SuccessList(c *fiber.Ctx, message string, data any, meta *model.Meta) error {
    return c.Status(fiber.StatusOK).JSON(model.WebResponse{
        Success: true, Message: message, Data: data, Meta: meta,
    })
}

// Created mengirim 201 sekaligus memasang header Location.
func Created(c *fiber.Ctx, message string, data any, location string) error {
    c.Set("Location", location)
    return c.Status(fiber.StatusCreated).JSON(model.WebResponse{
        Success: true, Message: message, Data: data,
    })
}
```

Halaman 8 dari 24

---

```go
func NoContent(c *fiber.Ctx) error {
    return c.SendStatus(fiber.StatusB)
}

func Fail(c *fiber.Ctx, status int, r
    return c.Status(status).JSON(model
        Success: false, Message: mes
    })
}

func FailValidation(c *fiber.Ctx, err
    return c.Status(fiber.StatusUnpro
        Success: false, Message: "var
    ))
}
```

```javascript
doContent)

message string) error {
    ..WebResponse{
age,

map[string]string) error {
    accessableEntity).JSON(model.WebResponse{
dasi gagal", Errors: errs,
```

Perhatikan huruf besar di awal nama fungsi. Karer dipakai dari luar harus diawali huruf kapital. Inilah a kini terasa akibatnya.

helper kini menjadi package tersendiri, fungsi yang ran visibilitas Go yang Anda pelajari di pertemuan 1,

```
> helper/request.go
```

```javascript
package helper

import (
    "context"
    "strconv"
    "strings"
    "time"

    "github.com/gofiber/fiber/v2"

    "latihan-fiber/app/model"
)

// RequestContext memberi timeout unti
func RequestContext(c *fiber.Ctx) (c
    return context.WithTimeout(c.Use
}

// ParamID membaca parameter :id dari
func ParamID(c *fiber.Ctx) (int, bool
    id, err := strconv.Atoi(c.Params)
    if err != nil || id < 1 {
        return 0, false
    }
    return id, true
}

var allowedSort = map[string]bool{
    "id": true, "username": true, "e
}

// ParseListQuery membaca query stri
func ParseListQuery(c *fiber.Ctx) model
    q := model.ListQuery{
        Page:   c.QueryInt("page", 1)
        Limit:  c.QueryInt("limit",
            Search: strings.TrimSpace(c.
            Sort:   c.Query("sort", "id")
            Order:  strings.ToLower(c.Qu
    }

    if q.Page < 1 {
        q.Page = 1
    }
    if q.Limit < 1 {
        q.Limit = 10
    }
    if q.Limit > 100 {
```

```java
uk setiap operasi database.
ntext.Context, context.CancelFunc) {
Context(), 5*time.Second)

jalur dan memastikan bentuknya benar.
} {
"id"))
}

mail": true, "created_at": true,

g dan memberi nilai bawaan yang aman.
el.ListQuery {

},
0),
query("search")),
,
ry("order", "asc"),
```

Halaman 9 dari 24

---

```go
        q.Limit = 100
    }
    if !allowedSort[q.Sort] {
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

#### LANGKAH 3 — app/service: Business Rules Murni

Inilah bagian terpenting pertemuan ini, dan bagian yang paling mudah dilewati. Sebelum memindahkan 
handler, keluarkan dulu business rulesnya menjadi fungsi biasa yang tidak menyentuh Fiber sama sekali.

▸ **app/service/user_rules.go**

```go
  package service
  import (
      "strings"
      "latihan-fiber/app/model"
  )
  // File ini berisi business rules MURNI: tidak menyentuh fiber.Ctx,
  // tidak menyentuh database, dan tidak tahu apa pun tentang HTTP.
  // ValidateCreate memeriksa isi permintaan pembuatan user.
  // Mengembalikan peta berisi field yang bermasalah; kosong berarti lolos.
  func ValidateCreate(req model.CreateUserRequest) map[string]string {
      errs := map[string]string{}
      if strings.TrimSpace(req.Username) == "" {
          errs["username"] = "wajib diisi"
      }
      if !isValidEmail(req.Email) {
          errs["email"] = "format email tidak valid"
      }
      if len(req.Password) < 8 {
          errs["password"] = "minimal 8 karakter"
      }
      return errs
  }
  // ValidateReplace memeriksa isi permintaan PUT.
  // Seluruh field wajib ada karena PUT mengganti isi secara keseluruhan.
  func ValidateReplace(req model.ReplaceUserRequest) map[string]string {
      errs := map[string]string{}
      if strings.TrimSpace(req.Username) == "" {
          errs["username"] = "wajib diisi pada PUT"
      }
      if !isValidEmail(req.Email) {
          errs["email"] = "wajib diisi dan berformat email pada PUT"
      }
      return errs
```

Halaman 10 dari 24

---

```go
}

// ApplyPatch menyalin field yang dikirim ke data yang sudah ada.
// Field yang bernilai nil dibiarkan apa adanya.
func ApplyPatch(
    current model.User, req model.PatchUserRequest,
) (model.User, map[string]string) {
    errs := map[string]string{}

    if req.Username != nil {
        if strings.TrimSpace(*req.Username) == "" {
            errs["username"] = "tidak boleh kosong"
        } else {
            current.Username = *req.Username
        }
    }
    if req.Email != nil {
        if !isValidEmail(*req.Email) {
            errs["email"] = "format email tidak valid"
        } else {
            current.Email = *req.Email
        }
    }
    if req.IsActive != nil {
        current.IsActive = *req.IsActive
    }

    return current, errs
}

// IsEmptyPatch menandai permintaan PATCH yang tidak mengubah apa pun.
func IsEmptyPatch(req model.PatchUserRequest) bool {
    return req.Username == nil && req.Email == nil && req.IsActive == nil
}

// CountTotalPages membulatkan ke atas tanpa memakai bilangan pecahan.
func CountTotalPages(total, limit int) int {
    if limit <= 0 {
        return 0
    }
    return (total + limit - 1) / limit
}

// isValidEmail adalah pemeriksaan sederhana, bukan validasi RFC.
// Pemeriksaan yang sungguh-sungguh dibahas pada pertemuan 7.
func isValidEmail(email string) bool {
    email = strings.TrimSpace(email)
    at := strings.Index(email, "@")
    dot := strings.LastIndex(email, ".")

    return at > 0 && dot > at+1 && dot < len(email)-1
}
```

#### Mengapa file ini layak ditulis lebih dulu

Seluruh isi file ini dapat diuji hanya dengan memanggilnya: tidak perlu server, tidak perlu database, tidak perlu 
fiber.Ctx. Bila kelak Anda diminta membuktikan bahwa validasi bekerja, inilah satu-satunya bagian yang dapat 
dibuktikan dengan mudah.

Fungsi-fungsi ini juga yang paling dekat dengan layer Use Cases pada gambar lingkaran. Sisa file service adalah 
Controller yang kebetulan tinggal di folder yang sama.

**LANGKAH 4 — app/service: Service yang Menerima fiber.Ctx**

Halaman 11 dari 24

---

Sekarang pindahkan handler.go menjadi app/service/user_service.go. Struct UserHandler berganti nama 
menjadi UserService, dan seluruh pemanggilan fungsi bantuan kini memakai awalan helper.

<u>▸</u> <u><strong>app/service/user&#95;service.go — bagian 1</strong></u>

▸ app/service/user_service.go — bagian 1

```go
  package service
  import (
      "errors"
      "strconv"
      "strings"
      "github.com/gofiber/fiber/v2"
      "latihan-fiber/app/model"
      "latihan-fiber/app/repository"
      "latihan-fiber/helper"
  )
  // UserService memegang dua tanggung jawab sekaligus pada struktur baku
  // mata kuliah ini: menerima *fiber.Ctx (peran controller) dan menjalankan
  // business rules (peran use case).
  type UserService struct {
      repo repository.UserRepository
  }
  // NewUserService menerima INTERFACE, bukan struct konkret.
  func NewUserService(repo repository.UserRepository) *UserService {
      return &UserService{repo: repo}
  }
  func (s *UserService) List(c *fiber.Ctx) error {
      ctx, cancel := helper.RequestContext(c)
      defer cancel()
      q := helper.ParseListQuery(c)
      users, total, err := s.repo.FindAll(ctx, q)
      if err != nil {
          return helper.Fail(c, fiber.StatusInternalServerError,
              "gagal mengambil data user")
      }
      return helper.SuccessList(c, "daftar user berhasil diambil", users, &model.Meta{
          Page:       q.Page,
          Limit:      q.Limit,
          Total:      total,
          TotalPages: CountTotalPages(total, q.Limit),
      })
  }
  func (s *UserService) Get(c *fiber.Ctx) error {
      ctx, cancel := helper.RequestContext(c)
      defer cancel()
      id, valid := helper.ParamID(c)
      if !valid {
          return helper.Fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
      }
      user, err := s.repo.FindByID(ctx, id)
      if err != nil {
          return translateError(c, err, "gagal mengambil data user")
      }
      return helper.Success(c, fiber.StatusOK, "user ditemukan", user)
  }
  func (s *UserService) Create(c *fiber.Ctx) error {
      ctx, cancel := helper.RequestContext(c)
```

Halaman 12 dari 24

---

```go
    defer cancel()

    var req model.CreateUserRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.Fail(c, fiber.StatusBadRequest,
            "body harus berupa JSON yang valid")
    }

    req.Username = strings.TrimSpace(req.Username)
    req.Email = strings.TrimSpace(req.Email)

    // Business rulesnya dipanggil, bukan ditulis ulang di sini.
    if errs := ValidateCreate(req); len(errs) > 0 {
        return helper.FailValidation(c, errs)
    }

    newUser, err := s.repo.Create(ctx, model.User{
        Username: req.Username,
        Email:    req.Email,
        Password: req.Password,
        IsActive: true,
    })
    if err != nil {
        return translateError(c, err, "gagal menyimpan user")
    }

    return helper.Created(c, "user berhasil dibuat", newUser,
        "/api/v1/users/"+strconv.Itoa(newUser.ID))
}
```

▸ app/service/user_service.go — bagian 2

```go
func (s *UserService) Replace(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    id, valid := helper.ParamID(c)
    if !valid {
        return helper.Fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }

    var req model.ReplaceUserRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.Fail(c, fiber.StatusBadRequest,
            "body harus berupa JSON yang valid")
    }

    if errs := ValidateReplace(req); len(errs) > 0 {
        return helper.FailValidation(c, errs)
    }

    result, err := s.repo.Update(ctx, model.User{
        ID:       id,
        Username: strings.TrimSpace(req.Username),
        Email:    strings.TrimSpace(req.Email),
        IsActive: req.IsActive,
    })
    if err != nil {
        return translateError(c, err, "gagal memperbarui user")
    }

    return helper.Success(c, fiber.StatusOK, "user berhasil diganti seluruhnya", result)
}

func (s *UserService) Patch(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    id, valid := helper.ParamID(c)
    if !valid {
        return helper.Fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }
```

Halaman 13 dari 24

---

```go
    var req model.PatchUserRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.Fail(c, fiber.StatusBadRequest,
            "body harus berupa JSON yang valid")
    }

    if IsEmptyPatch(req) {
        return helper.Fail(c, fiber.StatusBadRequest, "tidak ada field yang diubah")
    }

    current, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return translateError(c, err, "gagal mengambil data user")
    }

    updated, errs := ApplyPatch(current, req)
    if len(errs) > 0 {
        return helper.FailValidation(c, errs)
    }

    result, err := s.repo.Update(ctx, updated)
    if err != nil {
        return translateError(c, err, "gagal memperbarui user")
    }

    return helper.Success(c, fiber.StatusOK, "user berhasil diperbarui sebagian", result)
}

func (s *UserService) Delete(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    id, valid := helper.ParamID(c)
    if !valid {
        return helper.Fail(c, fiber.StatusBadRequest, "id harus berupa angka positif")
    }

    if err := s.repo.Delete(ctx, id); err != nil {
        return translateError(c, err, "gagal menghapus user")
    }

    return helper.NoContent(c)
}

// translateError memetakan error milik repository menjadi status HTTP.
func translateError(c *fiber.Ctx, err error, generalMessage string) error {
    switch {
    case errors.Is(err, repository.ErrNotFound):
        return helper.Fail(c, fiber.StatusNotFound, "user tidak ditemukan")
    case errors.Is(err, repository.ErrDuplicate):
        return helper.Fail(c, fiber.StatusConflict, "username sudah dipakai")
    default:
        return helper.Fail(c, fiber.StatusInternalServerError, generalMessage)
    }
}
```

**LANGKAH 5 — middleware: Layer Pemeriksaan**

▸ **middleware/middleware.go**

package middleware

import (
"log/slog"
"strings"
"time"

Halaman 14 dari 24

---

```javascript
    "github.com/gofiber/fiber/v2"
    "github.com/gofiber/fiber/v2/middleware/c"
    "github.com/gofiber/fiber/v2/middleware/h"
    "github.com/gofiber/fiber/v2/middleware/r"
    "github.com/gofiber/fiber/v2/middleware/r"

    "latihan-fiber/helper"
)

// Register memasang seluruh middleware yang
// URUTAN PENTING: middleware dieksekusi sesu
func Register(app *fiber.App, logger *slog.Lo
    app.Use(requestid.New())        // 1. beri
    app.Use(recover.New())         // 2. tang
    app.Use(helmet.New())          // 3. pasa
    app.Use(cors.New())            // 4. atur
    app.Use(RequestLogger(logger)) // 5. cata
}

// RequestLogger mencatat setiap request ke l
// Perhatikan polanya: fungsi yang MENGEMBALI
// inilah cara middleware menerima dependensi
func RequestLogger(logger *slog.Logger) fiber
    return func(c *fiber.Ctx) error {
        start := time.Now()

        err := c.Next() // serahkan ke middle

        requestID, _ := c.Locals("requestid")

        logger.Info("http_request",
            slog.String("request_id", request
            slog.String("method", c.Method())
            slog.String("path", c.Path()),
            slog.Int("status", c.Response().S
            slog.Duration("duration", time.Si
            slog.String("ip", c.IP()),
        )

        return err
    }
}

var methodsWithBody = map[string]bool{
    fiber.MethodPost:  true,
    fiber.MethodPut:   true,
    fiber.MethodPatch: true,
}

// RequireJSON menolak request berisi body ya
// Dipasang per grup route, bukan global.
func RequireJSON(c *fiber.Ctx) error {
    if methodsWithBody[c.Method()] {
        ct := c.Get("Content-Type")
        if !strings.HasPrefix(ct, fiber.MIMEA
            return helper.Fail(c, fiber.Status
                "Content-Type harus applicati
            )
    }
    return c.Next()
}
```

````
```json
{
  "ars"
  "almet"
  "cover"
  "requestid"
}
```

---

Berlaku untuk semua route.
Si urutan pemasangan.
Anger) {
  setiap request satu ID unik
  ap panic agar server tidak mati
  g header keamanan dasar
  Cross-Origin Resource Sharing
  setiap request
}

g terstruktur.
AN fungsi (closure) -
dari luar.
Handler {

are/handler berikutnya

(string)

(D),

statusCode()),
ce(start),




g Content-Type-nya bukan JSON.


applicationJSON) {
UnsupportedMediaType,
n/json")
}
```
````

Middleware logger bawaan Fiber diganti dengan buat yang akan dibuat pada langkah berikutnya. Mulai pe autentikasi.

n sendiri agar catatannya masuk ke logger terstruktur emuan 5, folder ini juga menjadi tempat middleware

Halaman 15 dari 24

---

**LANGKAH 6 — route: Daftar Alamat**

▸ **route/route.go**

```go
package route

import (
    "context"
    "time"

    "github.com/gofiber/fiber/v2"
    "github.com/jackc/pgx/v5/pgxpool"

    "latihan-fiber/app/service"
    "latihan-fiber/helper"
    "latihan-fiber/middleware"
)

// Register memetakan URL ke method pada service.
//
// Perhatikan isi file ini: tidak ada logika bisnis, tidak ada query,
// tidak ada validasi. Hanya daftar alamat dan siapa yang melayaninya.
func Register(app *fiber.App, pool *pgxpool.Pool, userService *service.UserService) {
    api := app.Group("/api/v1")

    api.Get("/health", healthCheck(pool))

    users := api.Group("/users", middleware.RequireJSON)
    users.Get("/", userService.List)
    users.Get("/:id", userService.Get)
    users.Post("/", userService.Create)
    users.Put("/:id", userService.Replace)
    users.Patch("/:id", userService.Patch)
    users.Delete("/:id", userService.Delete)
}

// healthCheck melaporkan kondisi layanan beserta databasenya.
func healthCheck(pool *pgxpool.Pool) fiber.Handler {
    return func(c *fiber.Ctx) error {
        ctx, cancel := context.WithTimeout(c.UserContext(), 2*time.Second)
        defer cancel()

        if err := pool.Ping(ctx); err != nil {
            return helper.Fail(c, fiber.StatusServiceUnavailable,
                "database tidak dapat dihubungi")
        }

        return helper.Success(c, fiber.StatusOK, "server dan database berjalan", nil)
    }
}
```

**Bacalah file ini seolah-olah Anda orang baru.** Dalam waktu kurang dari satu menit Anda sudah tahu seluruh 
kemampuan API ini. Kemampuan itulah yang hilang ketika route bercampur dengan logika, dan itulah alasan 
folder ini berdiri sendiri.

**LANGKAH 7 — config: Logger, Perakitan, dan Titik Masuk**

go get gopkg.in/natefinch/lumberjack.v2

▸ **config/logger.go**
package config

Halaman 16 dari 24

---

```go
import (
    "io"
    "log/slog"
    "os"
    "path/filepath"
    "strings"

    "gopkg.in/natefinch/lumberjack.v2"
)

// NewLogger membuat logger terstruktur yang menulis ke dua tujuan sekaligus:
// layar (stdout) agar terlihat saat praktikum, dan file logs/app.log yang
// dirotasi otomatis agar tidak membengkak tanpa batas.
func NewLogger() *slog.Logger {
    if err := os.MkdirAll("logs", 0o755); err != nil {
        panic("gagal membuat folder logs: " + err.Error())
    }

    rotator := &lumberjack.Logger{
        Filename:   filepath.Join("logs", "app.log"),
        MaxSize:    10, // rotasi setiap file mencapai 10 MB
        MaxBackups: 5,  // simpan 5 file lama
        MaxAge:     14, // hapus file yang lebih tua dari 14 hari
        Compress:   true,
    }

    writer := io.MultiWriter(os.Stdout, rotator)
    handler := slog.NewJSONHandler(writer, &slog.HandlerOptions{
        Level: parseLevel(GetEnv("LOG_LEVEL", "info")),
    })

    logger := slog.New(handler)
    slog.SetDefault(logger)
    return logger
}

func parseLevel(value string) slog.Level {
    switch strings.ToLower(value) {
    case "debug":
        return slog.LevelDebug
    case "warn":
        return slog.LevelWarn
    case "error":
        return slog.LevelError
    default:
        return slog.LevelInfo
    }
}
```

io.MultiWriter mengirim tulisan yang sama ke dua tujuan sekaligus, seperti kertas karbon. Log berbentuk 
JSON memang kurang nyaman dibaca manusia, tetapi dapat disaring berdasarkan field — misalnya 
"tampilkan semua request berstatus 500". Ketika jumlah barisnya mencapai jutaan, kemampuan menyaring 
itulah yang menentukan apakah masalah dapat ditemukan.

▸ **config/app.go**

package config
import (
"log/slog"
"github.com/gofiber/fiber/v2"
"github.com/jackc/pgx/v5/pgxpool"
"latihan-fiber/app/service"
"latihan-fiber/helper"
"latihan-fiber/middleware"
"latihan-fiber/route"
)

Halaman 17 dari 24

---

```javascript
// NewApp merakit aplikasi: membuat instance Fiber
// lalu mendaftarkan route. File ini adalah tempat func NewApp(
    logger *slog.Logger, pool *pgxpool.Pool, user)
) *fiber.App {
    app := fiber.New(fiber.Config{
        AppName:      GetEnv("APP_NAME", "Praktik",
        ErrorHandler: newErrorHandler(logger),
    })

    middleware.Register(app, logger)
    route.Register(app, pool, userService)

    // Penampung terakhir untuk URL yang tidak di
    app.Use(func(c *fiber.Ctx) error {
        return helper.Fail(c, fiber.StatusNotFound
    })

    return app
}

// newErrorHandler adalah jaring pengaman terakhiri
// tertangani di service berakhir di sini dengan func newErrorHandler(logger *slog.Logger) fiber.E
    return func(c *fiber.Ctx, err error) error {
        status := fiber.StatusInternalServerError
        message := "terjadi error pada server"

        if e, ok := err.(*fiber.Error); ok {
            status = e.Code
            message = e.Message
        }

        logger.Error("unhandled_error",
            slog.String("path", c.Path()),
            slog.Int("status", status),
            slog.String("error", err.Error()),
        )

        return helper.Fail(c, status, message)
    }
}
```

```java
// memasang middleware,
// seluruh bagian bertemu.

service *service.UserService,

in Backend Lanjut),

enal.

{"endpoint tidak ditemukan"}

error yang tidak
format yang tetap konsisten.
ErrorHandler {
```

main.go

```javascript
package main

import (
    "context"
    "log/slog"
    "os"
    "os/signal"
    "syscall"
    "time"

    "latihan-fiber/app/repository"
    "latihan-fiber/app/service"
    "latihan-fiber/config"
    "latihan-fiber/database"
)

// main hanya berisi urutan perakitan. Tidak ada logika bisnis,
// tidak ada query, dan tidak ada satu pun handler di sini.
func main() {
    // 1. Konfigurasi dan logger
    config.LoadEnv()
    logger := config.NewLogger()

    // 2. Database
    pool, err := database.NewPool(context.Background())
    if err != nil {
```

Halaman 18 dari 24

---

```go
        logger.Error("gagal terhubung ke database", slog.String("error", err.Error()))
        os.Exit(1)
    }
    defer pool.Close()

    // 3. Perakitan dari dalam ke luar: repository -> service
    userRepository := repository.NewUserRepository(pool)
    userService := service.NewUserService(userRepository)

    // 4. Aplikasi
    app := config.NewApp(logger, pool, userService)

    port := config.GetEnv("APP_PORT", "3000")

    go func() {
        if err := app.Listen(":" + port); err != nil {
            logger.Error("server berhenti", slog.String("error", err.Error()))
            os.Exit(1)
        }
    }()

    logger.Info("server berjalan", slog.String("port", port))

    // 5. Graceful shutdown: tunggu Ctrl+C, lalu beri waktu request
    //    yang sedang berjalan untuk selesai.
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    logger.Info("sinyal berhenti diterima, menutup server")

    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := app.ShutdownWithContext(ctx); err != nil {
        logger.Error("gagal menutup server dengan rapi",
            slog.String("error", err.Error()))
    }

    logger.Info("server berhenti dengan rapi")
}
```

Hapus file handler.go dan helper.go yang lama dari folder utama. Bila masih tertinggal, kompilasi akan gagal 
karena nama fungsinya bertabrakan.

#### LANGKAH 8 — Menguji Bahwa Tidak Ada yang Berubah

go mod tidy
go build ./...
go vet ./...
go run .

Lalu jalankan kembali seluruh pengujian pertemuan 3. Semua hasilnya harus persis sama — itulah tanda 
restrukturisasi berhasil.

| Coba ini | Status | Yang perlu diperhatikan |
| --- | --- | --- |
| GET /api/v1/health | 200 | Kini dilayani dari package route, bukan dari main.go |
| POST user baru | 201 | Header Location tetap ada |

Halaman 19 dari 24

---

| Coba ini | Status | Yang perlu diperhatikan |
| --- | --- | --- |
| POST username yang sama, beda huruf besar | 409 | Terjemahan error masih bekerja lintas package |
| POST dengan isian salah semua | 422 | Rincian per field berasal dari ValidateCreate |
| GET daftar dengan ?limit=3&amp;page=2 | 200 | meta.total_pages berasal dari CountTotalPages |
| DELETE dua kali pada id yang sama | 204 lalu 404 | Perilaku tidak berubah sama sekali |
| GET /alamat-ngawur | 404 | Berasal dari penampung terakhir di config/app.go |
| Periksa file logs/app.log | — | Setiap request tercatat satu baris JSON ber-request_id |

Terakhir, buktikan bahwa pemisahan business rules benar-benar berguna dengan membuat satu file test:

▸ **app/service/user_rules_test.go**

```go
package service

import (
    "testing"

    "latihan-fiber/app/model"
)

// Perhatikan: pengujian ini tidak menyalakan server, tidak menyentuh
// database, dan tidak membuat fiber.Ctx.
func TestCountTotalPages(t *testing.T) {
    cases := []struct{ total, limit, want int }{
        {0, 10, 0},
        {1, 10, 1},
        {10, 10, 1},
        {11, 10, 2},
        {137, 20, 7},
    }

    for _, tc := range cases {
        if got := CountTotalPages(tc.total, tc.limit); got != tc.want {
            t.Errorf("total=%d limit=%d: harap %d, dapat %d",
                tc.total, tc.limit, tc.want, got)
        }
    }
}

func TestApplyPatch(t *testing.T) {
    initial := model.User{ID: 1, Username: "sari", Email: "sari@mail.com", IsActive: true}
    inactive := false

    result, errs := ApplyPatch(initial, model.PatchUserRequest{IsActive: &inactive})

    if len(errs) != 0 {
        t.Fatalf("tidak seharusnya ada error: %v", errs)
    }
    if result.IsActive {
        t.Error("is_active seharusnya berubah menjadi false")
    }
    if result.Username != "sari" {
        t.Error("field yang tidak dikirim seharusnya tidak berubah")
    }
}
```

go test ./app/service/... -v

Halaman 20 dari 24

---

Pengujian ini berjalan dalam hitungan milidetik tanpa menyalakan apa pun. Cobalah membayangkan 
bagaimana caranya menguji hal yang sama bila validasi masih tertanam di dalam method yang memegang 
fiber.Ctx — pertanyaan itulah yang akan dijawab tuntas pada pertemuan 12.

#### Eksplorasi sendiri

**?**  Jalankan go list -deps ./app/repository dan periksa apakah ada nama gofiber di dalamnya. Bila ada, di 
mana kebocorannya?

**?**  Coba tambahkan import "latihan-fiber/route" ke dalam package service, lalu kompilasi. Pesan apa yang 
muncul, dan mengapa Go melarangnya?

**?**  Bandingkan jumlah baris main.go pertemuan 3 dengan pertemuan 4. Ke mana perginya baris-baris itu, dan 
apakah menurut Anda perpindahannya membuat kode lebih mudah atau lebih sulit dibaca?

**?**  Bila kelak API ini perlu dipanggil dari command line interface, file mana saja yang harus ditulis ulang dan 
file mana yang bisa dipakai apa adanya?

---

## C. Tugas Mandiri

Restrukturisasi API mahasiswa (students) Anda ke dalam struktur baku mata kuliah. Perilaku HTTP-nya tidak 
boleh berubah sedikit pun; yang berubah hanya letak kodenya.

### 1. Restrukturisasi ke Struktur Baku

Susun ulang proyek Anda persis mengikuti struktur baku, dengan seluruh folder terisi sesuai tanggung 
jawabnya:

api-students/
├── app/
│   ├── model/          entitas Student dan struct request-response
│   ├── repository/     query ke tabel students
│   └── service/        business rules dan penerima fiber.Ctx
├── config/             app.go, env.go, logger.go
├── database/           koneksi PostgreSQL
├── helper/             response envelope dan pembaca query string
├── logs/               output log (tidak di-commit)
├── middleware/         middleware global dan RequireJSON
├── route/              pendaftaran route
├── .env             (tidak di-commit)
└── main.go

### 2. Pemisahan Business Rules

• Buat file terpisah di dalam app/service/ yang berisi business rules murni: tidak mengimpor Fiber sama 
sekali

• Minimal tiga fungsi: validasi untuk POST, validasi untuk PUT, dan penerapan perubahan untuk PATCH

• Tulis minimal tiga unit test untuk fungsi-fungsi tersebut, dan sertakan output go test di laporan

### 3. Logger dan File Log

• Buat config/logger.go yang menulis ke layar sekaligus ke logs/app.log dengan rotasi

• Setiap request tercatat satu baris berformat JSON, memuat minimal request_id, metode, jalur, status, 
dan durasi

• Pastikan folder logs/ tidak ikut ter-commit

• Sertakan potongan isi file log di laporan

### 4. Peta Arsitektur

Bagian ini dinilai dari penjelasan, bukan dari kode. Tuliskan di laporan:

1. Tabel pemetaan setiap folder pada proyek Anda ke salah satu dari empat layer Clean Architecture

2. Diagram arah dependency antar-package pada proyek Anda, boleh digambar tangan lalu difoto

3. Penjelasan mengenai bagian mana yang disederhanakan dibanding Clean Architecture yang murni, dan 
apa konsekuensinya

4. Satu paragraf berisi pendapat Anda sendiri: apakah struktur ini sepadan untuk proyek sebesar tugas ini, 
dan pada ukuran berapa ia mulai sepadan

Butir terakhir tidak punya jawaban benar. Yang dinilai adalah kejujuran dan kelurusan alasannya, bukan 
kesesuaiannya dengan pendapat dosen.

Halaman 22 dari 24

---

### 5. Pemeriksaan Kebocoran Layer

Periksa sendiri proyek Anda, lalu buktikan di laporan bahwa:

| Yang diperiksa | Harus |
| --- | --- |
| Import pada package app/model | Tidak ada satu pun package dari proyek Anda sendiri |
| Import pada package app/repository | Tidak ada gofiber sama sekali |
| Isi package app/service | Tidak ada satu pun perintah SQL |
| Isi file route | Tidak ada if untuk validasi maupun business rules |
| Isi file main.go | Tidak ada handler; hanya urutan perakitan |

Bila menemukan pelanggaran, perbaiki lalu ceritakan di laporan apa yang Anda temukan dan bagaimana 
memperbaikinya. Menemukan dan memperbaiki pelanggaran bernilai lebih tinggi daripada mengaku tidak 
menemukan apa-apa.

### Ketentuan Pengumpulan

1. Laporan dikumpulkan dalam bentuk PDF dengan nama file Tugas4_NIM.pdf

2. Laporan memuat struktur folder akhir, peta arsitektur, potongan kode penting, output go test, dan 
screenshot pengujian endpoint

3. Sertakan bukti bahwa perilaku API tidak berubah dibanding tugas pertemuan 3

4. Seluruh kode diunggah ke repositori GitHub, dan tautannya dicantumkan pada halaman pertama 
laporan

5. File .env dan folder logs/ tidak boleh ikut ter-commit

6. Buatlah commit yang bertahap, minimal satu commit untuk setiap folder yang dipindahkan

7. Cantumkan pula sumber bantuan yang Anda gunakan, termasuk alat bantu AI, beserta bagian mana 
yang dibantu

### Catatan Penyusunan

Penyusunan modul ini dibantu oleh kecerdasan buatan (AI) pada tahap pengembangan ide, penyusunan 
kerangka pembahasan, dan perumusan penjelasan.

Seluruh materi kemudian dikurasi dan diverifikasi ulang oleh penyusun sebelum diedarkan: setiap contoh 
kode dikompilasi dan dijalankan, struktur import diperiksa dengan go list, dan setiap perilaku yang dijanjikan 
di dalam modul diuji langsung terhadap PostgreSQL. Tanggung jawab atas isi modul sepenuhnya berada pada 
penyusun.

Praktik yang sama diharapkan dari Anda: AI boleh dipakai sebagai alat bantu, tetapi hasilnya wajib Anda 
periksa, Anda pahami, dan Anda pertanggungjawabkan sendiri.

---

### Rujukan

• Robert C. Martin, Clean Architecture: A Craftsman’s Guide to Software Structure and Design, Prentice 
Hall, 2017

• Artikel asli "The Clean Architecture" di blog.cleancoder.com

• Alistair Cockburn, Hexagonal Architecture (Ports and Adapters)

• Jeffrey Palermo, The Onion Architecture

• Effective Go, bagian Names dan Interfaces — go.dev/doc/effective_go

• Dokumentasi package log/slog — pkg.go.dev/log/slog