# Sevima-Mini

Sistem Informasi Akademik Mini (Sevima-Mini) adalah aplikasi berbasis Object-Oriented Programming (OOP) untuk mengelola aktivitas akademik di sebuah institusi pendidikan, seperti pendaftaran mahasiswa baru, pengisian Kartu Rencana Studi (KRS), penjadwalan kelas, pencatatan nilai, serta dilengkapi dengan **Backend RESTful API** menggunakan **FastAPI** dan **SQLAlchemy**.

## Fitur Utama

### 1. Desain Konseptual & OOP (UML & Arsitektur)
- **Manajemen pengguna (User):** Mahasiswa, Dosen, Admin, dan Calon Mahasiswa dengan sistem autentikasi (login/logout). User dirancang sebagai abstract base class.
- **Manajemen mata kuliah (Course):** Kode, nama, SKS, dan daftar prasyarat.
- **Pendaftaran Mahasiswa Baru (PMB):** Melalui kelas CalonMahasiswa dan PendaftaranPMB, dengan pemisahan proses antara pembayaran dan verifikasi hasil seleksi oleh Admin.
- **Pengisian KRS:** Melalui PendaftaranKRS dan Enrollment yang menghubungkan Mahasiswa dan Course, dilengkapi validasi komprehensif (prasyarat, SKS, jadwal, kapasitas) serta *deferred enrollment* setelah pembayaran lunas.
- **Penjadwalan kuliah (Schedule):** Hari, jam, dan ruangan (berelasi komposit dengan Kelas).
- **Pencatatan nilai (Grade):** Nilai angka, nilai huruf, dan bobot, terkait komposisi dengan Enrollment.
- **Desain berbasis prinsip SOLID** (terutama Open/Closed Principle dan Liskov Substitution Principle).
- **Relasi antar kelas** menggunakan Aggregation (relasi lemah) dan Composition (relasi kuat).

### 2. Implementasi Backend API (FastAPI & Database)
- **Modul PMB (Repository Pattern & Dependency Injection):** Pemisahan akses data (`IPMBRepository` & `SQLitePMBRepository`), registrasi calon mahasiswa, verifikasi/persetujuan kelulusan dengan pembuatan **NIM otomatis** aman *race condition*, serta agregasi statistik pendaftar (`GROUP BY`).
- **Modul KRS & Validasi (*Chain of Responsibility*):** Struktur dua tingkat (`krs` + `krs_detail` serta `krs_log` & `notifikasi`) dengan rantai validator `DuplicateValidator -> SKSValidator -> PrerequisiteValidator -> ConflictValidator` bebas *N+1 query* (maksimal 24 SKS, nilai prasyarat $\ge$ C via bobot numerik, deteksi irisan interval jadwal).
- **State Machine KRS, Transaksi ACID, & Penguncian Ganda:** Siklus hidup `DRAFT -> SUBMITTED -> APPROVED / REVISION` melalui tabel transisi `dict[(KRSStatus, Actor)]`, perlindungan `@validates("status")` agar status hanya berubah lewat `transition()`, unit kerja transaksi ACID (`KRSLog` + `Notifikasi` + `rollback`), serta penguncian ganda *Pessimistic Lock* (`with_for_update()`) dan *Optimistic Lock* (`version_id_col` & `diubah_pada`) untuk mencegah *race condition* dan layar basi.
- **Global Exception Handler & Validasi Pydantic:** Penanganan error terpusat melalui `@app.exception_handler(KRSError)` (`400`, `403`, `409`, `422`) dan `@app.exception_handler(ScheduleError)` secara polimorfik lewat `exc.body()` (`404`, `409` bentrok/kapasitas) beserta validasi skema Pydantic (`datetime.time`, `jam_mulai < jam_selesai` → `422`).
- **Challenge Opsional (+10%) — CSP Backtracking Recommender:** Penyusunan rekomendasi jadwal KRS bebas bentrok (`/api/krs/{nim}/recommend`) dengan prioritas MK wajib > pilihan yang hasil akhirnya wajib lolos `default_validators()`.
- **Modul Jadwal & Ruangan (Minggu 7–8):**
  - **Empat Model Domain & Migrasi (`b2c3d4sch008`):** `Ruangan` (PK `kode` & `kapasitas`), `Dosen` (`nidn` unik), `Kelas` (kelas paralel `kuota` & `semester`), dan `Jadwal` (multi-pertemuan per minggu dengan indeks gabungan `(hari, ruangan_kode)` dan `(hari, dosen_id)`), pemindahan jam keluar dari `MataKuliah`, serta penambahan `KRSDetail.kelas_id`.
  - **Detektor Bentrok 3D (*Naive* + *Grouping + Sort & Sweep*):** Memodelkan penjadwalan sebagai *Constraint Satisfaction Problem* (*Hard* vs *Soft Constraints*) dengan interval setengah terbuka `[jam_mulai, jam_selesai)` untuk mendeteksi `room_conflict` dan `lecturer_conflict`, plus pengecekan kapasitas `max(kuota, terdaftar) <= kapasitas` (`409 Conflict`).
  - **Scheduling Service & Penguncian Pesimis:** `create_schedule` dan `update_schedule` berbagi metode `_simpan()` dengan urutan ketat kunci baris `Ruangan -> Dosen` (`with_for_update()`), query bentrok langsung di SQL memakai indeks gabungan, cek kapasitas, dan tambah objek ke session paling akhir sebelum `commit()`.
  - **Observer Pattern (`ScheduleSubject` & `NotificationManager`):** Penyiaran otomatis event perubahan jadwal (`SCHEDULE_CREATED`, `SCHEDULE_CHANGED`, `SCHEDULE_DELETED`, `CONFLICT_DETECTED`) ke `StudentObserver`, `LecturerObserver`, dan `AdminObserver` dengan simulasi medium **Email / SMS / Push** via log.
  - **Conflict Resolver UI & Hybrid AI Rescheduler:** Dashboard web admin di `/dashboard/conflicts` untuk memantau bentrok, meminta 3 rekomendasi jadwal alternatif (`[{hari, jam, ruangan, reason}]`) via LLM API (jika key tersedia di `.env`) atau *rule-based fallback* dengan *guardrail* bebas bentrok, dan menerapkannya dalam satu klik.
  - **Integrasi KRS (`REVISION`):** Perubahan/penghapusan jadwal otomatis memindahkan KRS terdampak (`SUBMITTED`/`APPROVED`) kembali ke status `REVISION` (`KRS.invalidate_by_schedule_change()`) lengkap dengan `KRSLog` dan `Notifikasi` dalam satu transaksi ACID.
- **Database & Migrasi:** SQLite dengan SQLAlchemy 2.0 ORM (`Mapped` & `mapped_column`), Alembic migrations (`b2c3d4sch008 (head)`), dan skrip inisialisasi database.
- **Automated Testing (104 Passed):** Piramida pengujian lengkap menggunakan `pytest` dan `hypothesis` mencakup unit test validator & state machine, integrasi `KRSManager` + DB, *Property-Based Testing* (**2×1000 contoh acak** batas SKS $\le$ 24 & bebas bentrok, **28 kombinasi transisi ilegal**, **200 contoh CSP**, **2×300 contoh** properti bebas bentrok & *differential testing* `Sort & Sweep` vs `Naive`), pengujian 7 kasus bug klasik AI, penguncian pesimis, *Observer Pattern*, *Hybrid AI Rescheduler*, invalidasi KRS, serta API integration test via `TestClient` untuk PMB, KRS, & Schedule.

## Ringkasan Endpoint API, State Machine KRS, & Alur Penjadwalan

### Daftar Endpoint Utama

| Modul | Method & Endpoint | Body Utama | Status HTTP | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| **PMB** | `POST /api/pmb/register` | Data calon mahasiswa | `201`, `409`, `422` | Registrasi pendaftar baru |
| **PMB** | `GET /api/pmb/status/{id}` | — | `200`, `404` | Cek status pendaftaran |
| **PMB** | `PUT /api/pmb/approve/{id}` | — | `200`, `404`, `409` | Approval & generate NIM otomatis |
| **PMB** | `GET /api/pmb/stats` | — | `200` | Statistik pendaftar (`GROUP BY`) |
| **KRS** | `POST /api/krs/{nim}/courses` | `kode_mk` | `201`, `400`, `409` | Tambah MK (saat `DRAFT`/`REVISION`) |
| **KRS** | `DELETE /api/krs/{nim}/courses/{kode_mk}` | — | `200`, `400`, `409` | Hapus MK (saat `DRAFT`/`REVISION`) |
| **KRS** | `POST /api/krs/{nim}/submit` | — | `200`, `400`, `409` | Validasi penuh & ajukan KRS |
| **KRS** | `POST /api/krs/{nim}/approve` | `dosen_pa_id`, `version` | `200`, `403`, `409` | Setujui KRS (satu unit kerja ACID) |
| **KRS** | `POST /api/krs/{nim}/revise` | `dosen_pa_id`, `catatan`, `version` | `200`, `403`, `409`, `422` | Minta revisi KRS dengan catatan wajib |
| **KRS** | `POST /api/krs/{nim}/recommend` | `wajib_codes`, `pilihan_codes`, `max_sks` | `200` | Rekomendasi jadwal CSP tervalidasi |
| **Schedule** | `GET / POST /api/schedules/rooms` | Data ruangan (`kode`, `kapasitas`) | `200`, `201`, `409` | Daftar & tambah master ruangan |
| **Schedule** | `GET / POST /api/schedules/lecturers` | Data dosen (`nidn`, `nama`) | `200`, `201`, `409` | Daftar & tambah master dosen |
| **Schedule** | `GET / POST /api/schedules/classes` | Data kelas (`kode_mk`, `nama_kelas`, `kuota`) | `200`, `201`, `404`, `409` | Daftar & tambah kelas paralel |
| **Schedule** | `GET /api/schedules/courses` | — | `200` | Katalog mata kuliah |
| **Schedule** | `GET / POST /api/schedules` | Data jadwal (`kelas_id`, `ruangan_kode`, `dosen_id`, `hari`, `jam_mulai`, `jam_selesai`) | `200`, `201`, `404`, `409`, `422` | Daftar & buat jadwal (lock, cek bentrok SQL, kapasitas `409`) |
| **Schedule** | `GET /api/schedules/{id}` | — | `200`, `404` | Detail satu jadwal kuliah |
| **Schedule** | `PUT / DELETE /api/schedules/{id}` | Perubahan jadwal (`hari`, `jam_mulai`, `jam_selesai`, `ruangan_kode`) | `200`, `404`, `409`, `422` | Ubah/hapus jadwal, invalidasi KRS -> `REVISION`, & notify Observer |
| **Schedule** | `GET /api/schedules/conflicts` | — | `200` | Deteksi bentrok aktif via *Grouping + Sort & Sweep* |
| **Schedule** | `POST /api/schedules/detect` | `schedules[]` | `200`, `422` | Deteksi bentrok ruangan & dosen stateless |
| **Schedule** | `POST /api/schedules/{id}/suggest-alternatives` | — | `200`, `404` | 3 saran jadwal alternatif (Hybrid AI + guardrail) |
| **Schedule** | `GET /api/schedules/notifications` | — | `200` | Log simulasi notifikasi Observer (Email/SMS/Push) |
| **Schedule** | `POST /api/schedules/seed-demo` | — | `200` | Muat skenario data demo bentrok untuk Admin UI |
| **UI** | `GET /dashboard/conflicts` | — | `200` | Halaman **Conflict Resolver UI** untuk Admin Akademik |

### Alur Transisi Sah State Machine KRS

1. `DRAFT -> SUBMITTED` — dilakukan oleh **Mahasiswa** pemilik KRS (minimal 1 MK & lolos seluruh validator).
2. `SUBMITTED -> APPROVED` — dilakukan oleh **Dosen PA** mahasiswa tersebut (`krs.dosen_pa_id`).
3. `SUBMITTED -> REVISION` — dilakukan oleh **Dosen PA** mahasiswa tersebut dengan `catatan_revisi` wajib diisi.
4. `REVISION -> SUBMITTED` — dilakukan oleh **Mahasiswa** setelah memperbaiki isi KRS.

> **Catatan keamanan model:** Penulisan langsung `krs.status = ...` di luar `KRS.transition()` maupun `KRS.invalidate_by_schedule_change()` diblokir otomatis oleh `@validates("status")` (`TransitionError` / HTTP `409`). Saat jadwal mata kuliah berubah atau dihapus melalui `SchedulingService`, sistem memanggil `KRS.invalidate_by_schedule_change()` dalam transaksi ACID untuk mengembalikan KRS `SUBMITTED`/`APPROVED` terdampak ke `REVISION` beserta pencatatan `KRSLog` dan `Notifikasi`.

### Alur Modul Jadwal & Ruangan (Minggu 7–8)

1. **Deteksi Bentrok 3D (*Grouping + Sort & Sweep*):** `GET /api/schedules/conflicts` mengelompokkan jadwal per `(hari, ruangan_kode)` dan `(hari, dosen_id)` pada interval setengah terbuka `[jam_mulai, jam_selesai)` untuk mendeteksi `room_conflict` dan `lecturer_conflict` secara deterministik (diverifikasi identik terhadap versi *Naive* `itertools.combinations`).
2. **Saran Alternatif AI (`Hybrid`):** Admin memilih jadwal bentrok pada `/dashboard/conflicts` dan memanggil `POST /api/schedules/{id}/suggest-alternatives` untuk memperoleh 3 opsi `[{hari, jam, ruangan, reason}]` yang memenuhi kapasitas ruangan, bebas bentrok dosen/ruangan, dan meminimalkan gangguan jadwal mahasiswa.
3. **Penerapan & Invalidasi KRS (`ACID`):** `PUT /api/schedules/{id}` mengunci baris `Ruangan -> Dosen`, memvalidasi bentrok di SQL dan kapasitas (`409`), memperbarui tabel `jadwal`, sekaligus memindahkan KRS terdampak ke `REVISION`.
4. **Notifikasi Observer Pattern:** `NotificationManager` (`ScheduleSubject`) menyiarkan event ke `StudentObserver`, `LecturerObserver`, dan `AdminObserver` dengan simulasi log `EMAIL`, `SMS`, dan `PUSH`.

## Struktur Proyek

```text
.github/
└── PULL_REQUEST_TEMPLATE.md     # Template Pull Request (Fitur, Prompt, Risiko, OPAR)

backend/
├── alembic/                     # Migrasi database Alembic
│   ├── versions/
│   │   ├── 3f3403fad0b5_tabel_pmb.py
│   │   ├── 8b2104krs005_tabel_krs.py
│   │   ├── 9c3205krs006_krs_state_columns.py
│   │   ├── a1b2c3sch007_tabel_jadwal_ruangan.py
│   │   └── b2c3d4sch008_refactor_domain_jadwal.py
│   ├── README
│   ├── env.py
│   └── script.py.mako
├── app/
│   ├── core/                    # Konfigurasi aplikasi, database, & keamanan
│   │   ├── config.py            # Konfigurasi env & AI opsional
│   │   ├── database.py          # Koneksi & session SQLAlchemy
│   │   └── security.py          # Utilitas keamanan & autentikasi JWT
│   ├── models/                  # Model SQLAlchemy 2.0 ORM
│   │   ├── __init__.py
│   │   ├── base.py              # Declarative Base ORM
│   │   ├── calon_mahasiswa.py   # Model Calon Mahasiswa (PMB)
│   │   ├── course.py            # Model Mata Kuliah & Prasyarat
│   │   ├── enrollment.py        # Model Enrollment
│   │   ├── grade.py             # Model Nilai
│   │   ├── jalur_masuk.py       # Model Jalur Masuk PMB
│   │   ├── krs.py               # Model KRS, KRSDetail, KRSLog, & Notifikasi
│   │   ├── payment.py           # Model Pembayaran
│   │   ├── pendaftaran.py       # Model Pendaftaran PMB
│   │   ├── program_studi.py     # Model Program Studi
│   │   ├── schedule.py          # Model Ruangan, Dosen, Kelas, Jadwal, & ScheduleError
│   │   └── user.py              # Model User (Mahasiswa, Dosen, Admin)
│   ├── repositories/            # Repository Pattern
│   │   ├── __init__.py
│   │   ├── pmb_repository.py        # Interface IPMBRepository
│   │   └── sqlite_pmb_repository.py # Implementasi SQLitePMBRepository
│   ├── routers/                 # Endpoint FastAPI
│   │   ├── __init__.py
│   │   ├── krs.py               # Endpoint KRS & CSP Recommender (/api/krs)
│   │   ├── pmb.py               # Endpoint PMB (/api/pmb)
│   │   └── schedule.py          # Endpoint Jadwal, Ruangan, Dosen, Kelas, Conflict, AI & Logs (/api/schedules)
│   ├── schemas/                 # Skema Validasi Pydantic
│   │   ├── auth.py
│   │   ├── calon_mahasiswa.py
│   │   ├── course.py
│   │   ├── grade.py
│   │   ├── jalur_masuk.py
│   │   ├── krs.py
│   │   ├── payment.py
│   │   ├── program_studi.py
│   │   ├── schedule.py
│   │   └── user.py
│   ├── services/                # Business Logic Layer
│   │   ├── __init__.py
│   │   ├── conflict_detector.py    # Detektor bentrok Naive & Grouping + Sort & Sweep + cek_kapasitas
│   │   ├── krs_manager.py          # Manajemen transaksi ACID & state machine KRS
│   │   ├── krs_recommender.py      # CSP Backtracking Recommender KRS
│   │   ├── krs_validator.py        # Chain of Responsibility validator KRS
│   │   ├── pmb_service.py          # Layanan registrasi, approval, & NIM otomatis PMB
│   │   ├── schedule_observer.py    # Observer Pattern (ScheduleSubject, NotificationManager, Observers)
│   │   ├── schedule_recommender.py # Hybrid AI Rescheduler + Guardrail + Rule-Based Fallback
│   │   └── scheduling_service.py   # Layanan Penjadwalan (locking pesimis, SQL conflict, invalidasi KRS ACID)
│   ├── static/                  # Conflict Resolver Admin UI
│   │   └── conflict_resolver.html
│   └── main.py                  # Entry Point FastAPI, Exception Handler, & Dashboard UI
├── tests/
│   ├── test_krs_api.py          # API Integration Testing KRS (TestClient)
│   ├── test_krs_property.py     # Property-Based Testing (Hypothesis) & 28 Transisi Ilegal
│   └── test_schedule.py         # Unit, Property, Observer, AI Rescheduler, KRS Invalidation, & API/UI Tests
├── ai-usage-log.md              # Catatan penggunaan AI pengembangan backend & refleksi OPAR (Minggu 6–8)
├── alembic.ini                  # Konfigurasi Alembic
├── init_db.py                   # Skrip Inisialisasi & Seeding Database
├── requirements.txt             # Daftar Dependensi Python
├── test_models_and_schemas.py   # Unit & Integration Test Model, Validator, & State Machine KRS
└── test_pmb.py                  # API Integration Testing PMB (Pytest)

repo-structure/
├── diagrams/
│   ├── class-diagram.mmd              # Diagram kelas UML (Mermaid)
│   ├── sequence-krs.mmd               # Diagram sekuens KRS (Mermaid)
│   ├── sequence-pmb.mmd               # Diagram sekuens PMB (Mermaid)
│   ├── sequence-schedule-observer.mmd # Diagram sekuens Observer Pattern & Jadwal (Mermaid)
│   └── usecase-diagram.puml           # Diagram use case UML (PlantUML)
├── docs/
│   └── ADR-architecture-decisions.md  # Keputusan Arsitektur Sistem (ADR-001)
└── prompts/
    └── ai-usage-log.md                # Catatan penggunaan AI selama perancangan UML & arsitektur (Log 01–15)

.gitignore
README.md
```

## Teknologi & Tools

- **Bahasa Pemrograman:** Python
- **Backend Framework:** FastAPI, Uvicorn
- **ORM, Migrasi, & Database:** SQLAlchemy 2.0, Alembic, SQLite
- **Validasi, HTTP Client, & Pengujian:** Pydantic, `httpx` (integrasi opsional LLM API), Pytest, Hypothesis
- **Frontend Admin UI:** HTML5, CSS3, Vanilla JavaScript (`/dashboard/conflicts`)
- **Diagrams:** Mermaid (.mmd) untuk Class Diagram & Sequence Diagram, PlantUML (.puml) untuk Use Case Diagram
- **Dokumentasi & Arsitektur:** Markdown, Architecture Decision Records (ADR), OPAR

## Cara Menjalankan & Melihat

1. **Diagram UML:** Dapat dilihat menggunakan renderer Mermaid (.mmd) dan PlantUML (.puml) di VS Code (PlantUML/Mermaid Preview) atau GitHub.
2. **Instalasi Dependensi Backend:**
   ```bash
   pip install -r backend/requirements.txt
   ```
3. **Konfigurasi AI Opsional (`.env`):**
   - Tambahkan `GEMINI_API_KEY` atau `OPENAI_API_KEY` (serta `AI_MODEL` jika ingin menentukan model) di `.env` untuk memakai LLM sungguhan pada fitur rekomendasi rescheduling.
   - Jika tidak diisi, sistem otomatis memakai *rule-based fallback* yang tetap bebas bentrok dan aman kapasitas.
4. **Inisialisasi Database & Migrasi Alembic:**
   ```bash
   python backend/init_db.py
   cd backend && alembic upgrade head
   ```
5. **Menjalankan Seluruh Test Suite (Lintas OS — Windows PowerShell & Linux/macOS):**
   ```bash
   pytest -o pythonpath=backend backend/test_models_and_schemas.py backend/test_pmb.py backend/tests/test_krs_property.py backend/tests/test_krs_api.py backend/tests/test_schedule.py -v
   ```
6. **Menjalankan Server Backend (dari folder `backend/` agar terhubung ke `backend/pmb.db` hasil migrasi Alembic):**
   ```bash
   cd backend && uvicorn app.main:app --reload
   ```
   * Akses dokumentasi API interaktif (Swagger UI) di: http://127.0.0.1:8000/docs
   * Akses **Conflict Resolver Admin UI** di: http://127.0.0.1:8000/dashboard/conflicts (klik **Muat Data Demo Bentrok** untuk mencoba langsung).

## Lisensi

Tidak ada lisensi tertentu.
