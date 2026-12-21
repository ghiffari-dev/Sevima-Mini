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
