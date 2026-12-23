## Deskripsi Fitur
Implementasi **Minggu 1–3 — Perancangan Arsitektur OOP, Diagram UML (`repo-structure/`), & Fondasi Awal Backend**:
- Perancangan *Class Diagram* (`repo-structure/diagrams/class-diagram.mmd`) dengan penerapan *Inheritance*, *Polymorphism* (`getInfo()`), *Encapsulation* (`+`, `-`, `#`), *Association*, *Aggregation*, dan *Composition*.
- Perancangan *Use Case Diagram* (`usecase-diagram.puml`) serta *Sequence Diagram* alur PMB (`sequence-pmb.mmd`) dan KRS (`sequence-krs.mmd`).
- Pencatatan keputusan arsitektur awal **ADR-001** (`repo-structure/docs/ADR-architecture-decisions.md`) dan log penggunaan AI (`repo-structure/prompts/ai-usage-log.md`).
- Inisialisasi struktur proyek backend, konfigurasi dasar, dan peningkatan keamanan (`os.getenv` untuk `SECRET_KEY` pada `security.py`).

## Isu Terkait
- Tugas Kuliah OOP Minggu 1–3 (Branch: `tugas-3`)

## Apa yang Dibantu AI
- **Dibantu AI:** *Drafting* awal diagram UML Mermaid/PlantUML (`class-diagram.mmd`, `usecase-diagram.puml`, `sequence-pmb.mmd`, `sequence-krs.mmd`) dan kerangka awal struktur repository.
- **Direvisi & Diverifikasi Manual:** Penambahan entitas `Kelas` sebagai perantara `Course` dan penawaran semester, penyeragaman polimorfisme `getInfo()` & visibilitas `#` (*protected*) pada *abstract class*, perbaikan kardinalitas komposisi (`*--`) vs agregasi (`o--`), pemisahan verifikasi pembayaran dan seleksi pada *Sequence Diagram*, serta pemindahan `SECRET_KEY` ke environment variable.

## 3 Prompt Kunci
1. *Rancang Class Diagram Mermaid untuk Sistem Informasi Akademik (Sevima-Mini) dengan penerapan Inheritance, Polymorphism, Encapsulation, Aggregation, dan Composition.*
2. *Buatkan Use Case Diagram PlantUML dan Sequence Diagram alur PMB serta pengisian KRS dengan pemisahan proses pembayaran dan verifikasi.*
3. *Susun dokumen ADR-001 untuk mencatat keputusan arsitektur OOP awal dan amankan `SECRET_KEY` di `security.py` menggunakan `os.getenv`.*

## Risiko & Limitasi
- Implementasi endpoint penuh PMB, KRS, Jadwal, Nilai, Keuangan, dan Presensi dilanjutkan secara bertahap mulai Minggu 4 (`tugas-4`) hingga Minggu 12 (`tugas-12`).

## Cara Uji
- Verifikasi render seluruh diagram UML di `repo-structure/diagrams/` dan kelengkapan `repo-structure/docs/ADR-architecture-decisions.md`.
- Pastikan tidak ada secret yang di-hardcode di `security.py`.

## AI Usage Log & OPAR
- [x] Log iterasi prompt AI telah dicatat di `repo-structure/prompts/ai-usage-log.md`.
- [x] Keputusan arsitektur awal telah dicatat di `repo-structure/docs/ADR-architecture-decisions.md`.

---

## Deskripsi Fitur
Implementasi **Minggu 4 — Fondasi Backend & Modul PMB (Pendaftaran Mahasiswa Baru)**:
- Setup backend FastAPI, model SQLAlchemy, dan migrasi database Alembic.
- Implementasi Repository Pattern & Dependency Injection (`IPMBRepository` & `SQLitePMBRepository`).
- Endpoint registrasi calon mahasiswa (`POST /api/pmb/register`), cek status (`GET /api/pmb/status/{id}`), persetujuan kelulusan dengan generator **NIM otomatis** aman *race condition* (`PUT /api/pmb/approve/{id}`), dan statistik pendaftar (`GET /api/pmb/stats`).
- Pengujian otomatis model, skema, dan integrasi PMB.

## Isu Terkait
- Tugas Kuliah OOP Minggu 4 (Branch: `tugas-4`)

## Apa yang Dibantu AI
- **Dibantu AI:** Scaffolding awal struktur FastAPI, skema Pydantic, model SQLAlchemy, dan kerangka test PMB.
- **Direvisi & Diverifikasi Manual:** Penyesuaian Repository Pattern, validasi generator NIM otomatis, perbaikan path `DB_PATH` SQLite (`check_same_thread=False`), serta verifikasi seluruh endpoint dan test suite.

## 3 Prompt Kunci
1. *Implementasikan modul PMB pada FastAPI dengan Repository Pattern (`IPMBRepository` & `SQLitePMBRepository`) untuk registrasi, cek status, approval, dan statistik pendaftar.*
2. *Tambahkan generator NIM otomatis berbasis tahun, kode prodi, dan nomor urut yang aman terhadap duplikasi.*
3. *Buatkan unit dan integration test menggunakan `pytest` untuk memverifikasi alur registrasi hingga approval PMB.*

## Risiko & Limitasi
- Belum dilengkapi autentikasi JWT/RBAC (ditambahkan pada modul berikutnya).
- Menggunakan SQLite lokal (`pmb.db`) untuk pengembangan.

## Cara Uji
```powershell
$env:PYTHONPATH = "backend"
.\venv\Scripts\pytest.exe backend/test_models_and_schemas.py backend/test_pmb.py -v
```

## AI Usage Log & OPAR
- [x] Entri AI Usage Log telah diperbarui di `backend/ai-usage-log.md`.

---

## Deskripsi Fitur
Implementasi **Minggu 5 — Modul KRS (Struktur 2 Tingkat & Chain of Responsibility Validator)**:
- Refactor model ke **SQLAlchemy 2.0** (`Mapped` & `mapped_column`) dan penambahan 4 tabel KRS (`krs`, `krs_detail`, `krs_log`, `notifikasi`) beserta migrasi Alembic.
- Implementasi `KRSManager` dan rantai validator (*Chain of Responsibility*): `DuplicateValidator -> SKSValidator -> PrerequisiteValidator -> ConflictValidator` bebas *N+1 query* (maks. 24 SKS, prasyarat nilai, deteksi bentrok jadwal).
- Dokumentasi keputusan desain dua tingkat KRS dan urutan validator di `repo-structure/docs/ADR-architecture-decisions.md`.

## Isu Terkait
- Tugas Kuliah OOP Minggu 5 (Branch: `tugas-5`)

## Apa yang Dibantu AI
- **Dibantu AI:** Migrasi sintaks SQLAlchemy 2.0, kerangka pola *Chain of Responsibility* untuk validator KRS, dan draft awal ADR.
- **Direvisi & Diverifikasi Manual:** Penyesuaian urutan rantai validator, penghindaran *N+1 query*, dan verifikasi aturan batas SKS serta prasyarat mata kuliah.

## 3 Prompt Kunci
1. *Refactor model SQLAlchemy ke gaya 2.0 (`Mapped`/`mapped_column`) dan tambahkan 4 tabel KRS (`krs`, `krs_detail`, `krs_log`, `notifikasi`) beserta migrasi Alembic.*
2. *Implementasikan `KRSManager` dengan pola Chain of Responsibility (`DuplicateValidator`, `SKSValidator`, `PrerequisiteValidator`, `ConflictValidator`) tanpa N+1 query.*
3. *Dokumentasikan desain dua tingkat KRS dan urutan validator pada ADR.*

## Risiko & Limitasi
- State machine transisi status KRS dan endpoint API KRS baru dilengkapi pada Minggu 6 (`tugas-6`).

## Cara Uji
```powershell
$env:PYTHONPATH = "backend"
.\venv\Scripts\pytest.exe backend/test_models_and_schemas.py backend/test_pmb.py -v
```

## AI Usage Log & OPAR
- [x] Entri AI Usage Log & ADR telah diperbarui.

---

## Deskripsi Fitur
Implementasi **Minggu 6 — State Machine KRS, Transaksi ACID, API Router, Hypothesis, & CSP Recommender**:
- **State Machine satu pintu** `KRS.transition()` (`DRAFT -> SUBMITTED -> APPROVED / REVISION`) berbasis tabel `(KRSStatus, Actor)` dan guard `@validates("status")` agar status tidak dapat diubah langsung.
- **Transaksi ACID & Penguncian Ganda:** Pencatatan `KRSLog` & `Notifikasi` atomik, *Pessimistic Lock* (`with_for_update()`), dan *Optimistic Lock* (`version`).
- **KRS API Router & Global Exception Handler** (`@app.exception_handler(KRSError)`).
- **Challenge Opsional (+10%):** Rekomendasi jadwal KRS bebas bentrok berbasis *CSP Backtracking* (`/api/krs/{nim}/recommend`).
- **Property-Based Testing (`Hypothesis`)** dan penambahan `.github/PULL_REQUEST_TEMPLATE.md`.

## Isu Terkait
- Tugas Kuliah OOP Minggu 6 (Branch: `tugas-6`)

## Apa yang Dibantu AI
- **Dibantu AI:** Kerangka router FastAPI KRS, *boilerplate* *property-based testing* `Hypothesis`, dan algoritma awal *CSP Backtracking*.
- **Direvisi & Diverifikasi Manual:** Pengetatan guard `@validates("status")`, penambahan *Optimistic* & *Pessimistic Lock*, serta verifikasi seluruh 42 transisi ilegal state machine.

## 3 Prompt Kunci
1. *Implementasikan State Machine satu pintu `KRS.transition()` dengan tabel `(KRSStatus, Actor)` dan guard `@validates("status")`.*
2. *Tambahkan transaksi ACID (`KRSLog` + `Notifikasi`), Optimistic Lock (`version`), Pessimistic Lock (`FOR UPDATE`), dan router API KRS.*
3. *Buatkan Property-Based Testing menggunakan `Hypothesis` untuk batas SKS, bentrok jadwal, transisi ilegal, serta CSP Backtracking Recommender.*

## Risiko & Limitasi
- Parameter `dosen_pa_id` pada endpoint approve/revise masih dikirim via request body (RBAC JWT ditambahkan pada modul berikutnya).
- SQLite mengabaikan `SELECT ... FOR UPDATE` secara fisik (perlu diverifikasi pada PostgreSQL/MySQL untuk produksi).

## Cara Uji
```powershell
$env:PYTHONPATH = "backend"
.\venv\Scripts\pytest.exe backend/tests/test_krs_property.py backend/tests/test_krs_api.py -v
```

## AI Usage Log & OPAR
- [x] Entri AI Usage Log & OPAR telah diperbarui di `backend/ai-usage-log.md`.
- [x] ADR perbandingan State Machine telah dicatat di `repo-structure/docs/ADR-architecture-decisions.md`.

---

## Deskripsi Fitur
Implementasi **Minggu 7 — Modul Jadwal & Ruangan (4 Model Domain, Sort & Sweep, & Pessimistic Lock)**:
- Penambahan 4 model domain (`Ruangan`, `Dosen`, `Kelas`, `Jadwal`) dan migrasi Alembic dengan indeks gabungan `(hari, ruangan_kode)` serta `(hari, dosen_id)`.
- Detektor bentrok 3D (*Grouping + Sort & Sweep*) menggunakan interval setengah terbuka `[jam_mulai, jam_selesai)` untuk `room_conflict` dan `lecturer_conflict`, diverifikasi identik terhadap *Naive oracle* via `Hypothesis`.
- `SchedulingService` dengan penguncian pesimis terurut (`Ruangan -> Dosen`), cek bentrok di SQL, dan validasi kapasitas kelas vs ruangan (`409 Conflict`).

## Isu Terkait
- Tugas Kuliah OOP Minggu 7 (Branch: `tugas-7`)

## Apa yang Dibantu AI
- **Dibantu AI:** Scaffolding 4 model domain, skema Pydantic, kerangka algoritma *Sort & Sweep*, dan test `Hypothesis`.
- **Direvisi & Diverifikasi Manual:** Mengganti perbandingan jam `str` menjadi `datetime.time`, memperbaiki batas interval `[jam_mulai, jam_selesai)` agar kelas bersambung tidak dianggap bentrok, serta menetapkan urutan lock `Ruangan -> Dosen` untuk mencegah deadlock.

## 3 Prompt Kunci
1. *Tambahkan 4 model domain penjadwalan (`Ruangan`, `Dosen`, `Kelas`, `Jadwal`) beserta indeks gabungan dan migrasi Alembic.*
2. *Implementasikan detektor bentrok Grouping + Sort & Sweep dengan interval setengah terbuka `[jam_mulai, jam_selesai)` dan uji diferensial melawan Naive oracle via Hypothesis.*
3. *Terapkan penguncian pesimis berurutan (`Ruangan -> Dosen`) dan validasi kapasitas pada `SchedulingService`.*

## Risiko & Limitasi
- Fitur Observer/Outbox, AI Rescheduler, RBAC Admin, dan ekspor `.ics` dilanjutkan pada Minggu 8 (`tugas-8`).

## Cara Uji
```powershell
$env:PYTHONPATH = "backend"
.\venv\Scripts\pytest.exe backend/tests/test_schedule.py -v
```

## AI Usage Log & OPAR
- [x] Entri AI Usage Log & ADR telah diperbarui.
