# Portofolio Praktikum Computer Vision (P1–P12) — SIMUTEH

**SIMUTEH (Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra)** merupakan portofolio praktikum mata kuliah **Computer Vision**, Program Studi Teknik Informatika, Universitas Muhammadiyah Sukabumi (TA 2026/2027), Dosen Pengampu: Asriyanik, M.T.

## Identitas Mahasiswa

- **Nama:** Daffa Naufal Fadhil  
- **NIM:** 2330521011  
- **Kelas:** TI-7D  
- **SEED Dataset Sintetis:** 1011 (4 digit terakhir NIM)  
- **Repositori GitHub:** [https\://github.com/Kayyin1/simuteh-2330521011](https://github.com/Kayyin1/simuteh-2330521011)

## Struktur Repositori

```
simuteh-2330521011/
├── data/
│   ├── sintetis/         # 60 citra daun teh (SEED = 1011): 20 sehat, 20 ringan, 20 berat
│   └── tahap2/           # 300 citra tahap 2 untuk klasifikasi P11–P12 (100 per kelas)
├── notebook/
│   ├── P1-P4_Evaluasi_SIMUTEH.ipynb
│   ├── P5_P6_Tepi_dan_Morfologi_SIMUTEH.ipynb
│   ├── P7_Segmentasi_SIMUTEH.ipynb
│   ├── P9_Ekstraksi_Fitur_SIMUTEH.ipynb
│   ├── P10_Transformasi_Geometri_SIMUTEH.ipynb
│   ├── P11_Klasifikasi_Fitur_SIMUTEH.ipynb
│   └── P12_CNN_SIMUTEH_Lengkap.ipynb
├── src/
│   ├── buat_dataset_sintetis.py
│   ├── utils_cv.py
│   ├── praproses.py
│   ├── utils_tepi.py
│   ├── bercak.py
│   ├── utils_segmentasi.py
│   ├── segmentasi.py
│   ├── fitur.py
│   └── klasifikasi.py
├── hasil/                # Grafik, tabel CSV, JSON parameter, model (.joblib / .keras)
├── laporan/              # Laporan P5–P6 dan dokumen pendukung portofolio
├── LOGBOOK_dan_Refleksi_SIMUTEH.md
└── README.md
```

## Ringkasan Cakupan Pertemuan (P1–P12)

| Pertemuan | Topik | Luaran Utama |
| :---- | :---- | :---- |
| **P1–P4** | Setup, Citra Digital, Histogram/CLAHE, Konvolusi/Filter | Dataset sintetis SEED \= 1011, src/praproses.py, evaluasi P1–P4 |
| **P5–P6** | Deteksi Tepi (Canny) & Morfologi / Connected Components | Laporan P5–P6, hasil/param\_bercak.json, F1 Canny Kanal R 0,976 vs Gray 0,748, akurasi SIMUTEH v0.3 **96,7%** (58/60) |
| **P7** | Segmentasi (Global, Otsu, Adaptive), Watershed, IoU & Dice | src/segmentasi.py, hasil/param\_segmentasi.json, evaluasi IoU/Dice & overlay |
| **P8** | UTS | — |
| **P9** | Ekstraksi Fitur (Bentuk, Hu, HSV, GLCM, LBP, HOG) & Rasio Fisher | src/fitur.py, hasil/p9\_fitur\_daun.csv, hasil/p9\_fisher\_ranking.csv |
| **P10** | Transformasi Geometri, Interpolasi, ORB & RANSAC Homography | hasil/p10\_perbandingan\_interpolasi.csv, hasil/p10\_orb\_ransac\_matches.png |
| **P11** | Klasifikasi Fitur Rekayasa (KNN, SVM Linear & RBF, 5-Fold CV) | src/klasifikasi.py, hasil/model\_svm\_p11.joblib, Confusion Matrix uji |
| **P12** | CNN & Transfer Learning (MobileNetV2), Augmentasi, Fine-Tuning | hasil/model\_tl\_p12.keras, evaluasi TUGAS 3.2, 4.2, dan 5.4 |

## Cara Menjalankan Ulang

Seluruh notebook dirancang berjalan mandiri di **Google Colab**:

1. Buka file .ipynb yang diinginkan di Google Colab.  
2. Untuk P12\_CNN\_SIMUTEH\_Lengkap.ipynb, aktifkan **Runtime → Change runtime type → T4 GPU**.  
3. Pastikan NAMA \= "Daffa Naufal Fadhil", NIM \= "2330521011", KELAS \= "TI-7D", dan SEED \= 1011\.  
4. Klik **Runtime → Run all**. Dataset sintetis dibangkitkan otomatis tanpa unggahan berkas eksternal.

## Catatan Dataset & Etika

Portofolio ini sepenuhnya menggunakan **dataset sintetis** yang dibangkitkan oleh src/buat\_dataset\_sintetis.py untuk keperluan akademik. Sebelum digunakan pada penentuan harga atau mutu daun teh nyata di lapangan, sistem perlu diuji ulang pada citra nyata dengan izin pemilik kebun/mitra serta peninjauan manusia (*human-in-the-loop*).