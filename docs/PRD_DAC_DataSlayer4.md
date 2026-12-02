# Product Requirements Document (PRD) - Edisi Final Terpadu (Data Bersih & Eksekusi Native Power BI)
## Dashboard Analytics Competition (DAC) Data Slayer 4.0 - Sub-Tema 4 Jawa Tengah

---

## 1. Identitas Proyek & Keputusan Metodologi Terkunci

| Parameter Proyek | Spesifikasi Terkunci (Versi Final Sinkron) |
| :--- | :--- |
| **Nama Kompetisi** | Dashboard Analytics Competition (DAC) - Data Slayer 4.0 |
| **Penyelenggara** | Himpunan Mahasiswa Sains Data (HMSD) Telkom University Purwokerto & Pojok Statistik |
| **Tema Utama Resmi (Guidebook Hal. 2)** | *Smart Educational Visualization for Human Capital: Mengembangkan Dashboard yang Inklusif, Adaptif, dan Solutif* |
| **Sub-Tema Terpilih** | **Sub-Tema 4: Pendidikan untuk Masa Depan Dunia Kerja** |
| **Bobot Rubrik Penyisihan (Hal. 6)** | **Kesesuaian Tema & Informasi (30%)**, **Desain & Visualisasi (30%)**, dan **Analisis Data (40%)** |
| **Judul Riset & Dashboard** | *Mengapa Lulusan SMA/SMK dan Kuliah di Jawa Tengah Sulit Terserap Kerja? Pemetaan Klaster K-Medoids (PAM) & Simulasi Kebijakan Panel di 35 Kabupaten/Kota* |
| **Lokus & Unit Analisis** | **35 Kabupaten/Kota di Provinsi Jawa Tengah** (29 Kabupaten dan 6 Kota Otonom) |
| **Rentang Waktu Panel** | **Panel Seimbang 5 Tahun: 2020-2024** ($\displaystyle N \times T = 35 \times 5 = 175$ baris bersih, 0 nilai kosong) + **Snapshot Makro 2025** (`Macro_2025_Snapshot`, 35 baris dengan TPT per jenjang 2025 dibiarkan kosong `NaN` sesuai rilis BPS) |
| **Sumber Data Utama** | Portal Resmi Badan Pusat Statistik Provinsi Jawa Tengah (`https://jateng.bps.go.id`), seluruh berkas mentah JSON tersimpan di `artifacts/raw_bps/` |
| **Arsitektur File & Deliverables** | **Microsoft Power BI Desktop** ([Dashboard_DAC_Jateng.pbix](Dashboard_DAC_Jateng.pbix)) + [Master_Dataset_DAC_Jateng.xlsx](Master_Dataset_DAC_Jateng.xlsx) (**6 Sheet**) + [Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb) (reproduksi penuh dari nol) + [Prototype_Dashboard_DAC_Jateng.html](Prototype_Dashboard_DAC_Jateng.html) + `README_Akses_Juri.txt` dalam `DAC_NamaTim.zip` (< 100 MB) + `DAC_NamaTim.pdf` + **Surat Orisinalitas Karya**. |
| **Spesifikasi Kanvas & Watermark** | **1900 x 1100 piksel**, tepat **2 Halaman Utama** berpola **2x3** (Halaman 1 memakai baris atas asimetris dengan Peta sebagai *spotlight* tengah; Halaman 2 memakai grid 2x3 simetris) + Latar Belakang `Watermark_Presisi_1900x1100.png` (`Kesesuaian gambar: Pas`, `Transparansi: 0%`). |
| **Metode Statistik Terkunci** | 1. **Audit Data & Pembersihan**: Eksklusi Tabel BPS 2695 (`TK_Industri` & `Unit_Industri` yang melonjak 5,75x dan berosilasi 10x tanpa catatan metodologi) + koreksi label `Pekerja_Sektor_Sekunder` (Tabel 1879) + koreksi penyebut `Rasio_Vokasi_SMK` memasukkan Madrasah Aliyah (MA).<br>2. **Deteksi Pencilan *Robust MCD* + Klasterisasi K-Medoids (PAM, $\displaystyle k = 4$, `StandardScaler`)**: Menjaga ketahanan pusat klaster (*Medoid* nyata) terhadap **7 daerah berpola ekstrem** hasil MCD (`Silhouette = 0,3122`, `DBI = 0,9476`, `CH = 23,07`).<br>3. **Regresi Data Panel (1 Model Utama di Kanvas + 5 Spesifikasi Ketahanan di Excel)**: Uji Chow ($\displaystyle p = 5{,}55 \times 10^{-16}$) dan Uji Hausman ($\displaystyle p = 0{,}6182$) mengunci **1 model utama di kanvas**: **`REM + Time Dummies` dengan *Entity-Clustered Robust SE (Arellano)*** (`R2 Overall = 48,7%`, `Between = 49,9%`, `Within = 46,2%`), disertai **uji interaksi moderasi Vokasi x Pekerja Non-Pertanian** ($\displaystyle p = 0{,}0338$) dan **3 tuas simulator pendidikan murni** ber-CI 95% eksak (`3x3` matriks kovarians). Lima model pembanding ketahanan (`REM_Time_Interaksi_Moderasi`, `TWFE_Clustered`, `FEM1_Clustered`, `CEM_Time_Clustered`, `TWFE_TPT_Umum`) tetap disimpan di Excel memakai konvensi $\displaystyle R^2$ **Stata `xtreg, fe`** dan $\displaystyle R^2_{\text{LSDV}}$ inklusif. |

### Komposisi Tim & Pembagian Tugas
1. **Satria Musthofa 'Azmi (Lead Data Engineer & Econometrician)**: Ekstraksi JSON resmi `jateng.bps.go.id`, audit anomali data mentah, pembangunan notebook reproduksi dari nol ber-`assert` ([Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb)), kompilasi workbook 6 *sheet* ([Master_Dataset_DAC_Jateng.xlsx](Master_Dataset_DAC_Jateng.xlsx)), dan sinkronisasi prototipe interaktif ([Prototype_Dashboard_DAC_Jateng.html](Prototype_Dashboard_DAC_Jateng.html)).
2. **Jatni (Lead Power BI Developer & UI/UX Designer)**: Refresh sumber data dan pembaruan DAX di [Dashboard_DAC_Jateng.pbix](Dashboard_DAC_Jateng.pbix) sesuai dataset bersih, pembangunan **100% Visualisasi Native Power BI** pada kanvas `1900 x 1100 px` mengikuti koordinat *Safe Zone* Bagian 6, sinkronisasi *slicer*, publikasi *Publish to Web*, dan ekspor `DAC_NamaTim.pdf`.
3. **Dzaky (Lead Domain Researcher, Policy Analyst & Copywriter)**: Penyuntingan bahasa kanvas agar mudah dicerna pembaca non-teknis (tanpa jargon statistik berlebih), penyusunan rekomendasi operasional Dinas Pendidikan Provinsi vs Disnaker/Bappeda Kab/Kota, penyiapan `README_Akses_Juri.txt` + Surat Orisinalitas, serta penulisan Paper Final Top 10.

---

## 2. Rumusan Masalah, Audit Data, & Sintesis Temuan Empiris

### 2.1 Pertanyaan Penelitian (Research Questions)
1. **RQ1 (Pemetaan Kondisi & Tipologi Wilayah)**: Bagaimana pengelompokan 35 kabupaten/kota di Jawa Tengah berdasarkan kesiapan pendidikan (`SI_Supply`), serapan dan upah pasar kerja (`SI_Demand`), porsi siswa SMK terkoreksi MA (`Rasio_Vokasi_SMK`), dan tingkat pengangguran terdidik (`Y1_TPT_Terdidik`)?
2. **RQ2 (Faktor Pemicu & Efek Moderasi)**: Faktor pendidikan dan struktur ekonomi mana yang paling kuat menggerakkan pengangguran terdidik di Jawa Tengah, dan bagaimana dampak penambahan siswa SMK berubah seiring tingginya porsi pekerja non-pertanian di suatu daerah?
3. **RQ3 (Simulasi Kebijakan Pendidikan)**: Seberapa besar penurunan pengangguran terdidik yang dapat dicapai melalui 3 tuas kebijakan pendidikan (`RLS`, `APS 16-18`, dan penataan ulang porsi `SMK`) pada tiap kelompok daerah dengan rentang keyakinan 95%?

### 2.2 Keputusan Audit Data (Transparan & Terverifikasi)
- **Eksklusi Tabel BPS 2695 (`TK_Industri` & `Unit_Industri`)**: Data mentah menunjukkan lonjakan total tenaga kerja industri 5,75 kali lipat dalam 5 tahun (644 ribu jiwa di 2020 menjadi 3,70 juta jiwa di 2025) serta anomali lompatan 10x berulang pada jumlah unit industri di banyak kabupaten. Variabel ini dikeluarkan dari `SI_Demand` dan seluruh estimasi panel.
- **Koreksi Label Sektor Sakernas (Tabel 1879)**: Variabel pekerja sektor sekunder diberi nama akurat `Pekerja_Sektor_Sekunder` dan `Share_Secondary_Sector` (mencakup pertambangan, manufaktur, listrik/gas, air/limbah, dan konstruksi).
- **Koreksi Bias Madrasah Aliyah (MA)**: Memasukkan murid MA (rata-rata 13,24%) ke penyebut (`SMK + SMA + MA`) menurunkan porsi siswa SMK dari 64,38% (bias naik) menjadi **55,99%**. Di daerah berbasis pesantren seperti Kudus (MA 34%) dan Demak (MA 30%), koreksi ini mengubah porsi SMK hingga 16-22 poin.
- **Transparansi Bobot `Y1_TPT_Terdidik` & Snapshot 2025**: Karena BPS Jateng belum memublikasikan tabulasi jumlah angkatan kerja per jenjang pendidikan di level kabupaten/kota, `Y1_TPT_Terdidik` dibobot memakai proksi `APS_16_18` (2020-2024) dan `APS_19_23` (rilis 2025). Pada `Macro_2025_Snapshot`, kolom TPT menurut jenjang pendidikan (`TPT_Dasar`, `TPT_Menengah`, `TPT_Tinggi`, `Y1_TPT_Terdidik`) dibiarkan kosong (`NaN`, 35/35) agar tidak menimbulkan angka 0 palsu.

### 2.3 Temuan Empiris Kunci (Acuan Copywriting Kanvas)

#### A. Pencilan Multivariat *Robust MCD* & 4 Kelompok K-Medoids (PAM, $\displaystyle k = 4$)
- **Alasan Memakai PAM (K-Medoids) pada Data Bersih**: Jarak Mahalanobis Klasik gagal mendeteksi pencilan (0 daerah, *masking effect*), sedangkan **Robust MCD** ($\displaystyle \chi^2_{4; 0{,}975} = 11{,}1433$) menemukan **7 daerah berpola ekstrem**: `Kab. Cilacap` (29,37), `Kab. Brebes` (23,20), `Kota Magelang` (17,44), `Kab. Demak` (17,38), `Kota Semarang` (15,95), `Kota Salatiga` (14,83), dan `Kab. Tegal` (13,80). Karena terdapat 7 pencilan struktural, **K-Medoids (PAM)** (`StandardScaler`) dikunci agar pusat setiap kelompok berupa **kabupaten/kota nyata (*Medoid*)** yang kebal terhadap tarikan pencilan. Setelah pembersihan `X6`, kualitas partisi PAM melonjak dari Silhouette `0,2385` menjadi **`0,3122`** dengan **`DBI = 0,9476`** (< 1,0) dan **`CH = 23,07`**.

| Kelompok | Warna (*Okabe-Ito*) | Nama Profil (Bahasa Kanvas) | Jumlah | Medoid Nyata | `SI_Supply` | `SI_Demand` | Penganggur Terdidik (`Y1`) | Porsi SMK | Non-Tani | Upah/UMK |
| :--- | :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Klaster 1** | `#0072B2` | **Kota Jasa & Kampus** | 5 | **Kota Surakarta** | 80,85 | 75,04 | 4,98% | 53,48% | 96,44% | 118,83% |
| **Klaster 2** | `#009E73` | **Sabuk Industri Seimbang** | 11 | **Kab. Semarang** | 46,51 | 41,94 | 5,15% | 58,31% | 75,70% | 101,82% |
| **Klaster 3** | `#D97706` | **Basis Madrasah & Semi-Agraris** | 7 | **Kab. Jepara** | 36,58 | 40,35 | 5,55% | 43,96% | 74,76% | 100,90% |
| **Klaster 4** | `#D55E00` | **Zona Rawan Kerja** | 12 | **Kab. Purbalingga** | 27,32 | 34,53 | **8,52%** | **61,93%** | 71,04% | 98,03% |

Anggota **Klaster 4 (12 Kabupaten Prioritas)**: `Kab. Cilacap`, `Kab. Banyumas`, `Kab. Purbalingga` (Medoid), `Kab. Banjarnegara`, `Kab. Kebumen`, `Kab. Wonosobo`, `Kab. Blora`, `Kab. Kendal`, `Kab. Batang`, `Kab. Pemalang`, `Kab. Tegal`, `Kab. Brebes`.

#### B. Regresi Data Panel (`REM + Time Dummies`, *Entity-Clustered Robust SE*)
- **Seleksi Model Ringkas & Sahih (2 Uji Baku)**: Uji Chow (`F = 6,77; p < 0,0001`) menolak Pooled OLS, dan Uji Hausman Klasik (`chi2 = 5,34; p = 0,6182`) gagal menolak Random Effects, mengunci **1 model utama pada kanvas dashboard**: **`REM_Time_Clustered_Utama`** (`R2 Overall = 48,7%`, `R2 Between = 49,9%`, `R2 Within = 46,2%`). Penambahan *Time Dummies* (2021-2024) menyembuhkan korelasi lintas wilayah (Pesaran CD TWFE = `-1,30; p = 0,194`). *Standard error* menggunakan **Entity-Clustered Robust SE (Arellano)** karena panel pendek ($T = 5, N = 35$).
- **3 Penggerak Signifikan**:
  1. **Lama Sekolah Penduduk (`RLS`)**: $\displaystyle \hat{\beta} = -1{,}7722$ ($\displaystyle p = 0{,}0012$, $\displaystyle \beta_{\text{std}} = -0{,}9093$). Penekan pengangguran terdidik terkuat antar daerah.
  2. **Pekerja Non-Pertanian (`Share_Modern_Sector`)**: $\displaystyle \hat{\beta} = +0{,}0875$ ($\displaystyle p = 0{,}0071$, $\displaystyle \beta_{\text{std}} = +0{,}4567$). Kontrol struktural yang menunjukkan minimnya bantalan kerja informal tani di wilayah perkotaan/industri.
  3. **Porsi Siswa SMK (`Rasio_Vokasi_SMK`)**: $\displaystyle \hat{\beta} = +0{,}0797$ ($\displaystyle p = 0{,}0359$, $\displaystyle \beta_{\text{std}} = +0{,}2572$). Menambah porsi siswa SMK tanpa kecocokan industri justru menaikkan pengangguran terdidik.
- **Efek Moderasi (`Rasio_Vokasi_SMK x Share_Modern_Sector`, $\displaystyle p = 0{,}0338$)**: Dampak +1% porsi SMK naik dari `+0,014 pp` di daerah agraris (P10, 59,1% non-tani, belum nyata) menjadi **`+0,082 pp`** di daerah menengah (P50, 76,3% non-tani) hingga **`+0,165 pp`** di daerah perkotaan (P90, 97,3% non-tani).
- **Ketahanan 6 Model di Excel (Konvensi Stata `xtreg, fe` + LSDV)**: Seluruh 6 spesifikasi (`REM_Time_Clustered_Utama`, `REM_Time_Interaksi_Moderasi`, `TWFE_Clustered`, `FEM1_Clustered`, `CEM_Time_Clustered`, `TWFE_TPT_Umum`) tersedia di sheet `Model_Coefficients` tanpa artefak $\displaystyle R^2$ negatif (`TWFE`: `R2_Overall = 21,8%`, `R2_Between = 31,3%`, `R2_LSDV_Inclusive = 82,3%`; `FEM1`: `R2_LSDV_Inclusive = 69,8%`).

---

## 3. Arsitektur Data & Pembaruan Wajib di `Dashboard_DAC_Jateng.pbix`

File [Dashboard_DAC_Jateng.pbix](Dashboard_DAC_Jateng.pbix) sudah memuat fondasi *backend* (12 tabel & 80 *measures* + tema Okabe-Ito). Sebelum menyusun visual di Power BI Desktop, **Jatni wajib melakukan 3 langkah sinkronisasi backend** agar `.pbix` membaca versi bersih terbaru dari [Master_Dataset_DAC_Jateng.xlsx](Master_Dataset_DAC_Jateng.xlsx):

1. **Arahkan Ulang Path Excel & Refresh**:
   - Buka **Transformasi data > Pengaturan sumber data > Ubah sumber**, arahkan ke `Master_Dataset_DAC_Jateng.xlsx` di folder repo lokal, lalu klik **Tutup & Terapkan** (*Close & Apply*).
   - Periksa Power Query `Fact_Panel_Jateng` (70 kolom bersih, tanpa `TK_Industri`/`Unit_Industri`), `Dim_Klaster_KabKota` (41 kolom + kolom bantu PQ `Label_Klaster_Singkat`, `Lokasi_Peta`, `Klaster_Sort`, `Kuadran_Sort`), `Dim_Tahun` (3 kolom + kolom PQ `Periode_Tahun`), `Model_Coefficients` (61 baris x 17 kolom), `Model_Diagnostics` (22 baris), dan `Macro_2025_Snapshot` (56 kolom, TPT jenjang 2025 kosong `NaN`).
2. **Kunci Model Utama & 3 Tuas Pendidikan di DAX**:
   - Pada grafik koefisien Halaman 2, filter `Model_Coefficients[Model_ID] = "REM_Time_Clustered_Utama"` dan `Is_Predictor = TRUE` (tidak perlu menempatkan tombol pemilih 5 model di kanvas agar kanvas tidak penuh; 5 model lain cukup untuk pembuktian di Excel/Paper).
   - Pada simulator Halaman 2, gunakan **3 slider kebijakan pendidikan saja**: `Slider_Delta_RLS`, `Slider_Delta_APS`, dan `Slider_Delta_Vokasi` (sembunyikan/nolkan `Slider_Delta_Modern` karena struktur ekonomi non-tani merupakan variabel kontrol dasar daerah, bukan tuas kebijakan Dinas Pendidikan).
   - Gunakan matriks kovarians eksak `3x3` pada `[RLS, APS_16_18, Rasio_Vokasi_SMK]` untuk menghitung galat standar CI 95% simulasi (`[[0.28991827, -0.00252985, 0.00000460], [-0.00252985, 0.00088688, -0.00052100], [0.00000460, -0.00052100, 0.00141962]]`).
3. **Pastikan Batas Kuadran Dinamis**:
   - Nilai garis median bersih adalah `SI_Supply = 39,14` dan `SI_Demand = 40,16` (otomatis terhitung jika memakai `MEDIAN(Dim_Klaster_KabKota[SI_Supply])` dan `MEDIAN(Dim_Klaster_KabKota[SI_Demand])`).

---

## 4. Pedoman Bahasa Kanvas & Estetika Visual

1. **Bahasa Mudah Dipahami (Anti-Jargon di Judul)**:
   - Ganti istilah teknis berat pada judul/subjudul kanvas dengan bahasa lugas: gunakan *"Pengangguran Lulusan SMA/SMK & Kuliah"* alih-alih *"Y1 TPT Terdidik"*, *"Pekerja Non-Pertanian"* alih-alih *"Share Modern Sector"*, *"Lama Sekolah Penduduk (RLS)"*, *"Porsi Siswa SMK"*, *"Contoh Kelompok / Medoid"*, dan *"Kisaran Hasil yang Mungkin (95%)"*.
2. **Palet Warna Ramah Buta Warna (Okabe-Ito)**:
   - Tema JSON tersimpan di `artifacts/DAC_DataSlayer4_Jateng_OkabeIto.json`.
   - `K1 = #0072B2` (Biru), `K2 = #009E73` (Hijau Kebiruan), `K3 = #D97706` (Kuning Amber), `K4 = #D55E00` (Merah Vermilion). Netral/belum nyata: `#94A3B8`.
3. **Skala Koefisien Setara (`Beta_Standardized`)**:
   - Panjang batang pada grafik faktor pemicu Halaman 2 memakai **`Beta_Standardized`** agar variabel tahun (`RLS`) dan persen (`SMK`, `Non-Tani`) sejajar secara visual, sedangkan label angka di ujung batang menampilkan **koefisien asli (`Beta_Koefisien`) + tanda signifikansi** (`***`, `**`, `ns`).

---

## 5. Blueprint Zona Aman Watermark (`1900 x 1100 px`) & Kamus Ikon Power BI

### 5.1 Aturan Zona Aman terhadap Bingkai `Watermark_Presisi_1900x1100.png`
Pemindaian piksel pada bingkai watermark panitia menunjukkan area terlarang:
- **Garis Pink Atas**: `Y = 35` s.d. `74 px` (ornamen sudut kiri-atas di `X <= 318, Y <= 149`).
- **Garis Pink Bawah**: `Y = 1020` s.d. `1058 px` (ornamen sudut kanan-bawah di `X >= 1580, Y >= 850`).
- **Garis Pink Kiri**: `X = 10` s.d. `79 px`.
- **Emblem Logo Data Slayer (Kanan Tengah)**: `X = 1700` s.d. `1862 px`, `Y = 352` s.d. `616 px`.

> [!WARNING]
> Atur seluruh ukuran dan posisi visual lewat **Format visual > Umum > Properti > Ukuran & Posisi**. Koordinat di Bagian 6 dirancang agar seluruh baris tengah berhenti di `X <= 1690` dan baris bawah berhenti di `X <= 1572` serta `Y <= 1008`, sehingga menghasilkan **0 piksel tumpang-tindih** dengan bingkai watermark maupun emblem Data Slayer.

### 5.2 Kamus Posisi Ikon Panel `Visualisasi` (UI Power BI Bahasa Indonesia)

| Nama Visual Native (UI Indonesia) | Posisi di Panel `Visualisasi` | Penggunaan pada Dashboard 2x3 |
| :--- | :--- | :--- |
| **Bagan batang bertumpuk 100%** (*100% stacked bar*) | **Baris 1, Kolom 5** | Komposisi Siswa SMK, SMA, & Madrasah Aliyah (Halaman 1 Kanan Atas) |
| **Bagan batang gugus** (*Clustered bar chart*) | **Baris 1, Kolom 3** | Faktor Paling Berpengaruh (`Beta_Standardized`) + Bilah Kesalahan CI 95% (Halaman 2) |
| **Bagan garis dan kolom gugus** (*Line & clustered column*) | **Baris 2, Kolom 6** | Pengangguran per Wilayah Eks-Karesidenan (Halaman 1 Kiri Atas) |
| **Bagan garis** (*Line chart*) | **Baris 2, Kolom 1** | Tren Pengangguran Menurut Pendidikan 2020-2024 + Rilis Umum 2025 (Halaman 1 Bawah Tengah) |
| **Bagan sebar** (*Scatter chart*) | **Baris 3, Kolom 4** | Kuadran Kesiapan Pendidikan vs Serapan Kerja (Halaman 1 Bawah Kiri) |
| **Peta isian** / **Peta bentuk** | **Baris 4 Kol 2** / **Baris 8 Kol 2** | Peta 4 Kelompok K-Medoids (PAM) Jawa Tengah - *Spotlight* (Halaman 1 Tengah Atas) |
| **Kartu (baru)** (`123` berikon petir) | **Baris 4, Kolom 5** | 4 KPI Halaman 1, Proyeksi Simulator Halaman 2, & Kartu Aksi Disdik/Disnaker |
| **Pemotong** (*Slicer* klasik) | **Baris 5, Kolom 1** | Filter Drop-down & 3 Slider Kebijakan Pendidikan (Gaya: `Nilai tunggal`) |
| **Tabel** (*Table*) | **Baris 5, Kolom 2** | Top 5 Daerah Paling Rawan (Halaman 1 Bawah Kanan) |

---

## 6. Panduan Eksekusi Drag-and-Drop Per Visual (Layout 2x3 Spotlight, 100% Native)

Referensi visual utuh 1:1 tersedia pada [Prototype_Dashboard_DAC_Jateng.html](Prototype_Dashboard_DAC_Jateng.html).

### 6.1 Halaman 1: `Peta Daerah & Kondisi Kerja` (Grid 2x3 dengan Peta Spotlight Lebar di Tengah Atas)

#### Tabel Koordinat Zona Aman Halaman 1 (`1900 x 1100 px`)

| ID | Komponen Visual Halaman 1 | Jenis Visual Native | `X` | `Y` | `Lebar` | `Tinggi` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **H1-01** | Judul & Subjudul Utama | `Sisip > Kotak teks` | `330` | `82` | `590` | `66` |
| **H1-02** | Tombol Navigasi Halaman | `Navigator halaman` | `930` | `88` | `260` | `54` |
| **H1-03** | Filter Tahun | `Pemotong` (*Drop-down*) | `1200` | `88` | `175` | `54` |
| **H1-04** | Filter Wilayah (Eks-Karesidenan) | `Pemotong` (*Drop-down*) | `1385` | `88` | `175` | `54` |
| **H1-05** | Filter Tipe Wilayah (Kab/Kota) | `Pemotong` (*Drop-down*) | `1570` | `88` | `165` | `54` |
| **H1-06** | KPI 1: Pengangguran Lulusan SMA/SMK & Kuliah | `Kartu (baru)` | `90` | `158` | `400` | `100` |
| **H1-07** | KPI 2: Porsi Siswa SMK (Sudah Hitung MA) | `Kartu (baru)` | `505` | `158` | `400` | `100` |
| **H1-08** | KPI 3: Rata-rata Upah Formal vs UMK | `Kartu (baru)` | `920` | `158` | `400` | `100` |
| **H1-09** | KPI 4: Lama Sekolah Penduduk (RLS) | `Kartu (baru)` | `1335` | `158` | `400` | `100` |
| **H1-10** | **(1,1) Kiri**: Pengangguran per Eks-Karesidenan | `Bagan garis & kolom gugus` | `90` | `270` | `430` | `370` |
| **H1-11** | **(1,2) Tengah SPOTLIGHT**: Peta 4 Kelompok PAM (35 Kab/Kota) | `Peta isian` / `Peta bentuk` | `534` | `270` | `712` | `370` |
| **H1-12** | **(1,3) Kanan**: Porsi Siswa SMK, SMA, & Madrasah (MA) | `Bagan batang bertumpuk 100%` | `1260` | `270` | `430` | `370` |
| **H1-13** | **(2,1) Bawah Kiri**: Kesiapan Pendidikan vs Serapan Kerja | `Bagan sebar` (*Scatter*) | `90` | `654` | `484` | `354` |
| **H1-14** | **(2,2) Bawah Tengah**: Tren Pengangguran 2020-2025 | `Bagan garis` (*Line chart*) | `589` | `654` | `484` | `354` |
| **H1-15** | **(2,3) Bawah Kanan**: Ringkasan Utama & 5 Daerah Paling Rawan | `Kartu (baru)` + `Tabel` Top 5 | `1088` | `654` | `484` | `354` |

#### Resep Field Drag-and-Drop Halaman 1:
1. **Header (`H1-01` s.d. `H1-05`)**: Judul **"Mengapa Lulusan SMA/SMK dan Kuliah di Jawa Tengah Sulit Terserap Kerja?"** (`14 pt Bold`) + subjudul *"Pengangguran lulusan menengah-tinggi mencapai 2,16 kali lipat lulusan SD/SMP (6,36% dibanding 2,94%) di 35 daerah."* Filter: `Dim_Tahun[Periode_Tahun]`, `Dim_Klaster_KabKota[Eks_Karesidenan]`, `Dim_Klaster_KabKota[Tipe_Wilayah]`.
2. **4 Kartu KPI (`H1-06` s.d. `H1-09`)**: Gunakan `Kartu (baru)` dengan *Data* = `KPI1_TPT_Terdidik_Avg` (`6,36%`), `KPI2_Rasio_Vokasi_SMK_Avg` (`56,0%`), `KPI3_Wage_to_UMK_Avg` (`102,8%`), `KPI4_RLS_Avg` (`8,12 thn`) + masing-masing `[KPI*_Subtitle_Dynamic]` pada *Label referensi*.
3. **Pengangguran per Eks-Karesidenan (`H1-10`)**: Sumbu X = `Eks_Karesidenan`; Kolom = `TPT_Dasar` (`#94A3B8`), `TPT_Menengah` (`#D97706`), `TPT_Tinggi` (`#0072B2`); Garis = `Y1_TPT_Terdidik` (`#D55E00`). Urutkan menurun menurut `Y1_TPT_Terdidik` (Banyumas & Pekalongan di kiri).
4. **Peta 4 Kelompok PAM - Spotlight (`H1-11`)**: Lokasi = `Lokasi_Peta` (untuk `Peta isian`) atau `Kode_BPS` + TopoJSON Jateng (untuk `Peta bentuk`); Legenda = `Label_Klaster_Singkat` (K1 `#0072B2`, K2 `#009E73`, K3 `#D97706`, K4 `#D55E00`); Tooltip = `Nama_Medoid_Rujukan`, `Y1_TPT_Terdidik`, `Rasio_Vokasi_SMK`, `Mahalanobis_MCD_D2`, `Outlier_Robust_MCD`.
5. **Porsi Siswa SMK, SMA, & MA (`H1-12`)**: Sumbu Y = `Nama_KabKota` (saring Top 6 berdasarkan `Pangsa_Murid_MA` tertinggi: Kudus, Demak, Jepara, Pati, Rembang, Grobogan); Sumbu X = `Rasio_Vokasi_SMK` (`#D55E00`), `Pangsa_Murid_SMA` (`#0072B2`), `Pangsa_Murid_MA` (`#009E73`); Tooltip tampilkan `Rasio_Vokasi_Tanpa_MA` agar koreksi bias MA terlihat langsung.
6. **Kuadran Pendidikan vs Serapan Kerja (`H1-13`)**: Detail = `Nama_KabKota`; X = `Quad_SI_Supply_Val`; Y = `Quad_SI_Demand_Val`; Legenda = `Label_Klaster_Singkat`; Ukuran = `KPI1_TPT_Terdidik_Avg`. Pasang garis konstan X = `39,14` dan Y = `40,16` (putus-putus abu tua).
7. **Tren Pengangguran 2020-2025 (`H1-14`)**: Sumbu X = `Tahun`; Sumbu Y = `TPT_Menengah` (`#D97706`), `Y1_TPT_Terdidik` (`#D55E00`), `TPT_Tinggi` (`#0072B2`), `TPT_Umum` (`#0F172A`, dilengkapi titik rilis 2025 `4,41%` dari `Macro_2025_Snapshot`), `TPT_Dasar` (`#94A3B8` putus-putus).
8. **Ringkasan & 5 Daerah Paling Rawan (`H1-15`)**: Gabungkan `Kartu (baru)` narasi `[Narrative_Page1_Insight]` di atas (`H = 115 px`) dan `Tabel` Top 5 `Y1_TPT_Terdidik` di bawah (`H = 230 px`: `Nama_KabKota`, `Klaster_ID`, `Y1_TPT_Terdidik`, `Rasio_Vokasi_SMK`, `Mahalanobis_MCD_D2` -> Brebes, Cilacap, Tegal, Pemalang, Banjarnegara).

### 6.2 Halaman 2: `Faktor Pemicu & Simulasi Kebijakan` (Grid 2x3 Simetris)

#### Tabel Koordinat Zona Aman Halaman 2 (`1900 x 1100 px`)

| ID | Komponen Visual Halaman 2 | Jenis Visual Native | `X` | `Y` | `Lebar` | `Tinggi` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **H2-01** | Judul & Subjudul Halaman 2 | `Sisip > Kotak teks` | `330` | `82` | `520` | `66` |
| **H2-02** | Tombol Navigasi Halaman | `Navigator halaman` | `860` | `88` | `260` | `54` |
| **H2-03** | Filter Kelompok (Default: `Klaster 4`) | `Pemotong` (*Drop-down*) | `1130` | `88` | `210` | `54` |
| **H2-04** | Filter Daerah (Kab/Kota) | `Pemotong` (*Drop-down*) | `1350` | `88` | `195` | `54` |
| **H2-05** | Lencana Contoh Kelompok (Medoid) | `Kartu (baru)` | `1555` | `88` | `180` | `54` |
| **H2-06** | **(1,1)**: Faktor Paling Berpengaruh (`Beta_Standardized`) | `Bagan batang gugus` | `90` | `160` | `524` | `420` |
| **H2-07** | **(1,2)**: Peta Urgensi: Pengangguran vs Arah Tren 2020-2024 | `Bagan sebar` (*Scatter*) | `628` | `160` | `524` | `420` |
| **H2-08** | **(1,3)**: Perbandingan Daerah vs Medoid vs Jateng | `Bagan batang gugus` | `1166` | `160` | `524` | `420` |
| **H2-09a** | **(2,1a)** Slider 1: Tambah Lama Sekolah (`RLS`, -0,5 s.d. +2,0 thn) | `Pemotong` (`Nilai tunggal`) | `90` | `594` | `484` | `130` |
| **H2-09b** | **(2,1b)** Slider 2: Anak Sekolah 16-18 Thn (`APS`, -5 s.d. +15 pp) | `Pemotong` (`Nilai tunggal`) | `90` | `736` | `484` | `130` |
| **H2-09c** | **(2,1c)** Slider 3: Atur Ulang Porsi SMK (`Vokasi`, -15 s.d. +15 pp) | `Pemotong` (`Nilai tunggal`) | `90` | `878` | `484` | `130` |
| **H2-10** | **(2,2)**: Perkiraan Pengangguran Setelah Kebijakan + CI 95% | `Kartu (baru)` + Batang Kontribusi | `589` | `594` | `484` | `414` |
| **H2-11** | **(2,3)**: Langkah Aksi Terukur (Strip Target + 2 Instansi + Fokus) | `Kartu (baru)` bertumpuk | `1088` | `594` | `484` | `414` |

#### Resep Field Drag-and-Drop Halaman 2:
1. **Filter Default Fokus Zona Rawan (`H2-03` s.d. `H2-05`)**: Setel nilai awal `fKlaster` ke **`Klaster 4: Zona Rawan Kerja`** (12 kabupaten, Medoid **`Kab. Purbalingga`**) agar halaman langsung menampilkan kasus prioritas utama saat dibuka juri.
2. **Faktor Paling Berpengaruh (`H2-06`)**: Filter visual ke `Model_ID = "REM_Time_Clustered_Utama"` dan `Is_Predictor = TRUE`. Sumbu Y = `Label_Tampilan`; Sumbu X = `Beta_Standardized` (warna kondisional: hijau `#009E73` jika menurunkan signifikan, oranye-merah `#D55E00` jika menaikkan signifikan, abu `#94A3B8` jika belum nyata); Label data kustom = `Beta_Koefisien` + bintang signifikansi (`RLS = -1,772***`, `Non-Tani = +0,087***`, `SMK = +0,080**`). Tambahkan catatan kaki ringkas: `R2 Total 48,7% · Antardaerah 49,9% · Interaksi SMK x Non-Tani p = 0,034 (+0,165 poin di wilayah urban)`.
3. **Peta Urgensi: Pengangguran vs Arah Tren 2020-2024 (`H2-07`)**: Pakai `Bagan sebar` (*Scatter*) native dengan Detail = `Dim_Klaster_KabKota[Nama_KabKota]`, Sumbu X = `Y1_TPT_Terdidik` (garis konstan rata-rata Jateng `6,36%`), Sumbu Y = `Slope_TPT_Terdidik` (garis konstan `0,00` poin/thn), Legenda = `Label_Klaster_Singkat`, Tooltip = `u_i_REM` (selisih dari prediksi model). Langsung memisahkan 7 daerah **Darurat** (tinggi & makin naik: Cilacap, Brebes, Pemalang, Banjarnegara, Batang, Banyumas, Wonosobo) vs daerah **Mulai Pulih** (`Kendal -1,00 poin/thn`).
4. **Perbandingan Daerah vs Medoid vs Jateng (`H2-08`)**: Bandingkan 6 indikator kunci (`Y1_TPT_Terdidik`, `SI_Supply`, `SI_Demand`, `Rasio_Vokasi_SMK`, `Share_Modern_Sector`, `Wage_to_UMK_Pct`) untuk **Pilihan** (`#0072B2`), **Medoid Kelompok** (`#009E73`), dan **Rata-rata Jateng** (`#64748B`).
5. **3 Tuas Kebijakan Pendidikan (`H2-09a/b/c`)**: Gunakan 3 visual `Pemotong` klasik bergaya **`Nilai tunggal`** (`Single value`): `Slider_Delta_RLS`, `Slider_Delta_APS`, dan `Slider_Delta_Vokasi`. Sertakan catatan ruang lingkup: faktor struktur ekonomi (pekerja non-tani dan PDRB) dijaga tetap sebagai kondisi dasar daerah.
6. **Perkiraan Setelah Kebijakan (`H2-10`)**: Tampilkan `Kondisi Saat Ini` (`8,52%` untuk K4), `Perkiraan Setelah Kebijakan`, `Perubahan Bersih (poin)`, dan `Kisaran Hasil 95%` dari matriks kovarians eksak `3x3`, ditambah rincian sumbangan masing-masing tuas (RLS, APS, SMK).
7. **Langkah Aksi Pemprov & Pemkab/Pemkot (`H2-11`)**: Susun 3 blok ringkas agar padat tanpa ruang kosong: (a) **Strip Target Terukur** di atas (jarak ke target RLS `8,50` thn, porsi SMK vs Jateng, jumlah daerah `< UMK` & tren naik), (b) **2 Kartu Instansi** berformat poin konkret (Atas: Disdik Prov. Jateng, Bawah: Disnaker & Bappeda Kab/Kota), dan (c) **Footer Fokus & Percontohan** (3 daerah prioritas tertinggi + daerah rujukan turun tercepat seperti `Kendal -1,00/thn`).

---

## 7. Sinkronisasi Slicer & Interaksi Visual Power BI

1. **Sinkronisasi Slicer**: Aktifkan **Lihat > Sinkronkan pemotong**. Sinkronkan `Dim_Tahun` lintas halaman bila diperlukan, namun biarkan filter `Nama_KabKota` di Halaman 2 lokal pada Halaman 2 agar Peta Halaman 1 selalu utuh 35 kabupaten/kota saat kembali.
2. **Mode *Cross-Filtering* Penuh**: Buka **File > Opsi > File Saat Ini > Pengaturan laporan** -> centang **Ubah interaksi default visual dari penyorotan silang menjadi pemfilteran silang** agar klik kabupaten di Peta langsung memfilter penuh 4 kartu KPI, tren, dan ringkasan.

---

## 8. Checklist Kepatuhan Submisi (Anti-Diskualifikasi Guidebook Hal. 5-6)

- [x] **Reproduksi Analisis dari Nol**: [Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb) mereproduksi seluruh pipeline dari raw JSON BPS dengan `assert` lolos 100%.
- [x] **Dataset Bersih 6 Sheet**: [Master_Dataset_DAC_Jateng.xlsx](Master_Dataset_DAC_Jateng.xlsx) bebas `X6`, bebas `R2` negatif, TPT jenjang 2025 bersih `NaN`, metadata bersih (`Author/Creator = azmi`).
- [x] **Prototipe 1900 x 1100 Terverifikasi**: [Prototype_Dashboard_DAC_Jateng.html](Prototype_Dashboard_DAC_Jateng.html) lolos uji klik interaktif dan uji visual tanpa tumpang-tindih label.
- [x] **Backend DataModel `.pbix` Sinkron & Terverifikasi**: [Dashboard_DAC_Jateng.pbix](Dashboard_DAC_Jateng.pbix) sudah direfresh penuh ke dataset bersih PAM `k = 4` (tanpa `X6`), `REM_Time_Clustered_Utama`, 3 tuas pendidikan + kovarians 3x3, `Pangsa_Murid_SMA`, `u_i_REM`, lolos verifikasi live DAX 0 error.
- [ ] **Visual Native Halaman 1 & Halaman 2**: Bangun seluruh visual native di [Dashboard_DAC_Jateng.pbix](Dashboard_DAC_Jateng.pbix) sesuai koordinat Zona Aman Bagian 6, dan pasang `Watermark_Presisi_1900x1100.png` (`Pas`, Transparansi `0%`).
- [ ] **Publikasi & Paket Submisi Final**: Uji tautan *Publish to Web* di jendela *Incognito*, ekspor `DAC_NamaTim.pdf`, lengkapi **Surat Orisinalitas Karya**, dan bungkus `.pbix` + `.xlsx` + `README_Akses_Juri.txt` ke `DAC_NamaTim.zip` (< 100 MB).
