# SIMUTEH - Evaluasi Praktikum P1-P4 Computer Vision
Nama: Nama Mahasiswa | NIM: 2330521011 | Kelas: TI-6A | SEED: 1011

## Cara menjalankan
1. `pip install -r requirements.txt`
2. Dari folder utama: `python src/buat_dataset_sintetis.py`
3. Jalankan notebook di folder `notebook/` dari awal sampai akhir.

## Ringkasan hasil
- Kanal terpilih: R (KB tertinggi pada semua kondisi cahaya)
- Praproses final: {"gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "penapis": "median", "kernel": 3}
- Rerata KB sesudah praproses per kondisi: {'bayangan': 8.23, 'gelap': 10.76, 'kontras_rendah': 7.15, 'normal': 14.0, 'terang': 11.72}
