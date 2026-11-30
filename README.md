# MEP Cafe dan Kos — Engineering Portfolio

**Status:** preliminary design, belum untuk konstruksi.

## Project overview
Renovasi rumah eksisting menjadi kafe di depan dan kos dengan tiga kamar di belakang. Kajian mencakup elektrikal, ventilasi, dan plumbing. Daya tersambung awal PLN **1.300 VA**; kelayakan terhadap beban rencana harus dihitung dan dikonfirmasi.

## Problem — Solution
- **Problem:** penambahan AC, mesin espresso, stopkontak, pompa, laundry, penerangan, dan ventilasi menambah kebutuhan listrik yang berpotensi melampaui daya eksisting.
- **Solution:** susun load schedule, estimasi demand, kelompokkan sirkuit, bandingkan pilihan upgrade dan pemisahan meter token kamar, lalu verifikasi proteksi, kabel, dan utilitas.

## Confirmed planning inputs
| Item | Initial input | Notes |
|---|---|---|
| Kamar kos | 3 | masing-masing dengan kamar mandi dalam |
| AC kamar | 3 × 1/2 PK | **PK bukan konsumsi input W**, cek nameplate |
| Stopkontak kamar | 600 W/kamar | alokasi beban rencana |
| AC kafe | 2 unit | input W belum diketahui |
| Kipas smoking | 2 unit | input W belum diketahui |
| Mesin espresso | 1.500–2.000 W | rentang asumsi awal |
| Pompa, penerangan, kulkas, laundry | TBD | perlu survei |
| Metering | Existing + opsi meter terpisah | perlu konfirmasi PLN |

## Circuit concept
Setiap kamar kos memiliki **2 sirkuit akhir**: (1) AC; (2) lampu kamar, lampu kamar mandi, stopkontak 600 W dan exhaust. Sirkuit kafe dan utilitas bersama dipisahkan menurut kebutuhan serta hasil desain.

## Files
- `docs/01-design-basis.md` — basis desain, area dan kebutuhan
- `docs/02-load-calculation.md` — metode perhitungan dan contoh
- `docs/03-distribution-protection.md` — konsep distribusi dan catatan keselamatan
- `docs/04-layout-plumbing.md` — layout, akses dan plumbing
- `docs/05-survey-checklist.md` — data yang masih diperlukan

## Next deliverables
- [ ] Survey dan denah terukur
- [ ] XLSX load schedule dan demand calculation
- [ ] Drawing SLD dan CAD jalur listrik
- [ ] Layout air bersih, air kotor dan sanitary
- [ ] Review kelayakan sambungan PLN dan instalasi eksisting
- [ ] BOQ/RAB serta dokumentasi portofolio

**Safety:** nilai final kabel, MCB, RCD dan kapasitas sambungan tidak boleh diputuskan dari dokumen awal ini tanpa verifikasi lapangan, perhitungan teknis dan pemeriksaan sesuai persyaratan yang berlaku.
