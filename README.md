# DAC Data Slayer 4.0 - Jawa Tengah Human Capital & Educated Unemployment Dashboard

Repositori kolaborasi tim untuk **Dashboard Analytics Competition (DAC) Data Slayer 4.0** (Sub-Tema 4: *Pendidikan untuk Masa Depan Dunia Kerja*), menganalisis paradoks pengangguran terdidik di **35 Kabupaten/Kota Provinsi Jawa Tengah** (panel 2020-2024 + snapshot makro 2025, sumber resmi `jateng.bps.go.id`).

## Struktur File Penting

| File / Folder | Fungsi |
| :--- | :--- |
| `Prototype_Dashboard_DAC_Jateng.html` | Prototype interaktif 1900 x 1100 px (2 halaman, acuan tata letak & copywriting Power BI). Buka langsung di browser. |
| `Master_Dataset_DAC_Jateng.xlsx` | Sumber data tunggal (6 sheet bersih: `Fact_Panel_Jateng`, `Dim_Klaster_KabKota`, `Dim_Tahun`, `Model_Coefficients`, `Model_Diagnostics`, `Macro_2025_Snapshot`). |
| `Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb` | Dokumentasi reproducible: audit data, K-Means `k = 4`, MCD outlier, dan regresi panel `REM + Time Dummies`. |
| `PRD_DAC_DataSlayer4.md` | Product Requirements Document, katalog data BPS, tata letak 2 halaman, dan checklist anti-diskualifikasi. |
| `Dashboard.pbip` + `Dashboard.Report/` + `Dashboard.SemanticModel/` | Proyek Power BI Desktop (format TMDL ramah Git). |
| `powerbi_backend_pipeline.md` | Referensi relasi tabel & ukuran DAX untuk Power BI. |
| `artifacts/raw_bps/` | Data mentah resmi hasil tarikan dari `jateng.bps.go.id`. |
| `artifacts/hasil_analisis_panel_klaster.md` | Ringkasan angka empiris (klaster, koefisien panel, efek marjinal, dan keterbatasan data). |
| `GUIDEBOOK DAC.pdf` | Buku panduan resmi kompetisi. |
| `HANDOFF_AI_AGENT.md` | Panduan handoff lengkap untuk AI agent lain agar langsung sinkron dengan seluruh keputusan tim. |

## Cara Kerja Kolaborasi Tim
1. **Buka Prototype**: klik dua kali `Prototype_Dashboard_DAC_Jateng.html` di browser (pakai mode `Pas Layar` atau `1:1 (1900x1100)`).
2. **Buka Power BI (`Dashboard.pbip`)**: setelah `git pull`, buka `Dashboard.pbip` di Power BI Desktop lalu arahkan *Data Source Settings* ke path lokal `Master_Dataset_DAC_Jateng.xlsx` di laptop masing-masing sebelum menekan *Refresh*.
3. **Sebelum memakai AI Agent baru**: minta agent tersebut membaca `HANDOFF_AI_AGENT.md` terlebih dahulu supaya tidak membatalkan keputusan statistik/data yang sudah dikunci.
