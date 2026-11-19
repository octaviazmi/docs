Praktikum Pemrograman Backend Lanjut · Pertemuan 11

# Background Jobs & Asynchronous Processing

---

## Daftar kelas sekarang juga kirim email

1
**Mahasiswa klik 
“Daftar”**

1 **Mahasiswa klik** "Daftar"
2 **Simpan KRS** cepat: ± 0,003 detik
3 **Kirim email** lambat: ± 1,5 detik, kadang gagal
4 **Baru dapat jawaban**

**30 mahasiswa daftar bersamaan? Semua ikut menunggu email orang lain.**

Ibarat kasir kafe yang berdiri menunggu kopi matang sebelum melayani pembeli berikutnya.

---

## Kasir mencatat, barista meracik

**Tanpa background job**
Pelanggan memesan kopi
Kasir **menunggu** kopi matang
Baru melayani pembeli berikutnya

**Dengan background job**

Pelanggan memesan kopi

Kasir mencatat, memberi nomor antrean

Langsung melayani pembeli berikutnya

Di aplikasi: **kasir = API** (simpan KRS), **barista = worker** (kirim email).

---

## Pindahkan ke belakang atau langsung?

Lambat atau bergantung sistem lain? <sup>Ya</sup> Pengguna tidak perlu menunggu hasilnya? <sup>Ya</sup> Boleh telat beberapa detik? <sup>Ya</sup> **Jadikan background job Tidak Tidak Tidak Kerjakan langsung, saat itu juga**

**Cocok di belakang:** email, notifikasi, membuat PDF, mengolah gambar.

**Harus langsung:** memotong kuota kelas, mengecek login.

---

## Tiga pemain: pelayan, rel struk, koki

**Pelayan**

Menempelkan struk pesanan.

```
= producer
```

### Rel struk

Tempat struk menunggu diambil.

```
= broker (Redis)
```

### Koki

Mengambil struk, lalu memasak.

```
= worker (Asynq)
```

Koki sedang sibuk atau istirahat? Struk tetap menempel di rel — **pesanan tidak hilang.**

Satu rel untuk satu jenis pesanan. Koki hanya melihat rel yang ia jaga — salah rel, struk menunggu selamanya.

---

Flowchart · status task

## Perjalanan satu struk pesanan

**Menunggu** pending

**Sedang dimasak** active

berhasil

**Selesai** completed

gagal terus

gagal jeda habis

**Menyerah, dicek manusia** archived

Seperti koki yang kompornya mati: tunggu sebentar, lalu masak lagi.

**Tunggu, coba lagi** retry

Modul 11 · Background Jobs & Asynchronous Processing

---

## Mencatat di dua buku sekaligus

**Buku dulu, baru rel struk**

KRS tersimpan di database

Redis mati sebelum struk ditempel

**Email tidak pernah dikirim — hilang**

**Rel struk dulu, baru buku**

Struk “berhasil” ditempel di Redis

Penyimpanan KRS batal

**Email “berhasil” untuk yang gagal — bohong**

Database (PostgreSQL) dan Redis adalah dua buku berbeda. Urutan apa pun tetap punya celah.

---

## Kotak surat keluar

Simpan KRS **dan** taruh 
surat di kotak —
sekaligus
tabel outbox

2

Kurir mengecek kotak 
tiap 1 detik
relay

3

Surat ditempel di rel 
struk
Redis

4

Koki mengambil dan 
mengerjakan
worker

### Kantor pos tutup?

Redis mati: surat tetap aman di kotak, dikirim begitu Redis menyala. Tertunda, 
bukan hilang.

### Pendaftaran batal?

Suratnya ikut dibuang, karena disimpan bersama KRS. Tidak ada email palsu.

---

## Struk bisa datang dua kali

Struk datang
Nomornya sudah ada di buku tanda terima?
Ya
Lewati — email sudah pernah dikirim
Tidak
Catat nomornya, lalu kirim email

Seperti satpam yang mencatat setiap paket di buku: paket kembar datang, cukup dicek, tidak diterima dua kali.

Di aplikasi: buku tanda terima = tabel notifications, nomornya = id outbox (dijaga UNIQUE).

---

Flowchart · retry

## Gagal sementara atau gagal selamanya?

Kirim email gagal

Ya

Mungkin berhasil kalau dicoba 
lagi nanti?

Coba lagi, jeda makin lama
2, 4, 6, 8, 10 detik — maks. 6 kali

**Tidak**

Berhenti, simpan untuk dicek
archived

#### Seperti telepon “nada sibuk”

Server email sibuk, internet putus sebentar.

#### Seperti “nomor tidak terdaftar”

Alamat email tidak ada, akun sudah dihapus.

---

## Satu kode, dua terminal

**Satu kode program**

latihan-fiber

### Terminal 1 · Kasir (API)

go run . -role=api
Menerima pendaftaran, menyimpan KRS.

### Terminal 2 · Dapur (worker)

go run . -role=worker
Kurir kotak surat dan koki pengirim email.

**Tutup restoran dengan rapi (Ctrl+C):** dapur berhenti menerima pesanan baru, tapi menyelesaikan masakan yang sedang dimasak.

---

Setup · peta jalan

## Empat langkah sampai Redis siap

**1 · Pasang Docker**

**2 · Jalankan Redis**

**3 · Cek: PONG**

**4 · Hubungkan aplikasi**

### Docker = dapur portabel

Redis datang lengkap dalam satu kotak, tanpa dipasang manual. Sama di 
Windows, macOS, dan Linux.

### Image dan container

**Image** = resep kue. **Container** = kue yang sudah jadi dan sedang disajikan. 
Satu resep bisa jadi banyak kue.

---

## Pilih sesuai sistem operasi

### Windows 10/11

1. PowerShell (Administrator), lalu restart:

wsl --install

2. Unduh dan pasang Docker Desktop dari 
docker.com

3. Buka Docker Desktop, tunggu “Engine 
running”

**macOS**

1. Unduh Docker Desktop (Apple Silicon atau 
Intel), atau:

brew install --cask docker

2. Buka aplikasi Docker, beri izin yang diminta

3. Tunggu ikon paus berhenti bergerak

### Ubuntu

1. Pasang Docker Engine:

curl -fsSL https://get.docker.com 
| sudo sh

2. Agar tanpa sudo, lalu logout-login:

sudo usermod -aG docker $USER

### Cek berhasil

docker --version

## docker --version Cek berhasil

docker run hello-world

Muncul “Hello from Docker!” berarti siap.

---

#### Setup 2–3 · Redis di Docker

## Tiga perintah, Redis menyala

#### 1 · Unduh dan jalankan

docker run -d --name redis-praktikum -p 127.0.0.1:6379:6379 
redis:7-alpine

#### 2 · Pastikan berjalan

docker ps

Terlihat redis-praktikum dengan status Up

#### 3 · Sapa Redis

docker exec -it redis-praktikum redis-cli ping
Jawabannya harus PONG

### Arti tiap bagian

-**d** — jalan di belakang, terminal tetap bisa dipakai

--**name** — nama container agar mudah dipanggil

-**p 127.0.0.1:6379:6379** — menyambung pintu laptop ke pintu 
container, hanya dari laptop sendiri

**redis:7-alpine** — “resep” Redis versi 7 yang ukurannya kecil

---

## Simpan resepnya di satu file

**docker-compose.yml (di folder proyek)**
services:
redis:
image: redis:7-alpine
container_name: redis-praktikum
ports:
-"127.0.0.1:6379:6379"
command: ["redis-server", "--appendonly", "yes"]
volumes:
-redis-data:/data
volumes:
redis-data:

#### Menyalakan

docker compose up -d

#### Mematikan dan membuang container

docker compose down

**appendonly + volume:** isi Redis tersimpan di “gudang” redis-data, 
tidak hilang saat container dimatikan.

**Pilih salah satu:** docker run atau compose — namanya sama, jadi jangan 
dijalankan bersamaan.

---

## Perintah Docker sehari-hari

#### Mematikan Redis (untuk uji “Redis mati”)

docker stop redis-praktikum

#### Menyalakan lagi

docker start redis-praktikum

#### Melihat log Redis

docker logs -f redis-praktikum

#### Masuk ke redis-cli

docker exec -it redis-praktikum redis-cli

#### Mengintip antrean Asynq (di dalam redis-cli)

KEYS asynq:*

#### Menghapus container (mulai dari nol)

docker rm -f redis-praktikum

### Ingat: run hanya sekali di awal. Setelah itu cukup stop dan start.

---

Setup 4 · Hubungkan aplikasi

## Dari Redis ke aplikasi Go

### Isi .env

```
REDIS_ADDR=localhost:6379 · REDIS_PASSWORD= · REDIS_DB=0
```

### 2 Pasang library Asynq

go get github.com/hibiken/asynq@v0.26.0

### 3 Jalankan dua terminal

```
go run . -role=api · go run . -role=worker
```

### Coba daftar satu kelas

4 Coba daftar satu kelas

Tunggu 2–3 detik: notifikasi muncul dan logs/mail.log bertambah satu baris.

**Urutan menyalakan:** Docker Desktop → container Redis → terminal API → terminal worker.