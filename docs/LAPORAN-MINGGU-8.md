# Dokumentasi & Laporan — Minggu 8: Observer Pattern, Outbox, AI Rescheduler, & Conflict Resolver UI

## 1. Tujuan Minggu 8
Menerapkan **Observer Pattern** dengan **Transactional Outbox**, mengintegrasikan perubahan jadwal dengan Modul KRS, menambahkan **AI Rescheduler 4-stage**, antarmuka **Conflict Resolver UI**, serta ekspor jadwal **iCalendar (.ics)**.

## 2. Artefak & Struktur Branch minggu-8
- pp/observers/ & pp/models/outbox.py: events.py, subject.py, channels.py (3 kanal log notifikasi), dan outbox_dispatcher.py.
- pp/services/krs_invalidator.py: integrasi otomatis ke KRS (system → revision) saat jadwal kelas berubah/dihapus.
- pp/services/ai_rescheduler.py: rekomendasi penjadwalan ulang 4 tahap yang tetap diverifikasi detektor bentrok.
- pp/services/ical_exporter.py: ekspor jadwal kuliah ke format standar iCalendar .ics.
- pp/routers/conflict_resolver.py & pp/static/conflict_resolver.html: dashboard admin untuk meninjau & menyelesaikan bentrok.
- docs/ADR-004-observer-outbox-ai-rescheduler.md, docs/SEQUENCE-OBSERVER-PATTERN.md, docs/OPAR-MINGGU-8.md, 	ests/test_minggu_8.py.

## 3. Ringkasan Hasil
- Perubahan jadwal otomatis memberi tahu mahasiswa, dosen, dan admin secara andal tanpa risiko notifikasi terkirim sebelum *commit*.
