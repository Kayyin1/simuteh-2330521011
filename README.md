# Portofolio Praktikum Computer Vision (P1–P12) — SIMUTEH

**SIMUTEH (Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra)** merupakan portofolio praktikum mata kuliah **Computer Vision**, Program Studi Teknik Informatika, Universitas Muhammadiyah Sukabumi (TA 2026/2027), Dosen Pengampu: Asriyanik, M.T.

## Identitas Mahasiswa
- **Nama:** Daffa Naufal Fadhil
- **NIM:** 2330521011
- **Kelas:** TI-7D
- **SEED Dataset Sintetis:** `1011` (4 digit terakhir NIM)
- **Repositori GitHub:** https://github.com/Kayyin1/simuteh-2330521011

## Struktur Repositori
```text
simuteh-2330521011/
├── hasil/                # Grafik, tabel CSV, JSON parameter, model (.joblib / .keras)
├── laporan/
│   └── Laporan_P5-P6_2330521011_Daffa Naufal Fadhil.pdf
├── notebook/
│   ├── P1_P4_Computer_Vision.ipynb
│   ├── P5_P6_Tepi_dan_Morfologi_SIMUTEH.ipynb
│   ├── P7_Segmentasi_SIMUTEH.ipynb
│   ├── P9_Ekstraksi_Fitur_SIMUTEH.ipynb
│   ├── P10_Transformasi_Geometri_SIMUTEH.ipynb
│   ├── P11_Klasifikasi_Fitur_SIMUTEH.ipynb
│   └── P12_CNN_SIMUTEH.ipynb
├── src/                  # Modul Python yang dipakai ulang antarpertemuan
├── .gitignore
├── LOGBOOK_dan_Refleksi_SIMUTEH.md
├── README.md
└── requirements.txt
```

> **Catatan Dataset:** Folder `data/` (`sintetis/` dan `tahap2/`) sengaja tidak disertakan di repositori karena dibangkitkan otomatis oleh `src/buat_dataset_sintetis.py` (`SEED = 1011`) setiap kali notebook dijalankan di Google Colab.

## Ringkasan Cakupan Pertemuan (P1–P12)
| Pertemuan | Topik | Luaran Utama |
|---|---|---|
| **P1–P4** | Setup, Citra Digital, Histogram/CLAHE, Konvolusi/Filter | Dataset sintetis `SEED = 1011`, `src/praproses.py`, evaluasi P1–P4 |
| **P5–P6** | Deteksi Tepi (Canny) & Morfologi / Connected Components | Laporan P5–P6, `hasil/param_bercak.json`, F1 Canny Kanal R `0,976` vs Gray `0,748`, akurasi SIMUTEH v0.3 **96,7%** (58/60) |
| **P7** | Segmentasi (Global, Otsu, Adaptive), Watershed, IoU & Dice | `src/segmentasi.py`, `hasil/param_segmentasi.json`, evaluasi IoU/Dice & overlay |
| **P8** | UTS | — |
| **P9** | Ekstraksi Fitur (Bentuk, Hu, HSV, GLCM, LBP, HOG) & Rasio Fisher | `src/fitur.py`, `hasil/p9_fitur_daun.csv`, `hasil/p9_fisher_ranking.csv` |
| **P10** | Transformasi Geometri, Interpolasi, ORB & RANSAC Homography | `hasil/p10_perbandingan_interpolasi.csv`, `hasil/p10_orb_ransac_matches.png` |
| **P11** | Klasifikasi Fitur Rekayasa (KNN, SVM Linear & RBF, 5-Fold CV) | `src/klasifikasi.py`, `hasil/model_svm_p11.joblib`, Confusion Matrix uji |
| **P12** | CNN & Transfer Learning (MobileNetV2), Augmentasi, Fine-Tuning | `hasil/model_tl_p12.keras`, evaluasi TUGAS 3.2, 4.2, 5.4, dan analisis P12.1–P12.15 |

## Cara Menjalankan Ulang
Seluruh notebook dirancang berjalan mandiri di **Google Colab**:
1. Buka file `.ipynb` yang diinginkan di Google Colab.
2. Untuk `P12_CNN_SIMUTEH.ipynb`, aktifkan **Runtime → Change runtime type → T4 GPU**.
3. Pastikan `NAMA = "Daffa Naufal Fadhil"`, `NIM = "2330521011"`, `KELAS = "TI-7D"`, dan `SEED = 1011`.
4. Klik **Runtime → Run all**. Dataset sintetis dibangkitkan otomatis tanpa unggahan berkas eksternal.

## Catatan Dataset & Etika
Portofolio ini sepenuhnya menggunakan **dataset sintetis** yang dibangkitkan oleh `src/buat_dataset_sintetis.py` untuk keperluan akademik. Sebelum digunakan pada penentuan harga atau mutu daun teh nyata di lapangan, sistem perlu diuji ulang pada citra nyata dengan izin pemilik kebun/mitra serta peninjauan manusia (*human-in-the-loop*).
