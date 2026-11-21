# Catatan Teknis Metodologi & Formulasi Matematika (Sub-Tema 4 - Jawa Tengah)

Dokumen ini merupakan lampiran teknis untuk tim (Azmi, Jatni, dan Dzaky) yang memuat definisi matematis variabel turunan, prosedur pengujian pencilan dan pemilihan algoritma *Clustering* (**K-Means vs K-Medoids / PAM**) pada $\displaystyle N = 35$ Kabupaten/Kota di Provinsi Jawa Tengah, spesifikasi model **Regresi Data Panel** ($\displaystyle N = 35, T = 5$), serta rumus implementasi **DAX What-If Policy Simulator** di Microsoft Power BI.

---

## 1. Formulasi Rekayasa Fitur (Feature Engineering)

Misalkan indeks $\displaystyle i \in \{1, 2, \dots, 35\}$ menyatakan kabupaten/kota di Provinsi Jawa Tengah dan $\displaystyle t \in \{1, 2, \dots, 5\}$ menyatakan periode tahun pengamatan.

### 1.1 Rasio Orientasi Vokasi Daerah Terkoreksi (`Rasio_Vokasi_SMK`)
Untuk menghindari bias di kabupaten dengan populasi siswa Madrasah Aliyah (MA - Kemenag) yang besar (seperti Jepara, Kudus, Demak, Rembang, dan Brebes), penyebut rasio vokasi mencakup seluruh peserta didik tingkat menengah atas ($\displaystyle \text{SMA} + \text{SMK} + \text{MA}$):

$$
\begin{aligned}
\text{Rasio\_Vokasi}_{it} &= \left( \frac{\text{Murid\_SMK}_{it}}{\text{Murid\_SMK}_{it} + \text{Murid\_SMA}_{it} + \text{Murid\_MA}_{it}} \right) \times 100\%
\end{aligned}
$$

### 1.2 Rasio Murid-Guru SMK (`STR_SMK`)
Mengukur beban pengajaran pada sekolah vokasi sebagai proksi kualitas pendampingan praktik:

$$
\begin{aligned}
\text{STR\_SMK}_{it} &= \frac{\text{Murid\_SMK}_{it}}{\text{Guru\_SMK}_{it}}
\end{aligned}
$$

### 1.3 Persentase Upah Formal terhadap UMK (`Wage_to_UMK_Pct`)
Mengukur rasio antara rata-rata upah/gaji bersih sebulan pekerja formal ($\displaystyle \text{Upah\_Formal}_{it}$) terhadap Upah Minimum Kabupaten/Kota ($\displaystyle \text{UMK}_{it}$) yang berlaku, dinyatakan dalam skala persentase ($\displaystyle 0 - 100\%$) agar seragam dengan variabel persentase lainnya dan mencegah *unit scaling bug* pada simulator DAX:

$$
\begin{aligned}
\text{Wage\_to\_UMK\_Pct}_{it} &= \left( \frac{\text{Upah\_Formal}_{it}}{\text{UMK}_{it}} \right) \times 100\%
\end{aligned}
$$

Apabila $\displaystyle \text{Wage\_to\_UMK\_Pct}_{it} < 100\%$, maka rata-rata imbal hasil kerja formal di daerah tersebut masih berada di bawah standar upah minimum regional.
### 1.4 Pangsa Tenaga Kerja Sektor Modern / Industri-Jasa (`Share_Modern_Sector`)
Mengukur persentase penduduk bekerja (umur 15 tahun ke atas) yang terserap pada sektor manufaktur/industri pengolahan dan jasa formal terhadap total penduduk bekerja:

$$
\begin{aligned}
\text{Share\_Modern}_{it} &= \left( \frac{\text{Pekerja\_Industri}_{it} + \text{Pekerja\_Jasa}_{it}}{\text{Total\_Penduduk\_Bekerja}_{it}} \right) \times 100\%
\end{aligned}
$$

### 1.5 Sub-Indeks Supply Pendidikan dan Sub-Indeks Serapan Kerja (Normalisasi Pooled Tanpa Sirkularitas)
Untuk menyusun **Kuadran Supply-Demand Modal Manusia** pada Halaman 1 Power BI tanpa bias tahunan, normalisasi *Min-Max* dihitung pada seluruh observasi panel (*pooled* $\displaystyle N \times T = 175$ baris):

$$
\begin{aligned}
Z_{itk} &= \left( \frac{X_{itk} - \min_{i,t}(X_k)}{\max_{i,t}(X_k) - \min_{i,t}(X_k)} \right) \times 100
\end{aligned}
$$

Agar tidak terjadi penalaran sirkular terhadap pengujian Hipotesis 1, variabel $\displaystyle \text{Rasio\_Vokasi}_{it}$ **tidak dimasukkan** ke dalam Sub-Indeks Supply, melainkan diuji secara terpisah:
1. **Sub-Indeks Kesiapan Pendidikan ($\displaystyle \text{SI\_Supply}_{it}$)**: Rata-rata dari skor terstandardisasi *pooled* $\displaystyle \text{RLS}_{it}$, $\displaystyle \text{HLS}_{it}$, $\displaystyle \text{APS\_16\_18}_{it}$, dan $\displaystyle \text{APS\_19\_23}_{it}$.
2. **Sub-Indeks Serapan Pasar Kerja Formal ($\displaystyle \text{SI\_Demand}_{it}$)**: Rata-rata dari skor terstandardisasi *pooled* $\displaystyle \text{Share\_Modern}_{it}$, intensitas tenaga kerja industri per angkatan kerja, dan $\displaystyle \text{Wage\_to\_UMK\_Pct}_{it}$.
---

## 2. Diagnostik Pencilan & Clustering 35 Kabupaten/Kota (K-Means vs K-Medoids)

### 2.0 Perlakuan Dimensi Panel dan Pencegahan *Curse of Dimensionality* ($\displaystyle d = 4, N = 35$)
Memasukkan 175 baris *long format* langsung ke dalam K-Means/K-Medoids melanggar independensi pengamatan, sedangkan memecah 8 variabel menjadi 16 fitur (Level + Slope 5 titik) pada $\displaystyle N = 35$ kabupaten/kota memicu *curse of dimensionality* (matriks kovarians $\displaystyle 16 \times 16$ mendekati singular) dan memasukkan *sampling noise* dari *slope* 5 titik. Oleh sebab itu, klasterisasi dilakukan pada matriks $\displaystyle N = 35$ kabupaten/kota menggunakan **4 Fitur Komposit Level Rata-rata 5 Tahun** ($\displaystyle d = 4$):

$$
\begin{aligned}
\mathbf{z}_i &= \begin{bmatrix} \overline{\text{SI\_Supply}}_i \\ \overline{\text{SI\_Demand}}_i \\ \overline{\text{TPT\_Terdidik}}_i \\ \overline{\text{Rasio\_Vokasi}}_i \end{bmatrix} \in \mathbb{R}^4, \quad \text{dengan } \bar{X}_i = \frac{1}{T} \sum_{t=1}^{T} X_{it}
\end{aligned}
$$

Adapun kemiringan tren 5 tahun ($\displaystyle \hat{\theta}_{ik}$) tetap dihitung sebagai **atribut informasi tambahan pada Tooltip Power BI**, bukan sebagai fitur pembentuk jarak klaster.

### 2.1 Deteksi Pencilan Multivariat: Klasik vs Robust MCD dan Ambang Distribusi Beta
Karena 6 Kota Otonom di Jawa Tengah (Kota Semarang, Surakarta, Salatiga, Magelang, Pekalongan, Tegal) berpotensi menarik vektor rata-rata sampel dan menggelembungkan matriks kovarians klasik (*masking effect*), jarak Mahalanobis dihitung menggunakan dua pendekatan:
1. **Mahalanobis Klasik ($\displaystyle D_M^2$)**: Menggunakan rata-rata empiris $\displaystyle \bar{\mathbf{z}}$ dan kovarians sampel $\displaystyle \mathbf{S}$.
2. **Robust Mahalanobis berbasis Minimum Covariance Determinant ($\displaystyle D_{\text{MCD}}^2$)**: Menggunakan estimator lokasi $\displaystyle \hat{\boldsymbol{\mu}}_{\text{MCD}}$ dan matriks kovarians $\displaystyle \hat{\boldsymbol{\Sigma}}_{\text{MCD}}$ dari subset observasi dengan determinan kovarians terkecil:

$$
\begin{aligned}
D_{\text{MCD}}^2(\mathbf{z}_i) &= (\mathbf{z}_i - \hat{\boldsymbol{\mu}}_{\text{MCD}})^T \hat{\boldsymbol{\Sigma}}_{\text{MCD}}^{-1} (\mathbf{z}_i - \hat{\boldsymbol{\mu}}_{\text{MCD}})
\end{aligned}
$$

Untuk ukuran sampel kecil $\displaystyle N = 35$ dan dimensi $\displaystyle p = 4$, selain nilai kritis asimtotik $\displaystyle \chi^2_{p, 0.975}$, dievaluasi pula ambang batas eksak berbasis **Distribusi Beta**:

$$
\begin{aligned}
\frac{N}{(N-1)^2} D_M^2(\mathbf{z}_i) &\sim \text{Beta}\!\left( \frac{p}{2}, \, \frac{N - p - 1}{2} \right)
\end{aligned}
$$
### 2.2 Formulasi K-Means vs K-Medoids (PAM)
1. **Algoritma K-Means**: Meminimalkan jumlah kuadrat jarak Euclidean (*Within-Cluster Sum of Squares* / WCSS) terhadap rata-rata klaster (*centroid* $\displaystyle \boldsymbol{\mu}_c$):

$$
\begin{aligned}
\min_{\{C_1, \dots, C_k\}} \sum_{c=1}^{k} \sum_{\mathbf{x}_i \in C_c} \left\| \mathbf{x}_i - \boldsymbol{\mu}_c \right\|_2^2
\end{aligned}
$$

2. **Algoritma K-Medoids (Partitioning Around Medoids / PAM)**: Meminimalkan jumlah ketidaksamaan (jarak Manhattan atau Euclidean) terhadap objek aktual yang terpilih sebagai pusat klaster (*medoid* $\displaystyle \mathbf{m}_c \in C_c$):

$$
\begin{aligned}
\min_{\{C_1, \dots, C_k\}} \sum_{c=1}^{k} \sum_{\mathbf{x}_i \in C_c} \left\| \mathbf{x}_i - \mathbf{m}_c \right\|_1
\end{aligned}
$$

**Keunggulan Strategis K-Medoids untuk Laporan DAC**:
- Lebih tahan (*robust*) terhadap nilai ekstrem pada 6 kota otonom di Jawa Tengah.
- Setiap klaster memiliki satu kabupaten/kota nyata sebagai **Medoid ($\displaystyle \mathbf{m}_c$)**, sehingga di Halaman 2 Power BI kita dapat menyajikan perbandingan langsung antara kabupaten yang sedang dianalisis dengan kabupaten *Medoid* klasternya.

### 2.3 Evaluasi Jumlah Klaster Optimal ($\displaystyle k$)
Pemilihan jumlah klaster optimal $\displaystyle k \in \{3, 4, 5\}$ ditentukan berdasarkan kombinasi **Silhouette Coefficient** ($\displaystyle S$) dan **Davies-Bouldin Index** ($\displaystyle \text{DBI}$):

$$
\begin{aligned}
s(i) &= \frac{b(i) - a(i)}{\max\{a(i), b(i)\}}, \quad S = \frac{1}{N} \sum_{i=1}^{N} s(i)
\end{aligned}
$$

dengan $\displaystyle a(i)$ adalah rata-rata jarak kabupaten/kota $\displaystyle i$ ke anggota lain dalam klaster yang sama, dan $\displaystyle b(i)$ adalah rata-rata jarak ke anggota klaster terdekat berikutnya. Semakin tinggi nilai $\displaystyle S$ (mendekati 1) dan semakin rendah nilai $\displaystyle \text{DBI}$ (mendekati 0), semakin baik pemisahan klaster yang dihasilkan.

---

## 3. Spesifikasi Model Regresi Data Panel ($\displaystyle N = 35, T = 5$)

### 3.1 Persamaan Model Ekonometrika Panel (One-Way, Two-Way Fixed Effects, Mundlak, & Interaksi)
Dengan total $\displaystyle N \times T = 35 \times 5 = 175$ observasi, diestimasi beberapa spesifikasi untuk menjamin ketahanan (*robustness*) terhadap guncangan makro bersama (seperti pemulihan pasca-COVID) dan sifat variabel pendidikan yang bergerak lambat (*low within-variation*):

1. **Model Dasar & Two-Way Fixed Effects (TWFE)**:
   Menyertakan efek tetap kabupaten/kota ($\displaystyle \alpha_i$) dan efek tetap waktu/tahun ($\displaystyle \lambda_t$):

$$
\begin{aligned}
\text{TPT\_Terdidik}_{it} &= \alpha_i + \lambda_t + \beta_1 \text{RLS}_{it} + \beta_2 \text{APS\_MenengahTinggi}_{it} + \beta_3 \text{Rasio\_Vokasi}_{it} \\
&\quad + \beta_4 \text{STR\_SMK}_{it} + \beta_5 \text{Share\_Modern}_{it} + \beta_6 \ln(\text{TK\_Industri}_{it}) \\
&\quad + \beta_7 \text{Wage\_to\_UMK\_Pct}_{it} + \beta_8 \text{Usia\_Produktif}_{it} + \varepsilon_{it}
\end{aligned}
$$

2. **Model Interaksi Moderasi (Pengujian Hipotesis 1)**:
   Menguji apakah efektivitas rasio pendidikan vokasi bergantung pada kapasitas serapan sektor modern di daerah tersebut:

$$
\begin{aligned}
\text{TPT\_Terdidik}_{it} &= \alpha_i + \lambda_t + \sum_{k=1}^{8} \beta_k X_{kit} + \gamma \left( \text{Rasio\_Vokasi}_{it} \times \text{Share\_Modern}_{it} \right) + \varepsilon_{it}
\end{aligned}
$$

   Efek marjinal dari kenaikan rasio vokasi terhadap tingkat pengangguran terdidik dievaluasi pada berbagai tingkat pangsa sektor modern (persentil ke-25, ke-50, dan ke-75):

$$
\begin{aligned}
\frac{\partial \, \text{TPT\_Terdidik}_{it}}{\partial \, \text{Rasio\_Vokasi}_{it}} &= \beta_3 + \gamma \cdot \text{Share\_Modern}_{it}
\end{aligned}
$$

3. **Spesifikasi Correlated Random Effects (Pendekatan Mundlak)**:
   Untuk menangkap efek struktural antar-kabupaten (*between effect*) dari variabel yang bergerak lambat seperti $\displaystyle \text{RLS}_{it}$ tanpa kehilangan konsistensi terhadap korelasi efek individu, model REM diperluas dengan rata-rata waktu tiap kabupaten/kota ($\displaystyle \bar{\mathbf{X}}_i$).
### 3.2 Prosedur Pemilihan Estimator Panel (CEM, FEM, REM)
1. **Uji Chow (F-Restricted Test)**: Menguji hipotesis nol $\displaystyle H_0: \alpha_1 = \alpha_2 = \dots = \alpha_{35} = \alpha_0$ (CEM) melawan $\displaystyle H_1: \text{minimal ada satu } \alpha_i \neq \alpha_0$ (FEM):

$$
\begin{aligned}
F_{\text{hitung}} &= \frac{(\text{RSS}_{\text{CEM}} - \text{RSS}_{\text{FEM}}) / (N - 1)}{\text{RSS}_{\text{FEM}} / (NT - N - K)}
\end{aligned}
$$

2. **Uji Hausman**: Menguji hipotesis nol $\displaystyle H_0: \mathbb{E}[\alpha_i \mid \mathbf{X}_{it}] = 0$ (REM konsisten dan efisien) melawan $\displaystyle H_1: \mathbb{E}[\alpha_i \mid \mathbf{X}_{it}] \neq 0$ (FEM konsisten):

$$
\begin{aligned}
W &= (\hat{\boldsymbol{\beta}}_{\text{FEM}} - \hat{\boldsymbol{\beta}}_{\text{REM}})^T \left[ \text{Var}(\hat{\boldsymbol{\beta}}_{\text{FEM}}) - \text{Var}(\hat{\boldsymbol{\beta}}_{\text{REM}}) \right]^{-1} (\hat{\boldsymbol{\beta}}_{\text{FEM}} - \hat{\boldsymbol{\beta}}_{\text{REM}}) \sim \chi^2_K
\end{aligned}
$$

3. **Koreksi Standar Error Robust (Arellano / Clustered Robust SE)**:
   Untuk mengatasi potensi heteroskedastisitas antar kabupaten/kota dan autokorelasi serial dalam satu kabupaten/kota sepanjang 5 tahun, matriks kovarians estimator dihitung menggunakan perumus Arellano:

$$
\begin{aligned}
\widehat{\text{Var}}_{\text{Arellano}}(\hat{\boldsymbol{\beta}}) &= (\tilde{\mathbf{X}}^T \tilde{\mathbf{X}})^{-1} \left( \sum_{i=1}^{N} \tilde{\mathbf{X}}_i^T \hat{\tilde{\boldsymbol{\varepsilon}}}_i \hat{\tilde{\boldsymbol{\varepsilon}}}_i^T \tilde{\mathbf{X}}_i \right) (\tilde{\mathbf{X}}^T \tilde{\mathbf{X}})^{-1}
\end{aligned}
$$

---

## 4. Formulasi DAX untuk Simulator Skenario Berbasis Asosiasi Panel di Power BI

Pada Halaman 2 Power BI, fitur *What-If Parameter* disajikan sebagai **Simulator Skenario Berbasis Asosiasi Panel** dalam satuan perubahan **poin persentase (`pp`)**, lengkap dengan **suku interaksi moderasi ($\displaystyle \hat{\gamma}$)** dan **Rentang Interval Kepercayaan 95% ($\displaystyle \pm 1{,}96 \times \text{SE}_{\text{robust}}$)**.

### 4.1 Rumus Matematis Skenario dengan Suku Interaksi dan Interval Kepercayaan
Untuk kabupaten/kota $\displaystyle i$ dengan nilai aktual rasio vokasi $\displaystyle V_{i,\text{aktual}}$ dan pangsa sektor modern $\displaystyle M_{i,\text{aktual}}$, perubahan skenario $\displaystyle \Delta \widehat{\text{TPT}}_i$ akibat pergeseran *slider* $\displaystyle \Delta V_i$, $\displaystyle \Delta M_i$, dan variabel signifikan lainnya $\displaystyle \Delta X_{ik}$ adalah:

$$
\begin{aligned}
\Delta \widehat{\text{TPT}}_{i} &= \hat{\beta}_{\text{Vokasi}} \Delta V_i + \hat{\beta}_{\text{Modern}} \Delta M_i + \hat{\gamma} \Big( V_{i,\text{aktual}} \Delta M_i + M_{i,\text{aktual}} \Delta V_i + \Delta V_i \Delta M_i \Big) + \sum_{k \in \mathcal{S}^*} \hat{\beta}_k \Delta X_{ik}
\end{aligned}
$$

Rentang ketidakpastian 95% dihitung menggunakan *Clustered Robust Standard Error* ($\displaystyle \text{SE}_k$):

$$
\begin{aligned}
\widehat{\text{TPT}}_{i,\text{sim}} &= \max\!\left( 0, \; \text{TPT}_{i,\text{aktual}} + \Delta \widehat{\text{TPT}}_{i} \right), \quad \text{CI}_{95\%} = \widehat{\text{TPT}}_{i,\text{sim}} \pm 1{,}96 \sqrt{\sum_{k} \left( \text{SE}_k \cdot \Delta X_{ik} \right)^2}
\end{aligned}
$$

### 4.2 Implementasi Measure DAX di Power BI (Lengkap dengan Interaksi & CI 95%)

```dax
// 1. Nilai Aktual Kabupaten/Kota pada Tahun Evaluasi Terpilih
TPT_Terdidik_Aktual = AVERAGE(Fact_Panel_Jateng[Y1_TPT_Terdidik])
Vokasi_Aktual       = AVERAGE(Fact_Panel_Jateng[Rasio_Vokasi_SMK])
Modern_Aktual       = AVERAGE(Fact_Panel_Jateng[Share_Modern_Sector])

// 2. Koefisien & Robust SE dari Tabel Model_Coefficients
Beta_Modern  = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Nama_Variabel] = "Share_Modern_Sector")
Beta_Vokasi  = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Nama_Variabel] = "Rasio_Vokasi_SMK")
Beta_Wage    = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Nama_Variabel] = "Wage_to_UMK_Pct")
Gamma_Inter  = CALCULATE(MAX(Model_Coefficients[Beta_Koefisien]), Model_Coefficients[Nama_Variabel] = "Interaksi_Vokasi_Modern")

SE_Modern    = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Nama_Variabel] = "Share_Modern_Sector")
SE_Vokasi    = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Nama_Variabel] = "Rasio_Vokasi_SMK")
SE_Wage      = CALCULATE(MAX(Model_Coefficients[Std_Error_Robust]), Model_Coefficients[Nama_Variabel] = "Wage_to_UMK_Pct")

// 3. Perubahan TPT Skenario (Memuat Efek Langsung + Efek Interaksi Moderasi)
Delta_TPT_Simulasi = 
VAR d_M = [Slider_Delta_Modern_pp Value]
VAR d_V = [Slider_Delta_Vokasi_pp Value]
VAR d_W = [Slider_Delta_Wage_pp Value]
VAR M0  = [Modern_Aktual]
VAR V0  = [Vokasi_Aktual]
RETURN
    ( [Beta_Modern] * d_M ) +
    ( [Beta_Vokasi] * d_V ) +
    ( [Beta_Wage] * d_W ) +
    ( [Gamma_Inter] * ( (V0 * d_M) + (M0 * d_V) + (d_V * d_M) ) )

// 4. Estimasi Titik & Rentang Confidence Interval 95%
TPT_Terdidik_Simulasi = MAX( 0, [TPT_Terdidik_Aktual] + [Delta_TPT_Simulasi] )

Margin_Error_95 = 
VAR d_M = [Slider_Delta_Modern_pp Value]
VAR d_V = [Slider_Delta_Vokasi_pp Value]
VAR d_W = [Slider_Delta_Wage_pp Value]
RETURN
    1.96 * SQRT( POWER([SE_Modern] * d_M, 2) + POWER([SE_Vokasi] * d_V, 2) + POWER([SE_Wage] * d_W, 2) )

TPT_Simulasi_Batas_Bawah = MAX( 0, [TPT_Terdidik_Simulasi] - [Margin_Error_95] )
TPT_Simulasi_Batas_Atas  = [TPT_Terdidik_Simulasi] + [Margin_Error_95]
```
