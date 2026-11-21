# Laporan Hasil Empiris: Audit Data, Klasterisasi K-Medoids (PAM), dan Regresi Data Panel (35 Kabupaten/Kota Jawa Tengah)

Dokumen ini merangkum hasil olahan data resmi Badan Pusat Statistik Provinsi Jawa Tengah (`https://jateng.bps.go.id`) untuk 35 Kabupaten/Kota periode panel 5 tahun (**2020-2024**, $\displaystyle N \times T = 175$ observasi panel seimbang) serta snapshot makro **2025**. Seluruh perhitungan direproduksi dari berkas mentah BPS JSON dengan verifikasi `assert` di [Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](../Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb) dan hasilnya tersimpan di [Master_Dataset_DAC_Jateng.xlsx](../Master_Dataset_DAC_Jateng.xlsx).

---

## 1. Ringkasan Audit Data & Keputusan Pembersihan

1. **Eksklusi Tabel BPS 2695 (`TK_Industri` & `Unit_Industri`)**:
   - Audit langsung ke portal BPS menunjukkan lonjakan total tenaga kerja industri 5,75x dalam 5 tahun (644.549 jiwa di 2020 menjadi 3.703.980 jiwa di 2025) serta penurunan/kenaikan 10x berulang pada jumlah unit industri di banyak kabupaten tanpa catatan perubahan cakupan. Variabel ini dikeluarkan dari `SI_Demand` dan seluruh model panel agar tidak mendistorsi indeks maupun koefisien.
2. **Koreksi Label Sektor Sakernas (Tabel 1879)**:
   - Kolom pekerja industri pada Tabel 1879 merupakan gabungan sektor sekunder (pertambangan, industri pengolahan, listrik/gas, air/limbah, dan konstruksi), sehingga diberi nama akurat `Pekerja_Sektor_Sekunder` dan `Share_Secondary_Sector`.
3. **Catatan Bobot Target (`Y1_TPT_Terdidik`)**:
   - Rata-rata `TPT_Menengah` mencapai $\displaystyle 6{,}93\%$ (maksimum $\displaystyle 20{,}84\%$ di Kab. Brebes), `TPT_Tinggi` $\displaystyle 4{,}59\%$, dan `Y1_TPT_Terdidik` $\displaystyle 6{,}36\%$, melampaui `TPT_Dasar` ($\displaystyle 2{,}94\%$) dan `TPT_Umum` ($\displaystyle 5{,}40\%$).
   - Karena BPS Jateng tidak merilis tabulasi silang jumlah angkatan kerja per jenjang pendidikan di level kabupaten/kota, `Y1_TPT_Terdidik` dibobot dengan proksi partisipasi sekolah (`APS_16_18` 2020-2024 dan `APS_19_23` rilis 2025).
4. **Koreksi Bias Madrasah Aliyah (MA) pada `Rasio_Vokasi_SMK`**:
   - Rata-rata porsi murid SMK tanpa MA adalah $\displaystyle 64{,}38\%$, turun menjadi $\displaystyle 55{,}99\%$ setelah memasukkan murid MA ($\displaystyle 13{,}24\%$) ke penyebut ($\displaystyle \text{SMK} + \text{SMA} + \text{MA}$).
5. **Keterbatasan Data Transparan**:
   - `APS_16_18` tahun 2024 merupakan hasil interpolasi linier antara seri historis 2023 dan seri baru 2025.
   - Lonjakan serentak TPT per jenjang tahun 2023 dikontrol langsung oleh `Time Dummies` dalam model panel.
   - `Macro_2025_Snapshot` hanya memuat indikator yang sudah rilis 2025 (`TPT_Umum`, `RLS`, `HLS`, `APS`, `Upah_Formal`, `UMK`, `PDRB`), sedangkan kolom TPT per jenjang 2025 (`TPT_Dasar`, `TPT_Menengah`, `TPT_Tinggi`, `Y1_TPT_Terdidik`) dikosongkan (`NaN`, 35/35) agar bebas angka nol palsu.

---

## 2. Diagnostik Pencilan Multivariat & Klasterisasi K-Medoids (PAM, `k = 4`)

Pengujian dijalankan pada rata-rata 5 tahun 35 kabupaten/kota menggunakan 4 fitur bersih (`StandardScaler`): `SI_Supply` (3 komponen: `RLS`, `HLS`, `APS_16_18`), `SI_Demand` bersih (2 komponen: `Share_Modern_Sector`, `Wage_to_UMK_Pct`), `Y1_TPT_Terdidik`, dan `Rasio_Vokasi_SMK`.

- **Robust MCD ($\displaystyle \chi^2_{4, 0{,}975} = 11{,}1433$)**: Mahalanobis klasik mendeteksi **0 pencilan** (*masking effect*), sedangkan **Robust MCD** mengungkap **7 daerah berpola ekstrem**: `Kab. Cilacap` (29,37), `Kab. Brebes` (23,20), `Kota Magelang` (17,44), `Kab. Demak` (17,38), `Kota Semarang` (15,95), `Kota Salatiga` (14,83), dan `Kab. Tegal` (13,80).
- **Pemilihan Metode Klaster**: **K-Medoids (PAM eksak BUILD + SWAP, `k = 4`, Euclidean pada `StandardScaler`)** dikunci karena pusat kelompok (*Medoid*) adalah kabupaten/kota nyata yang tahan terhadap tarikan 7 pencilan struktural tersebut. Setelah pembersihan `X6`, **Silhouette PAM melonjak dari $\displaystyle 0{,}2385$ ke $\displaystyle 0{,}3122$**, **Davies-Bouldin Index turun ke $\displaystyle 0{,}9476$** ($\displaystyle < 1{,}0$), dan **Calinski-Harabasz mencapai $\displaystyle 23{,}07$**.

| Klaster | Profil Kelompok | Jumlah | Medoid Nyata | `SI_Supply` | `SI_Demand` | `Y1_TPT_Terdidik` (%) | `Rasio_Vokasi_SMK` (%) | `Share_Modern` (%) | `Wage/UMK` (%) |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Klaster 1** | Kota Jasa & Kampus | 5 | **Kota Surakarta** | 80,85 | 75,04 | 4,98 | 53,48 | 96,44 | 118,83 |
| **Klaster 2** | Sabuk Industri Seimbang | 11 | **Kab. Semarang** | 46,51 | 41,94 | 5,15 | 58,31 | 75,70 | 101,82 |
| **Klaster 3** | Basis Madrasah & Semi-Agraris | 7 | **Kab. Jepara** | 36,58 | 40,35 | 5,55 | 43,96 | 74,76 | 100,90 |
| **Klaster 4** | Zona Rawan Pengangguran Terdidik | 12 | **Kab. Purbalingga** | 27,32 | 34,53 | **8,52** | **61,93** | 71,04 | 98,03 |

---

## 3. Regresi Data Panel: 1 Model Utama Kanvas & 5 Pembanding Ketahanan

### 3.1 Pemilihan Model & Diagnostik Lengkap (22 Uji di `Model_Diagnostics`)
- **Uji Chow (`Pooled + Time` vs `TWFE`)**: $\displaystyle F = 6{,}7697$, $\displaystyle p = 5{,}55 \times 10^{-16}$ -> Tolak $\displaystyle H_0$ (efek antar daerah signifikan).
- **Uji Efek Waktu (`FEM1` vs `TWFE`)**: $\displaystyle F = 22{,}6802$, $\displaystyle p = 3{,}34 \times 10^{-14}$ -> Time Effects sangat signifikan.
- **Uji Breusch-Pagan LM (`CEM + Time` vs `REM + Time`)**: $\displaystyle \chi^2 = 93{,}2136$, $\displaystyle p < 0{,}0001$ -> REM + Time mengungguli Pooled OLS.
- **Uji Hausman Klasik (`TWFE` vs `REM + Time`)**: $\displaystyle \chi^2 = 5{,}3429$, $\displaystyle p = 0{,}6182$ -> Gagal tolak $\displaystyle H_0$, mengunci **1 model utama pada kanvas: `REM_Time_Clustered_Utama`** (`REM + Time Dummies` dengan **Entity-Clustered Robust SE / Arellano**).
- **Uji Robust Mundlak CRE (Clustered Wald)**: $\displaystyle \chi^2 = 7{,}5552$, $\displaystyle p = 0{,}3734$ -> Mendukung ketahanan spesifikasi REM terhadap korelasi efek individu.
- **Uji Pesaran CD**: Turun dari $\displaystyle 22{,}03$ ($\displaystyle p < 0{,}0001$, One-Way FEM) menjadi $\displaystyle -1{,}30$ ($\displaystyle p = 0{,}1944$, setelah Time Effects) -> korelasi lintas wilayah teratasi.
- **Multikolinearitas (VIF)**: Seluruh 7 prediktor memiliki $\displaystyle \text{VIF} \in [1{,}31; 4{,}26] < 10$.
- **Verifikasi Dekomposisi Residual**: Kolom `u_i_REM` disimpan eksplisit di `Fact_Panel_Jateng` dan `Dim_Klaster_KabKota` dengan galat rekonstruksi $\displaystyle \max |\hat{Y}_{it} + \hat{u}_i + \hat{e}_{it} - Y_{it}| < 10^{-14}$.

### 3.2 Ringkasan 6 Spesifikasi Panel (Konvensi Stata `xtreg, fe` + `R2_LSDV_Inclusive`)

| `Model_ID` | Variabel Dependen | `R2_Overall` | `R2_Within` | `R2_Between` | `R2_LSDV_Inclusive` | Peran |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`REM_Time_Clustered_Utama`** | `Y1_TPT_Terdidik` | **0,4868** | **0,4618** | **0,4994** | **0,4868** | **Model Utama Kanvas & Simulator** |
| **`REM_Time_Interaksi_Moderasi`** | `Y1_TPT_Terdidik` | 0,4882 | 0,4707 | 0,4970 | 0,4882 | Kurva Moderasi Vokasi x Non-Tani |
| `TWFE_Clustered` | `Y1_TPT_Terdidik` | 0,2176 | 0,0284 | 0,3128 | 0,8229 | Uji Ketahanan Two-Way FE |
| `FEM1_Clustered` | `Y1_TPT_Terdidik` | 0,1717 | 0,0993 | 0,2200 | 0,6983 | Uji Ketahanan One-Way FE |
| `CEM_Time_Clustered` | `Y1_TPT_Terdidik` | 0,5068 | 0,4300 | 0,5455 | 0,5068 | Pembanding Pooled OLS + Time |
| `TWFE_TPT_Umum` | `TPT_Umum` | 0,0643 | 0,5964 | 0,0410 | 0,9152 | Pembanding Target Makro TPT Umum |

### 3.3 Koefisien Model Utama (`REM_Time_Clustered_Utama`)

| Variabel Independen | Koefisien ($\displaystyle \hat{\beta}$) | Clustered SE | Nilai-$p$ | Beta Terstandardisasi | Makna Ekonomi |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`RLS` (Lama Sekolah, Thn)** | **-1,7722\*\*\*** | 0,5384 | 0,0012 | -0,9093 | Penekan pengangguran terdidik terkuat antar daerah. |
| **`APS_16_18` (Partisipasi 16-18, %)** | -0,0103 | 0,0298 | 0,7296 | -0,0333 | Arah negatif lemah saat dikontrol efek tahun dan RLS. |
| **`Rasio_Vokasi_SMK` (Porsi SMK, %)** | **+0,0797\*\*** | 0,0377 | 0,0359 | +0,2572 | Ekspansi porsi SMK tanpa kecocokan kerja menaikkan TPT terdidik. |
| **`STR_SMK` (Murid per Guru SMK)** | -0,0279 | 0,1665 | 0,8672 | -0,0212 | Tidak menunjukkan efek nyata secara statistik. |
| **`Share_Modern_Sector` (Non-Tani, %)** | **+0,0875\*\*\*** | 0,0321 | 0,0071 | +0,4567 | Variabel kontrol struktural: minimnya bantalan kerja informal tani di wilayah non-tani. |
| **`Wage_to_UMK_Pct` (Upah/UMK, %)** | +0,0055 | 0,0142 | 0,7003 | +0,0277 | Tidak menunjukkan efek nyata setelah dikontrol struktur ekonomi. |
| **`Ln_PDRB_PerKapita` (Log PDRB)** | +1,0208 | 1,1279 | 0,3668 | +0,2081 | Variabel kontrol skala ekonomi daerah (tidak signifikan secara clustered SE). |
| **Time Dummies (`D_2021`..`D_2024`)** | -1,59*** ; -1,86*** ; +0,59 ; -1,00* | - | - | - | Menyerap guncangan makro pasca-COVID dan lonjakan 2023. |

### 3.4 Uji Interaksi Moderasi (`Rasio_Vokasi_SMK x Share_Modern_Sector`)
Pada spesifikasi `REM_Time_Interaksi_Moderasi` (Entity-Clustered SE), suku interaksi bernilai **$\displaystyle +0{,}3950$ ($\displaystyle p = 0{,}0338$)**. Efek marjinal kenaikan +1% porsi SMK berubah mengikuti pangsa pekerja non-pertanian:
- **P10 (59,1% non-tani)**: `+0,014 pp` (CI 95%: `[-0,072 ; +0,099]`, belum nyata di daerah agraris)
- **P25 (67,7% non-tani)**: `+0,047 pp` (CI 95%: `[-0,028 ; +0,123]`)
- **P50 (76,3% non-tani)**: **`+0,082 pp`** (CI 95%: `[+0,004 ; +0,159]`)
- **P75 (86,3% non-tani)**: **`+0,121 pp`** (CI 95%: `[+0,027 ; +0,214]`)
- **P90 (97,3% non-tani)**: **`+0,165 pp`** (CI 95%: `[+0,043 ; +0,286]`)
