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
- **Global Exception Handler & Validasi Pydantic:** Penanganan error terpusat melalui `@app.exception_handler(KRSError)` (`400`, `403`, `409`, `422`) beserta skema Pydantic request/response yang tervalidasi.
- **Challenge Opsional (+10%) — CSP Backtracking Recommender:** Penyusunan rekomendasi jadwal KRS bebas bentrok (`/api/krs/{nim}/recommend`) dengan prioritas MK wajib > pilihan yang hasil akhirnya wajib lolos `default_validators()`.
- **Database & Migrasi:** SQLite dengan SQLAlchemy 2.0 ORM (`Mapped` & `mapped_column`), Alembic migrations, dan skrip inisialisasi database.
- **Automated Testing (86 Passed):** Piramida pengujian lengkap menggunakan `pytest` dan `hypothesis` mencakup unit test validator & state machine, integrasi `KRSManager` + DB, *Property-Based Testing* (**2×1000 contoh acak** untuk batas SKS $\le$ 24 & bebas bentrok, **28 kombinasi transisi ilegal**, **200 contoh CSP**), serta API integration test via `TestClient` untuk PMB & KRS.

## Ringkasan Endpoint API & Alur State Machine KRS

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

### Alur Transisi Sah State Machine KRS

1. `DRAFT -> SUBMITTED` — dilakukan oleh **Mahasiswa** pemilik KRS (minimal 1 MK & lolos seluruh validator).
2. `SUBMITTED -> APPROVED` — dilakukan oleh **Dosen PA** mahasiswa tersebut (`krs.dosen_pa_id`).
3. `SUBMITTED -> REVISION` — dilakukan oleh **Dosen PA** mahasiswa tersebut dengan `catatan_revisi` wajib diisi.
4. `REVISION -> SUBMITTED` — dilakukan oleh **Mahasiswa** setelah memperbaiki isi KRS.

> **Catatan keamanan model:** Penulisan langsung `krs.status = ...` di luar `KRS.transition()` diblokir otomatis oleh `@validates("status")` (`TransitionError` / HTTP `409`).

## Struktur Proyek

```text
.
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md       # Template Pull Request (Fitur, Prompt, Risiko, OPAR)
├── backend/
│   ├── alembic/                       # Migrasi database Alembic
│   │   ├── versions/
│   │   │   ├── 3f3403fad0b5_tabel_pmb.py
│   │   │   ├── 8b2104krs005_tabel_krs.py
│   │   │   └── 9c3205krs006_krs_state_columns.py
│   │   ├── env.py
│   │   ├── README
│   │   └── script.py.mako
│   ├── app/
│   │   ├── core/                      # Konfigurasi, koneksi DB, & keamanan JWT
│   │   │   ├── config.py
│   │   │   ├── database.py
│   │   │   └── security.py
│   │   ├── models/                    # Model SQLAlchemy 2.0 ORM
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── calon_mahasiswa.py
│   │   │   ├── course.py
│   │   │   ├── enrollment.py
│   │   │   ├── grade.py
│   │   │   ├── jalur_masuk.py
│   │   │   ├── krs.py
│   │   │   ├── payment.py
│   │   │   ├── pendaftaran.py
│   │   │   ├── program_studi.py
│   │   │   └── user.py
│   │   ├── repositories/              # Repository Pattern (IPMBRepository & SQLite)
│   │   │   ├── __init__.py
│   │   │   ├── pmb_repository.py
│   │   │   └── sqlite_pmb_repository.py
│   │   ├── routers/                   # Endpoint FastAPI
│   │   │   ├── __init__.py
│   │   │   ├── krs.py
│   │   │   └── pmb.py
│   │   ├── schemas/                   # Skema Validasi Pydantic
│   │   │   ├── auth.py
│   │   │   ├── calon_mahasiswa.py
│   │   │   ├── course.py
│   │   │   ├── grade.py
│   │   │   ├── jalur_masuk.py
│   │   │   ├── krs.py
│   │   │   ├── payment.py
│   │   │   ├── program_studi.py
│   │   │   └── user.py
│   │   ├── services/                  # Business Logic (PMB, KRS, Validator, Recommender)
│   │   │   ├── __init__.py
│   │   │   ├── krs_manager.py
│   │   │   ├── krs_recommender.py
│   │   │   ├── krs_validator.py
│   │   │   └── pmb_service.py
│   │   └── main.py                    # Entry Point FastAPI & Global Exception Handler
│   ├── tests/
│   │   ├── test_krs_api.py            # API Integration Testing KRS (TestClient)
│   │   └── test_krs_property.py       # Property-Based Testing (Hypothesis) & 28 Transisi Ilegal
│   ├── ai-usage-log.md                # Catatan penggunaan AI pengembangan backend & refleksi OPAR (Minggu 6)
│   ├── alembic.ini                    # Konfigurasi Alembic
│   ├── init_db.py                     # Skrip Inisialisasi & Seeding Database
│   ├── requirements.txt               # Daftar Dependensi Python
│   ├── test_models_and_schemas.py     # Unit & Integration Test Model, Validator, & State Machine KRS
│   └── test_pmb.py                    # API Integration Testing PMB (Pytest)
├── repo-structure/
│   ├── diagrams/
│   │   ├── class-diagram.mmd          # Diagram kelas UML (Mermaid)
│   │   ├── sequence-krs.mmd           # Diagram sekuens KRS (Mermaid)
│   │   ├── sequence-pmb.mmd           # Diagram sekuens PMB (Mermaid)
│   │   └── usecase-diagram.puml       # Diagram use case UML (PlantUML)
│   ├── docs/
│   │   └── ADR-architecture-decisions.md  # Keputusan Arsitektur Sistem (ADR-001)
│   └── prompts/
│       └── ai-usage-log.md            # Catatan penggunaan AI selama perancangan UML (Log 01–14)
├── .gitignore
└── README.md
```

## Teknologi & Tools

- **Bahasa Pemrograman:** Python
- **Backend Framework:** FastAPI, Uvicorn
- **ORM, Migrasi, & Database:** SQLAlchemy 2.0, Alembic, SQLite
- **Validasi & Pengujian:** Pydantic, Pytest, Hypothesis
- **Diagrams:** Mermaid (.mmd) untuk Class Diagram & Sequence Diagram, PlantUML (.puml) untuk Use Case Diagram
- **Dokumentasi & Arsitektur:** Markdown, Architecture Decision Records (ADR), OPAR

## Cara Menjalankan & Melihat

1. **Diagram UML:** Dapat dilihat menggunakan renderer Mermaid (.mmd) dan PlantUML (.puml) di VS Code (PlantUML/Mermaid Preview) atau GitHub.
2. **Instalasi Dependensi Backend:**
   ```bash
   pip install -r backend/requirements.txt
   ```
3. **Inisialisasi Database & Migrasi Alembic:**
   ```bash
   python backend/init_db.py
   cd backend && alembic upgrade head
   ```
4. **Menjalankan Seluruh Test Suite (Lintas OS — Windows PowerShell & Linux/macOS):**
   ```bash
   pytest -o pythonpath=backend backend/test_models_and_schemas.py backend/test_pmb.py backend/tests/test_krs_property.py backend/tests/test_krs_api.py -v
   ```
5. **Menjalankan Server Backend:**
   ```bash
   uvicorn app.main:app --app-dir backend --reload
   ```
   * Akses dokumentasi API interaktif (Swagger UI) di: http://127.0.0.1:8000/docs

## Lisensi

Tidak ada lisensi tertentu.
