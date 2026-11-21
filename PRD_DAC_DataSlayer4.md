# Product Requirements Document (PRD) Final
## Dashboard Analytics Competition (DAC) Data Slayer 4.0

---

## 1. Identitas Proyek dan Keputusan Kunci Tim

| Parameter Proyek | Keputusan Terkunci |
| :--- | :--- |
| **Nama Kompetisi** | Dashboard Analytics Competition (DAC) - Data Slayer 4.0 |
| **Penyelenggara** | Himpunan Mahasiswa Sains Data (HMSD) Telkom University Purwokerto & Pojok Statistik |
| **Tema Utama Resmi (Guidebook Hal. 2)** | *Smart Educational Visualization for Human Capital: Mengembangkan Dashboard yang Inklusif, Adaptif, dan Solutif* |
| **Sub-Tema Terpilih** | **Sub-Tema 4: Pendidikan untuk Masa Depan Dunia Kerja** |
| **Bobot Rubrik Penyisihan (Hal. 6)** | **Kesesuaian Tema & Informasi (30%)**, **Desain & Visualisasi (30%)**, dan **Analisis Data (40%)** |
| **Judul Kerja Riset & Dashboard** | *Membedah Paradoks Pengangguran Terdidik dan Ketidaksesuaian Keahlian (Skill Mismatch) di 35 Kabupaten/Kota Provinsi Jawa Tengah* |
| **Lokus & Unit Analisis** | **35 Kabupaten/Kota di Provinsi Jawa Tengah** (29 Kabupaten dan 6 Kota Otonom) |
| **Rentang Waktu Panel** | 5 Tahun Terakhir (2020-2024 / 2021-2025 sesuai rilis penuh tahunan kabupaten/kota pada Sakernas Agustus dan Susenas Maret, menghasilkan $\displaystyle N \times T = 35 \times 5 = 175$ baris observasi panel seimbang) |
| **Sumber Data Utama** | Portal Resmi Badan Pusat Statistik Provinsi Jawa Tengah (`https://jateng.bps.go.id`) |
| **Platform & Deliverables Penyisihan** | **Microsoft Power BI Desktop**: Berkas `DAC_NamaTim.zip` (< 100 MB, berisi `.pbix`, `Master_Dataset_DAC_Jateng.xlsx`, dan `README_Akses_Juri.txt` dengan tautan *Publish to Web*) + `DAC_NamaTim.pdf` (ekspor visual dashboard). **Catatan Penting Guidebook Hal. 5-6**: Paper Analisis baru dikumpulkan di Babak Final (1-7 Des 2026) menggunakan template `https://data-slayer.com/paper` bagi Top 10, sehingga kanvas dashboard wajib 100% *self-explanatory*. |
| **Spesifikasi Kanvas** | **1900 x 1100 piksel (Custom Page Size)**, tepat **2 Halaman (2 Views)** terhubung tombol navigasi + Watermark resmi (`https://data-slayer.com/watermark`) |
| **Metode Analisis Inti** | 1. **K-Means Clustering (`k = 4`, `StandardScaler`)** pada 4 fitur komposit bersih 5 tahun (Silhouette `0,3598`, DBI `0,9227`, didampingi deteksi pola ekstrem *Robust Mahalanobis MCD* & daerah percontohan terdekat centroid)<br>2. **1 Model Tunggal Regresi Data Panel (`REM + Time Dummies`)** dengan **Entity-Clustered Robust SE (Arellano)** (terpilih lewat 2 uji: Uji Chow & Uji Hausman) + uji interaksi moderasi SMK x non-pertanian, terintegrasi ke **Simulator Skenario Kebijakan Pendidikan (3 tuas)** |

### Komposisi Tim dan Peran Utama
1. **Satria Musthofa 'Azmi (Lead Data Engineer & Econometrician)**: Bertanggung jawab atas ekstraksi tabel resmi `jateng.bps.go.id`, pembersihan dan penyusunan panel $35 \times 5$, rekayasa fitur (*feature engineering*), uji diagnostik outlier (*Robust MCD*) dan pemodelan *Clustering* (K-Means vs K-Medoids), estimasi Regresi Data Panel (termasuk *Two-Way Fixed Effects* & model interaksi moderasi) di Python/R, serta penyusunan tabel parameter koefisien dan standar error untuk rumus DAX di Power BI.
2. **Jatni (Lead Power BI Developer & UI/UX Designer)**: Bertanggung jawab atas tata letak kanvas 1900 x 1100 piksel (2 halaman) menggunakan latar `.svg` ringan dari Figma, pemetaan spasial 35 Kabupaten/Kota Jawa Tengah (menggunakan *Azure Maps GeoJSON* / *Deneb TopoJSON embedded* agar tidak terkendala fitur *Preview Shape Map*), pembuatan ukuran (*measures*) DAX dengan rentang interval kepercayaan 95%, publikasi tautan *Publish to Web*, serta ekspor `DAC_NamaTim.pdf`.
3. **Dzaky (Lead Domain Researcher, Policy Analyst & Technical Copywriter)**: Pada Babak Penyisihan bertanggung jawab penuh merancang **micro-copywriting kanvas dashboard yang self-explanatory** (subjudul analitis, *callout box* metodologi, narasi *insight* otomatis, dan matriks rekomendasi operasional di Sheet 2), karena juri penyisihan hanya menilai kanvas dashboard tanpa paper terpisah. Pada Babak Final (Top 10), memimpin penulisan Paper Analisis di template resmi panitia dan dek presentasi final.
---

## 2. Rumusan Masalah, Tujuan Riset, dan Hipotesis Penelitian

### 2.1 Fenomena dan Latar Belakang Masalah
Peningkatan indikator pendidikan dasar dan menengah di Provinsi Jawa Tengah, yang tercermin dari kenaikan Rata-rata Lama Sekolah (RLS), Harapan Lama Sekolah (HLS), serta masifnya jumlah Sekolah Menengah Kejuruan (SMK), belum diikuti oleh penurunan pengangguran terdidik secara merata di 35 kabupaten/kota. Lulusan pendidikan menengah atas (SMA/SMK/MA) dan perguruan tinggi (Diploma/Sarjana) justru mendominasi komposisi pengangguran terbuka di banyak daerah, terutama di wilayah perkotaan dan kabupaten penyangga industri.

Fenomena ini mengindikasikan adanya ketidakseimbangan struktural antara sisi penawaran tenaga kerja terdidik (*educational supply*) dan sisi permintaan pasar kerja formal (*labor demand*). Di satu sisi, proporsi siswa vokasi (SMK) tinggi di sejumlah kabupaten, namun struktur ekonomi lokal masih bertumpu pada sektor primer atau informal dengan daya serap industri pengolahan yang terbatas. Di sisi lain, kesenjangan antara upah riil pekerja formal terhadap Upah Minimum Kabupaten/Kota (UMK) turut memengaruhi keputusan angkatan kerja terdidik dalam memasuki pasar kerja (*reservation wage effect*).

### 2.2 Pertanyaan Penelitian (Research Questions)
1. **RQ1 (Tipologi Spasial & Kewilayahan)**: Bagaimana pengelompokan 35 kabupaten/kota di Provinsi Jawa Tengah berdasarkan karakteristik kesiapan pendidikan vokasi/menengah-tinggi dan daya serap sektor kerja formal?
2. **RQ2 (Determinan Ekonometrika Panel)**: Seberapa besar pengaruh rasio pendidikan vokasi (SMK), angka partisipasi sekolah menengah-tinggi, pangsa penyerapan tenaga kerja industri-jasa, dan rasio upah formal terhadap tingkat pengangguran terdidik di Jawa Tengah selama periode 5 tahun terakhir?
3. **RQ3 (Simulasi Intervensi Kebijakan)**: Kebijakan intervensi variabel mana yang paling efektif menurunkan tingkat pengangguran terdidik pada masing-masing klaster kabupaten/kota jika disimulasikan secara kuantitatif?

### 2.3 Hipotesis Statistik (Regresi Data Panel)
- **Hipotesis 1 ($H_1$ - Efek Vokasi dan Struktur Industri)**: Proporsi siswa SMK terhadap total siswa menengah atas (`Rasio_Vokasi`) berpengaruh negatif terhadap tingkat pengangguran terdidik apabila diiringi oleh kapasitas serapan tenaga kerja industri pengolahan yang memadai.
- **Hipotesis 2 ($H_2$ - Efek Daya Serap Sektor Formal dan Upah)**: Pangsa tenaga kerja sektor industri-jasa modern serta rasio rata-rata upah pekerja formal terhadap UMK (`Wage_to_UMK_Ratio`) berpengaruh signifikan dalam menekan persentase pengangguran terdidik di tingkat kabupaten/kota.
- **Hipotesis 3 ($H_3$ - Efek Transisi Pendidikan Menengah-Tinggi)**: Peningkatan Rata-rata Lama Sekolah (RLS) dan Angka Partisipasi Sekolah usia 16-23 tahun tanpa pertumbuhan lapangan kerja formal yang sebanding berkorelasi positif dengan tumpukan pengangguran terdidik jangka pendek (*credential inflation / queuing effect*).

---

## 3. Katalog Lengkap Dataset Resmi BPS Jawa Tengah (`jateng.bps.go.id`) - Edisi Rilis Terbaru (s.d. 2025/2026)

Sesuai aturan kompetisi (nilai keaslian dan kecocokan dataset 15% serta analisis data 40%), seluruh data wajib diunduh langsung dari portal resmi Badan Pusat Statistik Provinsi Jawa Tengah (`https://jateng.bps.go.id`) tanpa menggunakan angka sintetis. Jendela panel utama dikunci pada **5 Tahun Terakhir (2021-2025, atau 2020-2024 jika ada indikator penyerta yang belum rilis untuk 2025)**.

### 3.1 Variabel Target / Dependen ($Y$)

| Kode Variabel | Nama Variabel Operasional | Nama Tabel Dinamis Resmi di `jateng.bps.go.id` | Tautan Resmi BPS Jawa Tengah (Terbaru) |
| :--- | :--- | :--- | :--- |
| **`Y1_TPT_Terdidik`** | Persentase Pengangguran Terbuka Lulusan SMA/SMK dan Perguruan Tinggi per Kab/Kota (%) | *Persentase Pengangguran Menurut Kabupaten/Kota dan Tingkat Pendidikan di Provinsi Jawa Tengah* (Tabel Dinamis `/2/`) | `https://jateng.bps.go.id/id/statistics-table/2/MTg2NiMy/persentase-pengangguran-menurut-kabupaten-kota-dan-tingkat-pendidikan-di-provinsi-jawa-tengah.html` |
| **`Y2_TPT_Umum`** | Tingkat Pengangguran Terbuka (TPT) Umum Menurut Kabupaten/Kota (%) | *Tingkat Pengangguran Terbuka (TPT) Menurut Kabupaten/Kota di Provinsi Jawa Tengah* (Tabel Dinamis `/2/`) | `https://jateng.bps.go.id/id/statistics-table/2/NjQjMg==/tingkat-pengangguran-terbuka--tpt--menurut-kabupaten-kota-di-provinsi-jawa-tengah.html` |
| **`Y2_TPAK`** | Tingkat Partisipasi Angkatan Kerja (TPAK) Menurut Kabupaten/Kota (%) | *Tingkat Pengangguran Terbuka (TPT) dan Tingkat Partisipasi Angkatan Kerja (TPAK) Menurut Kabupaten/Kota di Provinsi Jawa Tengah* (Gunakan parameter `?year=2021` s.d. `?year=2025`) | `https://jateng.bps.go.id/id/statistics-table/3/V2pOVWJWcHJURGg0U2pONFJYaExhVXB0TUhacVFUMDkjMw==/tingkat-pengangguran-terbuka--tpt--dan-tingkat-partisipasi-angkatan-kerja--tpak--menurut-kabupaten-kota-di-provinsi-jawa-tengah--2021.html?year=2023` |
| **`Y3_TPT_Makro_Didik`** | TPT Provinsi Menurut Tingkat Pendidikan yang Ditamatkan dan Jenis Kelamin (%) | *Tingkat Pengangguran Terbuka (TPT) Menurut Tingkat Pendidikan yang Ditamatkan dan Jenis Kelamin di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/MjMzOSMy/tingkat-pengangguran-terbuka--tpt--menurut-tingkat-pendidikan-yang-ditamatkan-dan-jenis-kelamin-di-provinsi-jawa-tengah.html` |

### 3.2 Variabel Independen Dimensi Penawaran Pendidikan / *Educational Supply* ($X_1 \dots X_4$)

| Kode Variabel | Nama Variabel Operasional | Nama Tabel Resmi di `jateng.bps.go.id` | Tautan Resmi BPS Jawa Tengah (Terbaru) |
| :--- | :--- | :--- | :--- |
| **`X1_RLS`** | Rata-rata Lama Sekolah (Tahun) | *[Indikator Strategis] [IPM] Rata-rata Lama Sekolah Menurut Kabupaten/Kota di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/MjQxNCMy/-indikator-strategis---ipm--rata-rata-lama-sekolah--menurut-kabupaten-kota-di-provinsi-jawa-tengah.html` |
| **`X2_HLS`** | Angka Harapan Lama Sekolah (Tahun) | *Angka Harapan Lama Sekolah Menurut Kabupaten/Kota di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/MjMyNCMy/angka-harapan-lama-sekolah-menurut-kabupaten-kota-di-provinsi-jawa-tengah.html` |
| **`X3_APS_16_18`** & **`X3_APS_19_23`** | Angka Partisipasi Sekolah Kelompok Umur 16-18 Tahun dan 19-23 Tahun (%) | *Angka Partisipasi Sekolah (APS) Menurut Kabupaten/Kota dan Kelompok Umur (Persen)* | `https://jateng.bps.go.id/id/statistics-table/2/MzYxMiMy/angka-partisipasi-sekolah-aps-menurut-kabupaten-kota-dan-kelompok-umur-persen.html` |
| **`X4_Data_SMK`** | Jumlah Sekolah, Guru, dan Murid SMK Menurut Kabupaten/Kota (s.d. 2025/2026) | *Jumlah Satuan Pendidikan, Kepala Sekolah dan Guru, serta Peserta Didik SMK Menurut Kabupaten/Kota* & Tabel Dinamis *Jumlah Murid SMK Menurut Status Sekolah dan Kabupaten/Kota* | 1. `https://jateng.bps.go.id/id/statistics-table/3/TVU5MFYwMVlaMFJ4ZW5obWJGZHNVMjFpVUhoMlp6MDkjMw==/jumlah-sekolah--guru--dan-murid-sekolah-menengah-kejuruan--smk--di-bawah-kementerian-pendidikan--kebudayaan--riset--dan-teknologi-menurut-kabupaten-kota-di-provinsi-jawa-tengah--2023.html?year=2023`<br>2. `https://jateng.bps.go.id/id/statistics-table/2/MjA4OSMy/jumlah-murid-sekolah-menengah-kejuruan-smk-di-bawah-kementerian-pendidikan-kebudayaan-riset-dan-teknologi-menurut-status-sekolah-dan-kabupaten-kota-di-provinsi-jawa-tengah.html` |
| **`X4_Data_SMA`** | Jumlah Sekolah, Guru, Murid, dan Rasio Murid-Guru SMA Menurut Kabupaten/Kota (s.d. 2025/2026) | *Jumlah Sekolah, Murid, Guru, dan Rasio Murid-Guru SMA Menurut Kabupaten/Kota* & Tabel *Satuan Pendidikan, Guru, dan Peserta Didik SMA 2025/2026* | 1. `https://jateng.bps.go.id/id/statistics-table/2/MzUxIzI=/jumlah-sekolah-murid-guru-dan-rasio-murid-guru-sekolah-menengah-atas-menurut-kabupaten-kota-di-provinsi-jawa-tengah.html`<br>2. `https://jateng.bps.go.id/id/statistics-table/3/YTFsRmNubEhOWE5ZTUZsdWVHOHhMMFpPWm5VMFp6MDkjMw==/jumlah-sekolah--guru--dan-murid-sekolah-menengah-atas--sma--di-bawah-kementerian-pendidikan--kebudayaan--riset--dan-teknologi-menurut-kabupaten-kota-di-provinsi-jawa-tengah--2022.html` |
| **`X4_Data_PT`** | Jumlah Perguruan Tinggi, Dosen, dan Mahasiswa Menurut Kabupaten/Kota (s.d. 2025) | *Jumlah Perguruan Tinggi, Dosen, dan Mahasiswa (Negeri dan Swasta) Menurut Kabupaten/Kota di Provinsi Jawa Tengah, 2025* | `https://jateng.bps.go.id/id/statistics-table/3/Y21kVGRHNXZVMEl3S3pCRlIyMHJRbnB1WkVZemR6MDkjMw==/jumlah-perguruan-tinggi-sup-1--sup---dosen--dan-mahasiswa-negeri-dan-swasta--di-bawah-kementerian-riset--teknologi-dan-pendidikan-tinggi-kementerian-pendidikan-dan-kebudayaan-menurut-kabupaten-kota-di-provinsi-jawa-tengah--2024.html` |
| **`X4_Data_MA`** | Jumlah Satuan Pendidikan, Guru, dan Murid Madrasah Aliyah (MA - Kemenag) Menurut Kabupaten/Kota (s.d. 2025/2026) | *Jumlah Satuan Pendidikan, Kepala Sekolah dan Guru, serta Peserta Didik Madrasah Aliyah (MA) di Bawah Kementerian Agama Menurut Kabupaten/Kota di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/3/VUUxWVltazBUblI1VG5veWNIbFliek5uYmtGSVp6MDkjMw==/number-of-schools--teachers--and-pupils-in-madrasah-aliyah--ma--under-the-ministry-of-religious-affairs-by-regency-municipality-in-jawa-tengah-province--2020.html?year=2023` |

### 3.3 Variabel Independen Dimensi Permintaan Pasar Kerja / *Labor Demand* ($X_5 \dots X_8$)

| Kode Variabel | Nama Variabel Operasional | Nama Tabel Resmi di `jateng.bps.go.id` | Tautan Resmi BPS Jawa Tengah (Terbaru) |
| :--- | :--- | :--- | :--- |
| **`X5_Pekerja_Sektor`** | Penduduk Bekerja (15+ Tahun) Menurut Kabupaten/Kota dan Lapangan Pekerjaan Utama | *Penduduk Berumur 15 Tahun ke Atas yang Bekerja Selama Seminggu yang Lalu Menurut Kabupaten/Kota dan Lapangan Pekerjaan Utama di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/MTg3OSMy/penduduk-berumur-15-tahun-ke-atas-yang-bekerja-selama-seminggu-yang-lalu-menurut-kabupaten-kota-dan-lapangan-pekerjaan-utama-di-provinsi-jawa-tengah.html` |
| **`X6_TenagaKerja_Industri`** | Jumlah Unit Usaha Industri dan Tenaga Kerja Industri Besar-Sedang Menurut Kabupaten/Kota | *Jumlah Industri dan Tenaga Kerja Menurut Kabupaten/Kota* & *Jumlah Tenaga Kerja pada Industri Besar dan Sedang Menurut Kabupaten/Kota* | 1. `https://jateng.bps.go.id/id/statistics-table/2/MjY5NSMy/jumlah-industri-dan-tenaga-kerja-menurut-kabupaten--kota-di-provinsi-jawa-tengah.html`<br>2. `https://jateng.bps.go.id/id/statistics-table/2/MjE3MSMy/jumlah-tenaga-kerja-pada-industri-besar-dan-sedang-menurut-kabupaten-kota-di-provinsi-jawa-tengah.html` |
| **`X7_Upah_Formal`** | Rata-rata Upah/Gaji Bersih Sebulan Pekerja Formal Menurut Kabupaten/Kota (Rupiah) | *Rata-rata Upah/Gaji Bersih Sebulan Pekerja Formal Menurut Kabupaten/Kota dan Lapangan Pekerjaan Utama di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/MjMxOSMy/rata-rata-upah-gaji-bersih-sebulan-pekerja-formal-menurut-kabupaten-kota-dan-lapangan-pekerjaan-utama-di-provinsi-jawa-tengah.html` |
| **`X7_Upah_Buruh`** | Rata-rata Upah Buruh/Karyawan/Pegawai Menurut Kabupaten/Kota (Rupiah) | *Rata-Rata Upah Buruh/Karyawan/Pegawai Menurut Kabupaten/Kota dan Jenis Kelamin di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/MTg3MCMy/rata-rata-upah-buruh-karyawan-pegawai-menurut-kabupaten--kota-dan-jenis-kelamin-di-provinsi-jawa-tengah.html` |
| **`X7_UMK`** | Upah Minimum Kabupaten/Kota (UMK) di Provinsi Jawa Tengah (Rupiah) | *Upah Minimum Kabupaten/Kota Menurut Kabupaten/Kota di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/2/NzA4IzI=/upah-minimum-kabupaten-kota-di-provinsi-jawa-tengah.html` |
| **`X8_Usia_Produktif`** | Proporsi Penduduk Usia Produktif (15-64 Tahun) Menurut Kabupaten/Kota (%) | *Proporsi Penduduk Usia Produktif Menurut Kabupaten/Kota* | `https://jateng.bps.go.id/id/statistics-table/2/OTc0IzI=/proporsi-penduduk-usia-produktif-menurut-kabupaten-kota.html` |
| **`X8_PDRB_PerKapita`** | PDRB per Kapita Atas Dasar Harga Berlaku Menurut Kabupaten/Kota (Ribu Rupiah) | *Produk Domestik Regional Bruto per Kapita Atas Dasar Harga Berlaku Menurut Kabupaten/Kota di Provinsi Jawa Tengah* | `https://jateng.bps.go.id/id/statistics-table/3/YWtoQlRVZzNiMU5qU1VOSlRFeFZiRTR4VDJOTVVUMDkjMyMzMzAw/produk-domestik-regional-bruto-per-kapita-atas-dasar-harga-berlaku-menurut-kabupaten-kota-di-provinsi-jawa-tengah--ribu-rupiah-.html` |

### 3.4 Bundel Publikasi Tahunan Terbaru (Seri Lengkap 2020-2026 untuk Cross-Check Panel 5 Tahun)
Jika ada tahun pada tabel dinamis di atas yang perlu dilengkapi secara manual per kabupaten/kota, unduh langsung PDF/Excel dari seri publikasi tahunan terbaru berikut:

| Seri Publikasi Resmi BPS Jawa Tengah | Edisi & Tanggal Rilis Terbaru | Tautan Unduh Resmi (`jateng.bps.go.id`) |
| :--- | :--- | :--- |
| **Keadaan Angkatan Kerja Provinsi Jawa Tengah (Sakernas Agustus)** | - **Agustus 2025** *(Rilis 15 Apr 2026 / Rev 4 Jun 2026)*<br>- **Agustus 2024** *(Rilis 16 Mei 2025)*<br>- **Agustus 2023** *(Rilis 17 Mei 2024)*<br>- **Agustus 2022** *(Rilis 17 Mei 2023)*<br>- **Agustus 2021** *(Rilis 18 Mei 2022)*<br>- **Agustus 2020** *(Rilis 18 Mei 2021)* | - 2025: `https://jateng.bps.go.id/id/publication/2026/04/15/846da24bda153c43f5cb0330/keadaan-angkatan-kerja-provinsi-jawa-tengah-agustus-2025.html`<br>- 2024: `https://jateng.bps.go.id/id/publication/2025/05/16/fd0bd3edf755e7d2de58531a/keadaan-angkatan-kerja-provinsi-jawa-tengah-agustus-2024.html`<br>- 2023: `https://jateng.bps.go.id/id/publication/2024/05/17/a14a36b467305a9ad8a9b22b/keadaan-angkatan-kerja-di-provinsi-jawa-tengah-agustus-2023.html`<br>- 2022: `https://jateng.bps.go.id/id/publication/2023/05/17/0b952a9526db0416e510b8f2/keadaan-angkatan-kerja-provinsi-jawa-tengah-agustus-2022.html`<br>- 2021: `https://jateng.bps.go.id/id/publication/2022/05/18/4e782ba6d798164717350798/keadaan-angkatan-kerja-provinsi-jawa-tengah-agustus-2021.html`<br>- 2020: `https://jateng.bps.go.id/id/publication/2021/05/18/058762cf57654c59266f6f31/keadaan-angkatan-kerja-provinsi-jawa-tengah-agustus-2020.html` |
| **Statistik Pendidikan Provinsi Jawa Tengah** | - **Edisi 2025** *(Rilis 7 Jul 2026 / Rev 8 Jul 2026)*<br>- **Edisi 2024** *(Rilis 7 Jul 2025)* | - 2025: `https://jateng.bps.go.id/id/publication/2026/07/07/8b6492df3a25c5302635ae41/statistik-pendidikan-provinsi-jawa-tengah-2025.html`<br>- 2024: `https://jateng.bps.go.id/id/publication/2025/07/07/813a857e2ca40d48e7b7aef3/statistik-pendidikan-provinsi-jawa-tengah-2024.html` |
| **Provinsi Jawa Tengah Dalam Angka** | - **Edisi 2026** *(Rilis 27 Feb 2026)*<br>- **Edisi 2025** *(Rilis 28 Feb 2025)* | - 2026: `https://jateng.bps.go.id/id/publication/2026/02/27/c15d76de2a762acd2303c346/provinsi-jawa-tengah-dalam-angka-2026.html`<br>- 2025: `https://jateng.bps.go.id/id/publication/2025/02/28/6f9ad30e8755ed2b706cb979/provinsi-jawa-tengah-dalam-angka-2025.html` |
| **Tinjauan PDRB Kabupaten/Kota se-Jawa Tengah** | - **Lapangan Usaha 2025** *(Rilis 3 Agu 2026)*<br>- **Pengeluaran 2025** *(Rilis 3 Agu 2026)* | - Lapangan Usaha: `https://jateng.bps.go.id/id/publication/2026/08/03/03cf3eea8fb1ef6d0cfffd9f/tinjauan-pdrb-kabupaten-kota-se-jawa-tengah-menurut-lapangan-usaha-2025.html`<br>- Pengeluaran: `https://jateng.bps.go.id/id/publication/2026/08/03/648f6e8bfc160b35825a6d67/tinjauan-pdrb-kabupaten-kota-se-jawa-tengah-menurut-pengeluaran-2025.html` |
| **Berita Resmi Statistik (BRS) Ketenagakerjaan Terbaru (Konteks Makro 2026)** | - **BRS TPT Mei 2026** *(Rilis 5 Agu 2026)*<br>- **BRS TPT Februari 2026** *(Rilis 5 Mei 2026)* | - Mei 2026: `https://jateng.bps.go.id/id/pressrelease/2026/08/05/1684/tingkat-pengangguran-terbuka--tpt--mei-2026-sebesar-4-30-persen.html`<br>- Feb 2026: `https://jateng.bps.go.id/id/pressrelease/2026/05/05/1664/tingkat-pengangguran-terbuka--tpt--pada-februari-2026-sebesar-4-24-persen.html` |
---

## 4. Rekayasa Fitur (Feature Engineering) dan Indeks Turunan

Untuk memperkuat bobot penilaian Analisis Data (40%) dan Kesesuaian Tema & Informasi (30%), data mentah dari tabel di atas diolah menjadi 5 indikator analitis turunan pada level Kabupaten/Kota ($i = 1, \dots, 35$) dan Tahun ($t = 1, \dots, 5$). Seluruh indikator rasio dan proporsi diseragamkan ke dalam skala persentase ($\displaystyle 0 - 100$) agar terhindar dari *unit scaling bug* pada regresi dan DAX. Rincian penurunan matematis tersedia di file `artifacts/catatan_metodologi_subtema4.md`.

1. **Tingkat Pengangguran Terbuka Terdidik (`TPT_Terdidik`, `TPT_Menengah`, `TPT_Tinggi`)**:
   Berdasarkan verifikasi empiris pada tabel BPS Jawa Tengah `MTg2NiMy` dan `MTg2NCMy`, BPS Jawa Tengah menyajikan **TPT Spesifik Jenjang Pendidikan** (persentase penganggur pada jenjang pendidikan Dasar ke Bawah, Menengah, dan Tinggi terhadap angkatan kerja pada masing-masing jenjang pendidikan di kabupaten/kota $i$ tahun $t$). Indikator `TPT_Terdidik` mengukur tingkat pengangguran terbuka kelompok berpendidikan menengah atas dan tinggi, disandingkan dengan `TPT_Umum` kabupaten/kota.
2. **Rasio Orientasi Vokasi Daerah Terkoreksi (`Rasio_Vokasi_SMK`)**:
   Mengukur persentase murid SMK terhadap total seluruh murid pendidikan menengah atas yang mencakup **SMA + SMK + Madrasah Aliyah (MA)** di kabupaten/kota $i$ pada tahun $t$. Penyertaan murid MA mencegah distorsi rasio vokasi semu di kabupaten dengan basis pesantren/madrasah yang besar (seperti Jepara, Kudus, Demak, Rembang, dan Brebes).
3. **Rasio Beban Pengajar Vokasi (`STR_SMK`)**:
   Rasio murid terhadap guru (*Student-Teacher Ratio*) pada jenjang SMK di kabupaten/kota $i$ pada tahun $t$ sebagai proksi kepadatan kelas dan kualitas pendampingan praktik kejuruan.
4. **Persentase Upah Formal terhadap UMK (`Wage_to_UMK_Pct`)**:
   Perbandingan antara rata-rata upah bersih pekerja formal terhadap Upah Minimum Kabupaten/Kota (UMK) yang berlaku pada tahun $t$, dinyatakan dalam skala persen ($\displaystyle 100\%$ berarti rata-rata upah formal tepat setara UMK). Nilai $\displaystyle < 100\%$ menandakan rata-rata pekerja formal di daerah tersebut masih menerima upah di bawah patokan UMK.
5. **Sub-Indeks Supply Pendidikan (`SI_Supply`) dan Sub-Indeks Serapan Kerja (`SI_Demand`) - Normalisasi Pooled Bersih**:
   Dihitung menggunakan transformasi *Min-Max* pada seluruh observasi panel (*pooled* 175 baris) agar skor konsisten lintas tahun. `SI_Supply` mengukur capaian pendidikan vertikal dari 3 komponen (`RLS`, `HLS`, `APS_16_18`; `Rasio_Vokasi_SMK` dipisah agar bebas sirkularitas dan `APS_19_23` baru tersedia di rilis 2025). `SI_Demand` dihitung dari **2 komponen bersih** (`Share_Modern_Sector` dan `Wage_to_UMK_Pct`) setelah **eksklusi Tabel BPS 2695 (`TK_Industri` & `Unit_Industri`)** akibat anomali lonjakan 5,75x dan ketidakkonsistenan cakupan antar tahun. Kolom pekerja industri pada Tabel Sakernas 1879 dilabeli sesuai definisi BPS sebagai `Pekerja_Sektor_Sekunder` (`Share_Secondary_Sector`). Bobot target `Y1_TPT_Terdidik` memakai proksi partisipasi sekolah (`APS_16_18` & `APS_19_23` 2025) karena BPS Jateng tidak merilis tabulasi silang angkatan kerja per jenjang pendidikan tingkat kab/kota.
---

## 5. Alur Metodologi Statistik (R / Python ke Power BI)

Semua pemodelan statistik dijalankan menggunakan script R atau Python yang dapat direproduksi (*reproducible script*), kemudian hasilnya diekspor ke dalam tabel terstruktur untuk divisualisasikan secara pribumi (*native visuals*) di Power BI.

```mermaid
flowchart LR
    A[Ekstraksi 12 Tabel BPS Jateng\n35 Kab/Kota x 5 Tahun] --> B[Data Cleaning & Feature Engineering\n175 Observasi Panel Seimbang]
    B --> C[Uji Outlier Mahalanobis\nData Cross-Section Tahun Terbaru]
    B --> D[Estimasi Regresi Data Panel\nCEM vs FEM vs REM]
    C --> E[Clustering 35 Kab/Kota\nK-Means vs K-Medoids PAM]
    D --> F[Uji Chow, Hausman, LM\n& Koefisien Robust SE]
    E --> G[Workbook Master_Dataset_DAC_Jateng.xlsx\n6 Sheet Terstruktur]
    F --> G
    G --> H[Power BI Dashboard\n1900 x 1100 px - 2 Halaman]
```

### 5.1 Tahap 1: Diagnostik Pencilan dan Clustering 35 Kabupaten/Kota pada Data Panel (K-Means vs K-Medoids)
1. **Perlakuan Dimensi Time-Series & Pencegahan *Curse of Dimensionality* ($\displaystyle d = 4, N = 35$)**:
   - Algoritma klasterisasi tidak dijalankan pada 175 baris *long format*, dan juga tidak menggunakan 16 fitur mentah (yang membuat matriks kovarians $\displaystyle 16 \times 16$ hampir singular pada $\displaystyle N = 35$) maupun *slope* 5 titik dari variabel survei yang rentan terhadap *sampling noise*.
   - Sebagai solusinya, setiap kabupaten/kota ($\displaystyle N = 35$) direpresentasikan oleh **4 Fitur Komposit Level Rata-rata 5 Tahun** ($\displaystyle d = 4$): (1) $\displaystyle Z_1$: Rata-rata Sub-Indeks Supply Pendidikan, (2) $\displaystyle Z_2$: Rata-rata Sub-Indeks Serapan Kerja Formal, (3) $\displaystyle Z_3$: Rata-rata Tingkat Pengangguran Terdidik, dan (4) $\displaystyle Z_4$: Rata-rata Rasio Orientasi Vokasi SMK. Rata-rata 5 tahun meredam *noise* tahunan Sakernas, menghasilkan matriks kovarians $\displaystyle 4 \times 4$ yang stabil dan *invertible*.
2. **Deteksi Pencilan Multivariat (*Robust MCD* & Ambang Beta Sampel Kecil)**:
   - Untuk mencegah *masking effect* (di mana 6 kota otonom di Jawa Tengah menarik rata-rata dan menggelembungkan kovarians klasik), pengujian jarak Mahalanobis dilakukan menggunakan estimator klasik sekaligus **Minimum Covariance Determinant (MCD - `MinCovDet`)**.
   - Mengingat $\displaystyle N = 35$ adalah sampel kecil, ambang batas dievaluasi menggunakan distribusi eksak **Beta** $\displaystyle \frac{N}{(N-1)^2} D_M^2 \sim \text{Beta}\left(\frac{p}{2}, \frac{N-p-1}{2}\right)$ di samping aproksimasi $\displaystyle \chi^2_{4, 0.975}$. Hasil deteksi pencilan ini menjadi justifikasi statistik pemilihan K-Medoids (bukan untuk membuang 6 kota otonom dari analisis).
3. **Pemilihan Algoritma & Penamaan Klaster Empiris**:
   - Membandingkan **K-Means** vs **K-Medoids (PAM)** untuk $\displaystyle k \in \{3, 4, 5\}$ menggunakan *Silhouette Coefficient* dan *Davies-Bouldin Index (DBI)*.
   - Nama profil klaster pada `Dim_Klaster_KabKota` ditetapkan secara **empiris setelah melihat karakteristik medoid/centroid hasil olahan data riil** (menghindari bias konfirmasi), dan disandingkan dengan **Kuadran Supply-Demand Modal Manusia** (diadaptasi dari pendekatan tipologi kuadran).

### 5.2 Tahap 2: Regresi Data Panel ($\displaystyle N = 35$ Kab/Kota, $\displaystyle T = 5$ Tahun)
1. **Spesifikasi Model Lengkap (Mengontrol Efek Individu, Efek Waktu, & Moderasi)**:
   - Mengestimasi **Common Effect Model (CEM)**, **One-Way Fixed Effect Model (FEM Individu $\displaystyle \alpha_i$)**, **Two-Way Fixed Effect Model (TWFE: Individu $\displaystyle \alpha_i + \text{Waktu } \lambda_t$)** untuk mengontrol guncangan makro serentak (seperti dinamika pasca-COVID), serta **Random Effect Model (REM)**.
   - Mengingat variabel capaian pendidikan (`RLS`, `HLS`) bergerak lambat secara tahunan (*low within-variation*), diestimasi pula spesifikasi **Correlated Random Effects (Pendekatan Mundlak)** yang memisahkan efek *within-district* dan *between-district*, serta **Model Interaksi Moderasi ($\displaystyle \text{Rasio\_Vokasi} \times \text{Share\_Modern}$)** beserta perhitungan efek marjinal pada persentil ke-25, ke-50, dan ke-75 dari pangsa sektor modern untuk menguji Hipotesis 1 secara presisi.
2. **Prosedur Uji Pemilihan Model & Diagnostik Asumsi**:
   - Uji Chow (CEM vs FEM), Uji Efek Waktu/Honda, Uji Hausman (FEM vs REM), dan Uji Lagrange Multiplier Breusch-Pagan (CEM vs REM).
   - Uji Multikolinearitas ($\displaystyle \text{VIF} < 10$), Uji Heteroskedastisitas (Breusch-Pagan / Modified Wald), dan Uji Autokorelasi Serial (Wooldridge / Durbin-Watson). Seluruh inferensi signifikansi dilengkapi dengan **Clustered Robust Standard Errors (Arellano)** pada level Kabupaten/Kota.
---

## 6. Skema Integrasi Data ke Power BI (`Master_Dataset_DAC_Jateng.xlsx`)

Untuk menjamin dashboard berjalan cepat, responsif, dan bebas dari kegagalan *runtime* R/Python visual di komputer dewan juri, seluruh output model disimpan ke dalam satu file Excel bersih `Master_Dataset_DAC_Jateng.xlsx` dengan **6 *sheet*** yang dihubungkan pada *Model View* Power BI:

### Sheet 1: `Fact_Panel_Jateng` (175 Baris: 35 Kab/Kota $\times$ 5 Tahun, 76 Kolom)
Berisi data historis lengkap (2020-2024) dan nilai prediksi model:
- `Kode_BPS` (Kode standar wilayah BPS Jawa Tengah: `3301` s.d. `3376`, kunci relasi ke dimensi dan peta).
- `Nama_KabKota`, `Tipe_Wilayah` (`Kabupaten` / `Kota`), `Eks_Karesidenan` (`Banyumas`, `Kedu`, `Pekalongan`, `Semarang`, `Pati`, `Surakarta`), dan `Tahun` (`2020` s.d. `2024`).
- Seluruh variabel asli ($Y_1, Y_2, X_1 \dots X_8$), variabel turunan (`Y1_TPT_Terdidik`, `Rasio_Vokasi_SMK`, `Rasio_Vokasi_Tanpa_MA`, `Pangsa_Murid_MA`, `STR_SMK`, `Wage_to_UMK_Pct`, `Share_Modern_Sector`, `SI_Supply`, `SI_Demand`, `Human_Capital_Match_Index`), serta kolom nilai suai dan residual model (`Fitted_REM`, `Resid_REM`, `Fitted_FEM1`, `Resid_FEM1`, `Fitted_TWFE`, `Resid_TWFE`).

### Sheet 2: `Dim_Klaster_KabKota` (35 Baris: 1 Baris per Kabupaten/Kota)
Berisi hasil *Clustering*, diagnostik MCD, dan tipologi kuadran:
- `Kode_BPS` (Primary Key, relasi 1-ke-banyak menuju `Fact_Panel_Jateng`).
- `Nama_KabKota`, `Tipe_Wilayah`, `Eks_Karesidenan`, serta ringkasan rata-rata 5 tahun dan tren *slope*.
- `Mahalanobis_Classic_D2`, `Mahalanobis_MCD_D2`, `Outlier_Robust_MCD`.
- `Klaster_ID` (`Klaster 1` s.d. `Klaster 4`), `Nama_Profil_Klaster`, `Is_Medoid` (`Ya` / `Tidak`), dan `Nama_Medoid_Rujukan`.
- `Kuadran_Supply_Demand` (`Kuadran I: Supply Tinggi - Serapan Tinggi`, `Kuadran II: Supply Tinggi - Serapan Rendah`, `Kuadran III: Supply Rendah - Serapan Tinggi`, `Kuadran IV: Supply Rendah - Serapan Rendah`).
- `Rekomendasi_Disdik`, `Rekomendasi_Disnaker`, dan `Alpha_Fixed_Effect_1Way`.

### Sheet 3: `Dim_Tahun` (5 Baris: 2020-2024)
Tabel dimensi waktu mandiri (`Tahun`, `Tahun_Teks`, `Fase_Ekonomi`).

### Sheet 4: `Model_Coefficients` (55 Baris Parameter Regresi Data Panel)
Berisi koefisien hasil estimasi R/Python untuk grafik efek ekonometrika dan rumus DAX simulator:
- `Model_ID`, `Variabel_Dependen`, `Nama_Variabel`, `Label_Tampilan`, `Dimensi`.
- `Beta_Koefisien` ($\displaystyle \hat{\beta}_k$), `Std_Error_Robust`, `T_Stat_Robust`, `P_Value_Robust`, `Kategori_Signifikansi`, `CI95_Lower`, `CI95_Upper`, `Std_Error_Clustered_Entity`, `P_Value_Clustered_Entity`.
- `Beta_Standardized` (digunakan sebagai panjang batang pada grafik determinan Halaman 2 agar skala antar variabel setara), serta `R2_Overall`, `R2_Within`, dan `R2_Between`.

### Sheet 5: `Model_Diagnostics` (22 Baris Uji Pemilihan Model & Asumsi Klasik)
Merangkum Uji Chow, Uji Efek Waktu, Uji LM Breusch-Pagan, Uji Hausman Klasik & Robust Mundlak, VIF, Heteroskedastisitas, Autokorelasi, dan Pesaran CD.

### Sheet 6: `Macro_2025_Snapshot` (35 Baris Rilis Makro Terbaru 2025)
Menyimpan indikator tahun 2025 yang sudah rilis (`TPT_Umum`, `TPAK`, `RLS`, `HLS`, `APS_16_18`, `APS_19_23_2025`, `Rasio_Vokasi_SMK`, `Share_Modern_Sector`, `Wage_to_UMK_Pct`) untuk konteks pembaruan tren terkini (kolom TPT per jenjang pendidikan dikosongkan karena belum rilis).

---

## 7. Spesifikasi Tata Letak Power BI (1900 x 1100 Piksel, 2 Halaman, Grid 2 x 3)

Sesuai ketentuan Guidebook, ukuran kanvas wajib dikunci pada **Width: 1900 px** dan **Height: 1100 px**, terdiri dari **2 Halaman** yang terhubung tombol navigasi interaktif, serta memiliki watermark resmi Data Slayer. Kedua halaman menggunakan tata letak **Grid 2 x 3** pada area konten utama agar proporsi setiap visual rapat dan bebas ruang kosong berlebih.

```
HALAMAN 1 (4 KPI + Grid 2 x 3 dengan Peta Spotlight Tengah Lebar):
+--------------------------------------------------------------------------------------------------+
| HEADER + NAVIGASI + FILTER (Periode, Eks-Karesidenan, Tipe Wilayah) + [Watermark]                |
+--------------------------------------------------------------------------------------------------+
| BARIS KPI: [KPI 1: Pengangguran Terdidik] [KPI 2: Porsi SMK] [KPI 3: Upah vs UMK] [KPI 4: RLS]   |
+-------------------------+----------------------------------------------+-------------------------+
| (1,1) Pengangguran per  | (1,2) Peta 4 Kelompok Karakteristik Kerja    | (1,3) Porsi Siswa SMK,  |
| Wilayah Eks-Karesidenan | Jawa Tengah (Grafik Utama / Spotlight Lebar) | SMA, & Madrasah (MA)    |
+-------------------------+------+-------------------------------+-------+-------------------------+
| (2,1) Kesiapan Pendidikan vs   | (2,2) Tren Pengangguran       | (2,3) Ringkasan Utama &         |
| Serapan Pasar Kerja (Kuadran)  | Menurut Pendidikan (2020-25)  | 5 Daerah Paling Rawan           |
+--------------------------------+-------------------------------+---------------------------------+

HALAMAN 2 (Grid 2 x 3 Sejajar - 1 Model Utama REM + Time Dummies):
+--------------------------------+-------------------------------+---------------------------------+
| (1,1) Faktor Paling Berpengaruh| (1,2) Dampak Tambah Siswa SMK | (1,3) Perbandingan Daerah vs    |
| (Beta Terstandardisasi · REM)  | di Daerah Non-Pertanian       | Contoh Kelompok & Jateng        |
+--------------------------------+-------------------------------+---------------------------------+
| (2,1) Uji Coba Skenario        | (2,2) Perkiraan Pengangguran  | (2,3) Langkah Aksi Pemprov &    |
| Kebijakan Pendidikan (3 Tuas)  | Setelah Kebijakan (+ CI 95%)  | Pemkab/Pemkot                   |
+--------------------------------+-------------------------------+---------------------------------+
```

### 7.1 Halaman 1: *Spatial Disparity & Supply-Demand Typology* (Fokus RQ1 & Konteks Makro)
1. **Header Bar (1900 x 90 px)**:
   - Judul utama dan subjudul lokus Provinsi Jawa Tengah.
   - *Page Navigator Button*: Tombol aktif **Halaman 1: Pemetaan Spasial & Tipologi Klaster** dan tombol pindah ke **Halaman 2: Determinan Panel & Simulator Kebijakan**.
   - *Slicer* ringkas (gaya *Dropdown* / *Tile*): `Tahun`, `Eks_Karesidenan` (6 wilayah), dan `Tipe_Wilayah` (Kabupaten/Kota).
   - Logo resmi Data Slayer 4.0 sebagai watermark dengan kontras yang proporsional.
2. **Baris 4 Kartu KPI Utama (1900 x 135 px)**:
   - **KPI 1**: Rata-rata Pengangguran Terdidik (`Y1_TPT_Terdidik`) Jawa Tengah (%) + *Sparkline* tren 5 tahun + selisih *YoY* (indikator warna semantik: merah jika naik, hijau/biru jika turun).
   - **KPI 2**: Rasio Orientasi Vokasi (`Rasio_Vokasi_SMK`) (%) + perbandingan TPT SMK terhadap TPT SMA tingkat provinsi.
   - **KPI 3**: Rata-rata Rasio Upah Formal terhadap UMK (`Wage_to_UMK_Ratio`) + jumlah kabupaten/kota yang rata-rata upah formalnya di bawah UMK.
   - **KPI 4**: Capaian Rata-rata Lama Sekolah (`X1_RLS`) dan Harapan Lama Sekolah (`X2_HLS`) Jawa Tengah terhadap target RPJMD Provinsi Jawa Tengah.
3. **Panel Kiri Tengah - Peta Klaster 35 Kabupaten/Kota Jawa Tengah (900 x 520 px)**:
   - Menggunakan visual peta yang langsung berjalan tanpa kendala *Preview switch* di laptop juri (**Azure Maps dengan GeoJSON Reference Layer** atau **Deneb tersertifikasi dengan TopoJSON embedded**, dilengkapi cadangan *Shape Map*).
   - Warna wilayah merepresentasikan hasil klaster **K-Medoids / K-Means** dengan palet ramah buta warna (*Okabe-Ito*) dan penanda khusus untuk kabupaten/kota **Medoid**.
4. **Panel Kanan Tengah - Kuadran Supply-Demand Modal Manusia (950 x 520 px)**:
   - Sumbu X: Sub-Indeks Kesiapan Pendidikan (`SI_Supply`, tanpa `Rasio_Vokasi` agar bebas sirkularitas).
   - Sumbu Y: Sub-Indeks Daya Serap Sektor Formal (`SI_Demand`).
   - Ukuran/Warna Gelembung: `Rasio_Vokasi_SMK` dan tingkat pengangguran terdidik, dengan garis pembagi median/rata-rata Provinsi Jawa Tengah.
5. **Panel Bawah - Kesenjangan Pendidikan & Ringkasan Otomatis (1900 x 315 px)**:
   - Sisi Kiri (1150 px): Grafik perbandingan (*Line and Clustered Column dengan Error Bars* / *Deneb Dumbbell Chart*) antara TPT Pendidikan Menengah & Tinggi vs TPT Pendidikan Dasar di 6 Eks-Karesidenan Jawa Tengah.
   - Sisi Kanan (720 px): Kotak *Dynamic Smart Narrative* & anotasi metodologi singkat agar juri penyisihan langsung memahami temuan kunci dari kanvas.

### 7.2 Halaman 2: *Econometric Drivers & Associative Scenario Simulator* (Fokus RQ2 & RQ3)
1. **Header Bar (1900 x 90 px)**:
   - Tombol kembali ke Halaman 1, *Slicer* pilih `Nama_KabKota` (atau `Klaster_ID`), serta lencana informasi klaster dan *Medoid* rujukan dari daerah yang dipilih.
2. **Panel Kiri Atas - *Econometric Effect Size, Marginal Effects & Model Diagnostics* (910 x 450 px)**:
   - Grafik batang horizontal (*Diverging Bar Chart*) nilai koefisien ($\displaystyle \hat{\beta}_k$) beserta rentang *Clustered Robust Confidence Interval* dan kurva **Efek Marjinal Vokasi terhadap Pangsa Sektor Modern** (Persentil 25, 50, 75).
   - *Callout Box* ringkas berisi hasil Uji Chow, Uji Hausman, $\displaystyle R^2$, dan alasan pemilihan estimator sehingga terverifikasi langsung di kanvas penyisihan.
3. **Panel Kanan Atas - *Benchmarking Kabupaten/Kota terhadap Medoid Klaster* (940 x 450 px)**:
   - Grafik profil perbandingan indikator utama antara **Kabupaten/Kota Terpilih** vs **Kabupaten/Kota Medoid (Percontohan Klaster)** vs **Rata-rata Jawa Tengah**.
4. **Panel Bawah - *Simulasi Skenario Berbasis Asosiasi Panel (DAX) & Matriks Aksi* (1900 x 520 px)**:
   - **Parameter Slider Interaktif (*What-If Parameters* dalam satuan Poin Persentase / `pp`)**:
     Hanya mengaktifkan variabel yang terbukti relevan/signifikan secara statistik dengan satuan **poin persentase (`pp`)** yang bebas ambiguitas skala (misal $\Delta \text{Pangsa Sektor Modern}$ dalam $\text{pp}$, $\Delta \text{Rasio Upah terhadap UMK}$ dalam $\text{pp}$, dan $\Delta \text{Rasio Vokasi SMK}$ dalam $\text{pp}$).
   - **Kartu Hasil Simulasi Skenario + Rentang Interval Kepercayaan 95%**: Menampilkan **TPT Terdidik Aktual** vs **Estimasi Skenario TPT Terdidik** lengkap dengan batas bawah dan batas atas ($\displaystyle \pm 1{,}96 \times \text{SE}_{\text{robust}}$) serta memperhitungkan **suku interaksi moderasi ($\displaystyle \hat{\gamma}$)** sehingga sensitivitas simulasi di kabupaten industri berbeda secara dinamis dari kabupaten agraris.
   - **Tabel Matriks Rekomendasi Kebijakan Operasional**: Rekomendasi spesifik bagi **Dinas Pendidikan & Kebudayaan Provinsi Jawa Tengah** (wewenang SMA/SMK) dan **Disnakertrans / Bappeda Kabupaten/Kota**.

---

## 8. Pembagian Tugas Spesifik Tim (Selaras Rubrik Penyisihan vs Final)

| Anggota | Fokus Babak Penyisihan (s.d. 22 Nov 2026) | Fokus Babak Final Top 10 (1-19 Des 2026) | Output File / Artefak |
| :--- | :--- | :--- | :--- |
| **Azmi**<br>*(Data & Econometrics)* | Mengunduh data resmi BPS Jateng, *cleaning* & *feature engineering* 175 baris, uji *Robust MCD*, klasterisasi K-Means vs K-Medoids ($d=4$), regresi panel lengkap (CEM, FEM, TWFE, REM, Mundlak, Interaksi) dengan *Robust SE*, serta membuat `Master_Dataset_DAC_Jateng.xlsx` dan dokumentasi Jupyter Notebook. | Pendalaman uji ketahanan (*robustness checks*) tambahan dan penulisan bagian metodologi/hasil di template Paper Final. | - `Master_Dataset_DAC_Jateng.xlsx`<br>- `Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb`<br>- Dokumentasi teknis di `./artifacts/` |
| **Jatni**<br>*(Power BI & UI/UX)* | Merancang layout 1900 x 1100 px (`.svg` ringan dari Figma), mulai membangun visual sejak Minggu 1, mengimplementasikan peta bebas masalah *Preview*, rumus DAX simulator ber-CI & ber-interaksi, menguji link *Publish to Web*, serta mengekspor `.pbix` dan `.pdf`. | Penyempurnaan interaktivitas untuk *live demo* di hadapan juri dan optimasi tampilan statis untuk post Instagram Juara Favorit (`@dataslayer.tup`). | - File `Dashboard_DAC_NamaTim.pbix` & `DAC_NamaTim.pdf`<br>- Link *Publish to Web* |
| **Dzaky**<br>*(Domain, Copywriting & Paper)* | **Prioritas Penyisihan**: Merancang *in-canvas copywriting* (judul analitis, *callout* penjelasan kuadran & model di dalam dashboard, serta matriks rekomendasi kebijakan di Sheet 2) agar dashboard 100% *self-explanatory* tanpa paper. | **Prioritas Final**: Menuangkan modul analisis ke dalam template resmi Paper Final (`https://data-slayer.com/paper`) pada 1-7 Des 2026 dan menyusun dek presentasi final. | - Teks Narasi Kanvas & Matriks Kebijakan Sheet 2<br>- Paper Final (Babak Final) & PPT |

---

## 9. Timeline Pengerjaan dan Milestone Mingguan

- **Minggu 1 (25 Oktober - 1 November 2026): Data Feasibility Gate, Pendaftaran Batch 1 & Fondasi Desain**
  - **Azmi**: Menyelesaikan pengunduhan data resmi BPS Jawa Tengah, *cleaning*, pemodelan klaster & regresi panel, serta menghasilkan `Master_Dataset_DAC_Jateng.xlsx` siap pakai.
  - **Jatni**: Tes fitur *Publish to Web* pada akun Microsoft 365 kampus, menyiapkan *wireframe* Figma (`.svg`), dan memilih visual peta (*Azure Maps* / *Deneb*).
  - **Dzaky**: Menyusun struktur narasi di dalam kanvas (*in-canvas storytelling*) dan pendaftaran tim pada Batch 1 (Rp30.000, sebelum 8 November 2026).
- **Minggu 2 (2 - 8 November 2026): Konstruksi Penuh Halaman 1 Power BI**
  - **Jatni**: Membangun Halaman 1 Power BI (4 KPI dengan *sparkline* *pooled*, Peta Klaster 35 Kab/Kota, Kuadran Supply-Demand Modal Manusia, dan grafik perbandingan TPT per Eks-Karesidenan).
  - **Dzaky & Azmi**: Mengisi tabel matriks rekomendasi kebijakan spesifik per klaster berdasarkan profil empiris *Medoid* yang ditemukan dari data.
- **Minggu 3 (9 - 15 November 2026): Konstruksi Halaman 2 & Simulator DAX Ber-Interaksi**
  - **Jatni & Azmi**: Membangun Halaman 2 Power BI (Grafik Efek Koefisien Panel & Efek Marjinal, *Benchmarking* terhadap Medoid, dan *What-If Simulator* dengan suku interaksi $\hat{\gamma}$ serta rentang CI 95% dalam satuan `pp`).
  - **Dzaky**: Memoles seluruh teks anotasi di Halaman 1 dan Halaman 2 agar memenuhi bobot Kesesuaian Tema & Informasi (30%) dan Analisis Data (40%).
- **Minggu 4 (16 - 21 November 2026): Audit Aksesibilitas Juri & Submisi Babak Penyisihan**
  - **Seluruh Tim**: Uji buka `.pbix` di perangkat lain, pastikan `DAC_NamaTim.pdf` tajam dan terbaca utuh (termasuk untuk penilaian Juara Favorit di Instagram `@dataslayer.tup`), sertakan `README_Akses_Juri.txt` (berisi link *Publish to Web*), kemas dalam `DAC_NamaTim.zip` (< 100 MB), dan unggah maksimal **21 November 2026**.
- **Babak Final (1 - 19 Desember 2026): Penulisan Paper Final & Presentasi Top 10**
  - **1 - 7 Desember 2026**: Penyusunan dan pengumpulan Paper Analisis menggunakan template resmi `https://data-slayer.com/paper`.
  - **8 - 19 Desember 2026**: Persiapan dek presentasi dan simulasi tanya jawab final.

---

## 10. Checklist Kepatuhan Teknis (Anti-Diskualifikasi)

- [ ] **Ukuran Kanvas Presisi**: Pengaturan *Canvas Settings* pada kedua halaman Power BI bernilai tepat **1900 x 1100 piksel**.
- [ ] **Jumlah Halaman**: Tepat **2 Halaman utama** terhubung tombol navigasi (halaman *Custom Tooltip* berstatus *Hidden*).
- [ ] **Watermark Resmi**: Watermark dari `https://data-slayer.com/watermark` terpasang di kedua halaman sesuai ketentuan panitia.
- [ ] **Surat Orisinalitas Karya**: Surat orisinalitas (`https://data-slayer.com/orisinalitas`) telah diisi dan ditandatangani (wajib, tanpa lampiran ini berisiko diskualifikasi).
- [ ] **Jaminan Aksesibilitas Dewan Juri (Mitigasi Diskualifikasi Hal. 5)**: File tunggal `.pbix` (bukan folder `.pbip`) menggunakan *Import Mode* mandiri, menghindari jebakan *Preview Feature* yang mati default, didampingi ekspor visual `DAC_NamaTim.pdf` beresolusi tinggi serta tautan **Publish to Web** di dalam `README_Akses_Juri.txt`.
- [ ] **Kelengkapan Submisi Penyisihan**: Mengunggah `DAC_NamaTim.zip` (< 100 MB, berisi file dashboard + dataset Excel) dan `DAC_NamaTim.pdf` sesuai ketentuan halaman 5-6 Guidebook.
