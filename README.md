# DAC Data Slayer 4.0 - Jawa Tengah Human Capital & Educated Unemployment Dashboard

Repositori kolaborasi tim untuk **Dashboard Analytics Competition (DAC) Data Slayer 4.0** (Sub-Tema 4: *Pendidikan untuk Masa Depan Dunia Kerja*), menganalisis paradoks pengangguran terdidik di **35 Kabupaten/Kota Provinsi Jawa Tengah** (panel 2020-2024 + snapshot makro 2025, sumber resmi `jateng.bps.go.id`).

## Struktur File Penting

| File / Folder | Fungsi |
| :--- | :--- |
| `Dashboard_DAC_Jateng.pbix` | File Power BI Desktop utama (sudah berisi 12 tabel backend, 80 measures DAX, dan tema warna Okabe-Ito). |
| `Prototype_Dashboard_DAC_Jateng.html` | Prototipe interaktif 1900 x 1100 px (2 halaman berpola 2x3 + Peta spotlight, acuan tata letak & copywriting Power BI). Buka langsung di browser. |
| `Master_Dataset_DAC_Jateng.xlsx` | Sumber data tunggal bersih (6 sheet: `Fact_Panel_Jateng`, `Dim_Klaster_KabKota`, `Dim_Tahun`, `Model_Coefficients`, `Model_Diagnostics`, `Macro_2025_Snapshot`). |
| `Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb` | Notebook reproduksi penuh dari berkas mentah BPS JSON (10 sel ber-`assert`): audit data, Robust MCD, K-Medoids PAM `k = 4`, 6 spesifikasi panel (Stata R2 + LSDV R2), dan ekspor Excel. |
| `PRD_DAC_DataSlayer4.md` | Product Requirements Document terpadu: keputusan metodologi, koordinat Zona Aman Watermark (`1900 x 1100 px`), kamus ikon Power BI Indonesia, panduan drag-and-drop native, dan checklist submisi. |
| `powerbi_backend_pipeline.md` | Referensi relasi tabel Power Query & formula DAX untuk Power BI. |
| `artifacts/raw_bps/` | Data mentah JSON resmi hasil tarikan dari `jateng.bps.go.id`. |
| `artifacts/hasil_analisis_panel_klaster.md` | Ringkasan angka empiris (PAM `k = 4`, 6 spesifikasi panel, efek marjinal moderasi, dan 22 uji diagnostik). |
| `artifacts/DAC_DataSlayer4_Jateng_OkabeIto.json` | File tema warna ramah buta warna Okabe-Ito siap impor di Power BI. |
| `GUIDEBOOK DAC.pdf` | Buku panduan resmi kompetisi. |
| `HANDOFF_AI_AGENT.md` | Panduan handoff lengkap untuk AI agent lain agar langsung sinkron dengan seluruh keputusan tim. |

## Cara Kerja Kolaborasi Tim
1. **Buka Prototipe**: klik dua kali `Prototype_Dashboard_DAC_Jateng.html` di browser (pilih `Pas Layar` atau `1:1 (1900x1100)`).
2. **Sinkronkan Power BI (`Dashboard_DAC_Jateng.pbix`)**: setelah `git pull`, buka `Dashboard_DAC_Jateng.pbix` di Power BI Desktop -> **Transformasi data > Pengaturan sumber data > Ubah sumber** -> arahkan ke path lokal `Master_Dataset_DAC_Jateng.xlsx` -> **Tutup & Terapkan** agar DataModel menarik dataset PAM `k = 4` bersih terbaru (tanpa `X6`).
3. **Bangun Visual Native**: ikuti tabel koordinat Zona Aman Watermark & resep drag-and-drop pada `PRD_DAC_DataSlayer4.md` Bagian 5-7.
4. **Sebelum memakai AI Agent baru**: minta agent tersebut membaca `HANDOFF_AI_AGENT.md` terlebih dahulu supaya tidak membatalkan keputusan statistik/data yang sudah dikunci.
