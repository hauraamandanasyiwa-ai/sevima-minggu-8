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

## 6. Lampiran Cuplikan Kode Utama (Minggu 8)

### `app/observers/outbox_dispatcher.py` ([Lihat kode lengkap di GitHub (90 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/observers/outbox_dispatcher.py))

````python
from contextvars import ContextVar
import logging
from datetime import datetime, timezone

from sqlalchemy import select
from sqlalchemy.orm import Session

from app.models.outbox import OutboxEvent, OutboxStatus
from app.observers.subject import ScheduleSubject

logger = logging.getLogger("simak.outbox")

MAX_OUTBOX_ATTEMPTS = 5

# Menyimpan session aktif selama `OutboxDispatcher.run()` agar repository observer
# (mis. StudentObserver) membaca database yang sama termasuk pada SQLite in-memory test.
current_dispatch_session: ContextVar[Session | None] = ContextVar(
    "current_dispatch_session", default=None
)


class OutboxDispatcher:
    """Membaca baris `notification_outbox` berstatus `pending` SETELAH transaksi
    utama di-commit, lalu meneruskannya ke `ScheduleSubject.notify()`.

    - Memakai `with_for_update(skip_locked=True)` agar dua dispatcher paralel
      tidak memproses baris yang sama.
    - Jika semua observer sukses -> status menjadi `sent`.
    - Jika ada observer gagal -> `attempts` naik dan baris tetap `pending` untuk
      dicoba ulang (sampai `MAX_OUTBOX_ATTEMPTS = 5`, lalu ditandai `failed`).
    - Pengulangan aman dari pesan ganda karena setiap kanal memeriksa kunci
      idempotensi (`event_id:recipient:channel`).
    """

    def __init__(
        self,
        subject: ScheduleSubject,
        max_attempts: int = MAX_OUTBOX_ATTEMPTS,
    ) -> None:
        self._subject = subject
        self._max_attempts = max_attempts

    @property
    def subject(self) -> ScheduleSubject:
        return self._subject

    def run(self, session: Session, *, limit: int = 50) -> dict[str, int]:
        """Memproses antrean outbox pending dan mengembalikan ringkasan jumlah."""
        stmt = (
            select(OutboxEvent)
            .where(OutboxEvent.status == OutboxStatus.PENDING.value)
            .order_by(OutboxEvent.id)
            .limit(limit)
            .with_for_update(skip_locked=True)
        )
# ... (dipotong untuk ringkasan laporan; total 90 baris — lihat lengkap di GitHub)
````
### `app/services/ai_rescheduler.py` ([Lihat kode lengkap di GitHub (389 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/services/ai_rescheduler.py))

````python
import json
import logging
import os
import re
from dataclasses import dataclass
from datetime import time
from typing import Protocol

import httpx
from pydantic import BaseModel, Field, ValidationError, model_validator
from sqlalchemy import func, select
from sqlalchemy.orm import Session

from app.exceptions import ScheduleNotFoundError
from app.models.krs import KRSDetail
from app.models.schedule import Jadwal, Kelas, Ruangan
from app.observers.events import HARI_LABEL
from app.services.conflict_detector import JadwalSlot, detect_schedule_conflicts

logger = logging.getLogger("simak.ai_rescheduler")

# Blok waktu kuliah standar (prioritas pagi lalu siang sesuai dokumen tugas)
STANDARD_TIME_BLOCKS: tuple[tuple[time, time], ...] = (
    (time(8, 0), time(9, 40)),
    (time(9, 40), time(11, 20)),
    (time(11, 20), time(13, 0)),
    (time(13, 0), time(14, 40)),
    (time(14, 40), time(16, 20)),
)


class LLMClient(Protocol):
    """Interface tunggal untuk pemanggilan LLM agar mudah diganti `FakeLLMClient` saat testing."""

    def complete(self, prompt: str) -> str: ...


class RescheduleSuggestion(BaseModel):
    """Saringan ke-2: Skema Pydantic untuk satu saran jadwal alternatif dari AI."""

    hari: int = Field(..., ge=1, le=6)
    jam_mulai: time
    jam_selesai: time
    ruangan_kode: str = Field(..., min_length=1, max_length=16)
    alasan: str = Field(..., min_length=1, max_length=400)

    @model_validator(mode="after")
    def _validate_time_range(self) -> "RescheduleSuggestion":
        if self.jam_selesai <= self.jam_mulai:
            raise ValueError("jam_selesai harus lebih lambat dari jam_mulai.")
        return self


@dataclass(frozen=True)
class AvailableSlot:
# ... (dipotong untuk ringkasan laporan; total 389 baris — lihat lengkap di GitHub)
````
### `app/services/ical_exporter.py` ([Lihat kode lengkap di GitHub (95 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-8/blob/main/app/services/ical_exporter.py))

````python
from collections.abc import Sequence
from datetime import date, datetime, time, timedelta, timezone

from app.models.schedule import Jadwal

# Offset WIB (Asia/Jakarta = UTC+7) tanpa bergantung paket tzdata eksternal di Windows
_WIB_OFFSET = timezone(timedelta(hours=7))


def _first_meeting_date(semester_start: date, hari: int) -> date:
    """Menghitung tanggal pertemuan pertama dari tanggal awal semester dan `hari` (1=Senin..6=Sabtu)."""
    target_weekday = hari - 1  # Python date.weekday(): 0=Senin..6=Minggu
    delta_days = (target_weekday - semester_start.weekday()) % 7
    return semester_start + timedelta(days=delta_days)


def _escape_ics_text(text: str) -> str:
    return (
        text.replace("\\", "\\\\")
        .replace(";", "\\;")
        .replace(",", "\\,")
        .replace("\n", "\\n")
    )


def export_schedules_to_ics(
    jadwals: Sequence[Jadwal],
    *,
    semester_start: date = date(2025, 9, 1),
    semester_end: date = date(2025, 12, 20),
    tzid: str = "Asia/Jakarta",
    domain: str = "sevima-mini.ac.id",
) -> str:
    """Mengekspor daftar jadwal kuliah ke format iCalendar (RFC 5545, `.ics`).

    Detail penting sesuai spesifikasi:
    - Pemisah baris wajib CRLF (`\\r\\n`).
    - Setiap VEVENT memiliki `UID` stabil (`jadwal-{id}@sevima-mini.ac.id`) dan
      `SEQUENCE` yang naik setiap jadwal berubah agar impor ulang memperbarui
      event lama, bukan membuat duplikat.
    - Karena `DTSTART` memakai zona waktu (`TZID=Asia/Jakarta`), nilai `UNTIL`
      pada `RRULE` ditulis dalam UTC (`YYYYMMDDTHHMMSSZ`).
    """
    now_utc = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
    until_local = datetime.combine(semester_end, time(23, 59, 59), tzinfo=_WIB_OFFSET)
    until_utc = until_local.astimezone(timezone.utc).strftime("%Y%m%dT%H%M%SZ")

    lines: list[str] = [
        "BEGIN:VCALENDAR",
        "VERSION:2.0",
# ... (dipotong untuk ringkasan laporan; total 95 baris — lihat lengkap di GitHub)
````
