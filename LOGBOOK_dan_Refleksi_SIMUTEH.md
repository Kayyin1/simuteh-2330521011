# Logbook, Checklist Responsible CV, dan Refleksi Individu

## Portofolio Praktikum Computer Vision (P1–P12) — SIMUTEH

- **Nama:** Daffa Naufal Fadhil  
- **NIM:** 2330521011 (SEED \= 1011\)  
- **Kelas:** TI-7D  
- **Program Studi:** Teknik Informatika, Universitas Muhammadiyah Sukabumi (TA 2026/2027)

---

## 1\. Logbook Praktikum P1–P12

| Pertemuan | Aktivitas Utama | Status |
| :---- | :---- | :---- |
| **P1** | Persiapan Python, OpenCV, Google Colab, GitHub, struktur folder portofolio | Selesai |
| **P2** | Eksplorasi ruang warna RGB/HSV/Grayscale dan sifat citra digital | Selesai |
| **P3** | Operasi titik, histogram, koreksi gamma, equalization, dan CLAHE kanal V | Selesai |
| **P4** | Konvolusi, filter rerata/Gaussian/median, unsharp masking, PSNR | Selesai |
| **P5** | Deteksi tepi Canny (perbandingan Kanal Gray vs Kanal R, sigma=2.0, 30/90) | Selesai |
| **P6** | Morfologi (elips 5×5), connected components, penyaringan bercak (SIMUTEH v0.3, akurasi 96,7%) | Selesai |
| **P7** | Segmentasi daun (Otsu \+ morfologi), Watershed, evaluasi IoU & Dice | Selesai |
| **P8** | Ujian Tengah Semester (UTS) | — |
| **P9** | Ekstraksi fitur bentuk (Hu), warna (HSV/R/Hue), tekstur (GLCM/LBP), HOG & Rasio Fisher | Selesai |
| **P10** | Transformasi geometri, perbandingan interpolasi, ORB \+ Lowe Ratio \+ RANSAC | Selesai |
| **P11** | Klasifikasi tahap 2 (300 citra) dengan KNN, SVM Linear, dan SVM RBF (5-fold CV) | Selesai |
| **P12** | CNN dari awal, augmentasi, Transfer Learning MobileNetV2 (frozen & fine-tuning), evaluasi citra utuh | Selesai |

## 2\. Checklist Responsible Computer Vision

- [x] **Reproduksibilitas:** Seluruh eksperimen memakai SEED \= 1011 yang deterministik dan terdokumentasi di README.md.  
- [x] **Bebas Kebocoran Data (*Data Leakage*):** Pembagian data tahap 2 dilakukan berstrata (60/20/20) dan normalisasi fitur (StandardScaler) maupun augmentasi hanya di-*fit*/diterapkan pada data latih.  
- [x] **Transparansi Keterbatasan Dataset:** Dataset yang digunakan adalah citra sintetis; akurasi pada dataset sintetis tidak otomatis merepresentasikan performa pada daun teh nyata di lapangan dengan variasi latar, embun, dan pencahayaan ekstrem.  
- [x] **Keadilan & Bias Model Terlatih:** Model MobileNetV2 dilatih awal pada ImageNet (bukan khusus daun teh tropis), sehingga validasi dengan peta oklusi dan uji lapangan nyata tetap diperlukan.  
- [x] **Privasi & Izin Data:** Tidak menggunakan data pribadi individu atau citra berhak cipta tanpa izin.  
- [x] **Pengawasan Manusia (*Human-in-the-Loop*):** SIMUTEH dirancang sebagai alat bantu pemeriksaan mutu, bukan penentu harga tunggal otomatis yang merugikan petani.

## 3\. Refleksi Individu & Nilai AIK

Selama mengerjakan portofolio **SIMUTEH** dari P1 sampai P12, saya memahami bagaimana sebuah sistem visi komputer dibangun secara bertahap dan terukur mulai dari praproses pencahayaan, pemilihan kanal warna yang tepat (Kanal R terbukti jauh lebih tahan terhadap gangguan tulang daun dibanding grayscale pada deteksi tepi Canny), morfologi, segmentasi Watershed, ekstraksi fitur rekayasa, hingga klasifikasi berbasis *machine learning* (SVM/KNN) dan *deep learning* (CNN & Transfer Learning MobileNetV2).

Salah satu pembelajaran teknis terpenting adalah bahwa kualitas masukan dan pencegahan kebocoran data sering kali lebih menentukan daripada kerumitan arsitektur model. Pemotongan area daun, pemilihan augmentasi yang masuk akal secara domain, serta penggunaan laju belajar kecil saat *fine-tuning* (lr=1e-5 dibanding 1e-3) memberi dampak langsung terhadap stabilitas dan akurasi validasi.

Dari sisi nilai Al-Islam dan Kemuhammadiyahan (AIK), pengembangan sistem seperti SIMUTEH mengingatkan pentingnya amanah, kejujuran ilmiah, dan kebermanfaatan (*khairunnas anfa'uhum linnas*). Kejujuran dalam melaporkan kesalahan prediksi (misalnya pada kondisi bayangan dan kontras\_rendah), keterbukaan mengenai batas data sintetis, serta komitmen menjaga akurasi agar tidak merugikan petani teh merupakan tanggung jawab nyata seorang insinyur informatika.