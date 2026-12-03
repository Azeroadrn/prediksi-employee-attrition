# Prediksi Employee Attrition pada Perusahaan Menggunakan Algoritma Klasifikasi

- **Mata Kuliah:** Data Mining (`SID124306` / 3 SKS) — Semester Ganjil 2026/2027 (Kelas A)
- **Institusi:** Program Studi S1 Sains Data, Fakultas Ilmu Komputer, Universitas Pembangunan Nasional “Veteran” Jakarta
- **Dosen Pengampu:** Musthofa Galih Pradana, M.Kom.
- **Jenis Tugas:** Project Akhir Kelompok (Pengganti Ujian Akhir Semester / UAS) — Topik 3 (`03_Employee`)
- **Repository GitHub:** [`https://github.com/Azeroadrn/prediksi-employee-attrition`](https://github.com/Azeroadrn/prediksi-employee-attrition)

---

## 1. Identitas & Pembagian Tugas Kelompok

| No | Nama Anggota | NIM | Peran | Tanggung Jawab Utama |
|---:|---|---|---|---|
| 1 | **Daffa Adriansyah** | `2510514033` | *Extract Engineer* | Inisiasi repo, ekstraksi dataset mentah `03_Employee` dari Excel, setup kerangka pipeline & konfigurasi path proyek |
| 2 | **Muhammad Farand Danendra** | `2510514025` | *Data Understanding & Quality Auditor* | Identifikasi karakteristik 9 atribut & audit kualitas data (`01_data_quality_audit.csv`) |
| 3 | **Bramantyo Danadyaksa Wibawanto** | `2510514008` | *Data Cleaning & Preprocessing Specialist* | Pembersihan duplikat, standardisasi kategori, imputasi, evaluasi *outlier*, & `employee_cleaned.csv` |
| 4 | **Benaya Alexander Manuel** | `2510514007` | *Exploratory Data Analysis (EDA) Analyst* | Statistik deskriptif & visualisasi distribusi, hubungan antarvariabel, dan pola *attrition* |
| 5 | **Irsyad Fadhil** | `2510514034` | *Feature Engineering & Modeling Lead* | *Encoding*, *scaling*, penanganan *class imbalance* SMOTE/`class_weight`, serta model Random Forest & Decision Tree |
| 6 | **Ziohamdan Putra Yudhana** | `2510514012` | *Comparative Modeling & Tuning Specialist* | Pelatihan model pembanding Gaussian Naive Bayes & KNN serta komparasi skenario *Baseline vs Balanced* |
| 7 | **Abimanyu Daffa Saputra** | `2510514032` | *Model Evaluator & Business Insight Analyst* | Evaluasi *Confusion Matrix*, *ROC-AUC*, *Feature Importance*, analisis *False Negative vs False Positive*, & rekomendasi HR |

---

## 2. Deskripsi Permasalahan & Gambaran Dataset (`03_Employee`)

Tingkat pengunduran diri karyawan (*employee attrition*) yang tinggi berdampak langsung pada biaya rekrutmen ulang, *onboarding*, dan hilangnya *institutional knowledge*. Proyek ini bertujuan membangun pipeline klasifikasi untuk memprediksi risiko *attrition* karyawan berdasarkan dataset [`Dataset Project Data Mining.xlsx`](data/raw/Dataset%20Project%20Data%20Mining.xlsx) pada sheet **`03_Employee`**.

- **Dimensi Awal:** `2.505` baris × `9` kolom (`1` baris = `1` karyawan)
- **Daftar Atribut:**
  1. `employee_id` — ID unik karyawan (*Identifier*, di-drop sebelum pemodelan)
  2. `age` — Usia karyawan dalam tahun (Numerik / Rasio)
  3. `department` — Departemen kerja (Kategorikal / Nominal)
  4. `years_at_company` — Masa kerja di perusahaan dalam tahun (Numerik / Rasio)
  5. `monthly_salary_idr` — Gaji bulanan dalam Rupiah (Numerik / Rasio)
  6. `job_satisfaction_1_5` — Skor kepuasan kerja skala 1–5 (Numerik / Interval)
  7. `overtime` — Status kerja lembur `Yes`/`No` (Kategorikal / Nominal)
  8. `employment_type` — Tipe kepegawaian `Permanent`/`Contract` (Kategorikal / Nominal)
  9. `attrition` — **Target** status pengunduran diri `Yes`/`No` (Kategorikal / Nominal)

---

## 3. Rencana Alur Kerja (8 Tahapan Pipeline)

1. **Data Understanding** & **Data Quality Assessment** *(Tahap selanjutnya)*
2. **Data Preprocessing** (pembersihan, justifikasi *outlier* & *missing value*, serta split 80:20 *anti-data leakage*)
3. **Exploratory Data Analysis (EDA)** (statistik deskriptif & visualisasi)
4. **Method Selection & Modeling** (**Random Forest** sebagai model utama vs **Decision Tree**, **Gaussian Naive Bayes**, dan **KNN**)
5. **Penanganan Class Imbalance** (komparasi *Baseline* vs *Balanced*: `class_weight='balanced'` & `SMOTE`)
6. **Evaluation & Analisis Bisnis** (*Confusion Matrix*, *Precision/Recall/F1 Class Yes*, *ROC-AUC*, & konsekuensi *False Negative vs False Positive*)
7. **Interpretation & Conclusion** (*Feature Importance*, keterbatasan, & rekomendasi strategis SDM)

---

## 4. Struktur Direktori Repositori

```text
prediksi-employee-attrition/
├── data/
│   ├── raw/
│   │   └── Dataset Project Data Mining.xlsx       # Dataset mentah asli (sheet: 03_Employee)
│   └── processed/                                 # Target output dataset bersih & train/test split
├── notebooks/
│   └── 01_employee_attrition_pipeline.ipynb       # Kerangka notebook utama pipeline analisis
├── outputs/
│   ├── figures/                                   # Target penyimpanan grafik visualisasi (.png)
│   └── tables/                                    # Target penyimpanan tabel audit & metrik (.csv)
├── .gitignore
├── README.md
└── requirements.txt
```

---

## 5. Panduan Menjalankan Proyek

```bash
git clone https://github.com/Azeroadrn/prediksi-employee-attrition.git
cd prediksi-employee-attrition
pip install -r requirements.txt
jupyter notebook notebooks/01_employee_attrition_pipeline.ipynb
```
