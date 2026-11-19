# Chore/Foundation Implementation Plan (Task 0.3, 0.4, 0.8)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Melengkapi fondasi MedicFo — konfigurasi env + logger, inisialisasi PostgreSQL pool & MongoDB client, response envelope + mapping error terpusat.

**Architecture:** Flat Clean Architecture, mengikuti pola **modul praktikum** (`medicfo-docs/modules/`): `config/env.go` + `config/logger.go` (Modul 4), `database/postgres.go` `NewPool(ctx)` (Modul 3), `database/mongo.go` `NewMongoClient(ctx)` (Modul 10), envelope `WebResponse{success, message, data, meta, errors}` (Modul 2), error sentinel repository (Modul 3). Envelope/konvensi ini juga sudah disinkronkan ke `medicfo-docs/CONVENTIONS.md`.

**Tech Stack:** Go 1.22+, `github.com/joho/godotenv`, `gopkg.in/natefinch/lumberjack.v2`, `github.com/jackc/pgx/v5/pgxpool`, `go.mongodb.org/mongo-driver/v2`, `log/slog`.

**Repo:** `medicfo/` — branch `chore/foundation`, push → PR → merge oleh Git Master.

---

## File Structure

| File | Modul rujukan | Tanggung jawab |
| --- | --- | --- |
| `config/env.go` | Modul 3 Langkah 2 | `LoadENV()`, `GetENV()`, `GetENVInt()` — tanpa struct Config |
| `config/logger.go` | Modul 4 | `NewLogger()` — slog JSON ke stdout + rotasi file `logs/app.log` |
| `config/env_test.go` | — | Test Load/GetEnv/GetEnvInt |
| `database/postgres.go` | Modul 3 Langkah 3 | `NewPool(ctx)` → `*pgxpool.Pool` + ping |
| `database/mongo.go` | Modul 10 | `NewMongoClient(ctx)` → `*mongo.Client` + ping |
| `database/database_test.go` | — | Test jalur error (DSN/URI salah) |
| `helper/response.go` | Modul 2 | `WebResponse`, `Meta`, `ok()`, `fail()`, `FromError()` |
| `helper/errors.go` | Modul 3 + API.md | Sentinel errors domain → kode + HTTP status |
| `helper/response_test.go` | — | Test JSON envelope sukses & gagal |
| `.env.example` | Modul 3 | Daftar env var, nilai dikosongkan |

Urutan commit (micro commit sesuai `medicfo-docs/TASK.md`):

1. `chore(config): load env variables and logger` (0.3)
2. `feat(database): add postgres pool and mongo client init` (0.4)
3. `feat(helper): add response envelope and error mapping` (0.8)

---

### Task 1: Konfigurasi & Logger (commit 0.3)

**Files:**
- Create: `config/env.go`, `config/logger.go`, `config/env_test.go`, `.env.example`
- Delete: `config/.gitkeep`

- [ ] **Step 1: Tambah dependency godotenv + lumberjack**

```bash
go get github.com/joho/godotenv
go get gopkg.in/natefinch/lumberjack.v2
```

- [ ] **Step 2: Tulis test yang gagal**

```go
// config/env_test.go
package config_test

import (
	"testing"

	"medicfo/config"
)

func TestGetENV(t *testing.T) {
	t.Setenv("DB_HOST", "dbhost-test")
	if got := config.GetENV("DB_HOST", "localhost"); got != "dbhost-test" {
		t.Fatalf("expected override, got %q", got)
	}
	if got := config.GetENV("DB_HOST_MISSING", "localhost"); got != "localhost" {
		t.Fatalf("expected fallback, got %q", got)
	}
	// nilai kosong dianggap tidak ada → fallback
	t.Setenv("DB_HOST_EMPTY", "")
	if got := config.GetENV("DB_HOST_EMPTY", "localhost"); got != "localhost" {
		t.Fatalf("expected fallback for empty value, got %q", got)
	}
}

func TestGetEnvInt(t *testing.T) {
	t.Setenv("DB_PORT", "5433")
	if got := config.GetEnvInt("DB_PORT", 5432); got != 5433 {
		t.Fatalf("expected 5433, got %d", got)
	}
	t.Setenv("DB_PORT", "bukan-angka")
	if got := config.GetEnvInt("DB_PORT", 5432); got != 5432 {
		t.Fatalf("expected fallback 5432 for invalid value, got %d", got)
	}
}

func TestGetENVInt(t *testing.T) {
	t.Setenv("DB_PORT", "5433")
	if got := config.GetENVInt("DB_PORT", 5432); got != 5433 {
		t.Fatalf("expected 5433, got %d", got)
	}
	t.Setenv("DB_PORT", "bukan-angka")
	if got := config.GetENVInt("DB_PORT", 5432); got != 5432 {
		t.Fatalf("expected fallback 5432 for invalid value, got %d", got)
	}
}
```

- [ ] **Step 2: Jalankan test, pastikan gagal**

Run: `go test ./config/ -v`
Expected: FAIL — paket `config` belum ada.

- [ ] **Step 3: Implementasi `config/env.go` (pola Modul 3 Langkah 2, senada dengan kode Minggu10)**

```go
// config/env.go
package config

import (
	"log"
	"os"
	"strconv"

	"github.com/joho/godotenv"
)

// LoadENV memuat variabel dari berkas .env ke environment proses.
// Bila berkasnya tidak ada, aplikasi tetap jalan memakai environment sistem.
func LoadENV() {
	if err := godotenv.Load(); err != nil {
		log.Println("Peringatan: berkas .env tidak ditemukan, memakai environment sistem")
	}
}

// GetENV mengambil nilai environment. Bila kosong, kembalikan nilai bawaan.
func GetENV(key, fallback string) string {
	if value, ok := os.LookupEnv(key); ok && value != "" {
		return value
	}
	return fallback
}

// GetENVInt sama seperti GetENV, tetapi hasilnya berupa int.
func GetENVInt(key string, fallback int) int {
	value, ok := os.LookupEnv(key)
	if !ok || value == "" {
		return fallback
	}
	parsed, err := strconv.Atoi(value)
	if err != nil {
		log.Printf("Peringatan: %s bukan angka (%q), memakai bawaan %d", key, value, fallback)
		return fallback
	}
	return parsed
}
```

Tidak ada struct `Config`: nilai env dibaca langsung oleh pemakainya (database, middleware, worker) dengan `config.GetENV`/`config.GetENVInt` — persis pola Modul 3/11 dan kode Minggu10. Kredensial krusial (JWT_SECRET, DB_PASSWORD) divalidasi eksplisit di `main.go` sebelum mulai (ada di rencana task selanjutnya).

- [ ] **Step 4: Implementasi `config/logger.go` (pola Modul 4)**

```go
// config/logger.go
package config

import (
	"io"
	"log/slog"
	"os"
	"path/filepath"
	"strings"

	"gopkg.in/natefinch/lumberjack.v2"
)

// NewLogger membuat logger terstruktur yang menulis ke dua tujuan:
// stdout dan file logs/app.log (rotasi via lumberjack).
func NewLogger() *slog.Logger {
	if err := os.MkdirAll("logs", 0o755); err != nil {
		panic("gagal membuat folder logs: " + err.Error())
	}

	rotator := &lumberjack.Logger{
		Filename:   filepath.Join("logs", "app.log"),
		MaxSize:    10, // MB per file
		MaxBackups: 5,
		MaxAge:     14, // hari
		Compress:   true,
	}

	writer := io.MultiWriter(os.Stdout, rotator)
	handler := slog.NewJSONHandler(writer, &slog.HandlerOptions{
		Level: parseLevel(GetENV("LOG_LEVEL", "info")),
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

- [ ] **Step 5: Jalankan test, pastikan lolos**

Run: `go test ./config/ -v`
Expected: PASS (dua test).

- [ ] **Step 6: Buat `.env.example` (nilai dikosongkan, format env Minggu 11)**

```bash
APP_PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=
DB_NAME=praktikum_backend
DB_SSLMODE=disable
DB_MAX_CONNS=10
JWT_SECRET=
JWT_ISSUER=praktikum-backend
JWT_ACCESS_TTL_MINUTES=15
JWT_REFRESH_TTL_DAYS=7
MONGO_URI=mongodb://localhost:27017/
MONGO_DATABASE=praktikum-backend-mongo
MONGO_MAX_POOL=20
ALLOWED_ORIGINS=http://localhost:5173
REDIS_ADDR=localhost:6379
REDIS_PASSWORD=
REDIS_DB=0

WORKER_CONCURRENCY=5
RELAY_INTERVAL_MS=1000
RELAY_BATCH=100

SWAGGER_ENABLED=true
LOG_LEVEL=info
```

- [ ] **Step 7: Hapus `.gitkeep`, commit**

```bash
git rm config/.gitkeep
git add config/ .env.example go.mod go.sum
go test ./config/ -v
git commit -m "chore(config): load env variables and logger"
```

---

### Task 2: Inisialisasi Database (commit 0.4)

**Files:**
- Create: `database/postgres.go`, `database/mongo.go`, `database/database_test.go`
- Delete: `database/.gitkeep`

- [ ] **Step 1: Tambah dependency**

```bash
go get github.com/jackc/pgx/v5/pgxpool
go get go.mongodb.org/mongo-driver/v2/mongo
go get go.mongodb.org/mongo-driver/v2/mongo/options
go get go.mongodb.org/mongo-driver/v2/mongo/readpref
go mod tidy
```

- [ ] **Step 2: Tulis test yang gagal**

```go
// database/database_test.go
package database_test

import (
	"context"
	"testing"
	"time"

	"medicfo/database"
)

func TestNewPoolBadHost(t *testing.T) {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()

	// host tidak ada → harus error dalam 3 detik, bukan menggantung
	t.Setenv("DB_HOST", "127.0.0.1")
	t.Setenv("DB_PORT", "1")
	t.Setenv("DB_PASSWORD", "wrong")
	t.Setenv("DB_NAME", "none")
	_, err := database.NewPool(ctx)
	if err == nil {
		t.Fatal("expected error for unreachable postgres")
	}
}

func TestNewMongoClientBadURI(t *testing.T) {
	t.Setenv("MONGO_URI", "ht!tp://bukan-uri")
	_, err := database.NewMongoClient(context.Background())
	if err == nil {
		t.Fatal("expected error for invalid URI")
	}
}
```

Run: `go test ./database/ -v`
Expected: FAIL — `NewPool`/`NewMongoClient` belum ada.

- [ ] **Step 3: Implementasi `database/postgres.go` (pola Modul 3)**

```go
// database/postgres.go
package database

import (
	"context"
	"fmt"
	"os"
	"time"

	"github.com/jackc/pgx/v5/pgxpool"

	"medicfo/config"
)

// NewPool membuat connection pool ke PostgreSQL.
//
// Pool, bukan koneksi tunggal: server melayani banyak permintaan sekaligus,
// sedangkan membuka koneksi baru untuk setiap permintaan sangat mahal.
// Pool menyediakan sejumlah koneksi siap pakai yang dipinjam lalu dikembalikan.
func NewPool(ctx context.Context) (*pgxpool.Pool, error) {
	dsn := fmt.Sprintf(
		"postgres://%s:%s@%s:%d/%s?sslmode=%s",
		config.GetENV("DB_USER", "postgres"),
		os.Getenv("DB_PASSWORD"),
		config.GetENV("DB_HOST", "localhost"),
		config.GetENVInt("DB_PORT", 5432),
		config.GetENV("DB_NAME", "praktikum_backend"),
		config.GetENV("DB_SSLMODE", "disable"),
	)

	pgCfg, err := pgxpool.ParseConfig(dsn)
	if err != nil {
		return nil, fmt.Errorf("konfigurasi database tidak valid: %w", err)
	}

	pgCfg.MaxConns = int32(config.GetENVInt("DB_MAX_CONNS", 10))
	pgCfg.MinConns = 2
	pgCfg.MaxConnLifetime = time.Hour
	pgCfg.MaxConnIdleTime = 30 * time.Minute

	pool, err := pgxpool.NewWithConfig(ctx, pgCfg)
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
	}

	return pool, nil
}
```

- [ ] **Step 4: Implementasi `database/mongo.go` (pola Modul 10)**

```go
// database/mongo.go
package database

import (
	"context"
	"fmt"
	"time"

	"go.mongodb.org/mongo-driver/v2/mongo"
	"go.mongodb.org/mongo-driver/v2/mongo/options"
	"go.mongodb.org/mongo-driver/v2/mongo/readpref"

	"medicfo/config"
)

// NewMongoClient menyiapkan client MongoDB dan memastikan servernya
// benar-benar dapat dihubungi.
//
// Berbeda dari pgxpool, mongo.Connect pada driver v2 TIDAK menghubungi
// server sama sekali — ia hanya menyiapkan client. Alamat yang salah atau
// server yang mati baru ketahuan saat query pertama. Karena itu Ping wajib
// dilakukan di sini: lebih baik aplikasi menolak menyala daripada gagal
// pada request pertama.
func NewMongoClient(ctx context.Context) (*mongo.Client, error) {
	opts := options.Client().
		ApplyURI(config.GetENV("MONGO_URI", "mongodb://localhost:27017/")).
		SetServerSelectionTimeout(5 * time.Second).
		SetMaxPoolSize(uint64(config.GetENVInt("MONGO_MAX_POOL", 20)))

	client, err := mongo.Connect(opts)
	if err != nil {
		return nil, fmt.Errorf("menyiapkan client MongoDB: %w", err)
	}

	pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	if err := client.Ping(pingCtx, readpref.Primary()); err != nil {
		_ = client.Disconnect(context.Background())
		return nil, fmt.Errorf("ping MongoDB: %w", err)
	}

	return client, nil
}
```

- [ ] **Step 5: Jalankan test, pastikan lolos**

Run: `go test ./database/ -v`
Expected: PASS (dua test jalur error — tanpa perlu DB lokal berjalan; test `NewPoolBadHost` membutuhkan ~3 detik timeout).

- [ ] **Step 6: Hapus `.gitkeep`, commit**

```bash
git rm database/.gitkeep
git add database/ go.mod go.sum
go test ./database/ -v
git commit -m "feat(database): add postgres pool and mongo client init"
```

---

### Task 3: Response Envelope & Error Mapping (commit 0.8)

Envelope mengikuti **Modul 2**: `WebResponse{success, message, data, meta, errors}`.

**Files:**
- Create: `helper/response.go`, `helper/errors.go`, `helper/response_test.go`
- Delete: `helper/.gitkeep`

- [ ] **Step 1: Tulis test yang gagal**

```go
// helper/response_test.go
package helper_test

import (
	"encoding/json"
	"errors"
	"net/http"
	"testing"

	"medicfo/helper"
)

func TestOkEnvelope(t *testing.T) {
	body, status := helper.Ok(http.StatusCreated, "appointment created",
		map[string]any{"id": 98, "queueNumber": 7}, nil)

	if status != http.StatusCreated {
		t.Fatalf("expected 201, got %d", status)
	}
	var got map[string]any
	if err := json.Unmarshal([]byte(body), &got); err != nil {
		t.Fatal(err)
	}
	if got["success"] != true || got["message"] != "appointment created" {
		t.Fatalf("unexpected envelope: %v", got)
	}
	data, ok := got["data"].(map[string]any)
	if !ok || data["id"].(float64) != 98 {
		t.Fatalf("unexpected data: %v", got["data"])
	}
	if got["errors"] != nil {
		t.Fatalf("errors must be nil on success: %v", got["errors"])
	}
	if got["meta"] != nil {
		t.Fatalf("meta must be nil when not provided: %v", got["meta"])
	}
}

func TestFailEnvelope(t *testing.T) {
	body, status := helper.Fail(http.StatusConflict, "QUOTA_EXCEEDED",
		"doctor schedule quota is full")

	if status != http.StatusConflict {
		t.Fatalf("expected 409, got %d", status)
	}
	var got map[string]any
	_ = json.Unmarshal([]byte(body), &got)
	if got["success"] != false || got["data"] != nil {
		t.Fatalf("unexpected envelope: %v", got)
	}
	errObj, ok := got["errors"].(map[string]any)
	if !ok || errObj["code"] != "QUOTA_EXCEEDED" {
		t.Fatalf("unexpected errors object: %v", got["errors"])
	}
}

func TestFromErrorDomain(t *testing.T) {
	_, status := helper.FromError(helper.ErrQuotaExceeded)
	if status != http.StatusConflict {
		t.Fatalf("expected 409 for ErrQuotaExceeded, got %d", status)
	}

	// error asing → fail-closed: 500 tanpa membocorkan detail
	body, status := helper.FromError(errors.New("unexpected db panic"))
	if status != http.StatusInternalServerError {
		t.Fatalf("unknown error must be 500, got %d", status)
	}
	if jsonContains(body, "unexpected db panic") {
		t.Fatalf("internal error detail must not leak: %s", body)
	}
}

func jsonContains(hay, needle string) bool {
	return len(hay) >= len(needle) && (func() bool {
		for i := 0; i+len(needle) <= len(hay); i++ {
			if hay[i:i+len(needle)] == needle {
				return true
			}
		}
		return false
	})()
}
```

> Ganti bantuan `jsonContains` dengan `strings.Contains` (`import "strings"`) — tulis versi langsung.

- [ ] **Step 2: Implementasi `helper/errors.go`**

```go
// helper/errors.go
package helper

import (
	"errors"
	"net/http"
)

// AppError: error domain yang tahu kode & status HTTP-nya.
type AppError struct {
	Code   string
	Status int
	Detail string
}

func (e *AppError) Error() string { return e.Code + ": " + e.Detail }

// Sentinel error domain — daftar kode harus sama dengan API.md.
var (
	ErrInvalidCredentials = &AppError{Code: "INVALID_CREDENTIALS", Status: http.StatusUnauthorized, Detail: "email or password is wrong"}
	ErrRateLimited        = &AppError{Code: "RATE_LIMITED", Status: http.StatusTooManyRequests, Detail: "too many attempts, try again later"}
	ErrVersionConflict    = &AppError{Code: "VERSION_CONFLICT", Status: http.StatusConflict, Detail: "data was modified, reload and retry"}
	ErrQuotaExceeded      = &AppError{Code: "QUOTA_EXCEEDED", Status: http.StatusConflict, Detail: "doctor schedule quota is full"}
	ErrForbidden          = &AppError{Code: "FORBIDDEN", Status: http.StatusForbidden, Detail: "you do not have access to this resource"}
	ErrDuplicateReview    = &AppError{Code: "DUPLICATE_REVIEW", Status: http.StatusConflict, Detail: "you already reviewed this doctor"}
	ErrNotFound           = &AppError{Code: "NOT_FOUND", Status: http.StatusNotFound, Detail: "resource not found"}
	ErrTokenExpired       = &AppError{Code: "TOKEN_EXPIRED", Status: http.StatusUnauthorized, Detail: "token has expired"}
	ErrUnauthorized       = &AppError{Code: "UNAUTHORIZED", Status: http.StatusUnauthorized, Detail: "authentication required"}
	ErrInternal           = &AppError{Code: "INTERNAL_ERROR", Status: http.StatusInternalServerError, Detail: "internal server error"}
)

// AsAppError mengubah error apa pun menjadi *AppError.
// Error yang bukan *AppError dianggap internal (fail-closed, fallback 500).
func AsAppError(err error) *AppError {
	var ae *AppError
	if errors.As(err, &ae) {
		return ae
	}
	return ErrInternal
}
```

- [ ] **Step 3: Implementasi `helper/response.go`**

```go
// helper/response.go
package helper

import (
	"encoding/json"
)

// WebResponse: amplop baku untuk semua respons (pola Modul 2).
type WebResponse struct {
	Success bool   `json:"success"`
	Message string `json:"message"`
	Data    any    `json:"data,omitempty"`
	Meta    *Meta  `json:"meta,omitempty"`
	Errors  any    `json:"errors,omitempty"`
}

// Meta: keterangan paginasi — diisi khusus endpoint list.
type Meta struct {
	Page       int `json:"page"`
	Limit      int `json:"limit"`
	Total      int `json:"total"`
	TotalPages int `json:"total_pages"`
}

// errBody: isi bagian errors pada respons gagal.
type errBody struct {
	Code   string `json:"code"`
	Detail string `json:"detail"`
}

// Ok menghasilkan (JSON body, HTTP status) untuk respons sukses.
// meta boleh nil untuk endpoint non-list.
func Ok(status int, message string, data any, meta *Meta) (string, int) {
	return marshal(WebResponse{Success: true, Message: message, Data: data, Meta: meta}), status
}

// Fail menghasilkan (JSON body, HTTP status) untuk respons gagal eksplisit.
func Fail(status int, code, detail string) (string, int) {
	return marshal(WebResponse{
		Success: false,
		Errors:  errBody{Code: code, Detail: detail},
	}), status
}

// FromError menerjemahkan error service menjadi envelope + status.
// Error yang bukan *AppError selalu 500 INTERNAL_ERROR (fail-closed:
// detail internal tidak pernah bocor ke client).
func FromError(err error) (string, int) {
	ae := AsAppError(err)
	return Fail(ae.Status, ae.Code, ae.Detail)
}

func marshal(e WebResponse) string {
	b, _ := json.Marshal(e) // struct kita sendiri, marshal tidak bisa gagal
	return string(b)
}
```

- [ ] **Step 4: Jalankan seluruh test, pastikan lolos**

Run: `go test ./... -v`
Expected: PASS di `config`, `database`, `helper`.

- [ ] **Step 5: Verifikasi build & commit**

```bash
go build ./...
git rm helper/.gitkeep
git add helper/
go test ./... -v
git commit -m "feat(helper): add response envelope and error mapping"
```

---

### Task 4: Push & Pull Request

- [ ] **Step 1: Push branch**

```bash
git push -u origin chore/foundation
```

Expected: branch `chore/foundation` muncul di GitHub dengan 3 commit.

- [ ] **Step 2: Buka Pull Request**

Di GitHub: compare `main ← chore/foundation`, judul `Foundation: config, database, response envelope`, deskripsi mencantumkan 3 commit + `go test ./...` PASS.

- [ ] **Step 3: Merge oleh Git Master (Vicky)**

Merge dengan **Create a merge commit**. Setelah merge: semua anggota `git checkout main && git pull`.

---

## Self-Review

1. **Spec coverage:** Task 0.3 (config+logger) → Task 1; 0.4 (postgres+mongo) → Task 2; 0.8 (envelope+error) → Task 3. Semua commit di TASK.md fase 0 kini punya langkah konkret. ✅
2. **Placeholder scan:** Tidak ada TBD/TODO; semua langkah punya kode & perintah lengkap. ✅
3. **Type consistency:** Tidak ada struct `Config`; semua nilai env dibaca via `config.GetENV`/`config.GetENVInt` (nama sama dengan kode Minggu10). `NewPool(ctx)` & `NewMongoClient(ctx)` dipakai dengan signature sama di test & implementasi; envelope `WebResponse{success, message, data, meta, errors}` + `errBody{code, detail}` konsisten dengan test, `CONVENTIONS.md`, dan pola WebResponse di Modul 2; kode error sama dengan daftar di API.md. ✅
