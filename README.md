# Komstat_7_RB

# 📊 Tugas Besar Komputasi Statistik
## Tema: Estimasi Interval Kepercayaan Bootstrap untuk Rata-Rata dan Selisih Rata-Rata ISPU dan PM2.5 antara Sumatera Selatan dan Lampung

### 👨‍💻 Tim Penulis
- Dafa Elpriza (124450131)
- Ghiyats Thabularasa Meardhy (124450067)
- Cerine Sihotang (124450049)

---

## 📌 Deskripsi Proyek
Repositori ini berisi pengumpulan tugas besar mata kuliah Komputasi Statistik yang berfokus pada estimasi interval kepercayaan (CI) 95% untuk rata-rata dan selisih rata-rata konsentrasi PM2,5 serta Indeks Standar Pencemar Udara (ISPU) antara Sumatera Selatan dan Lampung menggunakan metode bootstrap. Dataset yang digunakan adalah data sekunder kualitas udara ISPU Indonesia tahun 2026 (10.000 observasi, 26 variabel) yang diperoleh dari Kaggle. Analisis dibatasi pada 550 observasi, yaitu 396 observasi Sumatera Selatan dan 154 observasi Lampung, dengan periode pengamatan 3 Januari hingga 22 Oktober 2026.

Data PM2,5 Sumatera Selatan sangat menceng ke kanan (skewness 1,93; Shapiro-Wilk p < 0,001), sehingga asumsi normalitas pada CI-t kurang terpenuhi. Karena itu, laporan ini membandingkan empat jenis CI bootstrap (Normal, Basic, Percentile, dan BCa) dengan CI klasik (CI-t dan uji Welch), serta melakukan analisis sensitivitas terhadap observasi bertanda asap kebakaran hutan dan lahan (karhutla).

Proses analisis meliputi:
- Memuat dataset dan memfilter provinsi Sumatera Selatan dan Lampung
- Membersihkan dan memvalidasi data (missing value, duplikat, logika PM2,5 ≤ PM10, konsistensi kategori ISPU)
- Mendeteksi pencilan dengan aturan IQR (dipertahankan karena mencerminkan episode pencemaran nyata)
- Menghitung statistik deskriptif, skewness, serta uji normalitas Shapiro-Wilk
- Visualisasi distribusi (histogram, boxplot, QQ-plot) dan pola rata-rata PM2,5 bulanan
- Bootstrap satu sampel (rata-rata per provinsi) dengan B = 10.000 replikasi
- Bootstrap dua sampel (selisih rata-rata Sumatera Selatan − Lampung) dengan resampling terpisah per provinsi
- Membentuk CI 95% Normal, Basic, Percentile, dan BCa menggunakan paket `boot`, lalu membandingkannya dengan CI-t dan Welch
- Analisis sensitivitas pada subkelompok dengan dan tanpa asap karhutla serta tanpa pencilan IQR
- Menginterpretasikan hasil dan implikasinya

---

## 📂 Struktur Repo
```
📁 tugas-besar-komputasi-statistik
│
├── README.md
│
└── Tugas Besar/
    ├── CodeR_7_RB.Rmd
    ├── indonesia_kualitas_udara_ispu_enriched.csv
    ├── Laporan_7_RB.docx
    ├── Poster_7_RB.pdf
    ├── PPT_7_RB.pptx
    └── Video_7_RB.mp4
```

---

## 🎥 Video Presentasi
Untuk penjelasan lebih interaktif, silakan tonton video presentasi kami di sini:
👉 [Video_7_RB.mp4](Tugas%20Besar/Video_7_RB.mp4)

---

## 📈 Hasil Utama
- Distribusi PM2,5 dan ISPU Sumatera Selatan sangat menceng ke kanan dengan banyak pencilan, sedangkan Lampung mendekati simetris
- Rata-rata PM2,5 Sumatera Selatan 58,20 µg/m³ (CI BCa 95%: 52,45–64,75), lebih tinggi daripada Lampung 38,59 µg/m³ (36,43–40,68)
- Rata-rata ISPU Sumatera Selatan 97,89 (91,70–104,91) dan Lampung 78,27 (75,34–80,97)
- Selisih rata-rata PM2,5 sebesar 19,61 µg/m³ (CI BCa 95%: 13,53–26,53) dan selisih ISPU sebesar 19,62 (12,88–27,19); kedua interval tidak memuat nol dan sejalan dengan uji Welch
- Pada data Sumatera Selatan, CI BCa bergeser ke kanan dibandingkan CI-t; pada Lampung seluruh metode menghasilkan interval yang hampir sama
- Selisih antarprovinsi dibentuk oleh 72 observasi bertanda asap karhutla (rata-rata 182,24 µg/m³); tanpa observasi tersebut, rata-rata Sumatera Selatan (30,63 µg/m³) justru lebih rendah daripada Lampung
- Implikasi: perlunya penguatan peringatan dini dan pengendalian karhutla pada musim kemarau (Juni–September)

> **Catatan:** nama stasiun pada dataset tidak selalu sesuai dengan provinsi yang tercatat, sehingga hasil diinterpretasikan sebagai perbandingan antarkelompok berdasarkan label provinsi pada dataset, bukan klaim mutlak mengenai kualitas udara riil kedua provinsi.

---

## 🛠 Tools & Teknologi
- R (tidyr, readr, dplyr, lubridate, ggplot2, boot)
- R Markdown untuk analisis yang dapat direproduksi
- GitHub untuk kolaborasi dan publikasi

---

## ▶️ Cara Menjalankan
1. Unduh dataset dari [Kaggle](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-kualitas-udara-polusi-ispu-2026) dan simpan sebagai `indonesia_kualitas_udara_ispu_enriched.csv`.
2. Ubah path pada fungsi `read_csv()` di `tubes_komstat_bootstrap.Rmd` sesuai lokasi berkas di komputer Anda.
3. Pasang paket yang dibutuhkan: `install.packages(c("tidyr", "readr", "dplyr", "lubridate", "ggplot2", "boot"))`.
4. Jalankan (knit) `tubes_komstat_bootstrap.Rmd`. Seed acak ditetapkan `set.seed(2026)` dengan B = 10.000 replikasi.

---

## 📚 Referensi Utama
- World Health Organization, *WHO Global Air Quality Guidelines: Particulate Matter (PM2.5 and PM10), Ozone, Nitrogen Dioxide, Sulfur Dioxide and Carbon Monoxide*. Geneva: WHO, 2021.
- Kementerian Lingkungan Hidup dan Kehutanan RI, *Peraturan Menteri LHK Nomor P.14/MENLHK/IKLIM/2020 tentang Indeks Standar Pencemar Udara*. Jakarta, 2020.
- B. Efron, "Bootstrap methods: Another look at the jackknife," *Ann. Stat.*, vol. 7, no. 1, pp. 1–26, 1979.
- B. Efron and R. J. Tibshirani, *An Introduction to the Bootstrap*. New York: Chapman & Hall, 1993.
- "Indonesia kualitas udara ISPU (enriched)," dataset sekunder, 2026. https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-kualitas-udara-polusi-ispu-2026
- R Core Team, *R: A Language and Environment for Statistical Computing*. Vienna, Austria: R Foundation for Statistical Computing. https://www.R-project.org/
- A. Canty and B. Ripley, "boot: Bootstrap R (S-Plus) functions," R package. https://CRAN.R-project.org/package=boot

---

## ✨ Catatan
Repositori ini dibuat sebagai bagian dari tugas besar mata kuliah *Komputasi Statistik* di Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA), 2026.
