# MODUL PRAKTIKUM PEMROGRAMAN BACKEND LANJUT

**EDISI PUZZLE KHUSUS BAGIAN TESTING — bagian Swagger dan Docker tidak mengandung kesalahan**

| Program Studi | D4 Teknik Informatika — Fakultas Vokasi, Universitas Airlangga |
| --- | --- |
| Mata Kuliah | Praktikum Pemrograman Backend Lanjut (2 SKS) — Semester 5 |
| Alokasi Waktu | 100 menit praktikum terbimbing + 100 menit tugas mandiri |
| Persiapan di rumah | WAJIB sebelum praktikum: memasang Docker (Langkah 0) dan membuat database test (Langkah 6, bagian pertama) |

### Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini, mahasiswa diharapkan mampu:

1. Menjelaskan perbedaan unit test, integration test, dan end-to-end test, beserta trade-off kecepatan 
dan tingkat keyakinan masing-masing.

2. Menulis test di Go dengan package testing: table-driven test, subtest, t.Helper, t.Cleanup, serta 
membedakan white-box test dan black-box test.

3. Mengganti dependency dengan test double (fake) melalui interface, dan menguji endpoint Fiber tanpa 
membuka port jaringan memakai app.Test.

4. Menulis integration test terhadap database test yang terpisah, aman, dan terisolasi antar-test.

5. Menilai kualitas sebuah test suite dengan coverage, -shuffle, -race, dan mutation testing manual —
bukan hanya dengan melihat semua test hijau.

6. Mendokumentasikan API dengan OpenAPI (Swagger) memakai anotasi swaggo/swag dan menyajikan 
Swagger UI dari aplikasi Fiber.

7. Membungkus aplikasi menjadi Docker image dengan multi-stage build, lalu menjalankan seluruh 
sistem (API, worker, PostgreSQL, MongoDB, Redis) dengan docker compose.

#### Tiga topik, satu benang merah

Sampai Modul 11, cara kita memastikan aplikasi benar adalah menjalankannya lalu mencoba endpoint satu 
per satu dengan curl. Cara itu tidak dapat diulang setiap kali kode berubah, tidak dapat dibaca orang lain, dan 
hanya berjalan di laptop Anda.

Pertemuan ini menjawab ketiganya. Testing membuat pemeriksaan dapat diulang dengan satu perintah. 
Swagger membuat kontrak API dapat dibaca orang lain tanpa membuka kode. Docker membuat aplikasi 
berjalan sama persis di komputer mana pun. Ketiganya adalah syarat sebelum sebuah backend layak 
diserahkan ke tim lain atau ke server.

## A. Landasan Teori

### A.1 Test Adalah Alarm, Bukan Upacara

Bayangkan alarm asap di dapur. Alarm itu tidak membuat masakan lebih enak, dan sebagian besar waktu ia 
diam saja. Nilainya baru terasa pada satu detik ketika ada asap — dan nilainya NOL bila baterainya mati, 
walaupun lampunya tetap menyala hijau.

---

Test bekerja dengan cara yang sama. Test yang baik diam selama kode benar, dan berbunyi ketika seseorang 
— termasuk Anda sendiri tiga bulan lagi — merusak sesuatu. Kegagalan sebuah test bukan kabar buruk; kabar 
buruknya adalah bug yang lolos ke production tanpa satu pun test yang berbunyi. Karena itu pertanyaan 
terpenting tentang sebuah test bukan "apakah ia hijau?", melainkan "apakah ia AKAN merah bila kodenya 
salah?".

Pada Modul 9 dan 11 kita sudah membuktikan bahwa bug konkurensi dan bug kegagalan tidak terlihat oleh 
pemeriksaan manual. Kita menulis alat uji beban dan skrip pemeriksaan sendiri. Pertemuan ini menjadikan 
pemeriksaan itu bagian dari proyek: dijalankan dengan go test, oleh siapa pun, kapan pun.

### A.2 Piramida Test

| Jenis | Yang diuji | Dependency | Kecepatan | Di modul ini |
| --- | --- | --- | --- | --- |
| Unit test | Satu fungsi atau satu komponen | Tidak ada, atau diganti fake | Milidetik | Aturan murni, worker, ReviewService dengan fake |
| Integration test | Kode kita bersama sistem sungguhan | PostgreSQL sungguhan | Puluhan milidetik | Repository, transaction, endpoint KRS |
| End-to-end test | Seluruh sistem seperti dipakai pengguna | Semua: database, Redis, worker | Detik | Bagian C Modul 11, dan docker compose di B3 |

Bentuknya piramida karena jumlah idealnya: banyak unit test di dasar, lebih sedikit integration test di tengah, 
dan sedikit end-to-end test di puncak. Makin ke atas, test makin meyakinkan karena makin mirip kenyataan 
— tetapi makin lambat, makin rumit disiapkan, dan bila gagal makin sulit ditebak penyebabnya.

Tidak ada jenis yang menggantikan jenis lain. Unit test tidak dapat membuktikan bahwa FOR UPDATE benarbenar mengunci row di PostgreSQL. Integration test terlalu lambat untuk memeriksa setiap kombinasi angka 
pada aturan batas SKS.

### A.3 Testing di Go

Go menyediakan semuanya di library standar. Tidak perlu framework tambahan.

| Konsep | Aturannya | Mengapa penting |
| --- | --- | --- |
| File test | Nama berakhiran _test.go | Tidak ikut dikompilasi ke binary production |
| Fungsi test | func TestXxx(t *testing.T) — persis seperti ini | go test hanya mengenali bentuk ini; bentuk lain ditolak |
| t.Error / t.Errorf | Mencatat kegagalan, test TETAP berlanjut | Satu kali jalan memperlihatkan semua kegagalan |
| t.Fatal / t.Fatal | Mencatat kegagalan, test LANGSUNG berhenti | Untuk keadaan yang membuat langkah berikutnya tidak bermakna. Hanya boleh dipanggil dari goroutine test itu sendiri |
| t.Run(nama, fn) | Membuat subtest | Setiap baris table-driven test punya nama sendiri di output |

---

| Konsep | Aturannya | Mengapa penting |
| --- | --- | --- |
| t.Helper() | Menandai fungsi bantu | Nomor baris kegagalan menunjuk ke test, bukan ke dalam fungsi bantu |
| t.Cleanup(fn) | Mendaftarkan pembersihan | Dijalankan SETELAH test selesai, berhasil maupun gagal |
| TestMain(m *testing.M) | Satu per package, berjalan sebelum semua test | Tempat menyiapkan koneksi dan skema satu kali saja |

#### Table-driven test

Pola paling umum di Go: skenario ditulis sebagai baris-baris tabel, lalu satu perulangan menjalankan 
semuanya. Menambah skenario cukup dengan menambah satu baris, dan setiap baris memiliki nama yang 
muncul di output bila gagal. Anda akan menulis pola ini pada Langkah 1.

#### White-box dan black-box

File test boleh memakai package yang sama dengan kode yang diuji (package service) atau package dengan 
akhiran _test (package service_test). Yang pertama disebut white-box test: ia dapat memanggil fungsi yang 
tidak di-export. Yang kedua disebut black-box test: ia hanya dapat memakai apa yang di-export, persis seperti 
kode lain di luar package. Black-box test lebih tahan terhadap refactor karena tidak bergantung pada detail 
di dalam package.

#### Build tag

Baris //go:build integration di puncak file membuat file itu hanya ikut dikompilasi bila perintahnya 
memakai -tags=integration. Dengan cara ini go test ./... biasa tetap cepat dan dapat dijalankan tanpa 
database, sedangkan integration test dijalankan dengan sengaja.

### A.4 Test Double: Mengganti Dependency

Pilot tidak belajar mendarat darurat di pesawat sungguhan; ia memakai simulator. Simulator cukup mirip 
untuk melatih keputusan pilot, tetapi tidak ada nyawa yang dipertaruhkan. Test double adalah simulator 
untuk dependency: objek pengganti yang cukup mirip untuk menguji keputusan kode kita, tanpa MongoDB, 
tanpa jaringan, tanpa menunggu.

| Jenis | Cara kerja | Contoh |
| --- | --- | --- |
| Stub | Mengembalikan jawaban yang sudah ditentukan, tanpa logika | FindByID selalu mengembalikan kelas yang sama |
| Fake | Implementasi sungguhan yang disederhanakan | Repository ulasan yang menyimpan data di slice, lengkap dengan aturan "satu ulasan per kelas" |
| Mock | Mencatat dan memeriksa panggilan yang diterimanya | "Pastikan Create dipanggil tepat sekali dengan rating 5" |

Modul ini memakai fake, karena fake menguji perilaku dan bukan urutan panggilan, sehingga test tidak ikut 
rusak setiap kali implementasi di dalam service berubah.

---

Inilah hadiah dari keputusan Modul 4: service bergantung pada INTERFACE repository, bukan pada struct 
PostgreSQL atau MongoDB. Karena itu fake dapat dipasang tanpa mengubah satu baris pun kode service. 
Dua teknik Go yang akan Anda pakai:

• **Embedding interface.** Struct fake menyertakan interface yang ditirunya sebagai field tanpa nama. Fake 
otomatis "memiliki" semua method interface itu, sehingga kita cukup menulis method yang benarbenar dipakai. Method lain bernilai nil dan akan panic bila terpanggil — dan panic itu justru informasi 
berguna: kode memakai dependency di luar perkiraan.

• **Compile-time assertion.** var _ repository.ReviewRepository = (*fakeReviewRepo)(nil) tidak 
melakukan apa pun saat program berjalan. Gunanya hanya membuat compiler memeriksa bahwa fake 
benar-benar memenuhi interface, dan bila tidak, pesan error-nya muncul di baris itu.

Untuk endpoint, Fiber menyediakan app.Test(req, timeout): request dari package net/http/httptest 
dijalankan melalui seluruh middleware, route, dan error handler — persis seperti request sungguhan — tanpa 
membuka port jaringan. Gunakan timeout -1 untuk menonaktifkan batas waktunya; bawaannya hanya satu 
detik.

### A.5 Integration Test dengan Database

Integration test menulis dan menghapus data. Tiga aturan menjaga agar hal itu aman dan dapat diulang:

| Aturan | Cara menerapkannya | Yang dicegah |
| --- | --- | --- |
| Database terpisah | praktikum_backend_test, dan test MENOLAK berjalan bila nama database tidak berakhiran _test | Data di database development terhapus karena salah ketik konfigurasi |
| Skema selalu terbaru | TestMain menjalankan seluruh migration sebelum test pertama | Test lolos di laptop teman tetapi gagal di laptop Anda karena skema berbeda |
| Data milik masing-masing test | Setiap test membuat data sendiri dengan nama acak, lalu menghapusnya lewat t.Cleanup | Test saling bergantung: lolos bila dijalankan berurutan, gagal bila dijalankan sendirian |

Aturan ketiga adalah alasan kita tidak memakai TRUNCATE untuk mengosongkan tabel. Setiap test hanya 
menghapus row yang ia buat sendiri, berdasarkan id-nya. Database test boleh berisi apa pun dari test lain, 
dan hasilnya tetap sama.

### A.6 Mengukur Kualitas Test

Semua test hijau adalah syarat, bukan bukti. Empat alat berikut menjawab pertanyaan "apakah alarm ini 
masih bekerja?":

| Alat | Perintah | Yang diungkapnya |
| --- | --- | --- |
| Coverage | go test -cover, -coverprofile | Baris mana yang PERNAH dijalankan oleh test. Baris yang tidak pernah dijalankan pasti tidak diuji |

---

| Alat | Perintah | Yang diungkapnya |
| --- | --- | --- |
| Shuffle | go test -shuffle=on -count=5 | Test yang diam-diam bergantung pada urutan atau pada data test lain |
| Race detector | go test -race | Data race: dua goroutine mengakses variabel yang sama tanpa sinkronisasi |
| Mutation testing | Merusak kode production dengan sengaja, lalu menjalankan test | Test yang tetap hijau walaupun kodenya sudah salah |

**Coverage 100% tidak berarti benar.** Coverage hanya mengukur baris yang DIJALANKAN, bukan apakah 
hasilnya DIPERIKSA dengan teliti. Fungsi WithinCreditLimit hanya satu baris; satu test apa pun yang 
memanggilnya membuat coverage-nya 100%. Tetapi bila tidak ada skenario tepat di batas 24 SKS, mengganti 
<= menjadi < tidak akan membuat test mana pun gagal. Mutation testing menangkap hal semacam ini: rusak 
kodenya sedikit — satu operator, satu kata kunci — lalu lihat apakah ada test yang berbunyi. Mutation yang 
tetap lolos menunjukkan lubang di test suite.

**Catatan untuk pengguna Windows:** race detector membutuhkan cgo, sehingga di Windows memerlukan C 
compiler (gcc) yang terpasang. Bila belum ada, lewati -race di laptop Anda; pemeriksaan ini tetap dijalankan 
dosen.

### A.7 API Documentation dengan OpenAPI (Swagger)

Dokumentasi API adalah menu restoran. Pelanggan tidak perlu masuk ke dapur untuk tahu apa yang dapat 
dipesan, apa isinya, dan berapa harganya. Tanpa menu, setiap pelanggan harus bertanya ke koki — dan di 
dunia backend, "bertanya ke koki" berarti tim frontend membaca kode Anda atau mengirim pesan setiap kali 
ragu.

OpenAPI adalah format standar untuk menu tersebut: sebuah file JSON atau YAML yang menyebut setiap 
endpoint, parameter, bentuk request, bentuk response, dan cara autentikasinya. Swagger adalah nama lama 
spesifikasi itu (versi 2.0) sekaligus nama perangkat di sekitarnya, termasuk Swagger UI: halaman web yang 
membaca file spesifikasi lalu menampilkannya sebagai dokumentasi interaktif yang dapat dicoba langsung.

| Pendekatan | Cara kerja | Kelebihan | Risiko |
| --- | --- | --- | --- |
| Code-first (modul ini) | Anotasi ditulis sebagai komentar di atas handler; swag menghasilkan spesifikasi | Dokumentasi berada di sebelum kode yang dijelaskannya | Lupa menjalankan swag init setelah mengubah anotasi |
| Design-first | Spesifikasi ditulis tangan lebih dulu, kode menyusul | Kontrak disepakati sebelum coding | Spesifikasi dan kode mudah tidak sinkron |

swaggo/swag membaca komentar berawalan @ di atas fungsi. Karena handler kita berada di layer service 
(Modul 4), anotasinya ditulis di atas method service. Satu hal yang sering terlewat: swag tidak dapat 
menjelaskan fiber.Map, karena map tidak memiliki nama maupun bentuk tetap. Menulis dokumentasi 
memaksa setiap response memiliki tipe yang jelas — dan itu sendiri sudah meningkatkan kualitas kode.

**Keamanan:** Swagger UI di server production adalah peta lengkap yang diberikan gratis kepada penyerang. 
Karena itu kita hanya menyalakannya bila SWAGGER_ENABLED=true, dan mematikannya secara bawaan.

---

### A.8 Docker: Mengirim Dapur, Bukan Resep

"Di laptop saya jalan" adalah kalimat paling terkenal di dunia software. Aplikasi kita kini membutuhkan Go 
1.26, PostgreSQL 16, MongoDB 9.0, dan Redis, masing-masing dengan pengaturan tertentu. Menyerahkan 
kode saja kepada orang lain sama dengan menyerahkan resep: hasilnya bergantung pada dapur, kompor, 
dan bahan yang mereka punya. Docker memungkinkan kita mengirim dapurnya sekaligus.

| Istilah | Analogi | Penjelasan |
| --- | --- | --- |
| Image | Masakan beku dalam kemasan | Paket read-only berisi aplikasi beserta seluruh yang dibutuhkannya. Dibuat dari Dockerfile |
| Container | Masakan yang sedang dihangatkan dan disajikan | Image yang sedang berjalan. Satu image dapat dijalankan menjadi banyak container |
| Volume | Lemari es di luar dapur | Penyimpanan data di luar container. Container boleh dihapus; isi volume tetap ada |
| Network | Interkom antar-ruangan | Container dalam satu compose saling memanggil dengan NAMA service, misalnya postgres, bukan localhost |
| Docker Compose | Daftar menu satu meja | Satu file YAML yang menyebut seluruh container, network, dan volume sebuah sistem |

#### Multi-stage build

Image golang berisi compiler Go dan berukuran ratusan megabyte, padahal yang dibutuhkan untuk 
MENJALANKAN aplikasi hanya satu file binary. Multi-stage build memakai image besar untuk compile, lalu 
menyalin binary-nya saja ke image kecil. Hasilnya lebih kecil, lebih cepat dikirim, dan lebih aman: tidak ada 
compiler maupun source code yang dapat dimanfaatkan penyerang.

#### Layer cache

Setiap instruksi Dockerfile menghasilkan satu layer, dan Docker memakai ulang layer yang masukannya tidak 
berubah. Karena itu go.mod dan go.sum disalin dan diunduh LEBIH DULU, terpisah dari kode program. 
Mengubah satu baris kode hanya membangun ulang layer compile, tanpa mengunduh ulang seluruh 
dependency.

#### Tiga kesalahan Docker yang paling sering

• **Menyalin .env ke dalam image.** Siapa pun yang memegang sebuah image dapat membaca seluruh 
isinya, termasuk file yang "tersembunyi". Secret diberikan saat container dijalankan, bukan saat image 
dibuat. File .dockerignore memastikan .env tidak pernah ikut dikirim ke proses build, sehingga tidak 
dapat masuk ke layer mana pun — termasuk layer tahap build yang tersimpan di cache.

• **Memakai localhost di dalam container.** Di dalam container, localhost adalah container itu sendiri. 
PostgreSQL berada di container lain dan dipanggil dengan nama service-nya: DB_HOST=postgres.

• **Menganggap "container sudah jalan" berarti "siap".** PostgreSQL butuh beberapa detik setelah 
container-nya menyala sebelum dapat menerima koneksi. Healthcheck dan depends_on dengan 
condition: service_healthy membuat API menunggu sampai database benar-benar siap.

## B. Langkah Panduan

---

Lanjutkan proyek latihan-fiber dari Modul 11. Bagian B1 berisi puzzle; bagian B2 dan B3 dijamin benar dan 
dapat diikuti apa adanya.

### B.0 Cara Berburu Kesalahan di Dalam Test

| Gejala | Pertanyaan pertama | Alat |
| --- | --- | --- |
| go test menolak berjalan | Apa kata compiler atau vet, sampai baris terakhir pesannya? | go vet ./... |
| Test merah | Kode production yang salah, atau test-nya? Komentar dan Bagian A dijamin benar | Baca pesan kegagalan, lalu baca kode production yang diuji |
| Test hijau | Apakah test ini AKAN merah bila kodenya salah? | Uji mutation pada Bagian C |
| Hijau bila dijalankan sendirian, merah bila bersama test lain (atau sebaliknya) | Apa yang dipakai bersama antar-test? | go test -shuffle=on -count=5, go test -run NamaTest |
| Test "ok" tetapi terlalu cepat | Apakah test-nya benar-benar berjalan? | go test -v: hitung baris --- PASS |

#### LANGKAH 0 — Memasang Docker (dikerjakan sebelum praktikum)

File installer Docker berukuran besar. Selesaikan langkah ini di rumah, bukan di laboratorium.

#### 0.1 Windows — Docker Desktop

1. Syarat menurut dokumentasi Docker: Windows 10 64-bit versi 22H2 (build 19045) atau Windows 11 
64-bit versi 23H2 (build 22631) ke atas, RAM 8 GB, dan virtualization aktif di BIOS/UEFI. Docker 
Desktop memakai WSL 2 (versi 2.1.5 atau lebih baru).

2. Unduh Docker Desktop Installer.exe dari https://docs.docker.com/desktop/setup/install/windowsinstall/ lalu jalankan. Pada halaman Configuration, biarkan pilihan WSL 2 tercentang.

3. Setelah selesai, buka Docker Desktop dari Start menu dan terima subscription terms. Docker Desktop 
tidak menyala otomatis sesaat setelah dipasang.

#### 0.2 macOS — Docker Desktop

1. Docker Desktop mendukung macOS versi terbaru dan dua versi sebelumnya, dengan RAM minimal 4 
GB.

2. Unduh Docker.dmg yang sesuai prosesor Anda (Apple silicon atau Intel) dari 
https://docs.docker.com/desktop/setup/install/mac-install/, buka, lalu seret Docker ke folder 
Applications.

3. Buka Docker dari Applications dan pilih Accept pada perjanjian lisensi.

#### 0.3 Linux — Docker Engine (Ubuntu 22.04, 24.04, 26.04)

sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

---

Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

Agar perintah docker dapat dijalankan tanpa sudo, ikuti bagian "Manage Docker as a non-root user" pada 
halaman Linux post-installation steps di dokumentasi Docker, lalu logout dan login kembali.

#### 0.4 Pemeriksaan (semua sistem operasi)

docker version
docker compose version
docker run --rm hello-world

Ketiga perintah harus berhasil. Pesan "Hello from Docker!" pada perintah terakhir menandakan Docker dapat 
mengunduh image dan menjalankan container.

#### Lisensi Docker Desktop

Menurut dokumentasi Docker, Docker Desktop gratis untuk penggunaan pribadi, pendidikan, proyek open 
source non-komersial, dan usaha kecil (kurang dari 250 karyawan DAN pendapatan tahunan di bawah 10 juta 
dolar AS). Pemakaian di perkuliahan termasuk kategori pendidikan.

### BAGIAN B1 — TESTING (PUZZLE)

#### LANGKAH 1 — Unit Test untuk Aturan Murni

Kita mulai dari dasar piramida: fungsi murni yang tidak menyentuh database maupun Fiber. Ketiga file berikut 
berada di folder yang sama dengan kode yang diuji dan memakai package yang sama.

▸ **app/service/course_rules_test.go**

package service
import "testing"
// Table-driven test: setiap baris tabel adalah satu skenario. Menambah
// skenario cukup dengan menambah satu baris, tanpa menyalin kode assertion.
func TestWithinCreditLimit(t *testing.T) {
tests := []struct {
name   string
taken  int
adding int
want   bool
}{
{name: "KRS masih kosong", taken: 0, adding: 3, want: true},
{name: "masih jauh dari batas", taken: 12, adding: 3, want: true},
{name: "melewati batas satu SKS", taken: 22, adding: 3, want: false},
{name: "KRS sudah penuh", taken: 24, adding: 1, want: false},
}
for _, tt := range tests {
// t.Run membuat subtest. Bila satu baris gagal, baris lain tetap
// dijalankan dan namanya muncul di output, sehingga kita langsung
// tahu skenario mana yang rusak.
t.Run(tt.name, func(t *testing.T) {
got := WithinCreditLimit(tt.taken, tt.adding)
if got != tt.want {
t.Errorf("WithinCreditLimit(%d, %d) = %v, seharusnya %v",

---

```go
                    tt.taken, tt.adding, got, tt.want)
            }
        })
    }
}

func TestCreditsAfterSwap(t *testing.T) {
    tests := []struct {
        name                    string
        taken, leaving, joining int
        want                    int
    }{
        {name: "pindah ke kelas dengan SKS sama", taken: 18, leaving: 3, joining: 3, want: 18},
        {name: "pindah ke kelas yang lebih berat", taken: 18, leaving: 2, joining: 4, want: 20},
        {name: "pindah ke kelas yang lebih ringan", taken: 18, leaving: 4, joining: 2, want: 16},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := CreditsAfterSwap(tt.taken, tt.leaving, tt.joining)
            if got != tt.want {
                t.Errorf("CreditsAfterSwap(%d, %d, %d) = %d, seharusnya %d",
                    tt.taken, tt.leaving, tt.joining, got, tt.want)
            }
        })
    }
}
```

▸ **app/service/review_rules_test.go**

```go
package service

import (
    "slices"
    "testing"
)

func TestNormalizeTags(t testing.T) {
    tests := []struct {
        name string
        in   []string
        want []string
    }{
        {name: "huruf besar dan spasi di tepi", in: []string{" Tugas-Banyak ", "SANTAI"}, want: 
[]string{"tugas-banyak", "santai"}},
        {name: "duplikat setelah normalisasi", in: []string{"Seru", "seru", " SERU"}, want: 
[]string{"seru"}},
        {name: "string kosong dibuang", in: []string{"", "   ", "praktis"}, want: 
[]string{"praktis"}},
        {name: "urutan kemunculan pertama dipertahankan", in: []string{"b", "a", "B"}, want: 
[]string{"b", "a"}},
        {name: "input kosong", in: []string{}, want: []string{}},
        {name: "input nil", in: nil, want: []string{}},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := NormalizeTags(tt.in)
            // slices.Equal membandingkan isi dan urutan. Operator == tidak
            // dapat dipakai untuk slice di Go.
            if !slices.Equal(got, tt.want) {
                t.Errorf("NormalizeTags(%q) = %q, seharusnya %q", tt.in, got, tt.want)
            }
            // Hasil tidak boleh nil: response JSON harus berisi [] bukan null.
            if got == nil {
                t.Errorf("NormalizeTags(%q) mengembalikan nil", tt.in)
            }
        })
    }
}
```

---

▸ **app/service/notification_rules_test.go**

```go
package service

import (
    "errors"
    "strings"
    "testing"

    "latihan-fiber/app/model"
)

func TestBuildMessage(t *testing.T) {
    user := model.User{ID: 7, Username: "mhsuji", Email: "mhsuji@student.unair.ac.id"}
    event := model.EnrollmentEvent{
        UserID: 7, CourseID: 4, CourseCode: "IF302", CourseName: "Keamanan Informasi",
        FromCourseCode: "IF102", FromCourseName: "Basis Data Lanjut",
    }

    tests := []struct {
        eventType   string
        wantSubject string
    }{
        {model.EventEnrollmentCreated, "KRS: berhasil terdaftar di IF302 Keamanan Informasi"},
        {model.EventEnrollmentDropped, "KRS: keluar dari IF302 Keamanan Informasi"},
        {model.EventEnrollmentSwapped, "KRS: pindah dari IF102 Basis Data Lanjut ke IF302 Keamanan 
Informasi"},
    }

    for _, tt := range tests {
        t.Run(tt.eventType, func(t *testing.T) {
            msg, err := BuildMessage(tt.eventType, event, user)
            if err != nil {
                t.Fatalf("error tidak diharapkan: %v", err)
            }
            if msg.Subject != tt.wantSubject {
                t.Errorf("subject = %q, seharusnya %q", msg.Subject, tt.wantSubject)
            }
            if msg.To != user.Email {
                t.Errorf("to = %q, seharusnya %q", msg.To, user.Email)
            }
            if !strings.Contains(msg.Body, user.Username) {
                t.Errorf("body tidak menyebut username: %q", msg.Body)
            }
        })
    }

    t.Run("event tidak dikenal", func(t *testing.T) {
        _, err := BuildMessage("enrollment.unknown", event, user)
        if !errors.Is(err, errUnknownEvent) {
            t.Errorf("error = %v, seharusnya membungkus errUnknownEvent", err)
        }
    })
}
```

Jalankan dari folder proyek:

go test ./app/service/ -v

Flag -v menampilkan setiap test dan subtest beserta hasilnya. Tanpa -v, go test hanya mencetak satu baris 
"ok" atau rincian test yang gagal.

**LANGKAH 2 — Test Double untuk Repository**

---

ReviewService bergantung pada dua repository: ulasan (MongoDB) dan kelas (PostgreSQL). Untuk unit test, 
keduanya diganti fake yang menyimpan data di memory. File ini memakai package service_test — black-box 
— karena test yang memakainya pada Langkah 3 juga black-box.

```go
▸ app/service/fakes_test.go

  package service_test

  import (
      "context"
      "strconv"
      "sync"
      "time"

      "latihan-fiber/app/model"
      "latihan-fiber/app/repository"
  )

  // Pastikan di waktu compile bahwa fake memenuhi interface yang ditiru.
  // Bila suatu hari interface berubah, baris ini yang pertama kali gagal,
  // bukan test yang memakainya.
  var (
      _ repository.ReviewRepository = (*fakeReviewRepo)(nil)
      _ repository.CourseRepository = (*fakeCourseRepo)(nil)
  )

  // fakeReviewRepo menyimpan ulasan di memory, menggantikan MongoDB.
  //
  // Mutex diperlukan karena Fiber melayani request di goroutine yang berbeda.
  type fakeReviewRepo struct {
      repository.ReviewRepository // method lain: panic bila terpanggil

      mu      sync.Mutex
      reviews []model.Review
  }

  func newFakeReviewRepo() *fakeReviewRepo {
      return &fakeReviewRepo{}
  }

  func (f *fakeReviewRepo) Create(_ context.Context, r model.Review) (model.Review, error) {
      f.mu.Lock()
      defer f.mu.Unlock()

      // Meniru unique index course_user_unique di MongoDB.
      for _, existing := range f.reviews {
          if existing.CourseID == r.CourseID && existing.UserID == r.UserID {
              return model.Review{}, repository.ErrDuplicate
          }
      }
      r.ID = strconv.Itoa(len(f.reviews) + 1)
      r.CreatedAt = time.Now()
      r.UpdatedAt = r.CreatedAt
      if r.Tags == nil {
          r.Tags = []string{}
      }
      r.Replies = []model.Reply{}
      f.reviews = append(f.reviews, r)
      return r, nil
  }

  func (f *fakeReviewRepo) FindByCourse(_ context.Context, courseID int) ([]model.Review, error) {
      f.mu.Lock()
      defer f.mu.Unlock()

      result := []model.Review{}
      for i := len(f.reviews) - 1; i >= 0; i-- {
          if f.reviews[i].CourseID == courseID {
              result = append(result, f.reviews[i])
          }
      }
```

---

```go
    return result, nil
}

// fakeCourseRepo hanya mengisi dua method yang dipakai ReviewService.
type fakeCourseRepo struct {
    repository.CourseRepository

    courses  map[int]model.Course
    enrolled map[[2]int]bool // {courseID, userID}
}

func (f *fakeCourseRepo) FindByID(_ context.Context, id int) (model.Course, error) {
    c, ok := f.courses[id]
    if !ok {
        return model.Course{}, repository.ErrNotFound
    }
    return c, nil
}

func (f *fakeCourseRepo) IsEnrolled(_ context.Context, courseID, userID int) (bool, error) {
    return f.enrolled[[2]int{courseID, userID}], nil
}
```

#### LANGKAH 3 — Component Test untuk Endpoint Ulasan

Test berikut menyusun aplikasi lengkap dengan config.NewApp — middleware, route, dan error handler yang 
SAMA dengan production — tetapi repository-nya diganti fake. Yang diperiksa hanya hal yang terlihat dari 
luar: status code dan isi response.

▸ **app/service/review_service_test.go**

package service_test
import (
"encoding/json"
"io"
"log/slog"
"net/http"
"net/http/httptest"
"strconv"
"strings"
"testing"
"time"
"github.com/gofiber/fiber/v2"
"latihan-fiber/app/model"
"latihan-fiber/app/service"
"latihan-fiber/config"
"latihan-fiber/helper"
"latihan-fiber/route"
)
// Test di file ini memakai package service_test (black-box): ia hanya dapat
// memakai apa yang di-export oleh package service, persis seperti kode lain
// di luar package. Yang diuji adalah perilaku yang terlihat dari luar —
// status code dan isi response — bukan detail di dalam service.
const (
courseBackend = 1 // kedua mahasiswa terdaftar di kelas ini
courseOther   = 2 // tidak ada yang terdaftar di kelas ini
studentA      = 7
studentB      = 8
)
// sharedReviews menampung ulasan selama test berjalan.
var sharedReviews = newFakeReviewRepo()
type testEnv struct {

---

```go
    app *fiber.App
    jwt *helper.JWTManager
}

// newTestEnv menyusun aplikasi lengkap — middleware, route, dan error
// handler yang SAMA dengan production — tetapi repository-nya diganti fake.
// Setiap test memanggil fungsi ini sendiri sehingga mendapat fake yang baru.
func newTestEnv(t *testing.T) testEnv {
    t.Helper()

    reviews := sharedReviews
    courses := &fakeCourseRepo{
        courses: map[int]model.Course{
            courseBackend: {ID: courseBackend, Code: "IF101", Name: "Pemrograman Backend Lanjut"},
            courseOther:   {ID: courseOther, Code: "IF102", Name: "Basis Data Lanjut"},
        },
        enrolled: map[[2]int]bool{{courseBackend, studentA}: true, {courseBackend, studentB}: true},
    }

    jwtManager := helper.NewJWTManager("secret-khusus-test-minimal-32-karakter", "test", time.Minute)
    perms := helper.NewPermissionSet(map[string][]string{"admin": {"review:moderate"}})

    app := config.NewApp(slog.New(slog.NewTextHandler(io.Discard, nil)), route.Dependencies{
        JWT:           jwtManager,
        Permissions:   perms,
        ReviewService: service.NewReviewService(reviews, courses, perms),
    })

    return testEnv{app: app, jwt: jwtManager}
}

// do mengirim request ke aplikasi TANPA membuka port jaringan. app.Test
// menjalankan seluruh rantai middleware dan handler secara langsung.
func (e testEnv) do(t *testing.T, userID int, method, path, body string) (int, map[string]any) {
    t.Helper()

    token, err := e.jwt.GenerateAccessToken(model.AuthUser{UserID: userID, Username: "mhs" + 
strconv.Itoa(userID), Role: "user"})
    if err != nil {
        t.Fatalf("membuat token: %v", err)
    }

    req := httptest.NewRequest(method, path, strings.NewReader(body))
    req.Header.Set("Authorization", "Bearer "+token)
    req.Header.Set("Content-Type", "application/json")

    resp, err := e.app.Test(req, -1) // -1: tanpa batas waktu
    if err != nil {
        t.Fatalf("%s %s: %v", method, path, err)
    }
    defer resp.Body.Close()

    var parsed map[string]any
    if err := json.NewDecoder(resp.Body).Decode(&parsed); err != nil {
        t.Fatalf("%s %s: response bukan JSON: %v", method, path, err)
    }
    return resp.StatusCode, parsed
}

const validReview = `{"rating": 5, "comment": "Materinya runtut dan contohnya nyata.", "tags": 
["Seru", "seru"]}`

func TestListReviews_NewCourseIsEmpty(t *testing.T) {
    env := newTestEnv(t)

    status, body := env.do(t, studentA, http.MethodGet, "/api/v1/courses/1/reviews", "")
    if status != http.StatusOK {
        t.Fatalf("status = %d, seharusnya 200", status)
    }
    if data := body["data"].([]any); len(data) != 0 {
        t.Errorf("jumlah ulasan = %d, seharusnya 0", len(data))
```

---

```go
    }
}

func TestCreateReview_Success(t *testing.T) {
    env := newTestEnv(t)

    status, body := env.do(t, studentA, http.MethodPost, "/api/v1/courses/1/reviews", validReview)
    if status != http.StatusCreated {
        t.Fatalf("status = %d, seharusnya 201 (body: %v)", status, body)
    }
    data := body["data"].(map[string]any)
    if tags := data["tags"].([]any); len(tags) != 1 || tags[0] != "seru" {
        t.Errorf("tags = %v, seharusnya [seru] setelah dinormalisasi", tags)
    }

    _, list := env.do(t, studentA, http.MethodGet, "/api/v1/courses/1/reviews", "")
    if n := len(list["data"].([]any)); n != 1 {
        t.Errorf("jumlah ulasan setelah dibuat = %d, seharusnya 1", n)
    }
}

func TestCreateReview_Rejected(t *testing.T) {
    tests := []struct {
        name       string
        path       string
        body       string
        wantStatus int
        wantCode   string
    }{
        {"bukan peserta kelas", "/api/v1/courses/2/reviews", validReview, http.StatusForbidden, 
"NOT_ENROLLED"},
        {"kelas tidak ada", "/api/v1/courses/99/reviews", validReview, http.StatusNotFound, 
"NOT_FOUND"},
        {"rating di luar 1..5", "/api/v1/courses/1/reviews", `{"rating": 9, "comment": "Komentar yang 
cukup panjang."}`, http.StatusUnprocessableEntity, "VALIDATION_ERROR"},
        {"body bukan JSON", "/api/v1/courses/1/reviews", `{rating:`, http.StatusBadRequest, 
"BAD_REQUEST"},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            env := newTestEnv(t)
            status, body := env.do(t, studentA, http.MethodPost, tt.path, tt.body)
            if status != tt.wantStatus || body["code"] != tt.wantCode {
                t.Errorf("dapat %d %v, seharusnya %d %s", status, body["code"], tt.wantStatus, 
tt.wantCode)
            }
        })
    }
}

func TestCreateReview_Twice(t *testing.T) {
    env := newTestEnv(t)

    if status, _ := env.do(t, studentB, http.MethodPost, "/api/v1/courses/1/reviews", validReview); 
status != http.StatusCreated {
        t.Fatalf("ulasan pertama: status = %d, seharusnya 201", status)
    }
    status, body := env.do(t, studentB, http.MethodPost, "/api/v1/courses/1/reviews", validReview)
    if status != http.StatusConflict || body["code"] != "ALREADY_REVIEWED" {
        t.Errorf("ulasan kedua: dapat %d %v, seharusnya 409 ALREADY_REVIEWED", status, body["code"])
    }
}
```

#### LANGKAH 4 — White-Box Test untuk Pemetaan Error

translateReviewError adalah fungsi kecil yang sangat menentukan: ia memutuskan status code setiap 
kegagalan. Fungsi ini tidak di-export.

▸ **app/service/review_errors_test.go**

---

```javascript
package service_test

import (
    "errors"
    "fmt"
    "testing"

    "latihan-fiber/app/repository"
    "latihan-fiber/app/service"
    "latihan-fiber/helper"
)

// Test ini memastikan setiap
// error dari repository berubah menjadi response yang
// error yang sudah dibungkus dengan fmt.Errorf("...:
func TestTranslateReviewError(t *testing.T) {
    tests := []struct {
        err          error
        wantStatus int
        wantCode   string
    }{
        {repository.ErrInvalidID, 400, helper.CodeBad}
        {repository.ErrNotFound, 404, helper.CodeNotFound}
        {repository.ErrDuplicate, 409, "ALREADY_REVIEW"}
        {repository.ErrNotOwner, 403, helper.CodeForb}
        {repository.ErrOwnReview, 409, "OWN_REVIEW"},
        {repository.ErrAlreadyVoted, 409, "ALREADY_VOTED"}
        {repository.ErrReplyLimit, 409, "REPLY_LIMIT"}
        {fmt.Errorf("lapisan luar: %w", repository.Err)
        {errors.New("koneksi MongoDB putus"), 500, he}
    }

    for _, tt := range tests {
        t.Run(tt.err.Error(), func(t *testing.T) {
            var appErr *helper.AppError
            if !errors.As(service.translateReviewError)
                t.Fatalf("hasil bukan *helper.AppError")
            }
            if appErr.Status != tt.wantStatus || appErr
                t.Errorf("dapat %d %s, seharusnya %d",
tt.wantCode)
            }
        })
    }
}
```

````
```javascript
tepat - termasuk
{%w", err}.

request},
bound},
RED"},
hidden},

RED"},

Duplicate), 409, "ALREADY_REVIEWED"},
per.CodeInternal},

(tt.err), &appErr) {
}
```

err.Code != tt.wantCode {
"", appErr.Status, appErr.Code, tt.wantStatus,
```
````

LANGKAH 5 — Unit Test untuk Worker, lalu Mengukur Test Suite

Worker dari Modul 11 juga dapat diuji tanpa Redis dan tanpa database, selama skenarionya berhenti sebelum transaction dimulai.

```
- app/service/notification_worker_test.go
```

```javascript
package service

import (
    "context"
    "encoding/json"
    "io"
    "log/slog"
    "testing"

    "github.com/hibiken/asynq"

    "latihan-fiber/app/model"
    "latihan-fiber/app/repository"
)

// fakeUsers memenuhi repository.UserRepository dengan cara embedding
// interface. Hanya FindByID yang benar-benar diisi; method lain berasal dari
```

---

```go
// interface yang di-embed dan bernilai nil, sehingga test akan PANIC bila
// kode yang diuji memanggilnya. Itu disengaja: panic tersebut memberi tahu
// bahwa kode memakai dependency di luar yang kita perkirakan.
type fakeUsers struct {
    repository.UserRepository
    users map[int]model.User
}

func (f *fakeUsers) FindByID(_ context.Context, id int) (model.User, error) {
    u, ok := f.users[id]
    if !ok {
        return model.User{}, repository.ErrNotFound
    }
    return u, nil
}

func newTask(t *testing.T, eventType string, event any) *asynq.Task {
    t.Helper()
    payload, err := json.Marshal(event)
    if err != nil {
        t.Fatalf("menyusun payload event: %v", err)
    }
    job, err := json.Marshal(model.NotificationJob{OutboxID: 1, EventType: eventType, Payload: 
payload})
    if err != nil {
        t.Fatalf("menyusun job: %v", err)
    }
    return asynq.NewTask(model.TaskSendNotification, job)
}

// Seluruh skenario di bawah ini berhenti SEBELUM worker menyentuh
// transaction dan mailer. Karena itu tx dan mailer boleh nil: test ini
// murni unit test, tanpa database dan tanpa Redis.
func TestHandleSend_PermanentFailures(t *testing.T) {
    worker := NewNotificationWorker(
        &fakeUsers{users: map[int]model.User{7: {ID: 7, Username: "mhsuji", Email: 
"mhsuji@student.unair.ac.id"}}},
        nil, nil, nil,
        slog.New(slog.NewTextHandler(io.Discard, nil)),
    )

    tests := []struct {
        name string
        task *asynq.Task
    }{
        {name: "payload task bukan JSON", task: asynq.NewTask(model.TaskSendNotification, 
[]byte("bukan json"))},
        {name: "user sudah dihapus", task: newTask(t, model.EventEnrollmentCreated, 
model.EnrollmentEvent{UserID: 99})},
        {name: "jenis event tidak dikenal", task: newTask(t, "enrollment.unknown", 
model.EnrollmentEvent{UserID: 7})},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := worker.HandleSend(context.Background(), tt.task)
            // Asynq memeriksa SkipRetry dengan errors.Is, maka test juga
            // harus memeriksa dengan cara yang sama.
            if err != asynq.SkipRetry {
                t.Errorf("error = %v, seharusnya membungkus asynq.SkipRetry", err)
            }
        })
    }
}
```

Sekarang jalankan seluruh unit test, lalu ukur kualitasnya:

# seluruh unit test di semua package
go test ./...
# coverage per fungsi
go test -coverprofile=coverage.out ./app/service/ go tool cover -func=coverage.out
# laporan coverage berwarna di browser
go tool cover -html=coverage.out
# urutan acak, diulang lima kali
go test -shuffle=on -count=5 ./app/service/
# race detector (lihat catatan Windows di A.6)
go test -race ./app/service/

Tambahkan coverage.out ke .gitignore. Pada laporan HTML, baris hijau pernah dijalankan oleh test dan baris 
merah tidak pernah. Perhatikan bahwa banyak fungsi di service masih merah — sebagian ditutup oleh 
integration test, sebagian menjadi Tugas Mandiri.

#### LANGKAH 6 — Database Test dan TestMain

Buat database test satu kali saja (bagian ini termasuk persiapan di rumah):

psql -U postgres -c "CREATE DATABASE praktikum_backend_test;"

Simpan konfigurasinya di folder proyek. Seperti .env, file ini tidak boleh di-commit:

**▸.env.test**

# Dipakai HANYA oleh integration test. Nama database WAJIB berakhiran _test;
# test menolak berjalan pada database lain agar data di database development aman.
TEST_DATABASE_URL=postgres://postgres:postgres@localhost:5432/praktikum_backend_test?sslmode=disable

Integration test ditempatkan di folder tersendiri, tests/integration, karena ia menguji beberapa package 
sekaligus: repository, service, route, dan config. File pertama menyiapkan segalanya:

▸ **tests/integration/main_test.go**

//go:build integration
// Package integration_test berisi integration test: test yang berbicara
// dengan PostgreSQL sungguhan. Baris go:build di atas membuat file ini
// HANYA ikut dikompilasi bila perintahnya memakai -tags=integration,
// sehingga "go test ./..." biasa tetap cepat dan tidak butuh database.
package integration_test
import (
"context"
"crypto/rand"
"encoding/hex"
"fmt"
"os"
"path/filepath"
"slices"
"strings"
"testing"
"time"
"github.com/jackc/pgx/v5/pgxpool"
"github.com/joho/godotenv"
"latihan-fiber/app/model"
)
// pool dipakai bersama oleh seluruh test di package ini.
var pool *pgxpool.Pool
// TestMain berjalan SEKALI sebelum seluruh test di package ini. Ia

---

```go
// menyiapkan koneksi dan skema, lalu memanggil m.Run() untuk menjalankan
// test satu per satu.
func TestMain(m *testing.M) {
    // Lokasi relatif terhadap folder package ini: tests/integration.
    _ = godotenv.Load(filepath.Join("..", "..", ".env.test"))

    dsn := os.Getenv("TEST_DATABASE_URL")
    if dsn != "" {
        fmt.Println("TEST_DATABASE_URL tidak diisi: integration test dilewati")
        os.Exit(0)
    }

    cfg, err := pgxpool.ParseConfig(dsn)
    if err != nil {
        fmt.Println("TEST_DATABASE_URL tidak valid:", err)
        os.Exit(1)
    }

    // PENGAMAN. Integration test menulis dan menghapus data. Test hanya
    // boleh berjalan pada database yang namanya berakhiran _test, agar
    // salah ketik pada .env.test tidak pernah menyentuh database development.
    if !strings.HasSuffix(cfg.ConnConfig.Database, "_test") {
        fmt.Printf("menolak berjalan: database %q tidak berakhiran _test\n", cfg.ConnConfig.Database)
        os.Exit(1)
    }

    // Cukup koneksi agar test konkurensi benar-benar berjalan serentak.
    cfg.MaxConns = 1

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    pool, err = pgxpool.NewWithConfig(ctx, cfg)
    if err == nil {
        err = pool.Ping(ctx)
    }
    if err != nil {
        fmt.Println("gagal terhubung ke database test:", err)
        os.Exit(1)
    }

    if err := applyMigrations(ctx); err != nil {
        fmt.Println("gagal menjalankan migration:", err)
        os.Exit(1)
    }

    code := m.Run()
    pool.Close()
    os.Exit(code)
}

// applyMigrations menjalankan seluruh file migrations/*.sql berurutan.
// Semua migration kita ditulis dengan IF NOT EXISTS dan ON CONFLICT,
// sehingga aman dijalankan berulang kali.
func applyMigrations(ctx context.Context) error {
    files, err := filepath.Glob(filepath.Join("..", "..", "migrations", "*.sql"))
    if err != nil {
        return err
    }
    slices.Sort(files)
    for _, f := range files {
        sql, err := os.ReadFile(f)
        if err != nil {
            return err
        }
        if _, err := pool.Exec(ctx, string(sql)); err != nil {
            return fmt.Errorf("%s: %w", filepath.Base(f), err)
        }
    }
    return nil
}
```

---

```go
// uniqueSuffix menghasilkan akhiran acak agar data milik setiap test tidak
// pernah bertabrakan dengan data test lain, termasuk saat dijalankan ulang.
func uniqueSuffix(t *testing.T) string {
    t.Helper()
    b := make([]byte, 4)
    if _, err := rand.Read(b); err != nil {
        t.Fatalf("membuat akhiran acak: %v", err)
    }
    return hex.EncodeToString(b)
}

// seedStudent membuat satu mahasiswa khusus untuk test yang memanggilnya.
//
// t.Cleanup mendaftarkan pembersihan yang dijalankan SETELAH test selesai
// — berhasil maupun gagal. Seluruh data turunannya (enrollments,
// notifications) ikut terhapus lewat ON DELETE CASCADE.
func seedStudent(t *testing.T) model.User {
    t.Helper()
    ctx := context.Background()
    s := uniqueSuffix(t)

    u := model.User{Username: "it_" + s, Email: "it_" + s + "@student.unair.ac.id", Role: "user"}
    err := pool.QueryRow(ctx,
        `INSERT INTO users (username, email, password, role) VALUES ($1, $2, '!', 'user') RETURNING 
id`,
        u.Username, u.Email).Scan(&u.ID)
    if err != nil {
        t.Fatalf("seed mahasiswa: %v", err)
    }

    t.Cleanup(func() {
        _, _ = pool.Exec(context.Background(),
            `DELETE FROM outbox WHERE (payload->>'user_id')::INT = $1`, u.ID)
        _, _ = pool.Exec(context.Background(), `DELETE FROM users WHERE id = $1`, u.ID)
    })
    return u
}

// seedCourse membuat satu kelas khusus untuk test yang memanggilnya.
func seedCourse(t *testing.T, credits, quota int) model.Course {
    t.Helper()
    ctx := context.Background()

    c := model.Course{Code: "IT" + uniqueSuffix(t), Name: "Kelas Uji", Credits: credits, Quota: 
quota}
    err := pool.QueryRow(ctx,
        `INSERT INTO courses (code, name, credits, quota) VALUES ($1, $2, $3, $4) RETURNING id`,
        c.Code, c.Name, c.Credits, c.Quota).Scan(&c.ID)
    if err != nil {
        t.Fatalf("seed kelas: %v", err)
    }

    defer func() {
        _, _ = pool.Exec(context.Background(), `DELETE FROM courses WHERE id = $1`, c.ID)
    }()
    return c
}
```

#### LANGKAH 7 — Integration Test untuk Repository dan Transaction

Test berikut memeriksa jaminan yang tidak mungkin dibuktikan dengan fake: UPDATE bersyarat benar-benar 
berhenti di kuota, UNIQUE constraint benar-benar menolak duplikat, rollback benar-benar membatalkan 
outbox, dan ON CONFLICT benar-benar mencegah claim ganda.

▸ **tests/integration/course_repository_test.go**
//go:build integration
package integration_test

---

```go
import (
    "context"
    "errors"
    "testing"

    "latihan-fiber/app/model"
    "latihan-fiber/app/repository"
)

func TestIncrementEnrolled_StopsAtQuota(t *testing.T) {
    ctx := context.Background()
    course := seedCourse(t, 3, 2)
    repo := repository.NewCourseRepository(pool)

    for i := 1; i <= 2; i++ {
        if _, err := repo.IncrementEnrolled(ctx, course.ID); err != nil {
            t.Fatalf("kursi ke-%d: error tidak diharapkan: %v", i, err)
        }
    }

    _, err := repo.IncrementEnrolled(ctx, course.ID)
    if !errors.Is(err, repository.ErrCourseFull) {
        t.Fatalf("kursi ke-3: error = %v, seharusnya ErrCourseFull", err)
    }

    got, err := repo.FindByID(ctx, course.ID)
    if err != nil {
        t.Fatalf("FindByID: %v", err)
    }
    if got.EnrolledCount != 2 {
        t.Errorf("enrolled_count = %d, seharusnya 2", got.EnrolledCount)
    }
}

func TestInsertEnrollment_Duplicate(t *testing.T) {
    ctx := context.Background()
    course := seedCourse(t, 3, 40)
    student := seedStudent(t)
    repo := repository.NewCourseRepository(pool)

    if err := repo.InsertEnrollment(ctx, course.ID, student.ID); err != nil {
        t.Fatalf("pendaftaran pertama: %v", err)
    }
    err := repo.InsertEnrollment(ctx, course.ID, student.ID)
    if !errors.Is(err, repository.ErrDuplicate) {
        t.Errorf("pendaftaran kedua: error = %v, seharusnya ErrDuplicate", err)
    }
}

// Transaction yang gagal harus membatalkan SEMUA langkahnya, termasuk
// catatan di outbox. Inilah jaminan yang menjadi dasar pola outbox Modul 11.
func TestWithTx_RollsBackEveryStep(t *testing.T) {
    ctx := context.Background()
    course := seedCourse(t, 3, 40)
    student := seedStudent(t)

    courses := repository.NewCourseRepository(pool)
    outbox := repository.NewOutboxRepository(pool)
    txm := repository.NewTxManager(pool)

    errStop := errors.New("gagal yang disengaja")
    err := txm.WithTx(ctx, func(tx repository.DBTX) error {
        if _, err := courses.WithTx(tx).IncrementEnrolled(ctx, course.ID); err != nil {
            return err
        }
        if err := outbox.WithTx(tx).Insert(ctx, model.EventEnrollmentCreated,
            model.EnrollmentEvent{UserID: student.ID, CourseID: course.ID}); err != nil {
            return err
        }
        return errStop
    })
    if !errors.Is(err, errStop) {
```

---

```go
        t.Fatalf("WithTx: error = %v, seharusnya errStop", err)
    }

    got, _ := courses.FindByID(ctx, course.ID)
    if got.EnrolledCount != 0 {
        t.Errorf("enrolled_count = %d, seharusnya 0 setelah rollback", got.EnrolledCount)
    }
    var events int
    _ = pool.QueryRow(ctx, `SELECT COUNT(*) FROM outbox WHERE (payload->>'user_id')::INT = $1`,
        student.ID).Scan(&events)
    if events != 0 {
        t.Errorf("baris outbox = %d, seharusnya 0 setelah rollback", events)
    }
}

func TestClaim_OnlyOnce(t *testing.T) {
    ctx := context.Background()
    student := seedStudent(t)
    repo := repository.NewNotificationRepository(pool)

    var outboxID int64
    err := pool.QueryRow(ctx,
        `INSERT INTO outbox (event_type, payload) VALUES ($1, jsonb_build_object('user_id', $2::INT)) 
RETURNING id`,
        model.EventEnrollmentCreated, student.ID).Scan(&outboxID)
    if err != nil {
        t.Fatalf("seed outbox: %v", err)
    }

    n := model.Notification{OutboxID: outboxID, UserID: student.ID, Channel: "email", Subject: "s", 
Body: "b"}
    first, err := repo.Claim(ctx, n)
    if err != nil || !first {
        t.Fatalf("claim pertama = %v, %v; seharusnya true, nil", first, err)
    }
    second, err := repo.Claim(ctx, n)
    if err != nil || second {
        t.Errorf("claim kedua = %v, %v; seharusnya false, nil", second, err)
    }
}
```

#### LANGKAH 8 — Integration Test untuk Endpoint KRS

Puncak bagian testing: endpoint POST /courses/:id/enroll diuji bersama PostgreSQL sungguhan, termasuk 
versi otomatis dari uji beban batas SKS pada Modul 9.

▸ **tests/integration/enroll_api_test.go**

//go:build integration
package integration_test
import (
"context"
"encoding/json"
"io"
"log/slog"
"net/http"
"net/http/httptest"
"strconv"
"sync"
"testing"
"time"
"github.com/gofiber/fiber/v2"
"latihan-fiber/app/model"
"latihan-fiber/app/repository"
"latihan-fiber/app/service"
"latihan-fiber/config"
"latihan-fiber/helper"

---

```javascript
    "latihan-fiber/route"
)

// api adalah aplikasi lengkap yang memakai PostgreSQL
// dengan production hanya satu: database-nya praktis
type api struct {
    app *fiber.App
    jwt *helper.JWTManager
}

func newAPI(t *testing.T) api {
    t.Helper()

    raw, err := repository.NewRoleRepository(pool).Load()
    if err != nil {
        t.Fatalf("memuat permission: %v", err)
    }
    perms := helper.NewPermissionSet(raw)
    jwtManager := helper.NewJWTManager("secret-khusus")

    courseService := service.NewCourseService(
        repository.NewCourseRepository(pool),
        repository.NewOutboxRepository(pool),
        repository.NewTxManager(pool),
    )

    app := config.NewApp(slog.New(slog.NewTextHandler,
        Pool:           pool,
        JWT:            jwtManager,
        Permissions:    permits,
        CourseService: courseService,
    ))
    return api{app: app, jwt: jwtManager}
}

// enroll mengirim POST /courses/:id/enroll atas nama
// mengembalikan status code beserta field "code" paal
func (a api) enroll(t *testing.T, student model.User)
    t.Helper()

    token, err := a.jwt.GenerateAccessToken(model.AuthenticateStudent.Username, Role: "user"))
    if err != nil {
        t.Errorf("membuat token: %v", err)
        return 0, ""
    }

    req := httptest.NewRequest(http.MethodPost, "/api/nil")
    req.Header.Set("Authorization", "Bearer "+token)
    req.Header.Set("Content-Type", "application/json")

    resp, err := a.app.Test(req, -1)
    if err != nil {
        // t.Errorf, bukan t.Fatalf: fungsi ini juga
        // goroutine, dan t.Fatalf hanya boleh dipang
        t.Errorf("request enroll: %v", err)
        return 0, ""
    }
    defer resp.Body.Close()

    var body struct {
        Code string `json:"code"`
    }
    _ = json.NewDecoder(resp.Body).Decode(&body)
    return resp.StatusCode, body.Code
}

func countRows(t *testing.T, sql string, args ...any)
    t.Helper()
    var n int
    if err := pool.QueryRow(context.Background(), sql
```

```java
import sungguhan. Bedanya
import m_backend_test.

public void Permissions(context.Background())

public test-minimal-32-karakter", "test", time.Minute)

public io.Discard, nil)), route.Dependencies{

public student dan
    response.
    courseID int) (int, string) {

    User{UserID: student.ID, Username:

v1/courses/"+strconv.Itoa(courseID)+"/enroll",

ipanggil dari
il dari goroutine test.


int {

    args...).Scan(&n); err != nil {
```

---

```go
        t.Fatalf("query %q: %v", sql, err)
    }
    return n
}

func TestEnrollEndpoint_WritesOutboxOnlyOnSuccess(t *testing.T) {
    a := newAPI(t)
    course := seedCourse(t, 3, 40)
    student := seedStudent(t)

    if status, _ := a.enroll(t, student, course.ID); status != http.StatusCreated {
        t.Fatalf("pendaftaran pertama: status = %d, seharusnya 201", status)
    }
    if status, code := a.enroll(t, student, course.ID); status != http.StatusConflict || code != 
"ALREADY_ENROLLED" {
        t.Fatalf("pendaftaran kedua: dapat %d %s, seharusnya 409 ALREADY_ENROLLED", status, code)
    }

    events := countRows(t,
        `SELECT COUNT(*) FROM outbox WHERE (payload->>'user_id')::INT = $1 AND event_type = $2`,
        student.ID, model.EventEnrollmentCreated)
    if events != 1 {
        t.Errorf("event enrollment.created = %d, seharusnya 1 (pendaftaran yang gagal tidak boleh 
meninggalkan jejak)", events)
    }
}

// Satu mahasiswa mengirim sepuluh pendaftaran SERENTAK ke sepuluh kelas
// 3 SKS. Batasnya 24 SKS, maka tepat delapan yang boleh berhasil.
// Test ini adalah versi otomatis dari uji beban mode credits pada Modul 9.
func TestEnrollEndpoint_ConcurrentCreditLimit(t *testing.T) {
    a := newAPI(t)
    student := seedStudent(t)

    const attempts = 10
    courses := make([]model.Course, attempts)
    for i := range courses {
        courses[i] = seedCourse(t, 3, 40)
    }

    var (
        wg      sync.WaitGroup
        mu      sync.Mutex
        results = map[int]int{}
        start   = make(chan struct{})
    )
    for _, c := range courses {
        wg.Add(1)
        go func(courseID int) {
            defer wg.Done()
            <-start // tunggu aba-aba agar semua request berangkat bersamaan
            status, _ := a.enroll(t, student, courseID)
            mu.Lock()
            results[status]++
            mu.Unlock()
        }(c.ID)
    }
    close(start) // aba-aba: semua goroutine dilepas pada saat yang sama
    wg.Wait()

    maxCourses := service.MaxCreditsPerSemester / 3
    if results[http.StatusCreated] != maxCourses {
        t.Errorf("berhasil = %d, seharusnya %d (hasil lengkap: %v)", results[http.StatusCreated], 
maxCourses, results)
    }
    enrolled := countRows(t, `SELECT COUNT(*) FROM enrollments WHERE user_id = $1`, student.ID)
    if enrolled != maxCourses {
        t.Errorf("baris enrollments = %d, seharusnya %d", enrolled, maxCourses)
    }
}
```

Jalankan integration test:

---

```
go test -tags=integration -v ./tests/integration/

# -count=1 memaksa test dijalankan ulang, bukan diambil dari cache
go test -tags=integration -count=1 -v ./tests/integration/
```

Go menyimpan hasil test yang lolos di cache dan menampilkan (cached) bila kode dan file test tidak berubah. 
Untuk integration test, isi database dapat berubah tanpa kode berubah, maka biasakan memakai -count=1.

#### Eksplorasi sendiri

**?**  Jalankan go test -run TestNormalizeTags/duplikat -v ./app/service/. Bagaimana nama subtest diubah 
menjadi pola -run? Apa gunanya bagi debugging?

**?**  Ganti t.Errorf pada TestWithinCreditLimit menjadi t.Fatalf, lalu rusak fungsi WithinCreditLimit agar dua 
baris tabel gagal. Berapa kegagalan yang dilaporkan sebelum dan sesudah penggantian?

**?**  Hapus pemanggilan t.Helper() pada fungsi do di review_service_test.go lalu buat sebuah test gagal di 
dalamnya. Nomor baris mana yang kini dilaporkan?

**?**  Panggil method fakeReviewRepo yang tidak diisi — misalnya tambahkan test GET /api/v1/reviews/abc. 
Seperti apa wujud kegagalannya, dan mengapa hal itu lebih baik daripada fake yang diam-diam 
mengembalikan nilai kosong?

### BAGIAN B2 — API DOCUMENTATION DENGAN SWAGGER

Bagian ini tidak mengandung kesalahan yang ditanam.

#### LANGKAH 9 — Memasang swag dan Middleware Swagger

go get -tool github.com/swaggo/swag/cmd/swag@v1.16.6
go get github.com/gofiber/swagger@v1.1.1

Perintah pertama memakai fitur tool dependency (Go 1.24 ke atas): swag dicatat di go.mod pada baris tool 
github.com/swaggo/swag/cmd/swag dan dijalankan dengan go tool swag. Dibanding go install, cara ini 
mengunci versi swag yang sama untuk seluruh anggota tim dan tidak bergantung pada pengaturan PATH di 
komputer masing-masing. Periksa:

go tool swag --version

Catatan: pada swag v1.16.6 perintah di atas mencetak "swag version v1.16.4". Itu bukan kesalahan 
pemasangan — konstanta versi di source code swag v1.16.6 memang belum diperbarui.

#### LANGKAH 10 — Memberi Nama pada Bentuk Response

Dua endpoint masih menyusun response dengan fiber.Map. Hasil JSON-nya tidak berubah sedikit pun, tetapi 
bentuknya kini diberi nama agar dapat didokumentasikan (lihat A.7).

▸ **app/model/course.go (tambahan di akhir file)**

// MyCourses adalah isi field data pada GET /courses/mine.
//
// Sebelumnya response ini disusun dengan fiber.Map. Hasil JSON-nya sama
// persis, tetapi map tidak memiliki nama dan bentuk yang dapat dibaca swag,
// sehingga dokumentasi API tidak dapat menjelaskan isinya.
type MyCourses struct {
Courses      []Course `json:"courses"`
TotalCredits int      `json:"total_credits"`

---

MaxCredits   int      `json:"max_credits"`
}

▸ **app/service/course_service.go — akhir method Mine**
return helper.Success(c, fiber.StatusOK, "KRS berhasil diambil", model.MyCourses{
Courses: courses, TotalCredits: total, MaxCredits: MaxCreditsPerSemester,
})

▸ **app/model/review.go (tambahan di akhir file)**

// ReviewPage adalah response GET /courses/{id}/reviews. Bentuk meta-nya
// berbeda dari WebResponse (cursor, bukan nomor halaman), maka ia memiliki
// struct sendiri agar dapat didokumentasikan dengan jujur.
type ReviewPage struct {
Success bool           `json:"success"`
Message string         `json:"message"`
Data    []Review       `json:"data"`
Meta    ReviewPageMeta `json:"meta"`
}
type ReviewPageMeta struct {
Limit      int    `json:"limit"`
HasMore    bool   `json:"has_more"`
NextBefore string `json:"next_before"`
}

▸ **app/service/review_service.go — akhir method ListByCourse**

return c.JSON(model.ReviewPage{
Success: true,
Message: "daftar ulasan berhasil diambil",
Data:    reviews,
Meta:    model.ReviewPageMeta{Limit: want, HasMore: hasMore, NextBefore: next},
})

Jalankan ulang go test ./... — seluruh unit test harus tetap lolos, karena bentuk JSON tidak berubah.

#### LANGKAH 11 — Menulis Anotasi

#### 11.1 Informasi umum

Tepat di atas func main(), dan tambahkan blank import package docs yang akan dihasilkan swag:

▸ **main.go**

// Blok komentar di bawah ini adalah informasi UMUM dokumentasi API. swag
// hanya membacanya dari file yang disebut pada flag -g (bawaannya main.go).
//
// @title                       API KRS Praktikum Backend Lanjut
// @version                     1.0
// @description                 API pendaftaran kelas (KRS), ulasan kelas, dan notifikasi.
// @description                 Seluruh endpoint selain /auth memerlukan access token.
// @BasePath                    /api/v1
// @securityDefinitions.apikey  BearerAuth
// @in                          header
// @name                        Authorization
// @description                 Isi dengan: Bearer <access_token>
func main() {

import (
// ... import lain tetap ...
_ "latihan-fiber/docs" // hasil swag init; mendaftarkan spesifikasi ke swagger
)

---

Swagger 2.0 tidak memiliki skema autentikasi "Bearer" bawaan, maka BearerAuth didefinisikan sebagai 
apiKey pada header Authorization. Akibatnya, di Swagger UI Anda harus mengetik kata Bearer, satu spasi, 
lalu token.

**11.2 Arti setiap anotasi**

| Anotasi | Arti | Contoh |
| --- | --- | --- |
| @Summary | Satu kalimat; tampil di daftar endpoint | Mendaftar ke sebuah kelas |
| @Description | Penjelasan panjang; boleh beberapa baris | Kode error 409: COURSE_FULL, ... |
| @Tags | Kelompok endpoint di Swagger UI | courses |
| @Accept / @Produce | Content-Type request / response | json |
| @Param | nama, lokasi (path/query/body/header), tipe, wajib?, keterangan | id path int true "ID kelas" |
| @Success / @Failure | status, {object}, tipe, keterangan | 201 {object} model.WebResponse{data=model.Course} |
| @Security | Skema autentikasi yang dibutuhkan | BearerAuth |
| @Router | Path (format {param}, bukan :param) dan method | /courses/{id}/enroll [post] |

model.WebResponse{data=model.Course} adalah sintaks komposisi milik swag: "WebResponse, dengan field 
data bertipe Course". Tanpa sintaks ini, dokumentasi hanya menyebut data bertipe objek apa saja, dan 
pembaca tidak tahu isinya.

#### 11.3 Anotasi endpoint

Tambahkan blok komentar berikut TEPAT di atas method yang bersangkutan — tidak boleh ada baris kosong 
di antara komentar dan func. Isi method tidak berubah.

▸ **app/service/auth_service.go**

// Register godoc
//
// @Summary      Mendaftarkan akun baru
// @Description  Role akun baru selalu "user". Password minimal 8 karakter dan memuat huruf serta 
angka.
// @Tags         auth
// @Accept       json
// @Produce      json
// @Param        body  body      model.RegisterRequest  true  "Data akun baru"
// @Success      201   {object}  model.WebResponse{data=model.User}
// @Failure      400   {object}  model.ErrorResponse  "Body bukan JSON yang valid"
// @Failure      409   {object}  model.ErrorResponse  "Username sudah dipakai"
// @Failure      422 {object}  model.ErrorResponse  "Validasi gagal; detail per field ada di 
fields"
// @Router       /auth/register [post]
func (s *AuthService) Register(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// Login godoc
//
// @Summary      Login dan mendapatkan pasangan token
// @Description  Dibatasi 5 kali gagal per menit per IP.
// @Tags         auth
// @Accept       json

---

```
// @Produce      json
// @Param        body  body      model.LoginRequest  true  "Username dan password"
// @Success      200   {object}  model.WebResponse{data=model.TokenPair}
// @Failure      401   {object}  model.ErrorResponse  "Username atau password salah"
// @Failure      429   {object}  model.ErrorResponse  "Terlalu banyak percobaan login"
// @Router       /auth/login [post]
func (s *AuthService) Login(c *fiber.Ctx) error {
    // ... isi method tidak berubah ...
}
```

// Refresh godoc
//
// @Summary      Menukar refresh token dengan pasangan token baru
// @Description  Refresh token lama langsung dicabut (rotation).
// @Tags         auth
// @Accept       json
// @Produce      json
// @Param        body  body      model.RefreshRequest  true  "Refresh token"
// @Success      200   {object}  model.WebResponse{data=model.TokenPair}
// @Failure      401   {object}  model.ErrorResponse  "Refresh token tidak valid, kedaluwarsa, atau 
sudah dicabut"
// @Router       /auth/refresh [post]
func (s *AuthService) Refresh(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

▸ **app/service/course_service.go**

// List godoc
//
// @Summary   Daftar seluruh kelas
// @Tags      courses
// @Produce   json
// @Success   200  {object}  model.WebResponse{data=[]model.Course}
// @Failure   401  {object}  model.ErrorResponse
// @Security  BearerAuth
// @Router    /courses [get]
func (s *CourseService) List(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// Mine godoc
//
// @Summary   KRS milik mahasiswa yang sedang login
// @Tags      courses
// @Produce   json
// @Success   200  {object}  model.WebResponse{data=model.MyCourses}
// @Failure   401  {object}  model.ErrorResponse
// @Security  BearerAuth
// @Router    /courses/mine [get]
func (s *CourseService) Mine(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// Get godoc
//
// @Summary   Detail satu kelas
// @Tags      courses
// @Produce   json
// @Param     id   path      int  true  "ID kelas"
// @Success   200  {object}  model.WebResponse{data=model.Course}
// @Failure   400  {object}  model.ErrorResponse  "ID bukan angka positif"
// @Failure   404  {object}  model.ErrorResponse
// @Security  BearerAuth
// @Router    /courses/{id} [get]
func (s *CourseService) Get(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

---

//
// @Summary      Mendaftar ke sebuah kelas
// @Description  Mengambil satu kursi dan mencatat event enrollment.created ke outbox dalam SATU 
transaction.
// @Description  Kode error 409: COURSE_FULL, ALREADY_ENROLLED, CREDIT_LIMIT_EXCEEDED.
// @Tags         courses
// @Produce      json
// @Param        id   path      int  true  "ID kelas"
// @Success      201  {object}  model.WebResponse{data=model.Course}
// @Header       201  {string}  Location  "URL kelas yang baru didaftari"
// @Failure      401  {object}  model.ErrorResponse
// @Failure      404  {object}  model.ErrorResponse
// @Failure      409  {object}  model.ErrorResponse  "Kuota penuh, sudah terdaftar, atau batas SKS 
terlampaui"
// @Security     BearerAuth
// @Router       /courses/{id}/enroll [post]
func (s *CourseService) Enroll(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// Drop godoc
//
// @Summary   Keluar dari sebuah kelas
// @Tags      courses
// @Param     id   path  int  true  "ID kelas"
// @Success   204  "Berhasil keluar; tanpa body"
// @Failure   401  {object}  model.ErrorResponse
// @Failure   409  {object}  model.ErrorResponse  "NOT_ENROLLED"
// @Security  BearerAuth
// @Router    /courses/{id}/enroll [delete]
func (s *CourseService) Drop(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// Swap godoc
//
// @Summary      Pindah kelas
// @Description  Keluar dari kelas lama dan masuk ke kelas baru sebagai satu tindakan. Bila kelas 
baru penuh, mahasiswa tetap di kelas lama.
// @Tags         courses
// @Accept       json
// @Produce      json
// @Param        body  body      model.SwapRequest  true  "Kelas asal dan kelas tujuan"
// @Success      200   {object}  model.WebResponse{data=model.Course}
// @Failure      401   {object}  model.ErrorResponse
// @Failure      409   {object}  model.ErrorResponse  "COURSE_FULL, NOT_ENROLLED, 
CREDIT_LIMIT_EXCEEDED"
// @Failure      422   {object}  model.ErrorResponse
// @Security     BearerAuth
// @Router       /enrollments/swap [post]
func (s *CourseService) Swap(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// UpdateQuota godoc
//
// @Summary      Mengubah kuota kelas (admin)
// @Description  Optimistic locking: kirim version yang terakhir dilihat. Membutuhkan permission 
course:manage.
// @Tags         courses
// @Accept       json
// @Produce      json
// @Param        id    path      int                       true  "ID kelas"
// @Param        body  body      model.UpdateQuotaRequest  true  "Kuota baru dan version"
// @Success      200   {object}  model.WebResponse{data=model.Course}
// @Failure      403   {object}  model.ErrorResponse
// @Failure      409   {object}  model.ErrorResponse  "VERSION_CONFLICT atau QUOTA_BELOW_ENROLLED"
// @Security     BearerAuth
// @Router       /courses/{id} [patch]
func (s *CourseService) UpdateQuota(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

---

▸ app/service/review_service.go

// Create godoc
//
// @Summary      Menulis ulasan untuk sebuah kelas
// @Description  Hanya peserta kelas. Satu mahasiswa hanya boleh menulis satu ulasan per kelas.
// @Tags         reviews
// @Accept       json
// @Produce      json
// @Param        id    path      int                        true  "ID kelas"
// @Param        body  body      model.CreateReviewRequest  true  "Isi ulasan"
// @Success      201   {object}  model.WebResponse{data=model.Review}
// @Failure      403   {object}  model.ErrorResponse  "NOT_ENROLLED"
// @Failure      409   {object}  model.ErrorResponse  "ALREADY_REVIEWED"
// @Failure      422   {object}  model.ErrorResponse
// @Security     BearerAuth
// @Router       /courses/{id}/reviews [post]
func (s *ReviewService) Create(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// ListByCourse godoc
//
// @Summary      Daftar ulasan sebuah kelas, terbaru lebih dulu
// @Description  Cursor pagination: kirim meta.next_before sebagai parameter before untuk halaman 
berikutnya.
// @Tags         reviews
// @Produce      json
// @Param        id      path      int     true   "ID kelas"
// @Param        tag     query     string  false  "Saring berdasarkan tag"
// @Param        before  query string  false  "Cursor: id ulasan terakhir yang sudah dilihat"
// @Param        limit   query     int     false  "Jumlah per halaman, 1 sampai 50"  default(10)
// @Success      200     {object}  model.ReviewPage
// @Failure      400     {object}  model.ErrorResponse
// @Security     BearerAuth
// @Router       /courses/{id}/reviews [get]
func (s *ReviewService) ListByCourse(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

▸ **app/service/notification_service.go**

// Mine godoc
//
// @Summary   Notifikasi milik mahasiswa yang sedang login
// @Tags      notifications
// @Produce   json
// @Success   200  {object}  model.WebResponse{data=[]model.Notification}
// @Failure   401  {object}  model.ErrorResponse
// @Security  BearerAuth
// @Router    /notifications/mine [get]
func (s *NotificationService) Mine(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

// Monitor godoc
//
// @Summary      Keadaan outbox dan queue (admin)
// @Description  Membutuhkan permission queue:monitor. Tetap menjawab 200 saat Redis mati; field 
queue_error menjelaskan sebabnya.
// @Tags         admin
// @Produce      json
// @Success      200  {object}  model.WebResponse{data=model.QueueStats}
// @Failure      403  {object}  model.ErrorResponse
// @Security     BearerAuth
// @Router       /admin/queue [get]
func (s *NotificationService) Monitor(c *fiber.Ctx) error {
// ... isi method tidak berubah ...
}

---

#### 11.4 Menyajikan Swagger UI

▸ **route/route.go — field baru pada Dependencies**
// EnableSwagger menyalakan Swagger UI di /swagger. Di production
// sebaiknya dimatikan: dokumentasi lengkap adalah peta gratis bagi
// penyerang.
EnableSwagger bool

▸ **route/route.go — awal fungsi Register**

```go
func Register(app *fiber.App, deps Dependencies) {
    if deps.EnableSwagger {
        // Swagger UI: http://localhost:3000/swagger/index.html
        app.Get("/swagger/*", swagger.HandlerDefault)
    }

    // ... route lain tetap ...
}
```

▸ **main.go — di dalam route.Dependencies pada startAPI**

```
EnableSwagger: config.GetEnv("SWAGGER_ENABLED", "false") == "true",
```

**▸.env (tambahan)**

```
SWAGGER_ENABLED=true
```

#### LANGKAH 12 — Menghasilkan Dokumentasi dan Mencobanya

go tool swag init

swag membaca informasi umum dari main.go, menelusuri seluruh package di folder proyek, lalu menulis tiga 
file ke folder docs: docs.go, swagger.json, dan swagger.yaml. Folder docs DI-COMMIT ke repository, karena 
aplikasi mengimpornya saat compile — termasuk saat build Docker image pada Bagian B3, yang tidak 
menjalankan swag.

**Aturan yang mudah terlupa**
Setiap kali anotasi berubah, jalankan go tool swag init lagi. Swagger UI menampilkan isi folder docs, bukan isi 
komentar. Dokumentasi yang lupa di-generate ulang adalah dokumentasi yang berbohong.

1. Jalankan aplikasi (go run . -role=api), lalu buka http://localhost:3000/swagger/index.html di browser.

2. Login lewat endpoint POST /auth/login di Swagger UI sendiri: klik endpoint-nya, Try it out, isi body, 
Execute. Salin access_token dari response.

3. Klik tombol Authorize di kanan atas, ketik Bearer, satu spasi, lalu tempel token. Klik Authorize, lalu 
Close.

4. Buka GET /courses, klik Try it out, lalu Execute. Response 200 berisi daftar kelas. Perhatikan juga bagian 
Curl: Swagger UI menunjukkan perintah curl yang setara.

5. Hentikan aplikasi, ubah SWAGGER_ENABLED menjadi false, jalankan lagi. Halaman 
/swagger/index.html kini harus 404.

### BAGIAN B3 — DOCKER DEPLOYMENT

Bagian ini tidak mengandung kesalahan yang ditanam. Pastikan Langkah 0 sudah berhasil.

---

#### LANGKAH 13 — Dockerfile dan .dockerignore

##### ▸ Dockerfile

```bash
# syntax=docker/dockerfile:1

# ============================================================
# Tahap 1 – build: image besar berisi Go compiler, HANYA untuk compile.
# ============================================================
FROM golang:1.26-alpine AS build
WORKDIR /src

# go.mod dan go.sum disalin lebih dulu, terpisah dari kode. Docker menyimpan
# hasil setiap instruksi sebagai layer. Selama dua file ini tidak berubah,
# layer "go mod download" dipakai ulang dari cache dan dependency tidak
# diunduh lagi - walaupun kode program berubah.
COPY go.mod go.sum ./
RUN go mod download

COPY . .

# CGO_ENABLED=0 menghasilkan binary statis yang tidak bergantung pada
# library C, sehingga dapat berjalan di image runtime yang sangat kecil.
# -trimpath membuang path folder komputer pembuat dari binary.
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app .

# ============================================================
# Tahap 2 – runtime: hanya binary, tanpa compiler dan tanpa source code.
# ============================================================
FROM alpine:3.24

# Aplikasi TIDAK dijalankan sebagai root. Bila suatu saat ada celah
# keamanan di aplikasi, penyerang hanya mendapat hak user biasa.
RUN addgroup -S app && adduser -S -G app app

WORKDIR /app
COPY --from=build /out/app ./app

# Logger menulis ke logs/app.log, maka foldernya harus dapat ditulis user app.
RUN mkdir logs && chown app:app logs
USER app

EXPOSE 3000
ENTRYPOINT ["./app"]
CMD ["-role=api"]
```

**▸.dockerignore**

###### File yang TIDAK ikut dikirim ke Docker saat build.

###### # Secret tidak boleh masuk image. Siapa pun yang memegang image dapat

###### # membaca seluruh isinya, termasuk file yang "tersembunyi". .env .env.*

###### # Hasil kerja lokal yang tidak dibutuhkan untuk build. .git logs/ *.log coverage.out

Build image-nya sekali secara manual untuk memastikan Dockerfile benar:

docker build -t latihan-fiber:local .
docker image ls latihan-fiber

---

Build pertama mengunduh image golang dan seluruh dependency sehingga butuh beberapa menit. Ubah 
satu baris kode lalu build lagi: perhatikan bahwa langkah go mod download kini tertulis CACHED.

#### LANGKAH 14 — docker-compose.yml

▸ **docker-compose.yml**

# Seluruh sistem dalam satu perintah: docker compose up -d --build
#
# Nilai secret (JWT_SECRET, DB_PASSWORD) dibaca dari file .env di folder
# yang sama — file .env yang sudah Anda pakai sejak Modul 3. Compose hanya
# mengambil variabel yang disebut di file ini dengan sintaks ${...}.
# Konfigurasi bersama untuk api dan worker: image yang sama, environment
# yang sama. Hanya -role yang berbeda.
x-app: &app
build: .
image: latihan-fiber:local
restart: unless-stopped
environment:
APP_PORT: "3000"
LOG_LEVEL: info
DB_HOST: postgres          # nama service, bukan localhost
DB_PORT: "5432"
DB_USER: postgres
DB_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD wajib diisi di .env}
DB_NAME: praktikum_backend
DB_SSLMODE: disable
DB_MAX_CONNS: "10"
JWT_SECRET: ${JWT_SECRET:?JWT_SECRET wajib diisi di .env}
JWT_ISSUER: praktikum-backend
JWT_ACCESS_TTL_MINUTES: "15"
JWT_REFRESH_TTL_DAYS: "7"
ALLOWED_ORIGINS: http://localhost:5173
MONGO_URI: mongodb://mongo:27017
MONGO_DATABASE: praktikum_backend
REDIS_ADDR: redis:6379
SWAGGER_ENABLED: ${SWAGGER_ENABLED:-false}
depends_on:
postgres:
condition: service_healthy
mongo:
condition: service_healthy
redis:
condition: service_healthy
services:
api:
<<: *app
command: ["-role=api"]
ports:
# host:container. Port 8080 di komputer Anda diteruskan ke port 3000
# di dalam container, agar tidak bentrok dengan "go run ." di port 3000.
-"8080:3000"
healthcheck:
test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://localhost:3000/api/v1/health"]
interval: 10s
timeout: 3s
retries: 5
start_period: 10s
worker:
<<: *app
command: ["-role=worker"]
postgres:
image: postgres:16-alpine
restart: unless-stopped
environment:
POSTGRES_USER: postgres
POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD wajib diisi di .env}

---

POSTGRES_DB: praktikum_backend
volumes:
-pgdata:/var/lib/postgresql/data
# Seluruh file .sql di folder ini dijalankan berurutan menurut nama,
# HANYA saat volume pgdata masih kosong (pertama kali dijalankan).
-./migrations:/docker-entrypoint-initdb.d:ro
healthcheck:
test: ["CMD-SHELL", "pg_isready -U postgres -d praktikum_backend"]
interval: 5s
timeout: 3s
retries: 10
mongo:
image: mongo:9.0
restart: unless-stopped
volumes:
-mongodata:/data/db
healthcheck:
test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping').ok"]
interval: 10s
timeout: 5s
retries: 10
start_period: 20s
redis:
image: redis:7.4-alpine
restart: unless-stopped
# appendonly yes: setiap perubahan dicatat ke disk, sehingga task di
# queue tidak hilang bila container redis dijalankan ulang (Modul 11, A.6).
command: ["redis-server", "--appendonly", "yes"]
volumes:
-redisdata:/data
healthcheck:
test: ["CMD", "redis-cli", "ping"]
interval: 5s
timeout: 3s
retries: 10
# Volume menyimpan data di luar container. Container boleh dihapus dan
# dibuat ulang; datanya tetap ada sampai volume-nya sendiri dihapus.
volumes:
pgdata:
mongodata:
redisdata:

Beberapa keputusan perancangan yang perlu dipahami:

• **Hanya API yang membuka port ke komputer Anda.** PostgreSQL, MongoDB, dan Redis hanya dapat 
dihubungi dari dalam network compose. Selain lebih aman, hal ini mencegah bentrok dengan 
PostgreSQL, MongoDB, dan Redis yang sudah Anda pasang langsung di laptop.

• **Migration lewat docker-entrypoint-initdb.d.** Image postgres resmi menjalankan seluruh file .sql di 
folder itu, berurutan menurut nama, tetapi HANYA saat volume datanya masih kosong. Migration yang 
ditambahkan kemudian harus dijalankan manual (lihat Langkah 15).

• **Satu image, dua peran.** api dan worker memakai image yang sama; yang berbeda hanya command -
role. Blok x-app dan sintaks <<: *app adalah fitur YAML untuk menulis konfigurasi bersama satu kali.

• **Secret dari .env.** Compose membaca .env di folder yang sama untuk mengisi ${JWT_SECRET} dan 
${DB_PASSWORD}. Sintaks ${NAMA:?pesan} membuat compose menolak berjalan bila variabelnya 
kosong — lebih baik gagal di awal daripada berjalan dengan secret kosong.

**LANGKAH 15 — Menjalankan Seluruh Sistem**

# build image lalu jalankan semua service di background
docker compose up -d --build

---

# status setiap service; tunggu sampai api berstatus healthy
docker compose ps
# log api dan worker (Ctrl+C untuk berhenti mengikuti)
docker compose logs -f api worker

Sistem kini berjalan di port 8080. Coba dari terminal lain:

curl http://localhost:8080/api/v1/health
curl -X POST http://localhost:8080/api/v1/auth/register \
-H "Content-Type: application/json" \
-d '{"username":"admin","email":"admin@unair.ac.id","password":"Rahasia123"}'
# menjadikan akun tadi admin, seperti pada Modul 6
docker compose exec postgres psql -U postgres -d praktikum_backend \
-c "UPDATE users SET role='admin' WHERE username='admin';"

Login, daftar ke sebuah kelas, lalu periksa GET /notifications/mine. Notifikasi yang tiba membuktikan bahwa 
kelima container bekerja bersama: API menulis ke PostgreSQL, worker memindahkan outbox ke Redis, lalu 
mengirim notifikasi. Pada Windows tanpa curl, gunakan Postman atau Swagger UI di 
http://localhost:8080/swagger/index.html setelah SWAGGER_ENABLED=true ditambahkan ke .env.

#### Perintah sehari-hari

| Perintah | Kegunaan |
| --- | --- |
| docker compose ps | Status dan health setiap container |
| docker compose logs -f api | Mengikuti log satu service |
| docker compose up -d --build api worker | Build ulang dan ganti container api dan worker saja, setelah kode berubah |
| docker compose exec postgres psql -U postgres -d praktikum_ backend | Membuka psql di dalam container database |
| docker compose restart worker | Menjalankan ulang satu service |
| docker compose down | Menghentikan dan menghapus container. Volume (data) TETAP ada |
| docker compose down -v | Menghapus container BESERTA volume — seluruh data hilang. Gunakan hanya bila memang ingin mulai dari nol |

Untuk migration baru yang ditulis setelah volume dibuat, jalankan file-nya langsung: docker compose exec 
-T postgres psql -U postgres -d praktikum_backend < migrations/009_xxx.sql. Perintah ini membaca 
file dari komputer Anda dan mengirimkannya ke psql di dalam container.

#### Eksplorasi sendiri

**?**  Jalankan docker image ls dan bandingkan ukuran image latihan-fiber:local dengan image golang:1.26-
alpine. Dari mana selisih sebesar itu?

**?**  Jalankan docker compose stop redis, daftar ke sebuah kelas, lalu docker compose start redis. Apakah 
perilakunya sama dengan uji C.2 Modul 11?

---

**?**  Jalankan docker compose exec api whoami. Siapa user yang menjalankan aplikasi, dan baris mana di 
Dockerfile yang menentukannya?

**?**  Jalankan docker compose down lalu docker compose up -d. Apakah akun admin masih ada? Ulangi dengan 
docker compose down -v. Apa bedanya?

## C. Spesifikasi Penerimaan

Pekerjaan Anda dinyatakan benar bila SELURUH pemeriksaan di bawah ini terpenuhi. Bagian ini dijamin 
benar: bila hasil Anda berbeda dari yang tertulis, kodenya yang perlu diperiksa, bukan spesifikasinya.

### C.1 Testing

**Pemeriksaan dasar**

| No | Perintah | Hasil yang diharapkan |
| --- | --- | --- |
| T1 | go test -count=1 ./... | Semua package ok, tidak ada FAIL |
| T2 | go test -shuffle=on -count=5 ./app/service/ | ok. Diulang tiga kali, ketiganya ok |
| T3 | go test -coverprofile=coverage.out ./app/service/lalu go tool cover -func=coverage.out | WithinCreditLimit, CreditsAfterSwap, NormalizeTags, dan BuildMessage masing-masing 100.0% |
| T4 | go test -tags=integration -count=1 -v./tests/integration/ | TEPAT enam baris --- PASS untuk test tingkat atas (tidak termasuk subtest), tanpa FAIL, dan tanpa pesan "dilewati" |

Keenam test pada T4 adalah TestIncrementEnrolled_StopsAtQuota, TestInsertEnrollment_Duplicate, 
TestWithTx_RollsBackEveryStep, TestClaim_OnlyOnce, TestEnrollEndpoint_WritesOutboxOnlyOnSuccess, 
dan TestEnrollEndpoint_ConcurrentCreditLimit.

#### Uji mutation

Uji ini membuktikan bahwa test suite Anda mampu MENANGKAP bug. Lakukan HANYA setelah T1 sampai T4 
terpenuhi — bila test sudah merah karena sebab lain, kegagalan pada uji mutation tidak membuktikan apa 
pun.

Untuk setiap baris tabel: (1) ubah kode production persis seperti tertulis; (2) jalankan perintahnya; (3) test 
yang disebut WAJIB gagal; (4) kembalikan kodenya — misalnya dengan git checkout -- <file> — lalu pastikan 
git diff kosong.

| No | Mutation (kode production) | Perintah | Test yang wajib gagal |
| --- | --- | --- | --- |
| T5 | app/service/course_rules.go: pada WithinCreditLimit, ganti <= menjadi < | go test -count=1 ./app/service/ | TestWithinCreditLimit |
| T6 | app/repository/course_repository.go: pada LockStudent, hapus FOR UPDATE dari query | go test -tags=integration -count=3 -run Concurrent./tests/integration/ | TestEnrollEndpoint_ConcurrentCreditLimit, pada SETIAP pengulangan |

---

| No | Mutation (kode production) | Perintah | Test yang wajib gagal |
| --- | --- | --- | --- |
| T7 | app/repository/notification_repository.go:pada Claim, hapus baris ON CONFLICT (outbox_id) DO NOTHING | go test - tags=integration - count=1 -run Claim ./tests/integration/ | TestClaim_OnlyOnce |

#### Mengapa T6 diulang tiga kali

Tanpa FOR UPDATE, pelanggaran batas SKS bergantung pada waktu: request harus benar-benar bertabrakan. 
Test konkurensi yang baik membuat tabrakan itu terjadi hampir pasti. Test yang hanya kadang-kadang gagal 
terhadap bug ini belum cukup baik.

#### Pemeriksaan tambahan (Linux dan macOS; Windows bila gcc tersedia)

go test -race -count=1 ./app/service/
go test -race -tags=integration -count=1 ./tests/integration/

Keduanya ok, tanpa laporan WARNING: DATA RACE.

### C.2 API Documentation

1. go tool swag init berjalan tanpa error, dan folder docs berisi docs.go, swagger.json, serta 
swagger.yaml.

2. docs/swagger.json memuat 11 path: /auth/register, /auth/login, /auth/refresh, /courses, 
/courses/mine, /courses/{id}, /courses/{id}/enroll, /enrollments/swap, /courses/{id}/reviews, 
/notifications/mine, /admin/queue.

3. Dengan SWAGGER_ENABLED=true, http://localhost:3000/swagger/index.html menampilkan Swagger 
UI berjudul "API KRS Praktikum Backend Lanjut". Dengan SWAGGER_ENABLED=false, alamat yang sama 
menghasilkan 404.

4. Setelah Authorize dengan Bearer <token>, Try it out pada GET /courses menghasilkan 200. Tanpa 
Authorize, hasilnya 401.

5. Pada POST /courses/{id}/enroll, Swagger UI menampilkan response 201, 401, 404, dan 409, dan skema 
data pada response 201 menampilkan field-field Course — bukan sekadar "object".

6. go test -count=1 ./... tetap lolos setelah Langkah 10.

### C.3 Docker Deployment

1. docker compose config berjalan tanpa error. Bila JWT_SECRET dihapus sementara dari .env, perintah 
yang sama menolak berjalan dengan pesan "JWT_SECRET wajib diisi di .env".

2. docker compose up -d --build berhasil. docker compose ps menunjukkan lima service berjalan, dengan 
api, postgres, mongo, dan redis berstatus healthy.

3. curl http://localhost:8080/api/v1/health menghasilkan 200 dengan pesan "server, PostgreSQL, dan 
MongoDB berjalan".

4. docker compose exec api whoami mencetak app — bukan root.

5. docker compose exec api ls -a /app hanya berisi app dan logs. Tidak ada .env, tidak ada source code.

6. Setelah register, login, dan mendaftar ke sebuah kelas lewat port 8080, GET /notifications/mine berisi 
notifikasi "KRS: berhasil terdaftar di ..." dalam beberapa detik.

7. Setelah docker compose down lalu docker compose up -d, akun dan KRS dari butir sebelumnya masih 
ada.

---

## D. Tugas Mandiri

### D.1 Berita Acara Perbaikan (wajib, bobot terbesar)

Untuk setiap kesalahan yang Anda temukan di Bagian B1, isi satu baris tabel berikut. Sembilan kesalahan 
berarti sembilan baris.

| No | Lokasi (file, fungsi) | Gejala yang diamati | Pemeriksaan yang mengungkapnya | Akar masalah | Perbaikan |
| --- | --- | --- | --- | --- | --- |
| 1 |  |  |  |  |  |
| ... |  |  |  |  |  |

Kolom "Pemeriksaan yang mengungkapnya" diisi kode pemeriksaan dari Bagian C (T1 sampai T7) atau 
"compiler". Untuk kesalahan yang membuat test tetap hijau, buktikan dengan keluaran uji mutation sebelum 
dan sesudah perbaikan.

### D.2 Menambah Test

1. Integration test untuk POST /enrollments/swap: kelas tujuan sudah penuh. Response harus 409 
COURSE_FULL, mahasiswa TETAP terdaftar di kelas asal, enrolled_count kedua kelas tidak berubah, 
dan tidak ada event enrollment.swapped di outbox.

2. Integration test untuk DELETE /courses/:id/enroll: berhasil keluar menghasilkan 204, baris enrollment 
hilang, enrolled_count berkurang satu, dan outbox berisi tepat satu event enrollment.dropped.

3. Untuk masing-masing test di atas, rancang SATU mutation pada kode production yang membuatnya 
gagal, dan lampirkan buktinya. Test yang belum pernah terbukti mampu gagal belum terbukti berguna.

### D.3 Melengkapi Dokumentasi API

Tambahkan anotasi untuk seluruh endpoint yang belum terdokumentasi: /auth/logout, /auth/me, seluruh 
endpoint /users, /courses/{id}/reviews/summary, dan seluruh endpoint /reviews/{id}. Bila ada response yang 
masih memakai fiber.Map, beri nama tipe terlebih dahulu seperti Langkah 10. Lampirkan screenshot Swagger 
UI yang menampilkan seluruh tag dan jumlah path di docs/swagger.json.

### D.4 Analisis Singkat

1. TestWithinCreditLimit sudah mencapai coverage 100% bahkan sebelum skenario batas ditambahkan. 
Jelaskan dengan kata-kata Anda sendiri mengapa coverage tidak dapat menggantikan uji mutation, dan 
mengapa uji mutation juga tidak dapat menggantikan coverage.

2. Fake pada Langkah 2 meniru unique index MongoDB dengan perulangan di Go. Sebutkan satu perilaku 
MongoDB sungguhan yang TIDAK ditiru fake tersebut, dan jelaskan test jenis apa yang seharusnya 
memeriksanya.

3. Migration pada compose dijalankan oleh image postgres, hanya saat volume kosong. Bandingkan 
dengan menjalankan migration di dalam aplikasi setiap kali aplikasi menyala, seperti yang dilakukan 
TestMain. Apa kelebihan dan risikonya bila api dijalankan tiga replika sekaligus?

4. Dosen menjalankan docker compose up di server kampus dengan SWAGGER_ENABLED=true dan port 
8080 terbuka ke internet. Sebutkan dua risiko konkret dan perbaikannya.

---

## Ketentuan Pengumpulan

| Nama file | Tugas12_NIM.pdf |
| --- | --- |
| Isi laporan | Berita Acara Perbaikan (D.1) berisi sembilan baris beserta buktinya; keluaran seluruh pemeriksaan C.1, C.2, dan C.3; kode dan bukti mutation D.2; screenshot D.3; jawaban D.4 |
| Kode sumber | Diunggah ke repository masing-masing, termasuk folder docs dan tests. Link repository dicantumkan pada halaman pertama laporan. Jangan mengunggah .env, .env.test, logs/, maupun coverage.out |
| Batas waktu | Sebelum praktikum pertemuan berikutnya dimulai |

Yang dinilai adalah pembuktian

Sebuah test suite yang seluruhnya hijau tidak membuktikan apa pun sampai ia terbukti mampu menjadi merah.

Karena itu bukti uji mutation pada D.1 dan D.2 bernilai lebih besar daripada jumlah test yang Anda tulis.

Dokumentasi dan Docker dinilai dari apakah orang lain dapat memakainya tanpa bertanya kepada Anda: dapatkan teman Anda menjalankan sistem Anda hanya dengan docker compose up dan membaca Swagger UI?

## Catatan Penyusunan

Penyusunan modul ini dibantu oleh AI untuk pengembangan ide, penyusunan struktur materi, dan penulisan 
draf awal. Seluruh isi — termasuk kode program, konfigurasi, dan hasil pengujian — telah dikurasi, dijalankan, 
dan diverifikasi ulang oleh dosen pengampu sebelum digunakan.

## Rujukan

• Dokumentasi package testing pada library standar Go: https://pkg.go.dev/testing

• Go — perintah go test dan flag-nya: https://pkg.go.dev/cmd/go#hdr-Test_packages

• Go — Data Race Detector: https://go.dev/doc/articles/race_detector

• Dokumentasi Fiber v2: https://docs.gofiber.io/v2.x/

---

• swaggo/swag — Declarative Comments Format: https://github.com/swaggo/swag

• gofiber/swagger: https://github.com/gofiber/swagger

• Docker Docs — Install Docker Desktop on Windows:

https://docs.docker.com/desktop/setup/install/windows-install/

• Docker Docs — Install Docker Desktop on Mac: https://docs.docker.com/desktop/setup/install/macinstall/

• Docker Docs — Install Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/

• Docker Docs — Multi-stage builds: https://docs.docker.com/build/building/multi-stage/