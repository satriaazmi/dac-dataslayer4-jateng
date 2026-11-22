# AI Agent Handoff Document - DAC Data Slayer 4.0 (Jawa Tengah, Sub-Tema 4)

Dokumen ini adalah acuan wajib bagi AI agent lain (Claude, Codex, Gemini, Cursor, dll.) yang melanjutkan pengerjaan proyek ini. Baca seluruh keputusan terkunci di bawah ini sebelum mengubah data, notebook, PRD, Power BI, atau prototipe.

---

## 1. Ringkasan Proyek & Status Terkini

- **Kompetisi**: Dashboard Analytics Competition (DAC) Data Slayer 4.0 (HMSD Telkom University Purwokerto & Pojok Statistik).
- **Sub-Tema**: Sub-Tema 4 (*Pendidikan untuk Masa Depan Dunia Kerja*).
- **Lokus & Periode**: 35 Kabupaten/Kota Provinsi Jawa Tengah, panel seimbang 5 tahun (`2020-2024`, `N x T = 175` baris, 0 nilai kosong) + snapshot makro `2025` (`35` baris).
- **Sumber Data**: Portal resmi `https://jateng.bps.go.id` (berkas mentah JSON tersimpan di `artifacts/raw_bps/`).
- **Status Selesai**:
  1. Audit data mentah & pembersihan selesai (`X6` dieksklusi, label sektor sekunder dikoreksi, TPT jenjang 2025 bersih `NaN`).
  2. Notebook reproduksi penuh dari nol ([Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb)) berisi 10 sel dengan `assert` ketat (menghasilkan `Master_Dataset_DAC_Jateng.xlsx` langsung dari raw JSON BPS).
  3. Dataset final bersih 6 *sheet* ([Master_Dataset_DAC_Jateng.xlsx](Master_Dataset_DAC_Jateng.xlsx)) sudah tervalidasi dengan metadata bersih (`Author = azmi`, `Creator = azmi`).
  4. Prototipe HTML interaktif 1900 x 1100 px ([Prototype_Dashboard_DAC_Jateng.html](Prototype_Dashboard_DAC_Jateng.html)) sudah 100% sinkron dengan PAM `k = 4` bersih, model tunggal `REM + Time Dummies`, bahasa non-teknis, dan lolos uji klik Playwright (`0` console error, `0` em dash, `0` tumpang-tindih label).
  5. File Power BI distandarisasi ke **`Dashboard_DAC_Jateng.pbix`** (versi `.pbip` lama diarsipkan lokal di `artifacts/pbip_archive/` yang masuk `.gitignore`) dan **backend DataModel-nya sudah disinkronkan serta di-refresh penuh** terhadap `Master_Dataset_DAC_Jateng.xlsx` bersih (`PAM k = 4`, `REM_Time_Clustered_Utama`, 3 tuas pendidikan + kovarians 3x3, `Pangsa_Murid_SMA`, `u_i_REM`, lolos verifikasi live DAX 0 error).
  6. PRD final terpadu ([PRD_DAC_DataSlayer4.md](PRD_DAC_DataSlayer4.md)) sudah menggabungkan metodologi bersih + layout 2x3 spotlight + koordinat Zona Aman Watermark (`1900 x 1100 px`) + kamus ikon UI Power BI Bahasa Indonesia + resep drag-and-drop.
- **Status Belum Selesai (Eksekusi Frontend Power BI Desktop oleh Tim / Jatni)**:
  1. Pembangunan 100% Visualisasi Native Power BI pada Halaman 1 & Halaman 2 di `Dashboard_DAC_Jateng.pbix` sesuai tabel koordinat Zona Aman di `PRD_DAC_DataSlayer4.md` Bagian 6 + pasang `Watermark_Presisi_1900x1100.png` (`Pas`, Transparansi `0%`).
  2. Jika suatu saat perlu refresh ulang di laptop lain, cukup ubah path lokal di **Pengaturan sumber data** ke `Master_Dataset_DAC_Jateng.xlsx` (skema kolom & DAX sudah bersih 100%).
  3. *Publish to Web* (verifikasi di jendela Incognito), ekspor `DAC_NamaTim.pdf`, siapkan `README_Akses_Juri.txt`, Surat Orisinalitas Karya, dan `DAC_NamaTim.zip` (< 100 MB).

---

## 2. Keputusan Metodologi Terkunci (DILARANG Diubah Sepihak)

### 2.1 Pembersihan Data & Transparansi
1. **DILARANG memasukkan kembali Tabel BPS 2695 (`TK_Industri`, `Unit_Industri`, `Ln_TK_Industri`)**:
   - Data mentah BPS menunjukkan lonjakan total tenaga kerja industri 5,75x dalam 5 tahun (644 ribu di 2020 -> 3,70 juta di 2025) serta lonjakan/penurunan 10x berulang pada jumlah unit industri di banyak kabupaten tanpa catatan perubahan cakupan.
   - Akibatnya, `SI_Demand` bersih dibangun dari **2 komponen**: `Norm_Share_Modern_Sector` + `Norm_Wage_to_UMK_Pct` (median bersih `SI_Supply = 39,1365`, `SI_Demand = 40,1639`).
2. **Penamaan Sektor Sakernas (Tabel 1879)**:
   - Gunakan `Pekerja_Sektor_Sekunder` dan `Share_Secondary_Sector` (bukan "Manufaktur murni", karena Tabel 1879 menggabungkan pertambangan, manufaktur, listrik/gas, air, dan konstruksi).
3. **Koreksi Madrasah Aliyah (MA)**:
   - `Rasio_Vokasi_SMK = Murid_SMK / (Murid_SMK + Murid_SMA + Murid_MA) * 100` (rata-rata `55,99%`, bukan `64,38%` tanpa MA).
4. **Snapshot 2025 (`Macro_2025_Snapshot`)**:
   - Kolom `TPT_Dasar`, `TPT_Menengah`, `TPT_Tinggi`, dan `Y1_TPT_Terdidik` wajib dibiarkan `NaN` (`35/35`) karena BPS belum merilis TPT menurut pendidikan tahun 2025 di level kabupaten/kota. Jangan pernah menggantinya dengan `0`.
5. **Bobot `Y1_TPT_Terdidik` & Keterbatasan Data**:
   - `Y1_TPT_Terdidik` dibobot memakai `APS_16_18` (2020-2024) dan proksi `APS_19_23` (rilis 2025) karena tidak ada tabulasi angkatan kerja per pendidikan kab/kota dari BPS.

### 2.2 Klasterisasi: K-Medoids (PAM `k = 4`, `StandardScaler`)
- **Robust MCD** ($\displaystyle \chi^2_{4; 0{,}975} = 11{,}1433$) menemukan **7 daerah berpola ekstrem** (`Kab. Cilacap`, `Kab. Brebes`, `Kota Magelang`, `Kab. Demak`, `Kota Semarang`, `Kota Salatiga`, `Kab. Tegal`), sedangkan Mahalanobis klasik gagal mendeteksi (0 daerah, *masking effect*).
- **K-Medoids (PAM eksak BUILD + SWAP, `k = 4`, Euclidean pada `StandardScaler`)** dikunci (bukan K-Means) agar pusat setiap kelompok berupa **kabupaten/kota nyata (*Medoid*)** yang tahan terhadap tarikan 7 pencilan tersebut.
- Metrik validitas PAM bersih: **`Silhouette = 0,3122`** (naik dari `0,2385` sebelum pembersihan `X6`), **`DBI = 0,9476`** (< 1,0), **`CH = 23,07`**.
- **Profil 4 Kelompok & Medoid Nyata**:
  - **Klaster 1 (5 daerah) - Medoid `Kota Surakarta` (`3372`)**: *Kota Jasa & Kampus* (`SI_Supply = 80,85`, `SI_Demand = 75,04`, `Y1 = 4,98%`, `SMK = 53,48%`).
  - **Klaster 2 (11 daerah) - Medoid `Kab. Semarang` (`3322`)**: *Sabuk Industri Seimbang* (`SI_Supply = 46,51`, `SI_Demand = 41,94`, `Y1 = 5,15%`, `SMK = 58,31%`).
  - **Klaster 3 (7 daerah) - Medoid `Kab. Jepara` (`3320`)**: *Basis Madrasah & Semi-Agraris* (`SI_Supply = 36,58`, `SI_Demand = 40,35`, `Y1 = 5,55%`, `SMK = 43,96%`).
  - **Klaster 4 (12 daerah) - Medoid `Kab. Purbalingga` (`3303`)**: *Zona Rawan Kerja* (`SI_Supply = 27,32`, `SI_Demand = 34,53`, `Y1 = 8,52%`, `SMK = 61,93%`).

### 2.3 Regresi Data Panel: 1 Model Utama Kanvas + 5 Ketahanan di Excel
- **Seleksi Model (2 Uji Baku)**:
  - Uji Chow (`Pooled + Time` vs `TWFE`): `F = 6,7697, p = 5,55e-16` -> Tolak Pooled OLS.
  - Uji Hausman (`TWFE` vs `REM + Time`): `chi2 = 5,3429, p = 0,6182` -> Kunci **1 model utama pada kanvas: `REM_Time_Clustered_Utama`** (`REM + Time Dummies`, **Entity-Clustered Robust SE / Arellano**).
  - Daya jelas model utama: `R2_Overall = 48,68%`, `R2_Between = 49,94%`, `R2_Within = 46,18%`. Pesaran CD setelah Time Effects = `-1,30 (p = 0,1944)`.
- **Koefisien Utama (`REM_Time_Clustered_Utama`)**:
  - `RLS`: `-1,7722*** (SE 0,5384, p = 0,0012, Beta_std = -0,9093)`
  - `Share_Modern_Sector`: `+0,0875*** (SE 0,0321, p = 0,0071, Beta_std = +0,4567)`
  - `Rasio_Vokasi_SMK`: `+0,0797** (SE 0,0377, p = 0,0359, Beta_std = +0,2572)`
  - `APS_16_18`: `-0,0103 (ns)`, `STR_SMK`: `-0,0279 (ns)`, `Wage_to_UMK_Pct`: `+0,0055 (ns)`, `Ln_PDRB_PerKapita`: `+1,0208 (ns)`.
- **Efek Moderasi (`REM_Time_Interaksi_Moderasi`)**:
  - Interaksi `Rasio_Vokasi_SMK x Share_Modern_Sector`: `gamma = +0,3950, p = 0,0338`.
  - Efek marjinal `+1% SMK`: `P10 = +0,014` -> `P25 = +0,047` -> `P50 = +0,082` -> `P75 = +0,121` -> `P90 = +0,165`.
- **Ketahanan Multi-Model di Excel**:
  - `Model_Coefficients` memuat **6 model (61 baris)** dan `Model_Diagnostics` memuat **22 uji**. Seluruh model Fixed Effects memakai konvensi **Stata `xtreg, fe`** (`R2_Overall`, `R2_Between`, `R2_Within` semuanya positif) ditambah kolom `R2_LSDV_Inclusive` (`TWFE = 82,29%`, `FEM1 = 69,83%`).
- **Simulator Kebijakan (3 Tuas Pendidikan Murni)**:
  - Hanya 3 slider: `RLS` (`-0,5 s.d. +2,0 thn`), `APS_16_18` (`-5 s.d. +15 pp`), dan `Rasio_Vokasi_SMK` (`-15 s.d. +15 pp`). Variabel `Share_Modern_Sector` & `Ln_PDRB_PerKapita` dijaga konstan sebagai kondisi dasar ekonomi daerah.
  - Matriks kovarians eksak `3x3` untuk CI 95% simulasi (`[RLS, APS_16_18, Rasio_Vokasi_SMK]`):
    `[[0.28991827, -0.00252985, 0.00000460], [-0.00252985, 0.00088688, -0.00052100], [0.00000460, -0.00052100, 0.00141962]]`.

---

## 3. Tata Letak & Aturan Desain Kanvas (`1900 x 1100 px`)

- **Halaman 1 (`Peta Daerah & Kondisi Kerja`)**:
  - Baris 1: 4 Kartu KPI (`Y = 158..258`, dengan sparkline 2020-2024).
  - Baris 2 (Asimetris Spotlight, `Y = 270..640`, `X = 90..1690`): Kiri = Pengangguran per Eks-Karesidenan | **Tengah Lebar = Peta 4 Kelompok K-Medoids (PAM)** | Kanan = Porsi Siswa SMK, SMA, & MA (Top 6 Basis MA).
  - Baris 3 (3 Kolom Setara, `Y = 654..1008`, `X = 90..1572`): Kiri = Kuadran Kesiapan Pendidikan vs Serapan Kerja | Tengah = Tren Pengangguran 2020-2025 | Kanan = Ringkasan Utama & Top 5 Daerah Paling Rawan.
- **Halaman 2 (`Faktor Pemicu & Simulasi Kebijakan`)**:
  - Default filter: `Klaster 4: Zona Rawan Kerja` (12 kabupaten, Medoid `Kab. Purbalingga`).
  - Baris 1 (`Y = 160..580`, `X = 90..1690`): Faktor Paling Berpengaruh (`Beta_Standardized` + label `Beta` asli + catatan interaksi SMK x Non-Tani `p = 0,034`) | Peta Urgensi: Pengangguran vs Arah Tren 2020-2024 (`Y1_TPT_Terdidik` vs `Slope_TPT_Terdidik`) | Perbandingan Daerah vs Medoid Kelompok vs Jateng.
  - Baris 2 (`Y = 594..1008`, `X = 90..1572`): 3 Tuas Pendidikan (RLS, APS, SMK) | Perkiraan Pengangguran + CI 95% + Kontribusi Tuas | Langkah Aksi Terukur (Strip Target RLS/SMK/UMK + 2 Kartu Poin Aksi Disdik & Disnaker + Footer Fokus & Rujukan).
- **Zona Aman Watermark**: Hindari garis pink atas (`Y 35..74`), garis pink bawah (`Y 1020..1058`), garis kiri (`X 10..79`), sudut kanan-bawah (`X >= 1580, Y >= 850`), dan emblem Data Slayer kanan-tengah (`X 1700..1862, Y 352..616`).

---

## 4. Aturan Kualitas & Kebersihan Repositori

1. **Bahasa Dashboard**: Gunakan bahasa yang mudah dipahami pembaca awam di seluruh judul, label, dan narasi kanvas (tanpa tanda hubung panjang, tanpa jargon statistik mentah di judul).
2. **Metadata Dokumen**: Setiap file `.xlsx`, `.docx`, atau `.pdf` yang dibuat/diubah wajib memiliki `Author = "azmi"`, `Creator = "azmi"`, dan mengosongkan `Comments`, `Description`, `Keywords`, `Subject`.
3. **Kebersihan Root**: Jangan meninggalkan file uji coba/screenshot sementara di direktori root. Letakkan file arsip lokal non-Git di `artifacts/` yang terdaftar di `.gitignore`.
4. **Reproduksi Notebook**: Jika ada perubahan angka, edit sumber mentah atau jalankan ulang `Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb` hingga seluruh `assert` lolos 100%; jangan mengedit `Master_Dataset_DAC_Jateng.xlsx` secara manual.
