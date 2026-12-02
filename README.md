# KOMPAS TERDIDIK: Dashboard Pengangguran Terdidik dan Ketidaksesuaian Vokasi Jawa Tengah

Dashboard interaktif Power BI dan pipeline ekonometrika panel untuk membedah tingginya tingkat pengangguran lulusan SMA/SMK dan perguruan tinggi di 35 kabupaten/kota Provinsi Jawa Tengah (panel 2020-2024 dan snapshot makro 2025). Proyek ini disusun oleh Tim BigDonss untuk Dashboard Analytics Competition (DAC) Data Slayer 4.0, Sub-Tema 4: Pendidikan untuk Masa Depan Dunia Kerja.

- Akses interaktif (Power BI Publish to Web): `[LINK_PUBLISH_TO_WEB_POWER_BI]` (belum terisi, tautan publikasi akan diperbarui)
- Pratinjau lokal tanpa Power BI: buka `Prototype_Dashboard_DAC_Jateng.html` langsung di browser

## Pratinjau Dashboard

### Halaman 1: Pemetaan Wilayah, Klaster K-Medoids, dan Tren Pengangguran

Halaman pertama menampilkan empat kartu KPI dengan sparkline 2020-2024, peta tematik empat klaster karakteristik kerja Jawa Tengah, perbandingan TPT per eks-karesidenan, komposisi siswa SMK-SMA-MA, kuadran kesiapan pendidikan vs serapan pasar kerja, serta lima daerah paling rawan.

![Halaman 1 Dashboard KOMPAS TERDIDIK](assets/dashboard_page1.png)

### Halaman 2: Faktor Pemicu Panel REM dan Simulator Kebijakan

Halaman kedua menyajikan koefisien terstandardisasi model regresi data panel, peta urgensi berbasis rata-rata dan arah tren TPT terdidik, perbandingan indikator tiap daerah terhadap contoh kelompok (medoid), tiga tuas simulasi kebijakan (lama sekolah, partisipasi usia 16-18 tahun, dan porsi siswa SMK) lengkap dengan interval kepercayaan 95%, serta rincian langkah untuk Dinas Pendidikan dan Dinas Tenaga Kerja.

![Halaman 2 Dashboard KOMPAS TERDIDIK](assets/dashboard_page2.png)

## Temuan Empiris Utama

Seluruh angka di bawah ini dihitung dari berkas mentah portal resmi BPS Provinsi Jawa Tengah (`jateng.bps.go.id`) pada 35 kabupaten/kota selama lima tahun (175 observasi panel seimbang) melalui [Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb](Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb).

- Rata-rata TPT terdidik Jawa Tengah mencapai 6,36% (lulusan SMA/SMK 6,93% dan perguruan tinggi 4,59%), lebih tinggi dibanding TPT lulusan SD/SMP (2,94%) maupun TPT umum (5,40%). Pada rilis makro 2025, TPT umum turun ke 4,41%.
- Memasukkan siswa Madrasah Aliyah (rata-rata 13,24% dari total murid menengah) ke penyebut rasio vokasi menurunkan rata-rata porsi siswa SMK dari 64,38% menjadi 55,99%, sehingga koridor berbasis madrasah seperti Demak, Kudus, dan Jepara tidak terbaca bias.
- Audit data menemukan lonjakan jumlah tenaga kerja industri sebesar 5,75 kali dalam lima tahun pada Tabel BPS 2695 tanpa catatan perubahan cakupan, sehingga variabel tersebut dikeluarkan dari indeks permintaan dan seluruh model panel.
- Jarak Mahalanobis klasik gagal mendeteksi pencilan (0 daerah karena masking effect), sementara Robust Mahalanobis berbasis Minimum Covariance Determinant (MCD, ambang batas chi-square 11,14) mendeteksi 7 daerah berpola ekstrem: Cilacap, Brebes, Kota Magelang, Demak, Kota Semarang, Kota Salatiga, dan Kab. Tegal.
- Dari model panel Random Effects dengan efek waktu dan entity-clustered standard error (`R2 overall = 0,4868`, lolos uji Hausman `p = 0,6182` dan Mundlak CRE `p = 0,3734`), Rata-Rata Lama Sekolah (RLS) menjadi faktor penekan pengangguran terdidik terkuat (`beta = -1,7722`, `p = 0,0012`). Sebaliknya, porsi siswa SMK berasosiasi positif terhadap TPT terdidik (`beta = +0,0797`, `p = 0,0359`).
- Uji interaksi moderasi (`Rasio_Vokasi_SMK x Share_Modern_Sector`, koefisien `+0,3950`, `p = 0,0338`) memperlihatkan efek marjinal kenaikan 1% porsi SMK naik dari +0,014 poin persentase di daerah agraris (P10, belum signifikan) menjadi +0,165 poin persentase di wilayah non-pertanian tinggi (P90).

### Ringkasan 4 Klaster K-Medoids (PAM)

Kami memilih K-Medoids (PAM eksak BUILD + SWAP, `k = 4`, jarak Euclidean pada fitur terstandardisasi) agar pusat kelompok berupa kabupaten/kota nyata yang tidak tertarik oleh 7 daerah ekstrem. Kualitas klaster menghasilkan Silhouette 0,3122, Davies-Bouldin 0,9476, dan Calinski-Harabasz 23,07.

| Klaster | Profil Kelompok | Jumlah Daerah | Medoid Nyata | TPT Terdidik (%) | Porsi SMK (%) | Upah Formal/UMK (%) |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: |
| K1 | Kota Jasa & Kampus | 5 | Kota Surakarta | 4,98 | 53,48 | 118,83 |
| K2 | Sabuk Industri Seimbang | 11 | Kab. Semarang | 5,15 | 58,31 | 101,82 |
| K3 | Basis Madrasah & Semi-Agraris | 7 | Kab. Jepara | 5,55 | 43,96 | 100,90 |
| K4 | Zona Rawan Pengangguran Terdidik | 12 | Kab. Purbalingga | 8,52 | 61,93 | 98,03 |

## Struktur Repositori

| Path | Isi dan Fungsi |
| :--- | :--- |
| `Dashboard_DAC_Jateng.pbix` | File Power BI Desktop utama (2 halaman kanvas 1900 x 1100 px, 12 tabel backend, 80+ measure DAX, visual hybrid native dan HTML Content, palet Okabe-Ito). |
| `Prototype_Dashboard_DAC_Jateng.html` | Prototipe interaktif 2 halaman berbasis HTML/CSS/SVG yang bisa dibuka langsung di browser tanpa lisensi Power BI. |
| `Master_Dataset_DAC_Jateng.xlsx` | Dataset hasil olahan bersih berisi 6 sheet (`Fact_Panel_Jateng`, `Dim_Klaster_KabKota`, `Dim_Tahun`, `Model_Coefficients`, `Model_Diagnostics`, `Macro_2025_Snapshot`). |
| `Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb` | Notebook Python reproduksi penuh dari data mentah JSON BPS, audit missing values, Robust MCD, PAM `k = 4`, estimasi 6 model panel, 22 uji diagnostik, hingga ekspor Excel. |
| `assets/` | Tangkapan layar final Halaman 1 dan Halaman 2 dashboard. |
| `docs/PRD_DAC_DataSlayer4.md` | Dokumen spesifikasi produk, rancangan tata letak 1900 x 1100 px, dan daftar kepatuhan teknis. |
| `docs/powerbi_backend_pipeline.md` | Dokumentasi skema relasi Power Query dan seluruh formula DAX. |
| `artifacts/raw_bps/` | Data mentah JSON hasil tarikan langsung dari portal BPS Provinsi Jawa Tengah. |
| `artifacts/hasil_analisis_panel_klaster.md` | Laporan ringkas angka empiris klasterisasi dan 6 spesifikasi regresi panel. |
| `artifacts/catatan_metodologi_subtema4.md` | Catatan detail justifikasi statistik dan keterbatasan data. |
| `artifacts/katalog_sumber_dataset.md` | Daftar kode tabel dan tautan sumber resmi BPS Jateng. |
| `artifacts/DAC_DataSlayer4_Jateng_OkabeIto.json` | Tema warna Power BI berbasis palet Okabe-Ito ramah buta warna. |

## Cara Menjalankan Ulang

1. Untuk mereproduksi seluruh perhitungan dan menghasilkan ulang `Master_Dataset_DAC_Jateng.xlsx`, jalankan seluruh sel di `Notebook_Analisis_Panel_Klaster_DAC_Jateng.ipynb` dengan Python 3 (membutuhkan `pandas`, `numpy`, `scipy`, `scikit-learn`, `statsmodels`, `linearmodels`, dan `openpyxl`).
2. Untuk membuka dashboard di Power BI Desktop, buka `Dashboard_DAC_Jateng.pbix`. Jika ingin menyegarkan koneksi data lokal, masuk ke Transform Data > Data source settings > Change Source, lalu arahkan ke lokasi lokal `Master_Dataset_DAC_Jateng.xlsx`.
3. Untuk melihat tata letak dan simulasi cepat tanpa Power BI, buka `Prototype_Dashboard_DAC_Jateng.html` di browser modern.

## Stack dan Metode

- Pengolahan data dan ekonometrika: Python (`pandas`, `numpy`, `scipy`, `scikit-learn`, `statsmodels`, `linearmodels`)
- Metode statistik: Robust Mahalanobis (MCD), K-Medoids (PAM), Random Effects Panel Regression dengan Time Dummies, Entity-Clustered Robust SE (Arellano), uji Chow, Breusch-Pagan LM, Hausman, Mundlak CRE, dan Pesaran CD
- Visualisasi: Microsoft Power BI Desktop (DAX, Power Query, HTML Content custom visual, palet Okabe-Ito) dan prototipe HTML/SVG
