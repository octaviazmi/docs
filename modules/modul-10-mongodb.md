# MODUL PRAKTIKUM PEMROGRAMAN BACKEND LANJUT

# Pertemuan 10 — API dengan MongoDB

| Program Studi | D4 Teknik Informatika — Fakultas Vokasi, Universitas Airlangga |
| --- | --- |
| Mata Kuliah | Praktikum Pemrograman Backend Lanjut (2 SKS) — Semester 5 |
| Alokasi Waktu | 100 menit praktikum terbimbing + 100 menit tugas mandiri |

### Tujuan Pembelajaran

Setelah menyelesaikan pertemuan ini, mahasiswa diharapkan mampu:

1. Memasang MongoDB Community Server, MongoDB Shell (mongosh), dan MongoDB Compass di 
Windows, macOS, atau Linux — atau memakai MongoDB Atlas bila pemasangan lokal tidak 
memungkinkan.

2. Menjelaskan document model dan perbedaannya dengan model relasional: collection, document, 
field, BSON, dan ObjectID.

3. Menjalankan operasi CRUD dasar langsung dari mongosh.

4. Memutuskan kapan data disimpan bersarang (embedding) dan kapan dirujuk (referencing).

5. Menghubungkan aplikasi Go/Fiber ke MongoDB dengan driver resmi v2, tanpa merusak repository 
pattern dari pertemuan sebelumnya.

6. Memakai operator update yang atomik ($set, $inc, $push, $addToSet) dan menyusun update bersyarat 
yang aman dari race condition.

7. Membuat index (unik, gabungan, multikey) dan menyusun aggregation pipeline.

8. Mengenali NoSQL injection dan mencegahnya.

9. Menjalankan PostgreSQL dan MongoDB berdampingan dalam satu aplikasi, beserta konsekuensinya.

#### MongoDB tidak menggantikan PostgreSQL

Pertemuan ini tidak memindahkan aplikasi kita ke MongoDB. Data kelas dan KRS tetap di PostgreSQL, karena 
di sanalah ia paling aman: kuota, batas SKS, dan pindah kelas membutuhkan constraint dan transaction yang 
melibatkan banyak baris sekaligus — kekuatan utama database relasional, seperti yang Anda alami di Modul 
9.

Yang kita simpan di MongoDB adalah ulasan kelas: rating, komentar, tag yang jumlahnya bervariasi, dan 
balasan yang nested di dalam ulasan. Data semacam ini lebih alami disimpan sebagai satu dokumen utuh 
daripada dipecah ke beberapa tabel.

Pelajarannya bukan "MongoDB lebih baik" atau "PostgreSQL lebih baik", melainkan memilih alat yang sesuai 
dengan bentuk datanya.

## A. Landasan Teori

### A.1 Dari Tabel ke Dokumen

Bayangkan dua cara menyimpan berkas pendaftaran mahasiswa. Cara pertama memakai formulir isian 
dengan kolom yang sudah tercetak: setiap mahasiswa mengisi kolom yang sama persis, dan informasi 
tambahan tidak punya tempat. Itulah tabel di PostgreSQL. Cara kedua memakai map arsip: setiap mahasiswa punya satu map, dan isinya boleh berbeda — ada yang melampirkan sertifikat, ada yang melampirkan surat 
rekomendasi, ada yang tidak melampirkan apa pun. Itulah dokumen di MongoDB.

| PostgreSQL | MongoDB | Catatan |
| --- | --- | --- |
| database | database | Sama |
| table | collection | Kumpulan dokumen |
| row | document | Satu data utuh, berbentuk seperti JSON |
| column | field | Boleh berbeda antar dokumen dalam collection yang sama |
| PRIMARY KEY | _id | Selalu ada di setiap dokumen; bawaannya bertipe ObjectID |
| JOIN | embedding atau $lookup | MongoDB lebih sering menyimpan data terkait di dalam satu dokumen |
| CREATE TABLE | (tidak ada) | Collection dibuat otomatis saat dokumen pertama disimpan |

Satu ulasan kelas, sebagaimana tersimpan di MongoDB (keluaran asli dari mongosh):

```ruby
{
  _id: ObjectId('6ad56544b40373846866ed4a'),
  course_id: 1,
  user_id: 4,
  username: 'mhs001',
  rating: 5,
  comment: 'Materi Go-nya jelas, tugasnya cukup banyak',
  tags: [ 'dosen-jelas', 'seru' ],
  replies: [
    {
      _id: ObjectId('6ad56567f2eb80c6a2936de5'),
      user_id: 6,
      username: 'mhs003',
      body: 'Setuju, tugasnya memang banyak',
      created_at: ISODate('2026-10-19T00:33:43.742Z')
    }
  ],
  helpful_count: 1,
  helpful_by: [ 5 ],
  created_at: ISODate('2026-10-19T00:33:08.334Z'),
  updated_at: ISODate('2026-10-19T00:33:43.665Z')
}
```

Di PostgreSQL, data yang sama membutuhkan setidaknya empat tabel: ulasan, tag ulasan, balasan, dan 
penanda "membantu". Membaca satu ulasan lengkap berarti menggabungkan keempatnya. Di MongoDB, 
cukup mengambil satu dokumen.

### A.2 BSON dan ObjectID

MongoDB menyimpan dokumen dalam format **BSON (Binary JSON):** bentuknya mirip JSON, tetapi biner dan 
memiliki tipe tambahan yang tidak dimiliki JSON, seperti tanggal (Date), bilangan bulat yang dibedakan dari 
pecahan, dan ObjectID.

---

ObjectID adalah nilai bawaan untuk _id. Panjangnya 12 byte, dan 4 byte pertamanya berisi waktu 
pembuatan. Akibatnya, ObjectID dapat dibuat oleh aplikasi tanpa bertanya ke database, hampir pasti unik, 
dan dapat diurutkan menurut waktu dibuat. Buktinya dari mongosh:

```
> d._id
ObjectId('6ad5652834f3d52956b7dd74')
> d._id.getTimestamp()
ISODate('2026-10-19T00:32:40.000Z')
```

Satu jebakan kecil yang sering lolos: tipe tanggal di BSON hanya menyimpan sampai milidetik, sedangkan 
time.Time di Go menyimpan sampai nanodetik. Hasil uji langsung:

```
waktu dikirim : 2026-10-19T00:34:33.591734937Z
waktu dibaca  : 2026-10-19T00:34:33.591Z
sama persis?  : false
```

Karena itu repository kita membulatkan waktu ke milidetik SEBELUM menyimpan. Tanpa pembulatan, 
response saat membuat ulasan akan menampilkan waktu yang berbeda dari response saat ulasan yang sama 
dibaca kembali.

### A.3 Embedding atau Referencing

Ini keputusan perancangan terpenting di MongoDB. Ada dua cara menghubungkan data:

|  | Embedding (disarangkan) | Referencing (dirujuk) |
| --- | --- | --- |
| Bentuk | Data anak disimpan DI DALAM dokumen induk | Data anak disimpan terpisah; induk hanya menyimpan id-nya |
| Cocok bila | Selalu dibaca bersama induknya, jumlahnya terbatas, tidak dipakai bersama dokumen lain | Sering dibaca sendiri, jumlahnya tumbuh tanpa batas, atau dipakai banyak dokumen |
| Di modul ini | replies — balasan tidak pernah dibaca tanpa ulasannya, dan dibatasi 50 | course_id dan user_id — data kelas dan mahasiswa tinggal di PostgreSQL |

**Batas keras yang wajib diingat:** satu dokumen MongoDB maksimal berukuran 16 MB. Array yang dibiarkan 
tumbuh tanpa batas — misalnya seluruh komentar sebuah forum yang ramai — suatu hari akan menabrak 
batas itu dan seluruh penulisan ke dokumen tersebut gagal. Itulah sebabnya jumlah balasan kita batasi.

Perhatikan juga field username yang ikut disimpan di ulasan, padahal datanya ada di tabel users PostgreSQL. 
Ini disebut denormalisasi: menyalin data agar tidak perlu bertanya ke database lain setiap kali ulasan 
ditampilkan. Harganya: bila seorang mahasiswa mengganti username, ulasan lamanya tetap menampilkan 
nama lama. Untuk ulasan, harga itu dapat diterima — ulasan memang potret saat ditulis. Untuk data saldo 
atau nilai, harga itu tidak dapat diterima.

### A.4 "Tanpa Skema" Bukan Berarti Tanpa Aturan

MongoDB tidak memaksa setiap dokumen memiliki field yang sama. Kebebasan itu juga berarti MongoDB 
tidak akan menolak kesalahan ketik: menyimpan "ratting" alih-alih "rating" akan diterima begitu saja, dan 
dokumen itu tidak akan pernah muncul dalam rata-rata rating. Tanggung jawab menjaga bentuk data 
berpindah ke aplikasi. Di modul ini tanggung jawab itu dipikul tiga hal:

---

• Struct Go bertipe tetap pada repository. Nama field ditulis sekali di tag bson, sehingga tidak mungkin 
salah ketik di tempat lain.

• Validasi deklaratif dari Modul 7 pada setiap request.

• Index unik untuk aturan yang wajib dijaga database, misalnya "satu ulasan per mahasiswa per kelas".

### A.5 Operator Update dan Atomicity

Di MongoDB, perubahan pada SATU dokumen selalu atomik — sama seperti satu pernyataan SQL di 
PostgreSQL. Perubahannya dinyatakan dengan operator:

| Operator | Fungsi | Contoh di modul ini |
| --- | --- | --- |
| $set | Mengganti nilai field | Mengubah rating dan komentar |
| $inc | Menambah atau mengurangi angka | helpful_count + 1 |
| $push | Menambah elemen ke array | Menambah balasan |
| $addToSet | Menambah elemen ke array HANYA bila belum ada | Mencatat siapa yang menilai "membantu" |
| $pull | Menghapus elemen dari array | Dipakai pada tugas mandiri |

**Pelajaran Modul 9 berlaku utuh di sini:** jangan membaca dokumen, memeriksa di Go, lalu menulis. Tulis 
pemeriksaannya di dalam filter, sehingga pemeriksaan dan perubahan terjadi dalam satu operasi. Kami 
menguji keduanya pada tombol "membantu", dengan SATU mahasiswa yang menekannya 20 kali secara 
serentak:

| Cara | Hasil helpful_count (seharusnya 1) |
| --- | --- |
| Baca, periksa di Go, lalu $push dan $inc | 19, 9, 9, 10, 10 pada lima kali percobaan |
| Syarat di dalam filter + $addToSet + $inc | 1 — 1 permintaan berhasil, 19 ditolak 409 |

MongoDB juga mendukung transaction yang melibatkan banyak dokumen, tetapi hanya pada deployment 
replica set — bukan pada pemasangan tunggal seperti di laptop Anda. Bila sebuah fitur sangat sering 
membutuhkan transaction lintas dokumen, itu pertanda kuat datanya lebih cocok disimpan di PostgreSQL.

### A.6 Index

Prinsipnya sama dengan PostgreSQL: index adalah daftar isi yang membuat database tidak perlu membaca 
seluruh collection. Dua jenis yang baru:

• Multikey index — index pada field bertipe array. Setiap elemen array diindeks, sehingga pencarian 
"ulasan dengan tag praktikal" tidak perlu membuka setiap dokumen.

• Unique index gabungan — seperti UNIQUE (course_id, user_id) di PostgreSQL. Inilah yang menjamin 
satu mahasiswa hanya menulis satu ulasan per kelas, bahkan bila dua request datang serentak.

Bukti index benar-benar dipakai, dari explain() di mongosh:

---

daftar ulasan satu kelas -> index: course_newest
dokumen diperiksa: 6   dikembalikan: 6
filter tag "praktikal"   -> index: course_tags
dokumen diperiksa: 2   dikembalikan: 2
Jumlah dokumen yang diperiksa sama dengan yang dikembalikan: tidak ada dokumen yang dibaca sia-sia.

### A.7 Aggregation Pipeline

Aggregation pipeline bekerja seperti ban berjalan di pabrik: dokumen masuk dari satu ujung, setiap tahap 
mengerjakan satu hal, lalu meneruskan hasilnya ke tahap berikutnya.

| Tahap | Padanan SQL | Fungsi |
| --- | --- | --- |
| $match | WHERE | Menyaring dokumen |
| $group | GROUP BY | Mengelompokkan dan menghitung ($sum, $avg) |
| $unwind | — | Memecah array: satu dokumen dengan 3 tag menjadi 3 dokumen |
| $sort / $limit | ORDER BY / LIMIT | Mengurutkan dan membatasi |
| $facet | — | Menjalankan beberapa pipeline kecil atas data yang sama sekaligus |

$unwind adalah tahap yang paling sering membingungkan. Bayangkan dokumen dengan tags: ["praktikal", 
"seru"]. Setelah $unwind pada tags, dokumen itu menjadi dua dokumen yang identik, satu dengan tags: 
"praktikal" dan satu lagi dengan tags: "seru". Barulah keduanya dapat dihitung oleh $group.

### A.8 NoSQL Injection

MongoDB tidak memakai SQL, tetapi bukan berarti kebal injeksi. Bila isi body JSON langsung dipakai sebagai 
filter, penyerang dapat mengirim operator alih-alih nilai. Diuji langsung di mongosh:

```javascript
db = db.getSiblingDB("latihan_mongo");
db.akun_demo.drop();
db.akun_demo.insertOne({ username: "admin", password: "rahasia-sekali" });

// Seolah-olah inilah isi body JSON yang dikirim penyerang
const body = JSON.parse('{"username": "admin", "password": {"$ne": ""}}');

print("== query yang menerima body apa adanya ==");
printjson(db.akun_demo.findOne({ username: body.username, password: body.password }));

print("== query yang memaksa password bertipe string ==");
const password = typeof body.password === "string" ? body.password : null;
printjson(db.akun_demo.findOne({ username: body.username, password: password }));


== query yang menerima body apa adanya ==
{
  _id: ObjectId('6ad565d22e5c62746d430056'),
  username: 'admin',
  password: 'rahasia-sekali'
}
== query yang memaksa password bertipe string ==
null
```

---

Filter pertama berbunyi "password yang tidak sama dengan kosong" — benar untuk password apa pun, 
sehingga penyerang masuk tanpa mengetahui password. Di Go, pertahanannya datang dengan sendirinya 
selama body didekode ke struct bertipe tetap, bukan ke map[string]any:

map[string]any : password = map[string]interface {}{"$ne":""}
struct bertipe : json: cannot unmarshal object into Go struct field
typed.password of type string

**Aturannya sederhana:** jangan pernah meneruskan isi request ke filter MongoDB tanpa melewati struct 
bertipe tetap. Ini padanan langsung dari aturan "selalu pakai parameter, jangan rangkai string" pada SQL di 
Modul 3.

### A.9 Dua Database dalam Satu Aplikasi

Memakai lebih dari satu jenis database dalam satu aplikasi disebut polyglot persistence. Keuntungannya 
jelas: setiap data disimpan di tempat yang paling cocok. Harganya juga perlu disadari sejak awal:

| Konsekuensi | Artinya bagi kita |
| --- | --- |
| Tidak ada FOREIGN KEY lintas database | MongoDB tidak tahu apakah course_id 99999 ada di PostgreSQL. Service yang harus memeriksanya. |
| Tidak ada transaction lintas database | Pemeriksaan "terdaftar di kelas" (PostgreSQL) dan penyimpanan ulasan (MongoDB) tidak atomik. Untuk ulasan, celah sekecil ini dapat diterima. |
| Data yatim | Bila sebuah kelas dihapus di PostgreSQL, ulasannya tetap tinggal di MongoDB. |
| Dua titik kegagalan | Aplikasi kini bergantung pada dua server. Health check harus memeriksa keduanya. |

Yang terjadi bila MongoDB dimatikan saat aplikasi berjalan (diuji langsung):

GET /health                   -> 503 "MongoDB tidak dapat dihubungi"   (2,0 detik)
GET /courses/1/reviews        -> 500                                (5,0 detik)
GET /courses   (PostgreSQL)   -> 200                                (0,002 detik)
setelah MongoDB dinyalakan kembali:
GET /health                   -> 200  — pulih sendiri, tanpa restart aplikasi

Fitur yang bergantung pada PostgreSQL tetap berjalan normal. Inilah sisi baik pemisahan: satu bagian yang 
mati tidak menjatuhkan seluruh aplikasi.

## B. Langkah Panduan

Lanjutkan proyek latihan-fiber dari Modul 9. Seluruh langkah di bawah sudah diuji dengan MongoDB 
Community Server 9.0.4, mongosh 2.13.0, Go 1.26, dan driver resmi go.mongodb.org/mongo-driver/v2 versi 
2.9.2.

| LANGKAH 1 — Memasang MongoDB |
| --- |
| Periksa sistem operasi Anda lebih dulu |

---

Menurut dokumentasi resmi, MongoDB 9.0 Community mendukung Windows 11 dan Windows Server 2022 
(64-bit), macOS 14 atau lebih baru, serta Ubuntu 24.04 dan 22.04. Windows 10 TIDAK termasuk daftar yang 
didukung, dan menjalankan MongoDB di dalam WSL juga tidak didukung.
Bila laptop Anda tidak termasuk daftar tersebut, langsung gunakan MongoDB Atlas (bagian 1.4). Jangan 
menghabiskan waktu praktikum untuk memaksa pemasangan yang tidak didukung.

#### 1.1 Windows

1. Buka MongoDB Download Center di https://www.mongodb.com/try/download/community. Pilih 
Version 9.0, Platform Windows, Package msi, lalu Download.

2. Jalankan file .msi. Pada Choose Setup Type, pilih Complete.

3. Pada Service Configuration, biarkan Install MongoD as a Service tercentang dan pilih Run the service as 
Network Service user (Default). Nama layanan bawaannya MongoDB.

4. Biarkan pilihan Install MongoDB Compass tercentang. Compass adalah aplikasi grafis untuk melihat isi 
database.

5. Klik Install. Layanan MongoDB langsung berjalan setelah pemasangan selesai.

6. Pasang mongosh secara TERPISAH — installer .msi server tidak menyertakannya. Buka 
https://www.mongodb.com/try/download/shell, pilih Windows 64-bit (10+) (MSI), unduh, lalu 
jalankan.

Periksa hasilnya di Command Prompt yang baru dibuka:

mongosh --version
mongosh

Program server terpasang di C:\Program Files\MongoDB\Server\9.0\bin. Untuk menghentikan atau 
menyalakan ulang layanan, buka aplikasi Services, cari MongoDB, lalu klik kanan → Stop atau Start.

#### 1.2 macOS (Homebrew)

Pastikan Xcode command-line tools dan Homebrew sudah terpasang, lalu jalankan di Terminal:

xcode-select --install          # lewati bila sudah pernah
brew tap mongodb/brew
brew trust mongodb/brew
brew update
brew install mongodb-community@9.0
brew services start mongodb-community@9.0
brew services list               # mongodb-community harus berstatus started
mongosh

Pemasangan lewat Homebrew sudah menyertakan mongosh. Lokasi file bergantung pada jenis prosesor:

|  | Prosesor Intel | Apple Silicon (M1 dan seterusnya) |
| --- | --- | --- |
| File konfigurasi | /usr/local/etc/mongod.conf | /opt/homebrew/etc/mongod.conf |
| Folder log | /usr/local/var/log/mongodb | /opt/homebrew/var/log/mongodb |
| Folder data | /usr/local/var/mongodb | /opt/homebrew/var/mongodb |

---

Bila macOS menolak menjalankan mongod karena "pengembang tidak dapat diverifikasi", buka System 
Settings → Privacy & Security, lalu klik Open Anyway pada pesan tentang mongod. Untuk mematikan layanan: 
brew services stop mongodb-community@9.0. Compass dipasang terpisah dari 
https://www.mongodb.com/try/download/compass (berkas .dmg).

#### 1.3 Linux (Ubuntu 24.04 dan 22.04)

sudo apt install gnupg curl
curl -fsSL https://pgp.mongodb.com/server-9.asc | \
sudo gpg -o /usr/share/keyrings/mongodb-server-9.gpg --dearmor
# Ubuntu 24.04 (noble). Untuk 22.04 ganti "noble" menjadi "jammy".
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-9.gpg ] 
https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/9.0 multiverse" | sudo tee 
/etc/apt/sources.list.d/mongodb-org-9.0.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
sudo systemctl status mongod
mongosh

**Perhatikan nama kunci: server-9.asc, bukan server-9.0.asc**
Saat modul ini disusun, halaman instalasi Linux resmi masih menampilkan perintah untuk seri 8.x dengan kunci 
server-8.0.asc. Mengikuti pola itu untuk 9.0 — kunci server-8.0.asc atau server-9.0.asc — GAGAL. Yang 
pertama ditolak apt dengan pesan NO_PUBKEY F366D55B602E502D; yang kedua tidak ada sama sekali (404).
Perintah di atas sudah diuji pada Ubuntu 24.04 dan berhasil memasang MongoDB 9.0.4 beserta mongosh 
2.13.0. Bila suatu saat dokumentasi resmi diperbarui dan berbeda dari modul ini, ikuti dokumentasi resmi.

Paket mongodb-org sudah menyertakan mongosh. Data tersimpan di /var/lib/mongodb dan log di 
/var/log/mongodb/mongod.log.

#### 1.4 Cadangan: MongoDB Atlas

Atlas adalah MongoDB yang dijalankan di cloud oleh MongoDB sendiri. Tersedia cluster gratis tanpa kartu 
kredit — cukup untuk seluruh praktikum ini. Gunakan bila sistem operasi Anda tidak didukung atau 
pemasangan lokal gagal.

1. Ikuti panduan resmi Get Started di https://www.mongodb.com/docs/get-started/ untuk membuat 
akun dan cluster gratis.

2. Buat database user, lalu simpan username dan password-nya di tempat aman.

3. Pada pengaturan akses jaringan, izinkan alamat IP komputer Anda.

4. Di halaman Clusters, klik Connect → Drivers, pilih Go, lalu salin connection string. Bentuknya diawali 
mongodb+srv://.

5. Ganti <db_password> di dalam connection string dengan password database user Anda, lalu 
tempelkan ke MONGO_URI pada file .env (Langkah 3).

---

File .env berisi password database Atlas Anda. Pastikan .env tercantum di .gitignore — **connection string 
yang bocor ke GitHub berarti siapa pun dapat membaca dan menghapus seluruh data Anda.**

Satu keterbatasan Atlas untuk praktikum: membutuhkan koneksi internet yang stabil, dan setiap query 
menempuh perjalanan ke server di luar negeri. Angka waktu tanggap pada modul ini diukur pada MongoDB 
lokal; di Atlas angkanya akan lebih besar.

#### LANGKAH 2 — Berkenalan dengan mongosh

Sebelum menulis satu baris Go pun, kenali MongoDB dari dalam. Simpan skrip berikut sebagai latihan.js, lalu 
jalankan dengan mongosh latihan.js — atau ketik perintahnya satu per satu di dalam mongosh.

```
// Latihan mongosh — dijalankan apa adanya di modul
db = db.getSiblingDB("latihan_mongo");
db.mahasiswa.drop();
print("== insertOne ==");
printjson(db.mahasiswa.insertOne({ nim: "434221001", nama: "Andi", angkatan: 2023, minat: ["backend", 
"data"] }));
print("== insertMany ==");
printjson(db.mahasiswa.insertMany([
  { nim: "434221002", nama: "Budi", angkatan: 2023, minat: ["mobile"] },
  { nim: "434221003", nama: "Citra", angkatan: 2024, minat: ["data", "ai"], organisasi: { nama: 
"HIMA", jabatan: "Ketua" } }
]));
print("== find angkatan 2023 ==");
printjson(db.mahasiswa.find({ angkatan: 2023 }, { _id: 0, nama: 1, minat: 1 }).toArray());
print("== find minat data ==");
printjson(db.mahasiswa.find({ minat: "data" }, { _id: 0, nama: 1 }).toArray());
print("== find field bersarang ==");
printjson(db.mahasiswa.find({ "organisasi.jabatan": "Ketua" }, { _id: 0, nama: 1 }).toArray());
print("== updateOne $push ==");
printjson(db.mahasiswa.updateOne({ nim: "434221002" }, { $push: { minat: "backend" } }));
print("== updateOne $inc pada field yang belum ada ==");
printjson(db.mahasiswa.updateOne({ nim: "434221001" }, { $inc: { poin: 10 } }));
printjson(db.mahasiswa.findOne({ nim: "434221001" }, { _id: 0, nama: 1, poin: 1 }));
print("== createIndex unik ==");
printjson(db.mahasiswa.createIndex({ nim: 1 }, { unique: true }));
print("== insert nim ganda ==");
try { db.mahasiswa.insertOne({ nim: "434221001", nama: "Andi Palsu" }); } catch (e) { 
print(e.message); }
print("== deleteOne ==");
printjson(db.mahasiswa.deleteOne({ nim: "434221003" }));
print("== countDocuments ==");
print(db.mahasiswa.countDocuments());
print("== ObjectId berisi waktu ==");
const d = db.mahasiswa.findOne({ nim: "434221001" });
print(d._id); print(d._id.getTimestamp());
```

#### Keluaran yang diamati (dipersingkat):

```ruby
== insertOne ==
{ acknowledged: true, insertedId: ObjectId('6ad5652834f3d52956b7dd74') }
== find angkatan 2023 ==
[ { nama: 'Andi', minat: [ 'backend', 'data' ] },
  { nama: 'Budi', minat: [ 'mobile' ] } ]
== find minat data ==
[ { nama: 'Andi' }, { nama: 'Citra' } ]
== find field bersarang ==
[ { nama: 'Citra' } ]
== updateOne $inc pada field yang belum ada ==
{ nama: 'Andi', poin: 10 }
== createIndex unik ==
nim_1
== insert nim ganda ==
E11000 duplicate key error collection: latihan_mongo.mahasiswa index: nim_1
  dup key: { nim: "434221001" }
== countDocuments ==
```

---

Empat hal yang perlu diperhatikan dari keluaran itu:

• Database latihan_mongo dan collection mahasiswa tidak pernah dibuat secara eksplisit. Keduanya 
muncul otomatis saat dokumen pertama disimpan.

• Citra memiliki field organisasi, Andi dan Budi tidak. MongoDB menerimanya tanpa keberatan.

• Filter { minat: "data" } menemukan dokumen yang array minat-nya MENGANDUNG "data". Pencarian di 
dalam array tidak membutuhkan sintaks khusus.

• $inc pada field yang belum ada tidak gagal — field itu dibuat dengan nilai awal 0 lalu ditambah. 
Nyaman, tetapi juga berarti salah ketik nama field tidak akan pernah dilaporkan.

Buka juga Compass, sambungkan ke mongodb://localhost:27017, dan temukan collection mahasiswa di 
database latihan_mongo. Melihat data yang sama dari dua alat yang berbeda membantu membangun 
gambaran yang utuh.

**LANGKAH 3 — Menghubungkan Go ke MongoDB**

go get go.mongodb.org/mongo-driver/v2

Driver versi 2.9 membutuhkan Go 1.25 atau lebih baru. Periksa dengan go version bila perintah di atas gagal.

```
▸.env — tambahan

  MONGO_URI=mongodb://localhost:27017
  MONGO_DATABASE=praktikum_backend
```

▸ **database/mongo.go**

```go
package database

import (
    "context"
    "fmt"
    "time"

    "go.mongodb.org/mongo-driver/v2/mongo"
    "go.mongodb.org/mongo-driver/v2/mongo/options"
    "go.mongodb.org/mongo-driver/v2/mongo/readpref"

    "latihan-fiber/config"
)

// NewMongoClient menyiapkan client MongoDB dan memastikan servernya benar-benar
// dapat dihubungi.
//
// Berbeda dari pgxpool, mongo.Connect pada driver v2 TIDAK menghubungi server
// sama sekali — ia hanya menyiapkan client. Alamat yang salah atau server yang
// mati baru ketahuan saat query pertama. Karena itu Ping wajib dilakukan di sini:
// lebih baik aplikasi menolak menyala daripada gagal pada request pertama.
func NewMongoClient(ctx context.Context) (*mongo.Client, error) {
    opts := options.Client().
        ApplyURI(config.GetEnv("MONGO_URI", "mongodb://localhost:27017")).
        SetServerSelectionTimeout(5 * time.Second).
        SetMaxPoolSize(uint64(config.GetEnvInt("MONGO_MAX_POOL", 20)))

    client, err := mongo.Connect(opts)
    if err != nil {
        return nil, fmt.Errorf("menyiapkan client MongoDB: %w", err)
    }
```

---

```go
    pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()
    if err := client.Ping(pingCtx, readpref.Primary()); err != nil {
        _ = client.Disconnect(context.Background())
        return nil, fmt.Errorf("ping MongoDB: %w", err)
    }

    return client, nil
}
```

▸ **main.go — setelah koneksi PostgreSQL**

```go
mongoClient, err := database.NewMongoClient(context.Background())
if err != nil {
    logger.Error("gagal terhubung ke MongoDB", slog.String("error", err.Error()))
    os.Exit(1)
}
// Disconnect menutup seluruh koneksi di pool milik driver. Diberi batas
// waktu sendiri, karena context milik request sudah tidak berlaku saat
// aplikasi berhenti.
defer func() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    _ = mongoClient.Disconnect(ctx)
}()
mongoDB := mongoClient.Database(config.GetEnv("MONGO_DATABASE", "praktikum_backend"))
```

▸ **route/route.go — health check kini memeriksa dua database**

```go
// healthCheck kini memeriksa DUA database. Aplikasi dianggap sehat hanya
// bila keduanya dapat dihubungi, dan pesan kegagalannya menyebut yang mana.
func healthCheck(pool *pgxpool.Pool, mongoClient *mongo.Client) fiber.Handler {
    return func(c *fiber.Ctx) error {
        ctx, cancel := context.WithTimeout(c.UserContext(), 2*time.Second)
        defer cancel()
        if err := pool.Ping(ctx); err != nil {
            return helper.ServiceUnavailable("PostgreSQL tidak dapat dihubungi")
        }
        if err := mongoClient.Ping(ctx, nil); err != nil {
            return helper.ServiceUnavailable("MongoDB tidak dapat dihubungi")
        }
        return helper.Success(c, fiber.StatusOK, "server, PostgreSQL, dan MongoDB berjalan", nil)
    }
}
```

Tambahkan field Mongo *mongo.Client pada struct Dependencies, lalu isi dengan mongoClient di main.go. 
Jalankan aplikasi; bila MongoDB mati, aplikasi akan menolak menyala:

{"level":"ERROR","msg":"gagal terhubung ke MongoDB","error":"ping MongoDB:
server selection error: context deadline exceeded, ... dial tcp
127.0.0.1:27017: connect: connection refused"}

#### LANGKAH 4 — Model dan Bentuk Dokumen

▸ **app/model/review.go**

package model
import "time"
// Review adalah bentuk ulasan yang dikenal seluruh aplikasi.
//
// Perhatikan: tidak ada satu pun tipe dari driver MongoDB di sini. ID disimpan
// sebagai string, bukan bson.ObjectID. Package model tetap tidak bergantung pada
// apa pun — aturan yang sama sejak Modul 4. Urusan menerjemahkan ke bentuk BSON
// adalah tugas repository.
type Review struct {
ID           string    `json:"id"`

---

```javascript
    CourseID      int        `json:"course_id"`
    UserID        int        `json:"user_id"`
   Username      string     `json:"username"`
    Rating        int        `json:"rating"`
    Comment       string     `json:"comment"`
    Tags         []string   `json:"tags"`
    Replies       []Reply    `json:"replies"`
    HelpfulCount int        `json:"helpful_count"`
    CreatedAt     time.Time  `json:"created_at"`
    UpdatedAt     time.Time  `json:"updated_at"`


// Reply disimpan DI DALAM dokumen Review (embedding), bukan terpisah. Balasan tidak pernah dibaca tanpa ulasan ini
type Reply struct {
    ID          string     `json:"id"`
    UserID      int        `json:"user_id"`
   Username      string     `json:"username"`
    Body        string     `json:"body"`
    CreatedAt time.Time  `json:"created_at"`
}


type CreateReviewRequest struct {
    Rating    int        `json:"rating"  validate:"required,min=5"`
    Comment string    `json:"comment"  validate:"required,min=5"`
    Tags      []string   `json:"tags"    validate:"max=5,dive"`
}

// UpdateReviewRequest memakai pointer seperti PATCH pada nil berarti "tidak dikirim", bukan "dikosongkan".
type UpdateReviewRequest struct {
    Rating    *int        `json:"rating,omitempty"  validate:
    Comment    *string     `json:"comment,omitempty"  validate:
    Tags      *[]string   `json:"tags,omitempty"  validate:
}

type ReplyRequest struct {
    Body string `json:"body"  validate:"required,min=2,max"
}

// ReviewQuery adalah parameter daftar ulasan satu kelas.
type ReviewQuery struct {
    CourseID int
    Tag        string
    Before    string // id ulasan terakhir yang sudah dilih
    Limit     int
}

type ReviewSummary struct {
    CourseID      int            `json:"course_id"`
    Count        int            `json:"count"`
    AverageRating float64        `json:"average_rating"`
    Distribution map[string]int `json:"distribution"`
    TopTags      []TagCount      `json:"top_tags"`
}

type TagCount struct {
    Tag        string `json:"tag"`
    Total int        `json:"total"`
}
```

````
dan di collection
knya.

```bash
min=1,max=5"
min=10,max=1000"
min=2,max=30"
```

Modul 2 dan Modul 7:

```bash
omitnil,min=1,max=5"
omitnil,min=10,max=1000"
omitnil,max=5,dive,min=2,max=30"
```

500"

at client
````

Model tidak mengenal MongoDB sama sekali. Bentuk dokumen di database didefinisikan terpisah di repository:

````
- `app/repository/review_repository.go - bagian awal`

```package repository

import (
    "context"
    "errors"
```
````

---

```javascript
    "fmt"
    "strconv"
    "time"

    "go.mongodb.org/mongo-driver/v2/bson"
    "go.mongodb.org/mongo-driver/v2/mongo"
    "go.mongodb.org/mongo-driver/v2/mongo/options"

    "latihan-fiber/app/model"
)

var (
    ErrInvalidID     = errors.New("format id tidak valid")
    ErrNotOwner     = errors.New("bukan pemilik data")
    ErrOwnReview     = errors.New("tidak boleh menilai ulu"
    ErrAlreadyVoted  = errors.New("sudah pernah menilai uu"
    ErrReplyLimit    = errors.New("jumlah balasan sudah mui")

// MaxRepliesPerReview membatasi pertumbuhan array repli
// MongoDB maksimal 16 MB; array yang dibiarkan tumbuh t
// akan menabrak batas itu.
const MaxRepliesPerReview = 50

type ReviewRepository interface {
    EnsureIndexes(ctx context.Context) error
    Create(ctx context.Context, r model.Review) (model.R)
    FindByID(ctx context.Context, id string) (model.RevI
    FindByCourse(ctx context.Context, q model.ReviewQuer
    UpdateOwn(ctx context.Context, id string, userID int
(model.Review, error)
    Delete(ctx context.Context, id string, userID int, a
    AddReply(ctx context.Context, id string, reply model
    MarkHelpful(ctx context.Context, id string, userID i
    Summary(ctx context.Context, courseID int) (model.Re
}

// reviewDocument adalah bentuk ulasan SEBAGAIMANA TERSI
//
// Tag bson menentukan nama field di database; tag json
// struct ini tidak pernah dikirim ke client. Pemisahan
// model tetap bebas dari tipe-tipe milk driver.
type reviewDocument struct {
    ID          bson.ObjectID   `bson:"_id,omitempty"`
    CourseID     int           `bson:"course_id"`
    UserID       int           `bson:"user_id"`
   Username     string         `bson:"username"`
    Rating       int           `bson:"rating"`
    Comment      string         `bson:"comment"`
    Tags        []string       `bson:"tags"`
    Replies      []replyDocument `bson:"replies"`
    HelpfulCount int           `bson:"helpful_count"`
    HelpfulBy     []int           `bson:"helpful_by"`
    CreatedAt     time.Time       `bson:"created_at"`
    UpdatedAt     time.Time       `bson:"updated_at"`
}

type replyDocument struct {
    ID          bson.ObjectID   `bson:"_id"`
    UserID       int           `bson:"user_id"`
   Username     string         `bson:"username"`
    Body        string         `bson:"body"`
    CreatedAt time.Time       `bson:"created_at"`
}

func (d reviewDocument) toModel() model.Review {
    replies := make([]model.Reply, 0, len(d.Replies))
    for _, r := range d.Replies {
        replies = append(replies, model.Reply{
            ID: r.ID.Hex(), UserID: r.UserID, Username:
            Body: r.Body, CreatedAt: r.CreatedAt,
        })
    }
}
```

```bash
van sendiri")
van ini")
capai batas")


. Satu dokumen
pa batas suatu saat



view, error)
(, error)
([[]model.Review, error]
req model.UpdateReviewRequest)

Owner bool) error
reply) (model.Review, error)
) (model.Review, error)
newSummary, error)


AN di MongoDB.

dak diperlukan karena
i membuat package


Username,
```

---

tags := d.Tags
if tags == nil {
tags = []string{}
}
return model.Review{
ID: d.ID.Hex(), CourseID: d.CourseID, UserID: d.UserID, Username: d.Username,
Rating: d.Rating, Comment: d.Comment, Tags: tags, Replies: replies,
HelpfulCount: d.HelpfulCount, CreatedAt: d.CreatedAt, UpdatedAt: d.UpdatedAt,
}
}
type reviewMongoRepository struct{ coll *mongo.Collection }
func NewReviewRepository(db *mongo.Database) ReviewRepository {
return &reviewMongoRepository{coll: db.Collection("course_reviews")}
}
// now membulatkan waktu ke milidetik. Tipe date pada BSON hanya menyimpan
// sampai milidetik, sedangkan time.Time di Go menyimpan sampai nanodetik.
// Tanpa pembulatan, nilai yang dikirim ke client saat membuat ulasan akan
// berbeda dari nilai yang dibaca kembali dari database.
func now() time.Time { return time.Now().UTC().Truncate(time.Millisecond) }
func parseID(id string) (bson.ObjectID, error) {
oid, err := bson.ObjectIDFromHex(id)
if err != nil {
return bson.ObjectID{}, ErrInvalidID
}
return oid, nil
}
// EnsureIndexes dijalankan sekali saat aplikasi menyala. Membuat index yang
// sudah ada tidak melakukan apa pun, sehingga aman dipanggil berulang kali.

**Mengapa repot memiliki dua struct untuk satu data?** Karena aturan arsitektur sejak Modul 4: package model 
tidak bergantung pada apa pun. Seandainya model.Review memakai bson.ObjectID, seluruh package yang 
memakai model — termasuk service dan handler — ikut bergantung pada driver MongoDB. Dengan 
pemisahan ini, MongoDB tetap menjadi urusan repository saja. Field helpful_by bahkan tidak ada di model, 
karena client tidak perlu tahu siapa saja yang menilai.

#### LANGKAH 5 — Index, Menyimpan, dan Membaca

▸ **app/repository/review_repository.go — index**

// EnsureIndexes dijalankan sekali saat aplikasi menyala. Membuat **index** yang
// sudah ada tidak melakukan apa pun, sehingga aman dipanggil berulang kali.
func (r *reviewMongoRepository) EnsureIndexes(ctx context.Context) error {
_, err := r.coll.Indexes().CreateMany(ctx, []mongo.IndexModel{
{
// Satu mahasiswa hanya boleh menulis SATU ulasan per kelas.
// Aturan ini dijaga database, bukan hanya diperiksa di kode.
Keys:    bson.D{{Key: "course_id", Value: 1}, {Key: "user_id", Value: 1}},
Options: options.Index().SetUnique(true).SetName("course_user_unique"),
},
{
// Mendukung daftar ulasan satu kelas, terbaru lebih dulu.
Keys:    bson.D{{Key: "course_id", Value: 1}, {Key: "_id", Value: -1}},
Options: options.Index().SetName("course_newest"),
},
{
// Mendukung filter berdasarkan tag. Index pada field array
// disebut multikey index: setiap elemen array diindeks.
Keys:    bson.D{{Key: "course_id", Value: 1}, {Key: "tags", Value: 1}},
Options: options.Index().SetName("course_tags"),
},
})
if err != nil {

---

```go
        return fmt.Errorf("membuat index course_reviews: %w", err)
    }
    return nil
}

▸  app/repository/review_repository.go — Create, FindByID, FindByCourse

  func (r *reviewMongoRepository) Create(ctx context.Context, rv model.Review) (model.Review, error) {
      t := now()
      doc := reviewDocument{
          ID:       bson.NewObjectID(),
          CourseID: rv.CourseID, UserID: rv.UserID, Username: rv.Username,
          Rating: rv.Rating, Comment: rv.Comment, Tags: rv.Tags,
          Replies: []replyDocument{}, HelpfulBy: []int{},
          CreatedAt: t, UpdatedAt: t,
      }
      if doc.Tags == nil {
          doc.Tags = []string{}
      }

      if _, err := r.coll.InsertOne(ctx, doc); err != nil {
          if mongo.IsDuplicateKeyError(err) {
              return model.Review{}, ErrDuplicate
          }
          return model.Review{}, fmt.Errorf("menyimpan ulasan: %w", err)
      }
      return doc.toModel(), nil
  }

  func (r *reviewMongoRepository) FindByID(ctx context.Context, id string) (model.Review, error) {
      oid, err := parseID(id)
      if err != nil {
          return model.Review{}, err
      }

      var doc reviewDocument
      if err := r.coll.FindOne(ctx, bson.M{"_id": oid}).Decode(&doc); err != nil {
          if errors.Is(err, mongo.ErrNoDocuments) {
              return model.Review{}, ErrNotFound
          }
          return model.Review{}, fmt.Errorf("mengambil ulasan: %w", err)
      }
      return doc.toModel(), nil
  }

  // FindByCourse mengambil ulasan satu kelas, terbaru lebih dulu.
  //
  // ObjectID memuat waktu pembuatannya, sehingga mengurutkan berdasarkan _id
  // sama dengan mengurutkan berdasarkan waktu dibuat — dan _id dijamin unik.
  // Itulah sebabnya _id dapat langsung dipakai sebagai cursor seperti Modul 7.
  func (r *reviewMongoRepository) FindByCourse(ctx context.Context, q model.ReviewQuery) 
  ([]model.Review, error) {
      filter := bson.M{"course_id": q.CourseID}

      // Nilai q.Tag selalu bertipe string. Ia tidak mungkin berubah menjadi
      // operator seperti {"$ne": null}, karena tipenya sudah dipastikan oleh Go.
      if q.Tag != "" {
          filter["tags"] = q.Tag
      }
      if q.Before != "" {
          before, err := parseID(q.Before)
          if err != nil {
              return nil, err
          }
          filter["_id"] = bson.M{"$lt": before}
      }

      opts := options.Find().
          SetSort(bson.D{{Key: "_id", Value: -1}}).
          SetLimit(int64(q.Limit)).
          // helpful_by tidak pernah dikirim ke client; tidak perlu diambil.
          SetProjection(bson.M{"helpful_by": 0})
```

---

```go
    cursor, err := r.coll.Find(ctx, filter, opts)
    if err != nil {
        return nil, fmt.Errorf("mengambil daftar ulasan: %w", err)
    }
    defer cursor.Close(ctx)

    var docs []reviewDocument
    if err := cursor.All(ctx, &docs); err != nil {
        return nil, fmt.Errorf("membaca daftar ulasan: %w", err)
    }

    result := make([]model.Review, 0, len(docs))
    for _, d := range docs {
        result = append(result, d.toModel())
    }
    return result, nil
}
```

Perhatikan mongo.IsDuplicateKeyError(err) pada Create. Itulah padanan pemeriksaan SQLSTATE 23505 di 
Modul 9: index unik menolak ulasan kedua dari mahasiswa yang sama, dan repository menerjemahkannya 
menjadi ErrDuplicate yang sudah kita kenal.

#### LANGKAH 6 — Update yang Atomik

```go
▸  app/repository/review_repository.go — mengubah dan menghapus

  // UpdateOwn mengubah ulasan HANYA bila pemanggil adalah pemiliknya.
  //
  // Pemeriksaan kepemilikan diletakkan di dalam filter, bukan diperiksa lebih
  // dulu lalu di-update. Satu operasi, tanpa celah di antaranya — prinsip yang
  // sama dengan UPDATE bersyarat pada Modul 9.
  func (r *reviewMongoRepository) UpdateOwn(ctx context.Context, id string, userID int, req 
  model.UpdateReviewRequest) (model.Review, error) {
      oid, err := parseID(id)
      if err != nil {
          return model.Review{}, err
      }

      set := bson.M{"updated_at": now()}
      if req.Rating != nil {
          set["rating"] = *req.Rating
      }
      if req.Comment != nil {
          set["comment"] = *req.Comment
      }
      if req.Tags != nil {
          set["tags"] = *req.Tags
      }

      opts := options.FindOneAndUpdate().SetReturnDocument(options.After)

      var doc reviewDocument
      err = r.coll.FindOneAndUpdate(ctx,
          bson.M{"_id": oid, "user_id": userID},
          bson.M{"$set": set},
          opts,
      ).Decode(&doc)
      if err == nil {
          return doc.toModel(), nil
      }
      if !errors.Is(err, mongo.ErrNoDocuments) {
          return model.Review{}, fmt.Errorf("mengubah ulasan: %w", err)
      }
      return model.Review{}, r.whyNoMatch(ctx, oid)
  }

  // whyNoMatch membedakan "ulasannya tidak ada" dari "ulasannya ada, tetapi
```

---

```go
// bukan milik Anda" setelah sebuah operasi bersyarat tidak mengenai dokumen.
func (r *reviewMongoRepository) whyNoMatch(ctx context.Context, oid bson.ObjectID) error {
    count, err := r.coll.CountDocuments(ctx, bson.M{"_id": oid})
    if err != nil {
        return fmt.Errorf("memeriksa ulasan: %w", err)
    }
    if count == 0 {
        return ErrNotFound
    }
    return ErrNotOwner
}

func (r *reviewMongoRepository) Delete(ctx context.Context, id string, userID int, anyOwner bool) 
error {
    oid, err := parseID(id)
    if err != nil {
        return err
    }

    filter := bson.M{"_id": oid}
    if !anyOwner {
        filter["user_id"] = userID
    }

    res, err := r.coll.DeleteOne(ctx, filter)
    if err != nil {
        return fmt.Errorf("menghapus ulasan: %w", err)
    }
    if res.DeletedCount == 0 {
        return r.whyNoMatch(ctx, oid)
    }
    return nil
}
```

##### ▸ app/repository/review_repository.go — balasan dan "membantu"

```go
  // AddReply menambahkan satu balasan ke dalam array replies.
  //
  // Syarat "replies.49 tidak ada" berarti array belum berisi 50 elemen
  // (indeks 0 sampai 49). Pemeriksaan batas dan penambahan terjadi dalam satu
  // operasi, sehingga dua balasan serentak tidak dapat sama-sama lolos ketika
  // tinggal satu tempat tersisa.
  func (r *reviewMongoRepository) AddReply(ctx context.Context, id string, reply model.Reply) 
  (model.Review, error) {
      oid, err := parseID(id)
      if err != nil {
          return model.Review{}, err
      }
      doc := replyDocument{
          ID: bson.NewObjectID(), UserID: reply.UserID, Username: reply.Username,
          Body: reply.Body, CreatedAt: now(),
      }
      limitField := "replies." + strconv.Itoa(MaxRepliesPerReview-1)
      var updated reviewDocument
      err = r.coll.FindOneAndUpdate(ctx,
          bson.M{"_id": oid, limitField: bson.M{"$exists": false}},
          bson.M{"$push": bson.M{"replies": doc}},
          options.FindOneAndUpdate().SetReturnDocument(options.After),
      ).Decode(&updated)
      if err == nil {
          return updated.toModel(), nil
      }
      if !errors.Is(err, mongo.ErrNoDocuments) {
          return model.Review{}, fmt.Errorf("menambah balasan: %w", err)
      }
      count, err := r.coll.CountDocuments(ctx, bson.M{"_id": oid})
      if err != nil {
          return model.Review{}, fmt.Errorf("memeriksa ulasan: %w", err)
      }
      if count == 0 {
```

---

```javascript
        return model.Review{}, ErrNotFound
    }
    return model.Review{}, ErrReplyLimit
}

// MarkHelpful menandai ulasan sebagai membantu, mendat
//
// Tiga syarat di dalam filter: ulasannya ada, buku
// pemberi nilai belum tercatat di helpful_by. Bilah
// $addToSet mencatat pemberi nilai dan $inc menam
// operasi atomik. Mengirim request yang sama dua
// dua kali.
func (r *reviewMongoRepository) MarkHelpful(ctx com
(model.Review, error) {
    oid, err := parseID(id)
    if err != nil {
        return model.Review{}, err
    }

    var updated reviewDocument
    err = r.coll.FindOneAndUpdate(ctx,
        bson.M{
            "_id":         oid,
            "user_id":      bson.M{"$ne": userID},
            "helpful_by":   bson.M{$ne": userID},
        },
        bson.M{
            "$addToSet": bson.M{"helpful_by": userID},
            "$inc":        bson.M{"helpful_count": 1}
        },
        options.FindOneAndUpdate().SetReturnDocument()
    ).Decode(&updated)
    if err == nil {
        return updated.toModel(), nil
    }
    if !errors.Is(err, mongo.ErrNoDocuments) {
        return model.Review{}, fmt.Errorf("menilai
    }

    // Tidak ada dokumen yang cocok. Cari tahu syar
    var current reviewDocument
    if err := r.coll.FindOne(ctx, bson.M{"_id": oid,
        if errors.Is(err, mongo.ErrNoDocuments) {
            return model.Review{}, ErrNotFound
        }
        return model.Review{}, fmt.Errorf("memerik
    }
    if current.UserID == userID {
        return model.Review{}, ErrOwnReview
    }
    return model.Review{}, ErrAlreadyVoted
}
```

```go
aksimal sekali per orang.

an milik pemberi nilai, dan
a ketiganya terpenuhi,
ah hitungan – dalam satu
alii tidak menambah hitungan

text.Context, id string, userID int)

D},
,

t(options.After),

ulasan: %w", err)

at mana yang gagal.

}).Decode(&current); err != nil {

a ulasan: %w", err)
```

## Membaca trik "replies.49"

Filter {"replies.49": {"$exists": false}} berarti "elemen ke-50 belum ada". Indeks array dimulai dari 0, sehingga elemen indeks 49 adalah elemen ke-50. Dokumen hanya cocok bila balasannya belum mencapai 50, dan $push hanya terjadi pada dokumen yang cocok. Hasil uji: ulasan berisi 48 balasan, lalu 10 balasan dikirim serentak:

```
2 201
8 409
balasan akhir: 50
balasan ke-51: {"success":false,"code":"REPLY_LIMIT", ...}
```

Tepat dua yang masuk, tidak lebih. Bila batas ini diperiksa dengan membaca panjang array di Go lalu menulis, hasilnya akan seperti versi naif pada A.5.

---

#### LANGKAH 7 — Ringkasan dengan Aggregation

```go
▸  app/repository/review_repository.go — Summary

  // Summary meringkas seluruh ulasan satu kelas dengan aggregation pipeline.
  //
  // $facet menjalankan beberapa pipeline kecil atas data yang SAMA dalam satu
  // perjalanan ke database: statistik umum, sebaran bintang, dan tag terpopuler.
  func (r *reviewMongoRepository) Summary(ctx context.Context, courseID int) (model.ReviewSummary, 
  error) {
      pipeline := mongo.Pipeline{
          {{Key: "$match", Value: bson.M{"course_id": courseID}}},
          {{Key: "$facet", Value: bson.M{
              "stats": bson.A{
                  bson.M{"$group": bson.M{
                      "_id":   nil,
                      "count": bson.M{"$sum": 1},
                      "avg":   bson.M{"$avg": "$rating"},
                  }},
              },
              "distribution": bson.A{
                  bson.M{"$group": bson.M{"_id": "$rating", "total": bson.M{"$sum": 1}}},
              },
              "top_tags": bson.A{
                  bson.M{"$unwind": "$tags"},
                  bson.M{"$group": bson.M{"_id": "$tags", "total": bson.M{"$sum": 1}}},
                  bson.M{"$sort": bson.D{{Key: "total", Value: -1}, {Key: "_id", Value: 1}}},
                  bson.M{"$limit": 5},
              },
          }}},
      }

      cursor, err := r.coll.Aggregate(ctx, pipeline)
      if err != nil {
          return model.ReviewSummary{}, fmt.Errorf("meringkas ulasan: %w", err)
      }
      defer cursor.Close(ctx)

      var out []struct {
          Stats []struct {
              Count int     `bson:"count"`
              Avg   float64 `bson:"avg"`
          } `bson:"stats"`
          Distribution []struct {
              Rating int `bson:"_id"`
              Total  int `bson:"total"`
          } `bson:"distribution"`
          TopTags []struct {
              Tag   string `bson:"_id"`
              Total int    `bson:"total"`
          } `bson:"top_tags"`
      }
      if err := cursor.All(ctx, &out); err != nil {
          return model.ReviewSummary{}, fmt.Errorf("membaca ringkasan: %w", err)
      }

      summary := model.ReviewSummary{
          CourseID:     courseID,
          Distribution: map[string]int{"1": 0, "2": 0, "3": 0, "4": 0, "5": 0},
          TopTags:      []model.TagCount{},
      }
      if len(out) == 0 {
          return summary, nil
      }
      if len(out[0].Stats) > 0 {
          summary.Count = out[0].Stats[0].Count
          // Dibulatkan dua angka di belakang koma agar mudah dibaca.
          summary.AverageRating = float64(int(out[0].Stats[0].Avg*100+0.5)) / 100
      }
      for _, d := range out[0].Distribution {
          summary.Distribution[strconv.Itoa(d.Rating)] = d.Total
      }
      for _, t := range out[0].TopTags {
          summary.TopTags = append(summary.TopTags, model.TagCount{Tag: t.Tag, Total: t.Total})
```

---

}
return summary, nil
}

Hasil untuk kelas dengan delapan ulasan:

{
"course_id": 1,
"count": 8,
"average_rating": 4.13,
"distribution": { "1": 0, "2": 1, "3": 1, "4": 2, "5": 4 },
"top_tags": [
{ "tag": "dosen-jelas",    "total": 4 },
{ "tag": "praktikal",      "total": 3 },
{ "tag": "tugas-banyak",   "total": 3 },
{ "tag": "seru",           "total": 2 },
{ "tag": "deadline-ketat", "total": 1 }
]
}
Periksa angkanya secara manual: delapan rating 5, 5, 3, 4, 5, 2, 4, 5 berjumlah 33, dan 33 ÷ 8 = 4,125, 
dibulatkan menjadi 4,13. Kelas yang belum punya ulasan tetap mendapat response lengkap dengan count 0, 
bukan error.

#### LANGKAH 8 — Service, Route, dan Permission

```go
▸  app/repository/course_repository.go — method baru (tambahkan juga ke interface)

  // IsEnrolled dipakai layer lain — misalnya layanan ulasan di MongoDB — yang
  // perlu tahu apakah seorang mahasiswa terdaftar di sebuah kelas.
  func (r *coursePostgresRepository) IsEnrolled(ctx context.Context, courseID, userID int) (bool, 
  error) {
      var exists bool
      err := r.db.QueryRow(ctx,
          "SELECT EXISTS (SELECT 1 FROM enrollments WHERE course_id = $1 AND user_id = $2)",
          courseID, userID).Scan(&exists)
      if err != nil {
          return false, fmt.Errorf("memeriksa pendaftaran: %w", err)
      }
      return exists, nil
  }
```

▸ **app/service/review_rules.go**

package service

```go
import "strings"
// NormalizeTags merapikan tag sebelum disimpan: huruf kecil, tanpa spasi di
// tepi, tanpa duplikat, urutan pertama dipertahankan.
//
// Tanpa normalisasi, "Tugas-Banyak", "tugas-banyak", dan " tugas-banyak "
// tercatat sebagai tiga tag berbeda, dan ringkasan tag terpopuler menjadi
// tidak bermakna.
func NormalizeTags(tags []string) []string {
    result := make([]string, 0, len(tags))
    seen := make(map[string]struct{}, len(tags))
    for _, t := range tags {
        t = strings.ToLower(strings.TrimSpace(t))
        if t == "" {
            continue
        }
        if _, dup := seen[t]; dup {
            continue
        }
        seen[t] = struct{}{}
        result = append(result, t)
    }
    return result
```

---

<u>}</u>

<u>▸</u> <u><strong>app/service/review&#95;service.go</strong></u>

▸ app/service/review_service.go

```go
package service

import (
    "errors"
    "strings"

    "github.com/gofiber/fiber/v2"

    "latihan-fiber/app/model"
    "latihan-fiber/app/repository"
    "latihan-fiber/helper"
)

// ReviewService memakai DUA database sekaligus: data kelas dan KRS dibaca
// dari PostgreSQL, ulasan disimpan di MongoDB. Service-lah satu-satunya
// tempat yang mengenal keduanya.
type ReviewService struct {
    reviews repository.ReviewRepository
    courses repository.CourseRepository
    perms   *helper.PermissionSet
}

func NewReviewService(
    reviews repository.ReviewRepository,
    courses repository.CourseRepository,
    perms *helper.PermissionSet,
) *ReviewService {
    return &ReviewService{reviews: reviews, courses: courses, perms: perms}
}

// ---------- POST /courses/:id/reviews ----------

func (s *ReviewService) Create(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }
    courseID, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id kelas harus berupa angka positif")
    }

    var req model.CreateReviewRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.BadRequest("body harus berupa JSON yang valid")
    }
    req.Comment = strings.TrimSpace(req.Comment)
    req.Tags = NormalizeTags(req.Tags)
    if errs := helper.ValidateStruct(req); errs != nil {
        return helper.Validation(errs)
    }

    // Tidak ada FOREIGN KEY yang menghubungkan MongoDB dengan PostgreSQL.
    // Pemeriksaan "kelasnya ada" dan "mahasiswa ini peserta kelasnya" harus
    // dilakukan sendiri oleh service, dengan bertanya ke PostgreSQL.
    if _, err := s.courses.FindByID(ctx, courseID); err != nil {
        return translateReviewError(err)
    }
    enrolled, err := s.courses.IsEnrolled(ctx, courseID, current.UserID)
    if err != nil {
        return helper.Internal(err)
    }
    if !enrolled {
        return helper.NewError(fiber.StatusForbidden, "NOT_ENROLLED",
```

---

```go
            "hanya peserta kelas yang boleh menulis ulasan")
    }

    created, err := s.reviews.Create(ctx, model.Review{
        CourseID: courseID, UserID: current.UserID, Username: current.Username,
        Rating: req.Rating, Comment: req.Comment, Tags: req.Tags,
    })
    if err != nil {
        return translateReviewError(err)
    }
    return helper.Created(c, "ulasan berhasil disimpan", created, "/api/v1/reviews/"+created.ID)
}

// ---------- GET /courses/:id/reviews ----------

func (s *ReviewService) ListByCourse(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    courseID, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id kelas harus berupa angka positif")
    }

    q := model.ReviewQuery{
        CourseID: courseID,
        Tag:      strings.ToLower(strings.TrimSpace(c.Query("tag"))),
        Before:   c.Query("before"),
        Limit:    c.QueryInt("limit", 10),
    }
    if q.Limit < 1 || q.Limit > 50 {
        q.Limit = 10
    }

    // Minta satu lebih banyak untuk mengetahui apakah masih ada halaman
    // berikutnya — teknik yang sama dengan Modul 7.
    want := q.Limit
    q.Limit = want + 1
    reviews, err := s.reviews.FindByCourse(ctx, q)
    if err != nil {
        return translateReviewError(err)
    }

    hasMore := len(reviews) > want
    if hasMore {
        reviews = reviews[:want]
    }
    next := ""
    if hasMore {
        next = reviews[len(reviews)-1].ID
    }

    return c.JSON(fiber.Map{
        "success": true,
        "message": "daftar ulasan berhasil diambil",
        "data":    reviews,
        "meta":    fiber.Map{"limit": want, "has_more": hasMore, "next_before": next},
    })
}

// ---------- GET /courses/:id/reviews/summary ----------

func (s *ReviewService) Summary(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    courseID, valid := helper.ParamID(c)
    if !valid {
        return helper.BadRequest("id kelas harus berupa angka positif")
    }
    if _, err := s.courses.FindByID(ctx, courseID); err != nil {
        return translateReviewError(err)
```

---

```go
    }

    summary, err := s.reviews.Summary(ctx, courseID)
    if err != nil {
        return helper.Internal(err)
    }
    return helper.Success(c, fiber.StatusOK, "ringkasan ulasan berhasil diambil", summary)
}

// ---------- GET /reviews/:id ----------

func (s *ReviewService) Get(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    review, err := s.reviews.FindByID(ctx, c.Params("id"))
    if err != nil {
        return translateReviewError(err)
    }
    return helper.Success(c, fiber.StatusOK, "ulasan ditemukan", review)
}

// ---------- PATCH /reviews/:id ----------

func (s *ReviewService) Update(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }

    var req model.UpdateReviewRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.BadRequest("body harus berupa JSON yang valid")
    }
    if req.Rating == nil && req.Comment == nil && req.Tags == nil {
        return helper.BadRequest("tidak ada field yang diubah")
    }
    if req.Comment != nil {
        trimmed := strings.TrimSpace(*req.Comment)
        req.Comment = &trimmed
    }
    if req.Tags != nil {
        normalized := NormalizeTags(*req.Tags)
        req.Tags = &normalized
    }
    if errs := helper.ValidateStruct(req); errs != nil {
        return helper.Validation(errs)
    }

    updated, err := s.reviews.UpdateOwn(ctx, c.Params("id"), current.UserID, req)
    if err != nil {
        return translateReviewError(err)
    }
    return helper.Success(c, fiber.StatusOK, "ulasan berhasil diubah", updated)
}

// ---------- DELETE /reviews/:id ----------
// Pemilik boleh menghapus ulasannya sendiri; pemegang permission
// review:moderate boleh menghapus ulasan siapa pun.

func (s *ReviewService) Delete(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }
```

---

```go
    anyOwner := s.perms.Can(current.Role, "review:moderate")
    if err := s.reviews.Delete(ctx, c.Params("id"), current.UserID, anyOwner); err != nil {
        return translateReviewError(err)
    }
    return helper.NoContent(c)
}

// ---------- POST /reviews/:id/replies ----------

func (s *ReviewService) Reply(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }

    var req model.ReplyRequest
    if err := c.BodyParser(&req); err != nil {
        return helper.BadRequest("body harus berupa JSON yang valid")
    }
    req.Body = strings.TrimSpace(req.Body)
    if errs := helper.ValidateStruct(req); errs != nil {
        return helper.Validation(errs)
    }

    updated, err := s.reviews.AddReply(ctx, c.Params("id"), model.Reply{
        UserID: current.UserID, Username: current.Username, Body: req.Body,
    })
    if err != nil {
        return translateReviewError(err)
    }
    return helper.Success(c, fiber.StatusCreated, "balasan berhasil ditambahkan", updated)
}

// ---------- POST /reviews/:id/helpful ----------

func (s *ReviewService) MarkHelpful(c *fiber.Ctx) error {
    ctx, cancel := helper.RequestContext(c)
    defer cancel()

    current, ok := helper.CurrentUser(c)
    if !ok {
        return helper.Unauthorized("belum terautentikasi")
    }

    updated, err := s.reviews.MarkHelpful(ctx, c.Params("id"), current.UserID)
    if err != nil {
        return translateReviewError(err)
    }
    return helper.Success(c, fiber.StatusOK, "terima kasih atas penilaiannya", updated)
}

func translateReviewError(err error) error {
    switch {
    case errors.Is(err, repository.ErrInvalidID):
        return helper.BadRequest("id ulasan tidak valid")
    case errors.Is(err, repository.ErrNotFound):
        return helper.NotFound("data tidak ditemukan")
    case errors.Is(err, repository.ErrDuplicate):
        return helper.NewError(fiber.StatusConflict, "ALREADY_REVIEWED",
            "Anda sudah menulis ulasan untuk kelas ini, ubah ulasan yang ada")
    case errors.Is(err, repository.ErrNotOwner):
        return helper.Forbidden("hanya pemilik ulasan yang boleh melakukan ini")
    case errors.Is(err, repository.ErrOwnReview):
        return helper.NewError(fiber.StatusConflict, "OWN_REVIEW", "tidak dapat menilai ulasan 
sendiri")
    case errors.Is(err, repository.ErrAlreadyVoted):
        return helper.NewError(fiber.StatusConflict, "ALREADY_VOTED", "Anda sudah menilai ulasan 
ini")
```

---

```
    case errors.Is(err, repository.ErrReplyLimit):
        return helper.NewError(fiber.StatusConflict, "REPLY_LIMIT", "jumlah balasan sudah mencapai 
batas")
    default:
        return helper.Internal(err)
    }
}
```

▸ **migrations/007_review_permissions.sql**

--Migration 007: permission moderasi ulasan
--psql -U postgres -d praktikum_backend -f migrations/007_review_permissions.sql
--
--Ulasannya sendiri disimpan di MongoDB, tetapi hak aksesnya tetap dikelola
--di PostgreSQL bersama permission lain. Satu sistem hak akses untuk seluruh
--aplikasi, apa pun database tempat datanya disimpan.
INSERT INTO permissions (name, description) VALUES
('review:moderate', 'Menghapus ulasan milik siapa pun')
ON CONFLICT (name) DO NOTHING;
INSERT INTO role_permissions (role_name, permission_name) VALUES
('admin', 'review:moderate')
ON CONFLICT DO NOTHING;

▸ **route/route.go — tambahan pada grup courses**

```
courses.Get("/:id/reviews", deps.ReviewService.ListByCourse)
courses.Get("/:id/reviews/summary", deps.ReviewService.Summary)
courses.Post("/:id/reviews", deps.ReviewService.Create)
```

▸ **route/route.go — grup baru**

```
// --- ulasan kelas (MongoDB) ---
reviews := api.Group("/reviews",
    middleware.RequireJSON,
    middleware.RequireAuth(deps.JWT))
reviews.Get("/:id", deps.ReviewService.Get)
reviews.Patch("/:id", deps.ReviewService.Update)
reviews.Delete("/:id", deps.ReviewService.Delete)
reviews.Post("/:id/replies", deps.ReviewService.Reply)
reviews.Post("/:id/helpful", deps.ReviewService.MarkHelpful)
```

▸ **main.go — repository dan service**

```go
reviewRepository := repository.NewReviewRepository(mongoDB)

if err := reviewRepository.EnsureIndexes(context.Background()); err != nil {
    logger.Error("gagal membuat index MongoDB", slog.String("error", err.Error()))
    os.Exit(1)
}

// ...

reviewService := service.NewReviewService(reviewRepository, courseRepository, permissions)
```

Tambahkan ReviewService *service.ReviewService pada struct Dependencies. Jalankan migration 007, 
lalu jalankan ulang aplikasi agar permission review:moderate ikut dimuat.

▸ **helper/validator.go — perbaikan kecil pada messageFor**

```
      case "min":
          switch fe.Kind() {
          case reflect.String:
              return "minimal " + fe.Param() + " karakter"
          case reflect.Slice, reflect.Array, reflect.Map:
              return "minimal " + fe.Param() + " item"
          }
```

---

```
    return "nilai minimal " + fe.Param()
case "max":
    switch fe.Kind() {
    case reflect.String:
        return "maksimal " + fe.Param() + " karakter"
    case reflect.Slice, reflect.Array, reflect.Map:
        return "maksimal " + fe.Param() + " item"
    }
    return "nilai maksimal " + fe.Param()
```

Tanpa perbaikan ini, batas jumlah tag dilaporkan sebagai "nilai maksimal 5" — menyesatkan, karena yang 
dibatasi adalah jumlah item, bukan nilainya. Kekeliruan ini ditemukan saat menguji modul ini.

#### LANGKAH 9 — Menguji Seluruh Endpoint

Hasil berikut diamati langsung. Mahasiswa mhs001 dan mhs002 terdaftar di IF101; mhs003 tidak.

<table><thead><tr><th>Request</th><th>Hasil</th></tr></thead><tbody><tr><td>mhs003 menulis ulasan IF101</td><td>403 NOT_ENROLLED</td></tr><tr><td>mhs001 menulis ulasan dengan tag ["Tugas-Banyak", "dosen-jelas", "tugas-banyak"]</td><td>201, tags tersimpan ["tugas-banyak", "dosen-jelas"], header Location terisi</td></tr><tr><td>mhs001 menulis ulasan kedua di kelas yang sama</td><td>409 ALREADY_REVIEWED</td></tr><tr><td>Rating 9, komentar "pendek", 6 tag</td><td>422 — rating: nilai maksimal 5; comment: minimal 10 karakter; tags: maksimal 5 item</td></tr><tr><td>Ulasan untuk kelas 99999</td><td>404</td></tr><tr><td>GET /reviews/bukan-objectid</td><td>400 "id ulasan tidak valid"</td></tr><tr><td>mhs002 mengubah ulasan mhs001</td><td>403</td></tr><tr><td>mhs001 mengubah ulasannya sendiri</td><td>200, updated_at berubah, created_at tetap</td></tr><tr><td>mhs001 menilai ulasannya sendiri "membantu"</td><td>409 OWN_REVIEW</td></tr><tr><td>mhs002 menilai "membantu", lalu mengulanginya</td><td>200 (helpful_count 1), lalu 409 ALREADY_VOTED</td></tr><tr><td>30 mahasiswa berbeda menilai serentak</td><td>30 × 200; helpful_count = 30</td></tr><tr><td>1 mahasiswa menilai 20 kali serentak</td><td>1 × 200, 19 × 409</td></tr><tr><td>mhs003 menghapus ulasan mhs002</td><td>403</td></tr><tr><td>admin menghapus ulasan mhs002</td><td>204</td></tr><tr><td>Menghapus ulasan yang sudah terhapus</td><td>404</td></tr><tr><td>Body {"comment": {"$ne": ""}}</td><td>400 — operator ditolak sebelum menyentuh database</td></tr><tr><td>?tag={{$ne": "}} pada daftar ulasan</td><td>200 dengan 0 hasil — diperlakukan sebagai teks biasa</td></tr></tbody></table>

Contoh perintah untuk menulis ulasan:

curl -X POST localhost:3000/api/v1/courses/1/reviews \
-H "Authorization: Bearer $TOKEN" \

---

```
-H "Content-Type: application/json" \
-d '{"rating":4,"comment":"Materi Go-nya jelas, tugasnya cukup banyak",
     "tags":["tugas-banyak","dosen-jelas"]}'
```

Setelah setiap uji, buka Compass atau mongosh dan lihat dokumennya secara langsung. Membandingkan 
response API dengan isi database adalah kebiasaan yang menemukan banyak bug.

#### Eksplorasi sendiri

**?**  Hapus pembulatan milidetik pada fungsi now(), buat ulasan baru, lalu bandingkan created_at pada 
response POST dengan response GET untuk ulasan yang sama. Apa yang berbeda?

**?**  Jalankan db.course_reviews.find({course_id: 1}).explain("executionStats") di mongosh, lalu hapus 
sementara index course_newest dan jalankan lagi. Bandingkan totalDocsExamined.

**?**  Siapa pun yang login boleh membalas ulasan, termasuk yang tidak terdaftar di kelasnya. Apakah itu 
keputusan yang tepat? Bila tidak, di layer mana pemeriksaannya sebaiknya ditambahkan?

**?**  Ganti username mhs001 di PostgreSQL, lalu lihat ulasan lamanya. Apakah perilaku itu dapat diterima untuk 
ulasan? Bagaimana dengan data lain?

**?**  Matikan PostgreSQL (bukan MongoDB) saat aplikasi berjalan. Endpoint ulasan mana yang masih berfungsi, 
dan mana yang tidak? Mengapa?

## C. Tugas Mandiri

Bangun fitur portofolio untuk entity students yang Anda kembangkan sejak Modul 3. Data mahasiswa tetap 
di PostgreSQL; portofolionya disimpan di MongoDB.

### C.1 Rancangan Dokumen

Buat collection student_portfolios. Setiap mahasiswa memiliki tepat SATU dokumen portofolio, berisi:

• student_id (merujuk students.id di PostgreSQL), headline, dan bio.

• projects: array berisi judul, daftar teknologi yang dipakai (array of string), tautan, dan tahun.

• certificates: array berisi nama sertifikat, penerbit, dan tanggal.

Pastikan "satu mahasiswa satu portofolio" dijaga oleh index, bukan hanya oleh kode. Tentukan sendiri index 
lain yang dibutuhkan endpoint Anda.

### C.2 Endpoint

1. GET dan PUT /students/:id/portfolio — membaca serta membuat atau mengganti portofolio. Tolak bila 
mahasiswanya tidak ada di PostgreSQL.

2. POST /students/:id/portfolio/projects — menambah satu proyek dengan $push, dibatasi maksimal 20 
proyek secara atomik (pola "replies.49" dari Langkah 6).

3. DELETE /students/:id/portfolio/projects/:projectId — menghapus satu proyek dengan $pull.

4. GET /portfolios/stats/technologies — aggregation pipeline yang menghasilkan 10 teknologi paling 
banyak dipakai di seluruh portofolio. Petunjuk: Anda membutuhkan dua kali $unwind.

---

Seluruh akses ke MongoDB melewati repository, dan package model tetap bebas dari tipe milik driver.

### C.3 Bukti

• Keluaran curl untuk setiap endpoint, termasuk minimal tiga kasus gagal yang berbeda.

• Bukti batas 20 proyek bertahan saat diserang secara serentak. Isi dulu 18 proyek, lalu kirim 10 
permintaan serentak; hasil yang benar adalah tepat 2 yang berhasil.

• Bukti NoSQL injection ditolak: kirim sebuah operator di dalam body dan tunjukkan response-nya.

• Hasil explain("executionStats") yang menunjukkan index Anda dipakai.

• Tangkapan layar Compass yang menampilkan satu dokumen portofolio lengkap.

### C.4 Analisis Singkat

Jawab dalam laporan, masing-masing satu paragraf, merujuk pada rancangan Anda sendiri:

10. Mengapa projects disarangkan (embedded) dan bukan disimpan di collection tersendiri? Sebutkan 
satu perubahan kebutuhan yang akan membuat keputusan itu harus dibalik.

11. Bila seorang mahasiswa dihapus dari PostgreSQL, apa yang terjadi pada portofolionya di MongoDB? 
Usulkan dua cara menanganinya beserta kelemahan masing-masing.

12. Endpoint mana di aplikasi Anda yang tetap berjalan bila MongoDB mati, dan mana yang tidak? 
Apakah perilaku itu yang Anda inginkan?

## Ketentuan Pengumpulan

| Nama berkas | Tugas10_NIM.pdf |
| --- | --- |
| Isi laporan | Rancangan dokumen (contoh satu dokumen lengkap), potongan kode penting, seluruh bukti C.3, dan jawaban analisis C.4 |
| Kode sumber | Diunggah ke repository masing-masing; tautan dicantumkan pada halaman pertama laporan. Pastikan .env TIDAK ikut terunggah. |
| Batas waktu | Sebelum praktikum pertemuan berikutnya dimulai |

## Catatan Penyusunan

Penyusunan modul ini dibantu oleh AI untuk pengembangan ide, penyusunan struktur materi, dan penulisan 
draf awal. Seluruh isi telah dikurasi, dijalankan, dan diverifikasi ulang oleh dosen pengampu sebelum 
digunakan.

---

## Rujukan

• MongoDB Manual — Install MongoDB Community Edition (Windows, macOS, Linux): 
https://www.mongodb.com/docs/manual/installation/

• MongoDB Shell — Install mongosh: https://www.mongodb.com/docs/mongodb-shell/install/

• MongoDB Compass — Download and Install Compass: 
https://www.mongodb.com/docs/compass/install/

• MongoDB — Get Started (Atlas): https://www.mongodb.com/docs/get-started/

• MongoDB Go Driver — Getting Started with Go: 
https://www.mongodb.com/docs/drivers/go/current/get-started/

• Dokumentasi package go.mongodb.org/mongo-driver/v2: https://pkg.go.dev/go.mongodb.org/mongodriver/v2

• MongoDB Manual — Aggregation Pipeline: 
https://www.mongodb.com/docs/manual/core/aggregation-pipeline/