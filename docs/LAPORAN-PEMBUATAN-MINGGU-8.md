# Laporan Pembuatan Sistem — Minggu 8

## Observer + Transactional Outbox, AI Rescheduler 4-Stage, Conflict Resolver UI & iCalendar

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Modul Jadwal Lanjutan & Integrasi Lintas Modul — Minggu 8  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 8:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-8  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-8.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-8/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-8.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Pengembangan arsitektur event-driven pada Modul Jadwal melalui pola Observer + Transactional Outbox, integrasi otomatis pembatalan/revisi KRS oleh aktor SYSTEM, fitur AI Rescheduler dengan 4 lapis validasi anti-halusinasi, dashboard Conflict Resolver UI, dan ekspor kalender standar RFC 5545 (.ics).

## 2. Komponen & Fitur Utama yang Dibangun

- Observer Pattern + Transactional Outbox (notification_outbox) yang menulis event dalam transaksi DB yang sama dan mengirim notifikasi ke 3 kanal (email, sms, push) setelah COMMIT dengan kunci idempotensi.
- Integrasi KRS: penambahan aktor KRSAktor.SYSTEM yang otomatis mengembalikan KRS terdampak perubahan jadwal ke status REVISION dalam satu transaksi atomik (48 kombinasi state machine).
- AI Rescheduler (LLMClient Protocol + Gemini Flash / fallback offline) dengan 4-Stage Validator (parsing JSON aman, skema Pydantic, cek eksistensi & kapasitas ruang di DB, cek nol bentrok).
- Dashboard Web Conflict Resolver (/conflict-resolver) berproteksi peran admin_akademik dengan prinsip satu pintu SchedulingService.update_jadwal().
- Ekspor iCalendar (.ics) standar RFC 5545 (CRLF, UID stabil, SEQUENCE increment, TZID Asia/Jakarta, RRULE UTC) beserta UML Sequence Diagram Observer Pattern & ADR-004.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`app/observers/outbox_dispatcher.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/observers/outbox_dispatcher.py) | Dispatcher Transactional Outbox pasca-COMMIT dengan retry |
| [`app/services/krs_invalidator.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/services/krs_invalidator.py) | Invalidasi otomatis KRS terdampak jadwal (KRSAktor.SYSTEM) |
| [`app/services/ai_rescheduler.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/services/ai_rescheduler.py) | AI Rescheduler dengan 4-Stage Anti-Hallucination Validator |
| [`app/static/conflict_resolver.html`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/static/conflict_resolver.html) | Dashboard Web interaktif Conflict Resolver |
| [`app/services/ical_exporter.py`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/services/ical_exporter.py) | Generator file kalender iCalendar (.ics) RFC 5545 |
| [`docs/ADR-004-observer-outbox-ai-rescheduler.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/docs/ADR-004-observer-outbox-ai-rescheduler.md) | ADR pola Observer, Outbox & 4-Stage AI Validator |

## 4. Pengujian, Validasi & Cara Menjalankan

Lulus 48 kombinasi state machine test, SpyObserver & BrokenObserver isolation test, FakeLLM 4-Stage Filter test, uji idempotensi retry, dan validasi format .ics.

```bash
pip install -r requirements.txt && uvicorn app.main:app --reload (buka /conflict-resolver)
```

## 5. Riwayat Commit GitHub (Minggu 8)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`2a4f2c8`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/commit/2a4f2c8) | 2026-11-22 | feat(schedule): implementasi Minggu 8 (Observer + Outbox, 3 kanal log, integrasi KRS system->revision, AI Rescheduler 4-stage, Conflict Resolver UI, iCalendar .ics, UML sequence diagram) |
| [`2390dbe`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/commit/2390dbe) | 2026-11-20 | feat(schedule): implementasi modul Jadwal & Ruang Minggu 7 (model, detektor 3D naive+sweep, SchedulingService, capacity check, tests, docs) |
