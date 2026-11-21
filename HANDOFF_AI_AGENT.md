# Handoff Guide untuk AI Agent Lain

Dokumen ini adalah ringkasan status terakhir proyek **DAC Data Slayer 4.0 (35 Kabupaten/Kota Provinsi Jawa Tengah)** agar AI agent mana pun yang membantu anggota tim bisa langsung melanjutkan pekerjaan secara konsisten tanpa mengulang audit dari nol atau membatalkan keputusan yang sudah dikunci.

---

## 1. Konteks Kompetisi & Aturan Wajib
- **Lomba**: Dashboard Analytics Competition (DAC) Data Slayer 4.0 (HMSD Telkom University Purwokerto & Pojok Statistik).
- **Sub-Tema**: Sub-Tema 4 (*Pendidikan untuk Masa Depan Dunia Kerja*).
- **Bobot Penyisihan**: Kesesuaian Tema & Informasi (30%), Desain & Visualisasi (30%), Analisis Data (40%). Babak penyisihan tidak menyertakan paper, sehingga kanvas dashboard wajib bisa dipahami mandiri.
- **Spesifikasi Wajib (Anti-Diskualifikasi)**:
  - Ukuran kanvas tepat **1900 x 1100 px**, maksimal **2 halaman**.
  - Platform final: **Microsoft Power BI Desktop** (untuk submisi wajib di-Save As menjadi single `.pbix` Import Mode di dalam `DAC_NamaTim.zip` < 100 MB + ekspor `DAC_NamaTim.pdf`, bukan folder `.pbip`).
  - Wajib pasang watermark resmi (`https://data-slayer.com/watermark`) dan lampirkan **Surat Orisinalitas Karya** bertanda tangan (`https://data-slayer.com/orisinalitas`).

---

## 2. Sumber Kebenaran Tunggal (Single Source of Truth)
Semua angka pada dashboard, notebook, dan laporan mengacu ke **`Master_Dataset_DAC_Jateng.xlsx`** (6 sheet, 0 missing values pada panel utama):

1. `Fact_Panel_Jateng` (`175 x 68`): panel seimbang 35 kab/kota x 5 tahun (2020-2024), termasuk `Fitted_REM`, `u_i_REM`, dan `Resid_REM` dengan identitas tepat `Fitted_REM + u_i_REM + Resid_REM == Y1_TPT_Terdidik`.
2. `Dim_Klaster_KabKota` (`35 x 41`): rata-rata 5 tahun, slope tren, `Mahalanobis_MCD_D2`, `Outlier_Robust_MCD`, `Klaster_ID` (K-Means `k = 4`), `Nama_Medoid_Rujukan` (contoh terdekat centroid), `Kuadran_Supply_Demand`, `Rekomendasi_Disdik`, `Rekomendasi_Disnaker`, dan `u_i_REM`.
3. `Dim_Tahun` (`5 x 3`): dimensi waktu 2020-2024.
4. `Model_Coefficients` (`25 x 16`): koefisien untuk 2 spesifikasi (`REM_Time_Clustered_Utama` dan `REM_Time_Interaksi_Moderasi`) termasuk `Beta_Standardized` dan `Std_Error_Robust` (Entity-Clustered Arellano).
5. `Model_Diagnostics` (`17 x 6`): Uji Chow, Uji Hausman, metrik K-Means `k = 4`, VIF, dan uji asumsi residual.
6. `Macro_2025_Snapshot` (`35 x 56`): rilis makro 2025 parsial (`TPT_Dasar`, `TPT_Menengah`, `TPT_Tinggi`, `Y1_TPT_Terdidik` sengaja `NaN` karena belum rilis).

---

## 3. Keputusan Metodologi yang SUDAH TERKUNCI (Jangan Diubah Sepihak)

### A. Pembersihan & Audit Data
- **Eksklusi Tabel BPS 2695 (`TK_Industri` & `Unit_Industri`)**: Dibuang total dari `SI_Demand` dan regresi utama. Audit live ke portal BPS membuktikan total tenaga kerja industri melompat 5,75x (644 ribu di 2020 -> 3,70 juta di 2025) dan unit industri jatuh-naik 10x berulang antar tahun tanpa catatan metodologi. Jangan masukkan kembali variabel `X6` ke indeks atau regresi.
- **Label Sektor Sakernas (Tabel 1879)**: Kolom pekerja industri pada Tabel 1879 adalah gabungan pertambangan, manufaktur, listrik/gas, air/limbah, dan konstruksi. Gunakan label **`Pekerja_Sektor_Sekunder` / `Share_Secondary_Sector`**, jangan sebut manufaktur murni.
- **Definisi Sub-Indeks (Normalisasi Min-Max Pooled 175 observasi)**:
  - `SI_Supply` = rata-rata 3 komponen (`Norm_RLS`, `Norm_HLS`, `Norm_APS_16_18`). `Rasio_Vokasi_SMK` dipisah agar bebas sirkularitas.
  - `SI_Demand` = rata-rata 2 komponen bersih (`Norm_Share_Modern_Sector`, `Norm_Wage_to_UMK_Pct`).
  - Batas tengah kuadran memakai median `Dim_Klaster_KabKota`: **`SI_Supply = 39,14`** dan **`SI_Demand = 40,16`**.
- **Bobot `Y1_TPT_Terdidik`**: Menggunakan bobot proksi partisipasi sekolah (`APS_16_18` dan `APS_19_23` 2025) karena tabulasi silang jumlah angkatan kerja per jenjang pendidikan tingkat kab/kota tidak tersedia di tabel dinamis maupun publikasi BPS Jateng. Tulis transparan di paper/metodologi.
- **Koreksi Bias Madrasah Aliyah (MA)**: `Rasio_Vokasi_SMK = Murid_SMK / (Murid_SMK + Murid_SMA + Murid_MA) * 100%` (menurunkan rata-rata dari `64,38%` menjadi `55,99%`).
- **Snapshot 2025**: Hanya tampilkan indikator yang asli rilis 2025 (`TPT_Umum`, `RLS`, `HLS`, `APS`, `Upah_Formal`, `UMK`, `PDRB`). Jangan hitung tren 2024-2025 untuk kolom SMA/MA/Upah_Buruh yang memakai `ffill()` dari 2024.

### B. Klasterisasi (`K-Means k = 4`, `StandardScaler`)
- Menggantikan K-Medoids PAM `k = 4` (Silhouette `0,2385`) karena metrik K-Means `k = 4` jauh lebih kuat: **Silhouette = `0,3598`**, **DBI = `0,9227`**, **CH = `26,69`**, ukuran kelompok `[5, 14, 8, 8]`.
- Profil 4 Kelompok & Contoh Daerah Terdekat Centroid (untuk benchmarking):
  1. **Klaster 1 (`Kota Jasa & Kampus`, 5 daerah)**: Kota Semarang, Kota Surakarta (*contoh*), Kota Salatiga, Kota Magelang, Kab. Sukoharjo (`Y1 = 4,98%`).
  2. **Klaster 2 (`Sabuk Industri`, 14 daerah)**: Kab. Semarang (*contoh*), Kendal, Banyumas, Boyolali, Klaten, Karanganyar, Sragen, Purworejo, Wonogiri, Blora, Temanggung, Kab. Pekalongan, Kota Pekalongan, Kota Tegal (`Y1 = 5,46%`).
  3. **Klaster 3 (`Basis Madrasah`, 8 daerah)**: Kab. Pati (*contoh*), Kudus, Jepara, Demak, Rembang, Grobogan, Kab. Magelang, Wonosobo (`SMK = 44,9%`, `Y1 = 5,66%`).
  4. **Klaster 4 (`Zona Rawan Kerja`, 8 daerah)**: Kab. Pemalang (*contoh*), Brebes, Cilacap, Kab. Tegal, Banjarnegara, Kebumen, Batang, Purbalingga (`Y1 = 9,51%`, `SMK = 63,4%`).
- Robust Mahalanobis MCD (`D² > 11,14`) tetap dipakai untuk menandai **7 daerah berpola ekstrem** (Cilacap, Brebes, Demak, Tegal, Kota Magelang, Kota Salatiga, Kota Semarang).

### C. Regresi Data Panel & Simulator (1 Model Tunggal)
- **Pemilihan 1 model lewat 2 uji**:
  - Uji Chow (`Pooled + Time` vs `TWFE`): `F = 6,77`, `p < 0,0001`.
  - Uji Hausman (`TWFE` vs `REM + Time`): `chi2 = 5,34`, `p = 0,6182` -> kunci **1 model tunggal: `REM + Time Dummies`** (`Model_ID = REM_Time_Clustered_Utama`).
- **Standard Error**: Menggunakan **Entity-Clustered Robust SE (Arellano)** (tepat untuk panel pendek `N = 35, T = 5`; jangan kembali ke Driscoll-Kraay yang asimtotik terhadap `T`).
- **Daya Jelas**: `R² Overall = 48,7%`, `R² Between = 49,9%`, `R² Within = 46,2%`.
- **Koefisien Utama**:
  - `RLS`: `-1,772 (p = 0,001 ***)`, `Beta_Std = -0,909`
  - `Share_Modern_Sector`: `+0,088 (p = 0,007 ***)`, `Beta_Std = +0,457` *(variabel kontrol struktur non-tani)*
  - `Rasio_Vokasi_SMK`: `+0,080 (p = 0,036 **)`, `Beta_Std = +0,257`
  - `APS_16_18`: `-0,010 (ns)`, `STR_SMK`: `-0,028 (ns)`, `Wage_to_UMK_Pct`: `+0,006 (ns)`, `Ln_PDRB_PerKapita`: `+1,021 (ns)`
- **Moderasi (`REM_Time_Interaksi_Moderasi`)**: Suku interaksi `SMK x Non-Tani` signifikan (`+0,395, p = 0,034`). Efek marjinal +1% SMK naik dari `+0,014` (P10) -> `+0,082` (P50) -> `+0,165` (P90).
- **Simulator Halaman 2**: **Hanya gunakan 3 tuas kebijakan pendidikan** (`RLS`, `APS_16_18`, `Rasio_Vokasi_SMK`). Jangan jadikan `Share_Modern_Sector` atau `Ln_PDRB` sebagai slider "perluas kerja" karena sifatnya variabel kontrol struktural (tanda positif akibat hilangnya bantalan kerja informal tani). Hitung CI 95% simulasi memakai matriks kovarians 3x3 penuh:
  ```json
  [
    [0.28991827, -0.00252985, 0.00000460],
    [-0.00252985, 0.00088688, -0.00052100],
    [0.00000460, -0.00052100, 0.00141962]
  ]
  ```

---

## 4. Arsitektur Visual & Aturan Copywriting Dashboard
Acuan visual utama ada di **`Prototype_Dashboard_DAC_Jateng.html`** (1900 x 1100 px):

- **Halaman 1 (`Peta Daerah & Kondisi Kerja`)**:
  - Row 1: 4 Kartu KPI (`Pengangguran Lulusan SMA/SMK & Kuliah`, `Porsi Siswa SMK (Sudah Hitung MA)`, `Rata-rata Upah Formal vs UMK`, `Lama Sekolah Penduduk (RLS)`).
  - Row 2 (Asimetris Spotlight `492px | 784px | 492px`):
    - Kiri: *Pengangguran per Wilayah Eks-Karesidenan*
    - Tengah Lebar (Spotlight): *Peta 4 Kelompok Karakteristik Kerja Jawa Tengah (35 Kab/Kota)*
    - Kanan: *Porsi Siswa SMK, SMA, dan Madrasah (MA)* (Top 6 basis MA)
  - Row 3 (3 Kolom Sama Lebar):
    - Kiri: *Kesiapan Pendidikan vs Serapan Pasar Kerja* (Kuadran)
    - Tengah: *Tren Pengangguran Menurut Pendidikan (2020-2025)*
    - Kanan: *Ringkasan Utama & 5 Daerah Paling Rawan*
- **Halaman 2 (`Faktor Pemicu & Simulasi Kebijakan`)**:
  - Grid 2 x 3 sejajar (tanpa bar selector 2 model):
    - Atas: *Faktor Paling Berpengaruh ke Pengangguran Terdidik* (wajib plot `Beta_Standardized`, bukan koefisien mentah) | *Dampak Tambah Siswa SMK di Daerah Non-Pertanian* (kurva interaksi + CI 95%) | *Perbandingan Daerah vs Contoh Kelompok & Jateng* (default fokus `K4: Zona Rawan Kerja`, jangan `Jateng vs Jateng`).
    - Bawah: *Uji Coba Skenario Kebijakan Pendidikan* (3 slider pendidikan, default preset aktif `+0,5 RLS, +5 APS, -5 SMK` agar PDF statis tidak `+0,00`) | *Perkiraan Pengangguran Setelah Kebijakan* (+ pita CI 95% & mini bar sumbangan 3 tuas) | *Langkah Aksi untuk Pemprov & Pemkab/Pemkot*.
- **Aturan Bahasa & Anti-Slop**:
  - Gunakan bahasa sehari-hari yang mudah dipahami pembaca non-statistik pada judul dan subjudul; simpan istilah teknis singkat di badge sudut (`K-Means · 4 Kelompok`, `Model Panel REM`, `Uji Interaksi p=0,034`).
  - Dilarang memakai tanda hubung panjang (em dash), kata klise AI (*solutif, holistik, komprehensif, optimal*), atau angka tanpa sumber di `Master_Dataset_DAC_Jateng.xlsx`.
  - Metadata dokumen final (Excel/PDF/Word) harus diset `Author = azmi`, `Creator = azmi`, tanpa jejak generator library.

---

## 5. Pekerjaan Lanjutan (Next Actions untuk Tim & AI Agent Berikutnya)

1. **Sinkronisasi Visual Power BI (`Dashboard.pbip` -> `.pbix`)**:
   - Skema tabel `.tmdl` di `Dashboard.SemanticModel/` sudah disinkronkan ke kolom & `Model_ID` baru (`REM_Time_Clustered_Utama`, `REM_Time_Interaksi_Moderasi`, tanpa `X6`, ditambah `u_i_REM`).
   - **Perhatian**: Power Query di file `.tmdl` saat ini menunjuk path absolut `C:\Users\Satria Musthofa Azmi\Downloads\LOMBA Data Slayer\Master_Dataset_DAC_Jateng.xlsx`. Saat dibuka di laptop anggota tim lain, perbarui path sumber data terlebih dahulu lalu klik *Refresh*.
   - Cek `_Measures_DAC.tmdl` untuk menghapus referensi slider ke-4 (`Slider_Delta_Modern`) dari rumus simulasi DAX supaya persis 3 tuas pendidikan seperti prototype, dan implementasikan visual layout Halaman 1 (peta spotlight tengah) & Halaman 2 (grid 2x3 + `Beta_Standardized` + Kurva Efek Marjinal).
   - Pasang file watermark resmi dari `https://data-slayer.com/watermark` pada kedua halaman Power BI.
   - Saat final submisi, ekspor menjadi file tunggal `.pbix` (Import Mode) + `DAC_NamaTim.pdf` (dengan default Halaman 2 pada `Zona Rawan Kerja` & skenario aktif).
2. **Persiapan Administrasi & Paper Final (Top 10)**:
   - Lengkapi **Surat Orisinalitas Karya** bertanda tangan (`https://data-slayer.com/orisinalitas`).
   - Untuk Paper Final, masukkan 1 paragraf khusus **Keterbatasan Data & Audit Kualitas** (eksklusi Tabel 2695, patahan `APS_16_18` 2024, bobot proksi `Y1_TPT_Terdidik`, dan snapshot 2025 parsial) merujuk langsung pada `artifacts/hasil_analisis_panel_klaster.md`.
