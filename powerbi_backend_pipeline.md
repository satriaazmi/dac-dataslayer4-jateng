# Pipeline Arsitektur Backend Microsoft Power BI - DAC Data Slayer 4.0 (Sub-Tema 4 Jawa Tengah)

Dokumen ini merinci langkah-langkah teknis (*step-by-step pipeline*) penyiapan *backend* **Microsoft Power BI Desktop** yang menyelaraskan spesifikasi [PRD_DAC_DataSlayer4.md](PRD_DAC_DataSlayer4.md), output ekonometrika pada [Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb), serta struktur riil [Master_Dataset_DAC_Jateng.xlsx](Master_Dataset_DAC_Jateng.xlsx).

> [!IMPORTANT]
> **Pembaruan Sinkronisasi Dataset Bersih (Wajib Saat Refresh `Dashboard_DAC_Jateng.pbix`)**:
> 1. **Skema Kolom Bersih (Tanpa `X6`)**: `Fact_Panel_Jateng` kini memiliki **70 kolom** (tanpa `TK_Industri`, `Unit_Industri`, `Ln_TK_Industri`), `Dim_Klaster_KabKota` memiliki **41 kolom** (PAM `k = 4` bersih dengan Medoid `Kota Surakarta`, `Kab. Semarang`, `Kab. Jepara`, `Kab. Purbalingga`, plus kolom eksplisit `u_i_REM`), `Model_Coefficients` memiliki **61 baris x 17 kolom**, dan `Macro_2025_Snapshot` memiliki **56 kolom** (TPT jenjang 2025 bersih `NaN`). Hapus referensi kolom `TK_Industri` / `Ln_TK_Industri` pada langkah *Changed Type* di Power Query jika muncul peringatan saat *Refresh*.
> 2. **ID Model Utama Baru**: Gunakan `Model_Coefficients[Model_ID] = "REM_Time_Clustered_Utama"` untuk model utama dan `"REM_Time_Interaksi_Moderasi"` untuk kurva moderasi (seluruh 6 model di Excel kini memakai konvensi `R2` Stata `xtreg, fe` + `R2_LSDV_Inclusive`).
> 3. **Simulator 3 Tuas Pendidikan Murni**: Di kanvas Halaman 2, tampilkan hanya 3 slider pendidikan (`Slider_Delta_RLS`, `Slider_Delta_APS`, `Slider_Delta_Vokasi`; nonaktifkan `Slider_Delta_Modern`) dan pakai matriks kovarians eksak `3x3` pada `[RLS, APS_16_18, Rasio_Vokasi_SMK]` (`[[0.28991827, -0.00252985, 0.00000460], [-0.00252985, 0.00088688, -0.00052100], [0.00000460, -0.00052100, 0.00141962]]`) untuk CI 95%.

---

## Tahap 0: Audit Sinkronisasi PRD vs Dataset Aktual (`Master_Dataset_DAC_Jateng.xlsx`)

Sebelum mengimpor data ke Power BI Desktop, terdapat **5 detail teknis** hasil pemeriksaan silang antara PRD dengan workbook [Master_Dataset_DAC_Jateng.xlsx](file:///D:/DATA%20SLAYER/Master_Dataset_DAC_Jateng.xlsx) yang wajib diantisipasi pada *backend* agar tidak memicu *silent calculation bug* di DAX:

| No | Komponen Backend | Spesifikasi di PRD Awal | Struktur Aktual di `Master_Dataset_DAC_Jateng.xlsx` | Solusi Penyesuaian pada Pipeline Power BI |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Jumlah & Struktur Sheet** | Tertulis 3 sheet (`Fact_Panel_Jateng`, `Dim_Klaster_KabKota`, `Model_Coefficients`). | Tersedia **6 sheet** (ditambah `Dim_Tahun` $\displaystyle 5 \times 3$, `Model_Diagnostics` $\displaystyle 22 \times 6$, dan `Macro_2025_Snapshot` $\displaystyle 35 \times 60$). | Impor keenam sheet langsung saat Get Data. Tabel `Dim_Tahun` sudah tersedia sebagai sheet Excel terstruktur (tidak perlu membuat Blank Query manual), `Model_Diagnostics` untuk *callout box* uji spesifikasi di Halaman 2, dan `Macro_2025_Snapshot` untuk konteks indikator rilis 2025 (`APS_19_23_2025`, `TPT_Umum`, `UMK_Rp`). |
| **2** | **Multi-Model di `Model_Coefficients`** | Contoh DAX hanya memfilter `Nama_Variabel`. | Sheet `Model_Coefficients` berisi **55 baris dari 6 model berbeda** (`REM_DriscollKraay_Utama`, `TWFE_DriscollKraay_Utama`, `FEM1_DriscollKraay_Utama`, `CEM_Clustered`, `REM_Interaksi_Moderasi`, `TWFE_TPT_Umum`). | Setiap *measure* DAX yang memanggil koefisien **wajib** menyertakan filter `Model_Coefficients[Model_ID] = "..."` agar nilai $\displaystyle \hat{\beta}_k$ antar-model tidak tercampur saat diagregasi dengan `MAX()` atau `AVERAGE()`. |
| **3** | **Penamaan Variabel Eksak** | Tertulis singkat seperti `"Share_Modern"`, `"Wage_to_UMK"`, `"Rasio_Vokasi"`. | String eksak di kolom `Nama_Variabel` adalah: `"RLS"`, `"APS_16_18"`, `"Rasio_Vokasi_SMK"`, `"STR_SMK"`, `"Share_Modern_Sector"`, `"Ln_TK_Industri"`, `"Wage_to_UMK_Pct"`, `"Ln_PDRB_PerKapita"`, dan `"Interaksi_Vokasi_Modern_Raw"`. | Seluruh teks filter di rumus DAX menggunakan string eksak sesuai kolom `Nama_Variabel` pada workbook. |
| **4** | **Scaling Suku Interaksi ($\displaystyle \div 100$)** | Suku interaksi ditulis $\displaystyle \hat{\gamma} (\text{Vokasi} \times \text{Modern})$ tanpa faktor pembagi. | Di Python Notebook, `Interaksi_Vokasi_Modern_Raw` dihitung sebagai $\displaystyle \frac{\text{Rasio\_Vokasi\_SMK} \times \text{Share\_Modern\_Sector}}{100}$ sehingga menghasilkan $\displaystyle \hat{\gamma} = 0{,}356021$ ($\displaystyle \text{SD} = 8{,}5208$). | Pada rumus DAX simulator interaksi, perkalian perubahan vokasi dan pangsa sektor modern **wajib dibagi `100`** agar skalanya identik dengan estimasi model di Python. |
| **5** | **Efek Spesifik Daerah ($\displaystyle \hat{u}_i$ vs $\displaystyle \hat{\alpha}_i$)** | PRD menyebut `Random_Effect_BLUP` di `Dim_Klaster_KabKota`. | Di `Dim_Klaster_KabKota` tersedia kolom `Alpha_Fixed_Effect_1Way`, sedangkan di `Fact_Panel_Jateng` tersedia `Fitted_REM` dan `Resid_REM`. | Tambahkan *measure* atau kolom terhitung `Random_Effect_BLUP` dari rata-rata selisih $\displaystyle (\text{Y1\_TPT\_Terdidik} - \text{Fitted\_REM})$ per kabupaten/kota sehingga baik $\displaystyle \hat{\alpha}_{i,\text{FEM}}$ maupun $\displaystyle \hat{u}_{i,\text{REM}}$ siap dipakai. |

---

## Tahap 1: Pipeline ETL di Power Query (M Language)

### 1.1 Pengaturan Global Power BI Desktop (Wajib Sebelum Impor)
1. Buka **Microsoft Power BI Desktop** $\rightarrow$ klik **File** $\rightarrow$ **Options and settings** $\rightarrow$ **Options**.
2. Pada bagian **Current File > Data Load**:
   - **Matikan (*Uncheck*)** opsi *Auto date/time for new files* (mencegah pembengkakan ukuran file `.pbix` oleh tabel kalender tersembunyi).
   - **Matikan (*Uncheck*)** opsi *Autodetect new relationships after data is loaded* (agar relasi tidak salah tersambung otomatis antar-kolom bernama sama seperti `SI_Supply` di tabel fakta dan dimensi).
3. Pada bagian **Current File > Regional Settings**: pastikan pemisah desimal tidak merusak pembacaan angka floating point dari Excel.

### 1.2 Aturan Transformasi per Tabel di Power Query Editor
Klik **Get Data > Excel Workbook** $\rightarrow$ pilih file `Master_Dataset_DAC_Jateng.xlsx` $\rightarrow$ centang keenam sheet (`Fact_Panel_Jateng`, `Dim_Klaster_KabKota`, `Dim_Tahun`, `Model_Coefficients`, `Model_Diagnostics`, `Macro_2025_Snapshot`) $\rightarrow$ klik **Transform Data**.

```mermaid
flowchart TD
    XL["Master_Dataset_DAC_Jateng.xlsx<br>(6 Sheets)"] --> PQ["Power Query Editor (ETL)"]
    PQ --> T1["1. Fact_Panel_Jateng<br>(175 Baris x 77 Kolom)<br>PK: Kode_BPS + Tahun"]
    PQ --> T2["2. Dim_Klaster_KabKota<br>(35 Baris x 46 Kolom)<br>PK: Kode_BPS + Sort Columns"]
    PQ --> T3["3. Dim_Tahun<br>(5 Baris: 2020-2024)<br>PK: Tahun (Whole Number)"]
    PQ --> T4["4. Model_Coefficients<br>(55 Baris x 20 Kolom)<br>Disconnected Metadata Table"]
    PQ --> T5["5. Model_Diagnostics<br>(22 Baris x 6 Kolom)<br>Disconnected Metadata Table"]
    PQ --> T6["6. Macro_2025_Snapshot<br>(35 Baris x 60 Kolom)<br>FK: Kode_BPS (1-to-1)"]
```

#### A. Tabel 1: `Fact_Panel_Jateng` (175 Baris Panel Utama 2020-2024)
- Pastikan kolom `Kode_BPS` bertipe **Text** (`"3301"` s.d. `"3376"`), **bukan** Whole Number. Ini syarat mutlak agar *join* ke GeoJSON/TopoJSON peta Jawa Tengah tidak gagal.
- Pastikan kolom `Tahun` bertipe **Whole Number** (`2020` s.d. `2024`).
- Hapus atau sembunyikan (*Hide in Report View*) kolom atribut yang duplikat dengan tabel dimensi (`Nama_KabKota`, `Tipe_Wilayah`, `Eks_Karesidenan`, `Klaster_ID`, `Kuadran_Supply_Demand`) pada `Fact_Panel_Jateng` agar semua *slicer* dan legenda visual selalu mengambil dimensi dari `Dim_Klaster_KabKota`.

#### B. Tabel 2: `Dim_Klaster_KabKota` (35 Baris Profil & Tipologi Daerah)
Tambahkan **3 kolom bantu (*Custom Columns*)** di Power Query agar urutan legenda klaster dan kuadran di Power BI tidak teracak secara alfabetis:
1. **`Klaster_Sort`** (Whole Number):
   - `"Klaster 1"` $\rightarrow$ `1`
   - `"Klaster 2"` $\rightarrow$ `2`
   - `"Klaster 3"` $\rightarrow$ `3`
   - `"Klaster 4"` $\rightarrow$ `4`
2. **`Kuadran_Sort`** (Whole Number):
   - Awalan `"Kuadran I:"` $\rightarrow$ `1`
   - Awalan `"Kuadran II:"` $\rightarrow$ `2`
   - Awalan `"Kuadran III:"` $\rightarrow$ `3`
   - Awalan `"Kuadran IV:"` $\rightarrow$ `4`
3. **`Label_Klaster_Singkat`** (Text - untuk menghemat ruang di legenda peta 900 $\times$ 520 px):
   - `"Klaster 1"` $\rightarrow$ `"K1: Aglomerasi Perkotaan & Jasa Modern"`
   - `"Klaster 2"` $\rightarrow$ `"K2: Koridor Manufaktur & Penyangga"`
   - `"Klaster 3"` $\rightarrow$ `"K3: Sentra Vokasi Semi-Agraris"`
   - `"Klaster 4"` $\rightarrow$ `"K4: Zona Kritis Mismatch Terdidik"`

Berikut kode **Power Query M** yang dapat ditempelkan pada *Advanced Editor* untuk penambahan kolom bantu di `Dim_Klaster_KabKota`:

```powerquery
// Tambahkan langkah ini di akhir query Dim_Klaster_KabKota
#"Added Klaster Sort" = Table.AddColumn(#"Changed Type", "Klaster_Sort", each 
    if [Klaster_ID] = "Klaster 1" then 1 
    else if [Klaster_ID] = "Klaster 2" then 2 
    else if [Klaster_ID] = "Klaster 3" then 3 
    else 4, Int64.Type),
#"Added Kuadran Sort" = Table.AddColumn(#"Added Klaster Sort", "Kuadran_Sort", each 
    if Text.StartsWith([Kuadran_Supply_Demand], "Kuadran I:") then 1 
    else if Text.StartsWith([Kuadran_Supply_Demand], "Kuadran II:") then 2 
    else if Text.StartsWith([Kuadran_Supply_Demand], "Kuadran III:") then 3 
    else 4, Int64.Type),
#"Added Short Cluster Label" = Table.AddColumn(#"Added Kuadran Sort", "Label_Klaster_Singkat", each 
    if [Klaster_ID] = "Klaster 1" then "K1: Aglomerasi Perkotaan & Jasa Modern"
    else if [Klaster_ID] = "Klaster 2" then "K2: Koridor Manufaktur & Penyangga"
    else if [Klaster_ID] = "Klaster 3" then "K3: Sentra Vokasi Semi-Agraris"
    else "K4: Zona Kritis Mismatch Terdidik", type text)
```

#### C. Tabel 3: `Dim_Tahun` (Tabel Dimensi Waktu Mandiri)
Tabel `Dim_Tahun` sekarang sudah otomatis di-export langsung dari notebook Python ke dalam sheet ke-3 di `Master_Dataset_DAC_Jateng.xlsx` (5 baris $\times$ 3 kolom). Jadi saat **Get Data**, kamu cukup mencentang sheet `Dim_Tahun` bersama tabel lainnya.

Di Power Query Editor, cukup verifikasi tipe datanya:
1. Kolom `Tahun` bertipe **Whole Number** (`Int64.Type`).
2. Kolom `Tahun_Teks` bertipe **Text** (`text`).
3. Kolom `Fase_Ekonomi` bertipe **Text** (`text`).

Isi data tabel `Dim_Tahun` di Excel:

| Tahun | Tahun_Teks | Fase_Ekonomi |
| :---: | :---: | :--- |
| 2020 | 2020 | Awal Pandemi COVID-19 |
| 2021 | 2021 | Pemulihan Awal |
| 2022 | 2022 | Ekspansi Pasca-Pandemi |
| 2023 | 2023 | Konsolidasi Industri |
| 2024 | 2024 | Evaluasi Terbaru Panel |

#### D. Tabel 4: `Model_Coefficients` (Penambahan Flag Non-Konstanta & Urutan Variabel)
Pada visual *Diverging Bar Chart* di Halaman 2, konstanta intersep (`Nama_Variabel = "const"`) memiliki rentang nilai yang jauh lebih lebar (hingga $\displaystyle 47{,}39$ pada TWFE) dan tidak memiliki interpretasi elastisitas kebijakan. Tambahkan 2 kolom di Power Query pada tabel `Model_Coefficients`:
1. **`Is_Predictor`** (Boolean): `if [Nama_Variabel] = "const" then false else true` (gunakan sebagai *Visual-level filter* `Is_Predictor = True` pada grafik batang koefisien).
2. **`Urutan_Variabel`** (Whole Number):
   - `"RLS"` $\rightarrow$ `1`
   - `"APS_16_18"` $\rightarrow$ `2`
   - `"Rasio_Vokasi_SMK"` $\rightarrow$ `3`
   - `"STR_SMK"` $\rightarrow$ `4`
   - `"Share_Modern_Sector"` $\rightarrow$ `5`
   - `"Ln_TK_Industri"` $\rightarrow$ `6`
   - `"Wage_to_UMK_Pct"` $\rightarrow$ `7`
   - `"Ln_PDRB_PerKapita"` $\rightarrow$ `8`
   - `"Interaksi_Vokasi_Modern_Raw"` $\rightarrow$ `9`
   - `"const"` $\rightarrow$ `99`

#### E. Tabel 5 & 6: `Model_Diagnostics` dan `Macro_2025_Snapshot`
- Pada `Model_Diagnostics`, pastikan kolom `Statistik_Uji` dan `P_Value` bertipe **Decimal Number** (`null` untuk baris VIF dan Durbin-Watson dibiarkan `null`, jangan diubah menjadi `0` agar tidak salah dibaca sebagai $\displaystyle p = 0{,}000$).
- Pada `Macro_2025_Snapshot`, pastikan `Kode_BPS` bertipe **Text** (`"3301"` s.d. `"3376"`).

---

## Tahap 2: Arsitektur Data Model & Relasi (*Star Schema* di *Model View*)

Setelah klik **Close & Apply** di Power Query, masuk ke **Model View** di Power BI Desktop dan bangun struktur relasi berikut:

```mermaid
erDiagram
    Dim_Klaster_KabKota ||--o{ Fact_Panel_Jateng : "Kode_BPS (1 to *, Single)"
    Dim_Tahun ||--o{ Fact_Panel_Jateng : "Tahun (1 to *, Single)"
    Dim_Klaster_KabKota ||--|| Macro_2025_Snapshot : "Kode_BPS (1 to 1, Single)"
    
    Dim_Klaster_KabKota {
        text Kode_BPS PK
        text Nama_KabKota
        text Tipe_Wilayah
        text Eks_Karesidenan
        text Klaster_ID
        int Klaster_Sort
        text Nama_Profil_Klaster
        text Nama_Medoid_Rujukan
        text Is_Medoid
        text Kuadran_Supply_Demand
        int Kuadran_Sort
        decimal Mahalanobis_MCD_D2
        boolean Outlier_Robust_MCD
        text Rekomendasi_Disdik
        text Rekomendasi_Disnaker
    }
    Fact_Panel_Jateng {
        text Kode_BPS FK
        int Tahun FK
        decimal Y1_TPT_Terdidik
        decimal TPT_Menengah
        decimal TPT_Tinggi
        decimal TPT_Dasar
        decimal TPT_Umum
        decimal RLS
        decimal HLS
        decimal APS_16_18
        decimal Rasio_Vokasi_SMK
        decimal STR_SMK
        decimal Share_Modern_Sector
        decimal Ln_TK_Industri
        decimal Wage_to_UMK_Pct
        decimal Ln_PDRB_PerKapita
        decimal SI_Supply
        decimal SI_Demand
        decimal Fitted_REM
        decimal Resid_REM
    }
    Dim_Tahun {
        int Tahun PK
        text Tahun_Teks
        text Fase_Ekonomi
    }
    Macro_2025_Snapshot {
        text Kode_BPS FK
        decimal TPT_Umum
        decimal TPAK
        decimal RLS
        decimal HLS
        decimal APS_16_18
        decimal APS_19_23_2025
        decimal Rasio_Vokasi_SMK
        decimal Wage_to_UMK_Pct
    }
```

### Aturan Konfigurasi Relasi & Properti Kolom:
1. **3 Relasi Aktif**:
   - `Dim_Klaster_KabKota[Kode_BPS]` (**1**) $\longrightarrow$ `Fact_Panel_Jateng[Kode_BPS]` (**\***), *Cross-filter direction*: **Single**.
   - `Dim_Tahun[Tahun]` (**1**) $\longrightarrow$ `Fact_Panel_Jateng[Tahun]` (**\***), *Cross-filter direction*: **Single**.
   - `Dim_Klaster_KabKota[Kode_BPS]` (**1**) $\longrightarrow$ `Macro_2025_Snapshot[Kode_BPS]` (**1**), *Cross-filter direction*: **Single** (`Dim_Klaster_KabKota` memfilter `Macro_2025_Snapshot`).
2. **2 Tabel Metadata Tanpa Relasi (*Disconnected Tables*)**:
   - Biarkan `Model_Coefficients` dan `Model_Diagnostics` **tidak memiliki garis relasi** ke tabel mana pun. Kedua tabel ini diakses murni melalui fungsi DAX `CALCULATE()` dan filter `Model_ID`.
3. **Pengaturan *Sort By Column* (Wajib di *Data View* / *Table View*)**:
   - Klik kolom `Dim_Klaster_KabKota[Klaster_ID]` $\rightarrow$ pilih menu **Sort by column** $\rightarrow$ pilih `Klaster_Sort`.
   - Klik kolom `Dim_Klaster_KabKota[Label_Klaster_Singkat]` $\rightarrow$ **Sort by column** $\rightarrow$ `Klaster_Sort`.
   - Klik kolom `Dim_Klaster_KabKota[Kuadran_Supply_Demand]` $\rightarrow$ **Sort by column** $\rightarrow$ `Kuadran_Sort`.
   - Klik kolom `Model_Coefficients[Label_Tampilan]` $\rightarrow$ **Sort by column** $\rightarrow$ `Urutan_Variabel`.
4. **Pengaturan *Default Summarization***:
   - Ubah *Summarization* pada kolom `Fact_Panel_Jateng[Tahun]` dan `Dim_Tahun[Tahun]` menjadi **Don't summarize** (agar tidak dijumlahkan menjadi `10110`).

---

## Tahap 3: Konstruksi Tabel Parameter Interaktif (*What-If Parameters* & *Model Selector*)

Di Halaman 2, juri membutuhkan kontrol interaktif untuk: (a) memilih spesifikasi model panel, (b) memilih metrik pada grafik *Benchmarking* terhadap Medoid, dan (c) menggeser *slider* simulasi kebijakan dalam satuan yang bebas dari *unit scaling bug*.

### 3.1 Tabel Pemilih Model Regresi (`Param_Model_Selector`)
Klik **Modeling > New Table**, lalu masukkan kode DAX berikut:

```dax
Param_Model_Selector = 
DATATABLE(
    "Model_ID", STRING,
    "Nama_Model_UI", STRING,
    "Deskripsi_Singkat", STRING,
    "Urutan", INTEGER,
    {
        {"REM_DriscollKraay_Utama", "1. REM - GLS (Driscoll-Kraay SE) [Model Utama]", "Menangkap variasi struktural antar-kab/kota (R² Between = 53,51%) & tahan autokorelasi/ketergantungan spasial.", 1},
        {"REM_Interaksi_Moderasi", "2. REM Moderasi (Vokasi × Sektor Modern)", "Menguji efek interaksi non-linier antara proporsi siswa SMK dan kapasitas serapan sektor modern (p = 0,0224).", 2},
        {"TWFE_DriscollKraay_Utama", "3. Two-Way Fixed Effects (TWFE - Individu & Waktu)", "Mengontrol guncangan makro tahunan (COVID-19); menyembuhkan korelasi lintas wilayah Pesaran CD (p = 0,2016).", 3},
        {"FEM1_DriscollKraay_Utama", "4. One-Way Fixed Effects (FEM Individu)", "Mengisolasi variasi murni di dalam kabupaten/kota (Within Estimator).", 4},
        {"CEM_Clustered", "5. Common Effects / Pooled OLS (Baseline)", "Model baseline tanpa efek spesifik daerah (ditolak oleh Uji Chow & Breusch-Pagan LM).", 5}
    }
)
```
> [!TIP]
> Buat relasi **1-ke-banyak** dari `Param_Model_Selector[Model_ID]` menuju `Model_Coefficients[Model_ID]`. Dengan begitu, saat juri mengklik tombol *slicer* `Nama_Model_UI` di Halaman 2, grafik batang koefisien dan *error bars* CI 95% langsung berubah otomatis!

### 3.2 Tabel Parameter *What-If Simulator* (4 Slider Intervensi Kebijakan)
Gunakan menu **Modeling > New Parameter > Numeric Range** (atau buat dengan **New Table** menggunakan kode di bawah ini) untuk membuat 4 *slider* kebijakan:

```dax
// Slider 1: Simulasi Perubahan Rata-rata Lama Sekolah (Delta RLS dalam Tahun: -0.5 s.d. +2.0 Tahun)
Slider_Delta_RLS = GENERATESERIES(-0.5, 2.0, 0.1)

// Slider 2: Simulasi Perubahan Angka Partisipasi Sekolah 16-18 Thn (Delta APS dalam Poin Persentase: -5 s.d. +15 pp)
Slider_Delta_APS = GENERATESERIES(-5.0, 15.0, 0.5)

// Slider 3: Simulasi Perubahan Rasio Orientasi Vokasi SMK (Delta Vokasi dalam Poin Persentase: -15 s.d. +15 pp)
Slider_Delta_Vokasi = GENERATESERIES(-15.0, 15.0, 1.0)

// Slider 4: Simulasi Perubahan Pangsa Sektor Modern Industri-Jasa (Delta Sektor Modern dalam Poin Persentase: -10 s.d. +20 pp)
Slider_Delta_Modern = GENERATESERIES(-10.0, 20.0, 1.0)
```

Tambahkan *measure* pembaca nilai slider (dengan nilai *default* `0` saat tidak digeser):

```dax
Val_Delta_RLS = SELECTEDVALUE(Slider_Delta_RLS[Value], 0)
Val_Delta_APS = SELECTEDVALUE(Slider_Delta_APS[Value], 0)
Val_Delta_Vokasi = SELECTEDVALUE(Slider_Delta_Vokasi[Value], 0)
Val_Delta_Modern = SELECTEDVALUE(Slider_Delta_Modern[Value], 0)
```

---

## Tahap 4: Arsitektur Folder Measure (`_Measures_DAC`) & Katalog Lengkap Rumus DAX

Buat satu tabel kosong bernama `_Measures_DAC` (melalui **Enter Data** $\rightarrow$ isi 1 kolom dummy $\rightarrow$ *Load* $\rightarrow$ sembunyikan kolom dummy setelah *measure* pertama dibuat) untuk menyimpan seluruh rumus DAX secara terpusat.

### 4.1 Modul A - Measures Halaman 1 (4 Kartu KPI Utama & Tren Makro)

Rumus matematis agregasi indikator utama dan selisih *Year-over-Year* ($\displaystyle \Delta \text{YoY}$) dalam poin persentase (`pp`) didefinisikan sebagai:

$$
\begin{aligned}
\overline{Y}_{t} &= \frac{1}{N_{\mathcal{S}}} \sum_{i \in \mathcal{S}} Y_{it} \\
\Delta \overline{Y}_{t,\text{YoY}} &= \overline{Y}_{t} - \overline{Y}_{t-1}
\end{aligned}
$$

Berikut implementasi DAX untuk keempat kartu KPI di Halaman 1:

```dax
// =========================================================================
// KPI 1: TPT TERDIDIK, TPT UMUM, GAP PENDIDIKAN, & YOY
// =========================================================================
KPI1_TPT_Terdidik_Avg = 
AVERAGE(Fact_Panel_Jateng[Y1_TPT_Terdidik])

KPI1_TPT_Umum_Avg = 
AVERAGE(Fact_Panel_Jateng[TPT_Umum])

KPI1_TPT_Dasar_Avg = 
AVERAGE(Fact_Panel_Jateng[TPT_Dasar])

KPI1_TPT_Menengah_Avg = 
AVERAGE(Fact_Panel_Jateng[TPT_Menengah])

KPI1_TPT_Tinggi_Avg = 
AVERAGE(Fact_Panel_Jateng[TPT_Tinggi])

KPI1_Gap_Terdidik_vs_Umum_pp = 
[KPI1_TPT_Terdidik_Avg] - [KPI1_TPT_Umum_Avg]

KPI1_Gap_Terdidik_vs_Dasar_pp = 
[KPI1_TPT_Terdidik_Avg] - [KPI1_TPT_Dasar_Avg]

KPI1_TPT_Terdidik_YoY_pp = 
VAR MaxTahun = MAX(Dim_Tahun[Tahun])
VAR ValNow = CALCULATE([KPI1_TPT_Terdidik_Avg], Dim_Tahun[Tahun] = MaxTahun)
VAR ValPrev = CALCULATE([KPI1_TPT_Terdidik_Avg], Dim_Tahun[Tahun] = MaxTahun - 1)
RETURN
    IF(NOT ISBLANK(ValPrev), ValNow - ValPrev, BLANK())

KPI1_Subtitle_Dynamic = 
VAR GapUmum = [KPI1_Gap_Terdidik_vs_Umum_pp]
VAR SignStr = IF(GapUmum >= 0, "+", "")
RETURN
    "vs TPT Umum: " & FORMAT([KPI1_TPT_Umum_Avg], "0.00") & "% (" & SignStr & FORMAT(GapUmum, "0.00") & " pp)"

// =========================================================================
// KPI 2: RASIO ORIENTASI VOKASI SMK (TERKOREKSI MA) & BIAS MA
// =========================================================================
KPI2_Rasio_Vokasi_SMK_Avg = 
AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK])

KPI2_Rasio_Vokasi_Tanpa_MA_Avg = 
AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_Tanpa_MA])

KPI2_Pangsa_Murid_MA_Avg = 
AVERAGE(Fact_Panel_Jateng[Pangsa_Murid_MA])

KPI2_Koreksi_Bias_MA_pp = 
[KPI2_Rasio_Vokasi_SMK_Avg] - [KPI2_Rasio_Vokasi_Tanpa_MA_Avg]

KPI2_Subtitle_Dynamic = 
"Pangsa MA: " & FORMAT([KPI2_Pangsa_Murid_MA_Avg], "0.0") & "% | TPT Menengah: " & FORMAT([KPI1_TPT_Menengah_Avg], "0.00") & "%"

// =========================================================================
// KPI 3: RASIO UPAH FORMAL TERHADAP UMK & KEPATUHAN DAERAH
// =========================================================================
KPI3_Wage_to_UMK_Avg = 
AVERAGE(Fact_Panel_Jateng[Wage_to_UMK_Pct])

KPI3_Count_Kab_Below_UMK = 
COUNTROWS(
    FILTER(
        VALUES(Dim_Klaster_KabKota[Kode_BPS]),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[Wage_to_UMK_Pct])) < 100
    )
)

KPI3_Total_Kab_Selected = 
DISTINCTCOUNT(Fact_Panel_Jateng[Kode_BPS])

KPI3_Subtitle_Dynamic = 
"Upah < UMK: " & [KPI3_Count_Kab_Below_UMK] & " dari " & [KPI3_Total_Kab_Selected] & " Kab/Kota"

// =========================================================================
// KPI 4: CAPAIAN RLS, HLS, & PROGRES TARGET RPJMD (8,50 TAHUN)
// =========================================================================
KPI4_RLS_Avg = 
AVERAGE(Fact_Panel_Jateng[RLS])

KPI4_HLS_Avg = 
AVERAGE(Fact_Panel_Jateng[HLS])

KPI4_APS_16_18_Avg = 
AVERAGE(Fact_Panel_Jateng[APS_16_18])

KPI4_APS_19_23_2025_Avg = 
AVERAGE(Macro_2025_Snapshot[APS_19_23_2025])

KPI4_RLS_Target_RPJMD = 8.50

KPI4_RLS_Progres_RPJMD_Pct = 
DIVIDE([KPI4_RLS_Avg], [KPI4_RLS_Target_RPJMD], 0) * 100

KPI4_Subtitle_Dynamic = 
"HLS: " & FORMAT([KPI4_HLS_Avg], "0.00") & " Thn | Progres RPJMD: " & FORMAT([KPI4_RLS_Progres_RPJMD_Pct], "0.0") & "%"
```

### 4.2 Modul B - Measures Halaman 1 (Kuadran Supply-Demand, Outlier MCD, & Narasi Otomatis)

Agar garis pembagi *Quadrant Scatter Plot* (Sumbu X: `SI_Supply`, Sumbu Y: `SI_Demand`) tetap stabil mengacu pada titik tengah Provinsi Jawa Tengah meskipun juri memfilter Eks-Karesidenan tertentu, gunakan fungsi `ALL(Dim_Klaster_KabKota)`:

```dax
// Nilai Sumbu X dan Y per Kabupaten/Kota (Mengikuti Filter Tahun)
Quad_SI_Supply_Val = AVERAGE(Fact_Panel_Jateng[SI_Supply])
Quad_SI_Demand_Val = AVERAGE(Fact_Panel_Jateng[SI_Demand])

// Garis Pembagi Konstan Provinsi Jawa Tengah (Median 35 Kab/Kota = 39,14 dan 31,78)
Quad_Const_Median_Supply_Jateng = 
CALCULATE(
    MEDIAN(Dim_Klaster_KabKota[SI_Supply]),
    ALL(Dim_Klaster_KabKota)
)

Quad_Const_Median_Demand_Jateng = 
CALCULATE(
    MEDIAN(Dim_Klaster_KabKota[SI_Demand]),
    ALL(Dim_Klaster_KabKota)
)

// Garis Pembagi Alternatif Berbasis Rata-rata Pooled (Mean = 42,85 dan 35,06)
Quad_Const_Mean_Supply_Jateng = 
CALCULATE(
    AVERAGE(Fact_Panel_Jateng[SI_Supply]),
    ALL(Dim_Klaster_KabKota)
)

Quad_Const_Mean_Demand_Jateng = 
CALCULATE(
    AVERAGE(Fact_Panel_Jateng[SI_Demand]),
    ALL(Dim_Klaster_KabKota)
)

// Measure Warna Semantik Klaster (Palet Okabe-Ito Colorblind-Safe)
Color_Klaster_Hex = 
VAR Klaster = SELECTEDVALUE(Dim_Klaster_KabKota[Klaster_ID])
RETURN
    SWITCH(
        Klaster,
        "Klaster 1", "#0072B2", // Biru Tua (Aglomerasi Perkotaan & Jasa Modern)
        "Klaster 2", "#009E73", // Hijau Bluish (Koridor Manufaktur Seimbang)
        "Klaster 3", "#E69F00", // Oranye Amber (Sentra Vokasi Semi-Agraris)
        "Klaster 4", "#D55E00", // Merah Vermilion (Zona Kritis Mismatch Terdidik)
        "#64748B"
    )

// Narasi Dinamis Halaman 1 (Kotak Kanan Bawah 720 x 315 px)
Narrative_Page1_Insight = 
VAR SelectedCount = DISTINCTCOUNT(Dim_Klaster_KabKota[Kode_BPS])
VAR SingleKab = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_KabKota])
VAR SingleKlaster = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Profil_Klaster])
VAR SingleKuadran = SELECTEDVALUE(Dim_Klaster_KabKota[Kuadran_Supply_Demand])
VAR SingleMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
VAR IsOutlierMCD = SELECTEDVALUE(Dim_Klaster_KabKota[Outlier_Robust_MCD])
VAR D2_MCD = SELECTEDVALUE(Dim_Klaster_KabKota[Mahalanobis_MCD_D2])
RETURN
    IF(
        SelectedCount = 1,
        "PROFIL DAERAH (" & UPPER(SingleKab) & "): Tergabung dalam " & SingleKlaster & 
        " dengan titik acuan (Medoid) " & SingleMedoid & ". Posisi struktural berada pada " & SingleKuadran & 
        ". Rata-rata TPT Terdidik tercatat " & FORMAT([KPI1_TPT_Terdidik_Avg], "0.00") & "% (selisih " & 
        FORMAT([KPI1_Gap_Terdidik_vs_Dasar_pp], "+0.00;-0.00") & " pp terhadap TPT Pendidikan Dasar) dengan Rasio Vokasi SMK " & 
        FORMAT([KPI2_Rasio_Vokasi_SMK_Avg], "0.00") & "%. " & 
        IF(IsOutlierMCD = TRUE(), "[Catatan Diagnostik: Terdeteksi sebagai Pencilan Multivariat Robust MCD dengan D² = " & FORMAT(D2_MCD, "0.00") & " > χ²₀.₉₇₅ = 11,14].", "[Catatan Diagnostik: Berada dalam sebaran normal multivariat Robust MCD dengan D² = " & FORMAT(D2_MCD, "0.00") & "]."),
        "TEMUAN MAKRO (" & SelectedCount & " KAB/KOTA TERPILIH): Tingkat Pengangguran Terdidik rata-rata mencapai " & 
        FORMAT([KPI1_TPT_Terdidik_Avg], "0.00") & "%, melampaui TPT Umum (" & FORMAT([KPI1_TPT_Umum_Avg], "0.00") & 
        "%) dan TPT Pendidikan Dasar (" & FORMAT([KPI1_TPT_Dasar_Avg], "0.00") & "%). Meskipun Rasio Orientasi Vokasi SMK mencapai " & 
        FORMAT([KPI2_Rasio_Vokasi_SMK_Avg], "0.00") & "% (setelah dikoreksi pangsa siswa MA sebesar " & FORMAT([KPI2_Pangsa_Murid_MA_Avg], "0.0") & 
        "%), sebanyak " & [KPI3_Count_Kab_Below_UMK] & " daerah masih memiliki rata-rata upah formal di bawah UMK. Deteksi Robust MCD mengidentifikasi 4 kabupaten pencilan struktural (Cilacap, Brebes, Demak, Tegal) yang memvalidasi pemilihan algoritma K-Medoids (PAM)."
    )
```

---

### 4.3 Modul C - Measures Halaman 2 (Koefisien Panel, Efek Marjinal Vokasi, & Callout Diagnostik)

Pada model dengan interaksi moderasi (`REM_Interaksi_Moderasi`), persamaan struktural dalam Python Notebook adalah:

$$
\begin{aligned}
\text{Y1\_TPT\_Terdidik}_{it} &= \hat{\beta}_0 + \hat{\beta}_1 \text{RLS}_{it} + \hat{\beta}_2 \text{APS\_16\_18}_{it} + \hat{\beta}_3 \text{Rasio\_Vokasi\_SMK}_{it} \\
&\quad + \hat{\beta}_4 \text{STR\_SMK}_{it} + \hat{\beta}_5 \text{Share\_Modern\_Sector}_{it} + \hat{\beta}_6 \ln(\text{TK\_Industri}_{it}) \\
&\quad + \hat{\beta}_7 \text{Wage\_to\_UMK\_Pct}_{it} + \hat{\beta}_8 \ln(\text{PDRB\_PerKapita}_{it}) \\
&\quad + \hat{\gamma} \left( \frac{\text{Rasio\_Vokasi\_SMK}_{it} \times \text{Share\_Modern\_Sector}_{it}}{100} \right) + u_i + \varepsilon_{it}
\end{aligned}
$$

Dengan demikian, turunan parsial atau **Efek Marjinal Orientasi Vokasi SMK** terhadap Tingkat Pengangguran Terdidik pada tingkat pangsa sektor modern sebesar $\displaystyle M$ adalah:

$$
\begin{aligned}
\frac{\partial \widehat{\text{TPT\_Terdidik}}}{\partial \text{Rasio\_Vokasi\_SMK}} \Bigg|_{M} &= \hat{\beta}_{\text{Vokasi}} + \frac{\hat{\gamma}}{100} \cdot M \\
&= -0{,}198670 + 0{,}00356021 \cdot M
\end{aligned}
$$

Berikut implementasi DAX untuk grafik *Diverging Bar Chart* koefisien beserta *Error Bars* CI 95% dan kartu Efek Marjinal di Halaman 2:

```dax
// =========================================================================
// VISUAL KOEFISIEN REGRESI PANEL & ERROR BARS CI 95%
// =========================================================================
Reg_Beta_Selected = 
AVERAGE(Model_Coefficients[Beta_Koefisien])

Reg_Beta_Standardized_Selected = 
AVERAGE(Model_Coefficients[Beta_Standardized])

Reg_SE_Robust_Selected = 
AVERAGE(Model_Coefficients[Std_Error_Robust])

Reg_CI95_Lower_Selected = 
AVERAGE(Model_Coefficients[CI95_Lower])

Reg_CI95_Upper_Selected = 
AVERAGE(Model_Coefficients[CI95_Upper])

Reg_P_Value_Selected = 
AVERAGE(Model_Coefficients[P_Value_Robust])

Reg_Sig_Badge = 
SELECTEDVALUE(Model_Coefficients[Kategori_Signifikansi], "-")

// =========================================================================
// EFEK MARJINAL VOKASI PADA PERSENTIL SEKTOR MODERN (P25, P50, P75, & LOKAL)
// =========================================================================
ME_Beta_Vokasi_Mod = 
CALCULATE(
    MAX(Model_Coefficients[Beta_Koefisien]),
    Model_Coefficients[Model_ID] = "REM_Interaksi_Moderasi",
    Model_Coefficients[Nama_Variabel] = "Rasio_Vokasi_SMK",
    ALL(Param_Model_Selector)
)

ME_Gamma_Interaksi_Mod = 
CALCULATE(
    MAX(Model_Coefficients[Beta_Koefisien]),
    Model_Coefficients[Model_ID] = "REM_Interaksi_Moderasi",
    Model_Coefficients[Nama_Variabel] = "Interaksi_Vokasi_Modern_Raw",
    ALL(Param_Model_Selector)
)

// Efek Marjinal pada P25 Sektor Modern (67,66%), P50 (76,32%), P75 (86,28%), dan Daerah Terpilih
ME_Vokasi_at_P25_Modern = [ME_Beta_Vokasi_Mod] + ([ME_Gamma_Interaksi_Mod] / 100.0) * 67.6597
ME_Vokasi_at_P50_Modern = [ME_Beta_Vokasi_Mod] + ([ME_Gamma_Interaksi_Mod] / 100.0) * 76.3208
ME_Vokasi_at_P75_Modern = [ME_Beta_Vokasi_Mod] + ([ME_Gamma_Interaksi_Mod] / 100.0) * 86.2790

ME_Vokasi_at_Selected_Kab = 
VAR ModernAktual = AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector])
RETURN
    [ME_Beta_Vokasi_Mod] + ([ME_Gamma_Interaksi_Mod] / 100.0) * ModernAktual

// =========================================================================
// CALLOUT BOX DIAGNOSTIK MODEL OTOMATIS (HALAMAN 2)
// =========================================================================
Diag_Summary_Callout = 
VAR SelectedMod = SELECTEDVALUE(Param_Model_Selector[Model_ID], "REM_DriscollKraay_Utama")
VAR R2_O = CALCULATE(MAX(Model_Coefficients[R2_Overall]), Model_Coefficients[Model_ID] = SelectedMod)
VAR R2_B = CALCULATE(MAX(Model_Coefficients[R2_Between]), Model_Coefficients[Model_ID] = SelectedMod)
VAR R2_W = CALCULATE(MAX(Model_Coefficients[R2_Within]), Model_Coefficients[Model_ID] = SelectedMod)
RETURN
    "Ringkasan Goodness-of-Fit (" & SelectedMod & "): R² Between = " & FORMAT(R2_B * 100, "0.00") & 
    "% | R² Overall = " & FORMAT(R2_O * 100, "0.00") & "% | R² Within = " & FORMAT(R2_W * 100, "0.00") & 
    "%. Uji Breusch-Pagan LM = 35,46 (p < 0,001) & Hausman Klasik = 9,67 (p = 0,2892) mengonfirmasi efisiensi REM dalam menangkap variasi struktural antar-kabupaten/kota dengan koreksi Driscoll-Kraay Robust SE (Max VIF = 8,99 < 10)."
```

---

### 4.4 Modul D - Measures Halaman 2 (*Benchmarking* Kabupaten Terpilih vs Medoid Klaster vs Jawa Tengah)

Di Panel Kanan Atas Halaman 2 (`940 x 450 px`), grafik profil membandingkan **Kabupaten/Kota Terpilih** dengan **Kabupaten/Kota Medoid (Percontohan Klaster)** dan **Rata-rata Provinsi Jawa Tengah**. Masalah klasik di Power BI adalah ketika *slicer* memfilter satu kabupaten (misal `Kab. Cilacap`), konteks filter langsung memotong baris kabupaten lain sehingga nilai Medoid rujukannya (`Kab. Batang`) ikut hilang jika tidak dilepas dengan `ALL(Dim_Klaster_KabKota)`.

Gunakan pola DAX `VAR MedoidName = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])` yang dikombinasikan dengan `CALCULATE(..., ALL(Dim_Klaster_KabKota), Dim_Klaster_KabKota[Nama_KabKota] = MedoidName)` seperti di bawah ini:

```dax
// =========================================================================
// BENCHMARKING MEDOID RUJUKAN & RATA-RATA PROVINSI JAWA TENGAH
// =========================================================================

// Nama Medoid Rujukan untuk Header Badge Halaman 2
Bench_Nama_Medoid_Aktif = 
SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan], "Pilih 1 Kab/Kota atau Klaster")

// 1. Perbandingan TPT Terdidik (%)
Bench_TPT_Terdidik_KabTerpilih = [KPI1_TPT_Terdidik_Avg]

Bench_TPT_Terdidik_Medoid = 
VAR TargetMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
RETURN
    IF(
        NOT ISBLANK(TargetMedoid),
        CALCULATE(
            AVERAGE(Fact_Panel_Jateng[Y1_TPT_Terdidik]),
            ALL(Dim_Klaster_KabKota),
            Dim_Klaster_KabKota[Nama_KabKota] = TargetMedoid
        ),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[Y1_TPT_Terdidik]), Dim_Klaster_KabKota[Is_Medoid] = "Ya")
    )

Bench_TPT_Terdidik_Jateng = 
CALCULATE(AVERAGE(Fact_Panel_Jateng[Y1_TPT_Terdidik]), ALL(Dim_Klaster_KabKota))

// 2. Perbandingan Sub-Indeks Supply Pendidikan (0-100)
Bench_SI_Supply_KabTerpilih = AVERAGE(Fact_Panel_Jateng[SI_Supply])

Bench_SI_Supply_Medoid = 
VAR TargetMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
RETURN
    IF(
        NOT ISBLANK(TargetMedoid),
        CALCULATE(
            AVERAGE(Fact_Panel_Jateng[SI_Supply]),
            ALL(Dim_Klaster_KabKota),
            Dim_Klaster_KabKota[Nama_KabKota] = TargetMedoid
        ),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[SI_Supply]), Dim_Klaster_KabKota[Is_Medoid] = "Ya")
    )

Bench_SI_Supply_Jateng = 
CALCULATE(AVERAGE(Fact_Panel_Jateng[SI_Supply]), ALL(Dim_Klaster_KabKota))

// 3. Perbandingan Sub-Indeks Demand Pasar Kerja (0-100)
Bench_SI_Demand_KabTerpilih = AVERAGE(Fact_Panel_Jateng[SI_Demand])

Bench_SI_Demand_Medoid = 
VAR TargetMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
RETURN
    IF(
        NOT ISBLANK(TargetMedoid),
        CALCULATE(
            AVERAGE(Fact_Panel_Jateng[SI_Demand]),
            ALL(Dim_Klaster_KabKota),
            Dim_Klaster_KabKota[Nama_KabKota] = TargetMedoid
        ),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[SI_Demand]), Dim_Klaster_KabKota[Is_Medoid] = "Ya")
    )

Bench_SI_Demand_Jateng = 
CALCULATE(AVERAGE(Fact_Panel_Jateng[SI_Demand]), ALL(Dim_Klaster_KabKota))

// 4. Perbandingan Rasio Orientasi Vokasi SMK (%)
Bench_Vokasi_KabTerpilih = AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK])

Bench_Vokasi_Medoid = 
VAR TargetMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
RETURN
    IF(
        NOT ISBLANK(TargetMedoid),
        CALCULATE(
            AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK]),
            ALL(Dim_Klaster_KabKota),
            Dim_Klaster_KabKota[Nama_KabKota] = TargetMedoid
        ),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK]), Dim_Klaster_KabKota[Is_Medoid] = "Ya")
    )

Bench_Vokasi_Jateng = 
CALCULATE(AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK]), ALL(Dim_Klaster_KabKota))

// 5. Perbandingan Pangsa Sektor Modern (%)
Bench_Modern_KabTerpilih = AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector])

Bench_Modern_Medoid = 
VAR TargetMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
RETURN
    IF(
        NOT ISBLANK(TargetMedoid),
        CALCULATE(
            AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector]),
            ALL(Dim_Klaster_KabKota),
            Dim_Klaster_KabKota[Nama_KabKota] = TargetMedoid
        ),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector]), Dim_Klaster_KabKota[Is_Medoid] = "Ya")
    )

Bench_Modern_Jateng = 
CALCULATE(AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector]), ALL(Dim_Klaster_KabKota))

// 6. Perbandingan Rasio Upah Formal thd UMK (%)
Bench_WageUMK_KabTerpilih = AVERAGE(Fact_Panel_Jateng[Wage_to_UMK_Pct])

Bench_WageUMK_Medoid = 
VAR TargetMedoid = SELECTEDVALUE(Dim_Klaster_KabKota[Nama_Medoid_Rujukan])
RETURN
    IF(
        NOT ISBLANK(TargetMedoid),
        CALCULATE(
            AVERAGE(Fact_Panel_Jateng[Wage_to_UMK_Pct]),
            ALL(Dim_Klaster_KabKota),
            Dim_Klaster_KabKota[Nama_KabKota] = TargetMedoid
        ),
        CALCULATE(AVERAGE(Fact_Panel_Jateng[Wage_to_UMK_Pct]), Dim_Klaster_KabKota[Is_Medoid] = "Ya")
    )

Bench_WageUMK_Jateng = 
CALCULATE(AVERAGE(Fact_Panel_Jateng[Wage_to_UMK_Pct]), ALL(Dim_Klaster_KabKota))
```

---

### 4.5 Modul E - Measures Halaman 2 (*What-If Scenario Simulator* Ber-Interaksi & CI 95%)

Untuk menjaga konsistensi penuh dengan **Hipotesis 1, 2, dan 3** serta temuan audit metodologis, perubahan proyeksi tingkat pengangguran terdidik ($\displaystyle \Delta \widehat{\text{TPT}}_i$) dihitung dalam dua mode yang mengikuti pilihan model di `Param_Model_Selector`:
1. **Jika dipilih `REM_Interaksi_Moderasi`**, rumus memasukkan suku interaksi non-linier dengan pembagi `100`:

$$
\begin{aligned}
\Delta \widehat{\text{TPT}}_{i,\text{mod}} &= \hat{\beta}_{\text{RLS}} \Delta \text{RLS} + \hat{\beta}_{\text{APS}} \Delta \text{APS} + \hat{\beta}_{\text{Vokasi}} \Delta V + \hat{\beta}_{\text{Modern}} \Delta M \\
&\quad + \frac{\hat{\gamma}}{100} \Big( V_{i,\text{aktual}} \Delta M + M_{i,\text{aktual}} \Delta V + \Delta V \Delta M \Big)
\end{aligned}
$$

2. **Jika dipilih model aditif (`REM_DriscollKraay_Utama` / `TWFE_DriscollKraay_Utama` / dll.)**, maka $\displaystyle \hat{\gamma} = 0$ sehingga rumus otomatis mereduksi menjadi kombinasi linier koefisien model aktif tersebut.
3. **Rentang Interval Kepercayaan 95% Perubahan Skenario ($\displaystyle \text{CI}_{95\%}$)**:
   Dengan pendekatan propagasi varians orde pertama (*delta method* dengan aproksimasi komponen independen menggunakan *Driscoll-Kraay Robust SE*):

$$
\begin{aligned}
\text{SE}(\Delta \widehat{\text{TPT}}_i) &= \sqrt{ (\Delta \text{RLS})^2 \text{SE}_{\text{RLS}}^2 + (\Delta \text{APS})^2 \text{SE}_{\text{APS}}^2 + (\Delta V)^2 \text{SE}_{V}^2 + (\Delta M)^2 \text{SE}_{M}^2 + \left( \frac{\Delta \text{Interaksi}_i}{100} \right)^2 \text{SE}_{\gamma}^2 } \\
\widehat{\text{TPT}}_{i,\text{sim}}^{\text{Lower, Upper}} &= \widehat{\text{TPT}}_{i,\text{sim}} \pm 1{,}96 \times \text{SE}(\Delta \widehat{\text{TPT}}_i)
\end{aligned}
$$

Berikut kode DAX lengkap untuk *Simulator Skenario* beserta matriks rekomendasi kebijakan di Halaman 2:

```dax
// =========================================================================
// SIMULATOR SKENARIO KEBIJAKAN BERBASIS ASOSIASI PANEL & RENTANG CI 95%
// =========================================================================

Sim_Delta_TPT_pp = 
VAR ActiveModel = SELECTEDVALUE(Param_Model_Selector[Model_ID], "REM_DriscollKraay_Utama")
VAR d_RLS    = [Val_Delta_RLS]
VAR d_APS    = [Val_Delta_APS]
VAR d_Vokasi = [Val_Delta_Vokasi]
VAR d_Modern = [Val_Delta_Modern]

VAR V_Aktual = AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK])
VAR M_Aktual = AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector])

VAR b_RLS = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "RLS")
VAR b_APS = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "APS_16_18")
VAR b_Vok = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "Rasio_Vokasi_SMK")
VAR b_Mod = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "Share_Modern_Sector")
VAR g_Int = COALESCE(CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "Interaksi_Vokasi_Modern_Raw"), 0)

VAR Delta_Interaksi_Scaled = ((V_Aktual * d_Modern) + (M_Aktual * d_Vokasi) + (d_Vokasi * d_Modern)) / 100.0

RETURN
    (b_RLS * d_RLS) + (b_APS * d_APS) + (b_Vok * d_Vokasi) + (b_Mod * d_Modern) + (g_Int * Delta_Interaksi_Scaled)

// Proyeksi TPT Terdidik Pasca-Simulasi (%)
Sim_TPT_Terdidik_Projected = 
MAX(0, [KPI1_TPT_Terdidik_Avg] + [Sim_Delta_TPT_pp])

// Standard Error & Rentang CI 95% dari Proyeksi Skenario
Sim_SE_Delta = 
VAR ActiveModel = SELECTEDVALUE(Param_Model_Selector[Model_ID], "REM_DriscollKraay_Utama")
VAR d_RLS    = [Val_Delta_RLS]
VAR d_APS    = [Val_Delta_APS]
VAR d_Vokasi = [Val_Delta_Vokasi]
VAR d_Modern = [Val_Delta_Modern]

VAR V_Aktual = AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK])
VAR M_Aktual = AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector])
VAR Delta_Interaksi_Scaled = ((V_Aktual * d_Modern) + (M_Aktual * d_Vokasi) + (d_Vokasi * d_Modern)) / 100.0

VAR se_RLS = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "RLS")
VAR se_APS = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "APS_16_18")
VAR se_Vok = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "Rasio_Vokasi_SMK")
VAR se_Mod = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "Share_Modern_Sector")
VAR se_Int = COALESCE(CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Model_ID] = ActiveModel, Model_Coefficients[Nama_Variabel] = "Interaksi_Vokasi_Modern_Raw"), 0)

VAR Var_Total = 
    POWER(d_RLS * se_RLS, 2) + 
    POWER(d_APS * se_APS, 2) + 
    POWER(d_Vokasi * se_Vok, 2) + 
    POWER(d_Modern * se_Mod, 2) + 
    POWER(Delta_Interaksi_Scaled * se_Int, 2)
RETURN
    SQRT(Var_Total)

Sim_TPT_CI95_Lower = 
MAX(0, [Sim_TPT_Terdidik_Projected] - (1.96 * [Sim_SE_Delta]))

Sim_TPT_CI95_Upper = 
[Sim_TPT_Terdidik_Projected] + (1.96 * [Sim_SE_Delta])

Sim_CI95_Text_Badge = 
"Rentang CI 95%: [" & FORMAT([Sim_TPT_CI95_Lower], "0.00") & "% s.d. " & FORMAT([Sim_TPT_CI95_Upper], "0.00") & "%]"

// =========================================================================
// MATRIKS REKOMENDASI KEBIJAKAN OPERasional OTOMATIS (DISDIK & DISNAKER)
// =========================================================================
Policy_Rekomendasi_Disdik = 
SELECTEDVALUE(
    Dim_Klaster_KabKota[Rekomendasi_Disdik],
    "Pilih Kabupaten/Kota atau Klaster pada peta/slicer untuk menampilkan rekomendasi spesifik Dinas Pendidikan & Kebudayaan Provinsi Jawa Tengah."
)

Policy_Rekomendasi_Disnaker = 
SELECTEDVALUE(
    Dim_Klaster_KabKota[Rekomendasi_Disnaker],
    "Pilih Kabupaten/Kota atau Klaster pada peta/slicer untuk menampilkan rekomendasi spesifik Disnakertrans & Bappeda Kabupaten/Kota."
)

// Efek Spesifik Kabupaten/Kota (BLUP REM & Alpha FEM)
Kab_Random_Effect_Resid_Mean = 
AVERAGE(Fact_Panel_Jateng[Resid_REM])

Kab_Alpha_Fixed_Effect_1Way = 
AVERAGE(Dim_Klaster_KabKota[Alpha_Fixed_Effect_1Way])
```

---

## Tahap 5: Pipeline Spasial 35 Kabupaten/Kota Jawa Tengah (Bebas Risiko *Preview Feature*)

Sesuai hasil audit teknis di [audit_plan_tim_dac.md](file:///C:/Users/ASUS/.gemini/antigravity/brain/7b7f5d1c-bac7-47cf-ae6b-ce139a3e1a0b/audit_plan_tim_dac.md), visual *Shape Map* bawaan Power BI merupakan fitur *Preview* yang sering mati secara default di komputer juri. Untuk menjamin peta 100% langsung tampil saat file `.pbix` dibuka maupun saat dipublikasikan ke *Publish to Web*:

1. **Opsi Utama (Deneb Certified Custom Visual + TopoJSON Embedded)**:
   - Unduh visual **Deneb: Declarative Visualization in Power BI** (tersertifikasi resmi Microsoft AppSource dan mendukung penuh *Publish to Web*).
   - Masukkan field `Dim_Klaster_KabKota[Kode_BPS]`, `Dim_Klaster_KabKota[Nama_KabKota]`, `Dim_Klaster_KabKota[Label_Klaster_Singkat]`, `Dim_Klaster_KabKota[Is_Medoid]`, `[KPI1_TPT_Terdidik_Avg]`, dan `[Color_Klaster_Hex]` ke dalam *Values* Deneb.
   - Sematkan geometri poligon 35 Kabupaten/Kota Jawa Tengah ber-atribut `Kode_BPS` (`"3301"` s.d. `"3376"`) langsung di dalam spesifikasi JSON Vega-Lite sehingga file `.pbix` **tidak bergantung pada file eksternal atau koneksi internet peta**.
2. **Opsi Pendamping (Azure Maps dengan GeoJSON Reference Layer)**:
   - Jika menggunakan *Azure Maps*, tarik `Dim_Klaster_KabKota[Nama_KabKota]` (tambahkan teks `", Jawa Tengah, Indonesia"` di kolom bantu Power Query: `Lokasi_Peta = [Nama_KabKota] & ", Jawa Tengah, Indonesia"`) dan unggah file `.geojson` batas 35 Kabupaten/Kota Jawa Tengah pada menu **Format Visual > Reference layer**.

---

## Tahap 6: Tabel Verifikasi Angka Referensi (*Ground Truth QA Loop*)

Setelah seluruh tabel, relasi, dan *measure* DAX di atas dimasukkan ke dalam Power BI Desktop, lakukan pengecekan kualitas (*Quality Assurance*) menggunakan tabel angka eksak dari [Master_Dataset_DAC_Jateng.xlsx](file:///D:/DATA%20SLAYER/Master_Dataset_DAC_Jateng.xlsx) berikut. Jika angka di kartu KPI dan tabel Power BI sudah **sama persis hingga 2-4 angka di belakang koma**, maka *backend* Power BI dinyatakan 100% terverifikasi dan siap masuk ke tahap penataan visual kanvas `1900 x 1100 px`:

### 6.1 Tabel Verifikasi Kartu KPI Halaman 1 Berdasarkan Filter Tahun (`Slicer = Semua 35 Kab/Kota`)

| Slicer `Tahun` | `KPI1_TPT_Terdidik_Avg` (%) | `KPI1_TPT_Umum_Avg` (%) | `KPI2_Rasio_Vokasi_SMK_Avg` (%) | `KPI3_Wage_to_UMK_Avg` (%) | `KPI4_RLS_Avg` (Tahun) | `KPI4_HLS_Avg` (Tahun) | `Quad_SI_Supply_Val` | `Quad_SI_Demand_Val` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Semua Tahun (2020-2024)** | **6,3639%** | **5,4011%** | **55,9917%** | **102,7653%** | **8,1169** | **13,0082** | **42,8491** | **35,0600** |
| **2020** | 7,3636% | 6,4017% | 56,7890% | 101,8694% | 7,8886 | 12,9169 | 39,7897 | 29,7426 |
| **2021** | 5,8775% | 5,8740% | 57,6390% | 100,0885% | 7,9794 | 12,9734 | 41,1043 | 33,6569 |
| **2022** | 5,2129% | 5,3454% | 55,3779% | 104,3239% | 8,1411 | 13,0163 | 42,5463 | 35,7127 |
| **2023** | 7,5668% | 4,8649% | 55,0112% | 104,2135% | 8,2546 | 13,0483 | 43,7010 | 38,9266 |
| **2024** | **5,7989%** | **4,5197%** | **55,1413%** | **103,3311%** | **8,3209** | **13,0860** | **47,1044** | **37,2615** |

### 6.2 Tabel Verifikasi *Benchmarking* Halaman 2 (Contoh Uji: Slicer `Nama_KabKota = "Kab. Cilacap"`, Semua Tahun)

Saat juri memilih **`Kab. Cilacap` (`Kode_BPS = "3301"`)** pada *slicer* Halaman 2, pastikan grafik *Benchmarking* menampilkan ketiga seri perbandingan berikut secara simultan:

| Indikator Benchmarking | Nilai `Kab. Cilacap` (Daerah Terpilih) | Nilai `Kab. Batang` (Medoid Klaster 4) | Nilai Rata-rata Provinsi Jawa Tengah | Status Verifikasi DAX `ALL(Dim_Klaster_KabKota)` |
| :--- | :---: | :---: | :---: | :--- |
| **`Y1_TPT_Terdidik` (%)** | **11,95%** (`11.9455`) | **8,30%** (`8.2997`) | **6,36%** (`6.3639`) | Jika angka `Kab. Batang` muncul `8,30%` (bukan kosong atau `11,95%`), konteks filter Medoid berhasil bekerja. |
| **`SI_Supply` (Skor 0-100)** | **31,22** (`31.2239`) | **20,65** (`20.6467`) | **42,85** (`42.8491`) | Memvalidasi pelepasan filter pada `Bench_SI_Supply_Medoid`. |
| **`SI_Demand` (Skor 0-100)** | **24,40** (`24.3991`) | **27,49** (`27.4863`) | **35,06** (`35.0600`) | Memvalidasi pelepasan filter pada `Bench_SI_Demand_Medoid`. |
| **`Rasio_Vokasi_SMK` (%)** | **62,16%** (`62.1649`) | **58,42%** (`58.4215`) | **55,99%** (`55.9917`) | Memvalidasi pelepasan filter pada `Bench_Vokasi_Medoid`. |
| **`Share_Modern_Sector` (%)** | **71,91%** (`71.9059`) | **76,78%** (`76.7843`) | **76,88%** (`76.8794`) | Memvalidasi pelepasan filter pada `Bench_Modern_Medoid`. |
| **`Wage_to_UMK_Pct` (%)** | **97,24%** (`97.2416`) | **91,15%** (`91.1491`) | **102,77%** (`102.7653`) | Memvalidasi pelepasan filter pada `Bench_WageUMK_Medoid`. |
| **`RLS` (Tahun)** | **7,21 Thn** (`7.2060`) | **6,96 Thn** (`6.9600`) | **8,12 Thn** (`8.1169`) | Memvalidasi konsistensi dimensi penawaran pendidikan. |

### 6.3 Uji Numerik Simulator Skenario (`Sim_Delta_TPT_pp`)
Untuk memastikan rumus DAX simulator bebas *scaling bug*, uji skenario berikut pada **`Kab. Cilacap`** (di mana $\displaystyle V_{\text{aktual}} = 62{,}1649\%$ dan $\displaystyle M_{\text{aktual}} = 71{,}9059\%$):
- Atur `Val_Delta_RLS = +1.0` (kenaikan RLS 1 tahun), `Val_Delta_APS = +5.0` (kenaikan APS 5 pp), `Val_Delta_Vokasi = -5.0` (penataan ulang/realokasi rasio SMK sebesar -5 pp), dan `Val_Delta_Modern = +5.0` (ekspansi pangsa sektor modern +5 pp):
  - Pada **`REM_DriscollKraay_Utama`**:
    - Efek RLS: $\displaystyle -1{,}719320 \times 1{,}0 = -1{,}7193\text{ pp}$
    - Efek APS: $\displaystyle -0{,}050826 \times 5{,}0 = -0{,}2541\text{ pp}$
    - Efek Vokasi: $\displaystyle +0{,}069112 \times (-5{,}0) = -0{,}3456\text{ pp}$
    - Efek Sektor Modern: $\displaystyle +0{,}068185 \times 5{,}0 = +0{,}3409\text{ pp}$
    - Total `Sim_Delta_TPT_pp` = **$\displaystyle -1{,}98\text{ pp}$** (`-1.9781`), menurunkan `Sim_TPT_Terdidik_Projected` Kabupaten Cilacap dari **11,95%** menjadi **9,97%**.
  - Pada **`REM_Interaksi_Moderasi`**:
    - Komponen interaksi terukur: $\displaystyle \Delta \text{Interaksi\_Scaled} = \frac{(62{,}1649 \times 5) + (71{,}9059 \times (-5)) + (-25)}{100} = -0{,}7370$
    - Kontribusi interaksi: $\displaystyle 0{,}356021 \times (-0{,}7370) = -0{,}2624\text{ pp}$
    - Total `Sim_Delta_TPT_pp` = **$\displaystyle -1{,}93\text{ pp}$** (`-1.9261`), menurunkan `Sim_TPT_Terdidik_Projected` menjadi **10,02%**.
