# Search Strings Multi-Database (Scopus, ERIC, dan Web of Science)

**Topik SLR:** Perumusan Konstruk dan Dimensi dalam Tes Diagnostik Literasi Digital (*Construct and Dimension Formulation in Digital Literacy Diagnostic Assessments*)  
**Rentang Tahun:** 2017–2026 (10 tahun terakhir) | **Bahasa:** English | **Jenis Dokumen:** Peer-reviewed Journal Articles & Reviews

---

## 1. Arsitektur 3 Blok Konsep (Concept Blocks)

| Blok | Peran | Kata Kunci & Sinonim |
| :--- | :--- | :--- |
| **Blok A** | Konstruk Inti | `"digital literacy"`, `"digital competence"`, `"ICT literacy"` |
| **Blok B** | Asesmen Diagnostik / Pengembangan Instrumen | **Q1 (Diagnostik Inti):** `"diagnostic test*"`, `"diagnostic assessment*"`, `"diagnostic instrument*"`, `"cognitive diagnostic*"`, `"diagnostic model*"`<br>**Q2 (Pengembangan Tes/SJT/Kinerja):** `"test development"`, `"instrument development"`, `"scale development"`, `"assessment instrument*"`, `"situational judgment*"`, `"situational judgement*"`, `"performance-based assessment*"` |
| **Blok C** | Perumusan Konstruk, Dimensi & Psikometri | **Q1:** `"construct*"`, `"dimension*"`, `"dimensionality"`, `"framework*"`, `"indicator*"`, `"instrument development"`, `"test development"`, `"psychometric*"`, `"Rasch"`, `"validit*"`<br>**Q2:** `"construct validity"`, `"construct definition"`, `"dimensionality"`, `"factor structure"`, `"Rasch"`, `"partial credit"`, `"item response theory"`, `"cognitive diagnosis"`, `"Q-matrix"` |

---

## 2. Scopus (Dieksekusi Otomatis via Scopus API + Siap Tempel di Advanced Search)

### Scopus Query 1 (Fokus Inti Tes Diagnostik Literasi Digital & Perumusan Konstruk/Dimensi)
```text
TITLE-ABS-KEY(("digital literacy" OR "digital competence" OR "ICT literacy") AND ("diagnostic test*" OR "diagnostic assessment*" OR "diagnostic instrument*" OR "cognitive diagnostic*" OR "diagnostic model*") AND ("construct*" OR "dimension*" OR "dimensionality" OR "framework*" OR "indicator*" OR "instrument development" OR "test development" OR "psychometric*" OR "Rasch" OR "validit*")) AND PUBYEAR > 2016 AND PUBYEAR < 2027 AND (LIMIT-TO(DOCTYPE, "ar") OR LIMIT-TO(DOCTYPE, "re")) AND (LIMIT-TO(LANGUAGE, "English"))
```

### Scopus Query 2 (Fokus Pengembangan Instrumen/SJT/Performance-Based & Validasi Dimensionalitas)
```text
TITLE-ABS-KEY(("digital literacy" OR "digital competence") AND ("test development" OR "instrument development" OR "scale development" OR "assessment instrument*" OR "situational judgment*" OR "situational judgement*" OR "performance-based assessment*") AND ("construct validity" OR "construct definition" OR "dimensionality" OR "factor structure" OR "Rasch" OR "partial credit" OR "item response theory" OR "cognitive diagnosis" OR "Q-matrix")) AND PUBYEAR > 2016 AND PUBYEAR < 2027 AND (LIMIT-TO(DOCTYPE, "ar") OR LIMIT-TO(DOCTYPE, "re")) AND (LIMIT-TO(LANGUAGE, "English"))
```

---

## 3. ERIC (https://eric.ed.gov/ — Siap Tempel)

> **Catatan teknis ERIC:** ERIC tidak mendukung wildcard `*` di dalam tanda kutip frasa, dan filter tahun serta *Peer reviewed only* sebaiknya dicentang langsung di panel kiri ERIC (`Peer reviewed only` = ON, `Publication Date` = Since 2017 / 2017–2026).

### ERIC Query 1 (Tes Diagnostik & Konstruk/Dimensi)
```text
("digital literacy" OR "digital competence" OR "ICT literacy") AND ("diagnostic test" OR "diagnostic tests" OR "diagnostic assessment" OR "diagnostic instrument" OR "cognitive diagnostic") AND (construct OR dimension OR dimensionality OR framework OR psychometric OR Rasch OR validity)
```

### ERIC Query 2 (Pengembangan Instrumen/Tes & Dimensionalitas)
```text
("digital literacy" OR "digital competence") AND ("test construction" OR "test development" OR "instrument development" OR "scale development" OR "situational judgment" OR "performance based assessment") AND ("construct validity" OR dimensionality OR "factor structure" OR Rasch OR "item response theory" OR "cognitive diagnosis")
```

### ERIC Query Gabungan (Ringkas — 1x Ekspor jika ingin satu kali unduh)
```text
("digital literacy" OR "digital competence" OR "ICT literacy") AND ("diagnostic assessment" OR "diagnostic test" OR "test construction" OR "instrument development" OR "scale development" OR "situational judgment" OR "performance based assessment") AND ("construct validity" OR dimensionality OR "factor structure" OR Rasch OR "item response theory" OR "cognitive diagnostic")
```

---

## 4. Web of Science Core Collection / WoS (Advanced Search — Siap Tempel)

> **Catatan teknis WoS:** Gunakan tag bidang `TS=` (*Topic*: mencakup Title, Abstract, Author Keywords, dan Keywords Plus). Filter di panel kiri atau lewat query: `PY=(2017-2026)`, `DT=(Article OR Review)`, `LA=(English)`.

### WoS Query 1 (Tes Diagnostik & Perumusan Konstruk/Dimensi)
```text
TS=(("digital literacy" OR "digital competence" OR "ICT literacy") AND ("diagnostic test*" OR "diagnostic assessment*" OR "diagnostic instrument*" OR "cognitive diagnostic*" OR "diagnostic model*") AND ("construct*" OR "dimension*" OR "dimensionality" OR "framework*" OR "indicator*" OR "instrument development" OR "test development" OR "psychometric*" OR "Rasch" OR "validit*")) AND PY=(2017-2026) AND DT=(Article OR Review) AND LA=(English)
```

### WoS Query 2 (Pengembangan Instrumen/SJT/Performance-Based & Validasi Dimensionalitas)
```text
TS=(("digital literacy" OR "digital competence") AND ("test development" OR "instrument development" OR "scale development" OR "assessment instrument*" OR "situational judgment*" OR "situational judgement*" OR "performance-based assessment*") AND ("construct validity" OR "construct definition" OR "dimensionality" OR "factor structure" OR "Rasch" OR "partial credit" OR "item response theory" OR "cognitive diagnosis" OR "Q-matrix")) AND PY=(2017-2026) AND DT=(Article OR Review) AND LA=(English)
```

### WoS Query Gabungan (1x Ekspor dari WoS Core Collection)
```text
TS=(("digital literacy" OR "digital competence" OR "ICT literacy") AND (("diagnostic test*" OR "diagnostic assessment*" OR "diagnostic instrument*" OR "cognitive diagnostic*" OR "diagnostic model*") OR (("test development" OR "instrument development" OR "scale development" OR "assessment instrument*" OR "situational judgment*" OR "situational judgement*" OR "performance-based assessment*") AND ("construct validity" OR "construct definition" OR "dimensionality" OR "factor structure" OR "Rasch" OR "partial credit" OR "item response theory" OR "cognitive diagnosis" OR "Q-matrix")))) AND PY=(2017-2026) AND DT=(Article OR Review) AND LA=(English)
```

---

## 5. Instruksi Ekspor CSV dari ERIC dan WoS (Untuk Penggabungan PRISMA 2020)
1. **WoS:** Pilih *Export* -> *Excel* atau *Tab delimited file* (Full Record) -> simpan ke folder `SLR/csv_database/` dengan nama `05_WoS_Raw.csv` (atau `.xlsx`).
2. **ERIC:** Ekspor hasil pencarian (atau simpan daftar lengkap/RIS/CSV) -> simpan ke folder `SLR/csv_database/` dengan nama `06_ERIC_Raw.csv`.
3. Setelah file WoS dan ERIC diletakkan di `SLR/csv_database/`, kita akan menjalankan skrip penggabungan dan deduplikasi lintas 3 database (Scopus + WoS + ERIC) untuk menghasilkan angka PRISMA 2020 yang utuh dan terverifikasi.
