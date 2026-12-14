# UAS Machine Learning — 241011401458

**Nama:** RIZKY WISNUSAPUTRA  
**NIM:** 241011401458  
**Kelas:** REG B  
**Mata kuliah:** Machine Learning  
**Random state:** 58

## Deskripsi

Repositori ini berisi pengerjaan UAS Machine Learning. Ada tiga eksperimen utama: K-Means untuk mengelompokkan pelanggan kedai kopi, PCA dan K-Means untuk melihat segmen smartphone, serta Q-Learning untuk mencari jalur pada labirin.

Notebook sudah ditinjau dari sisi bahasa dan kode. Penjelasan dibuat lebih ringkas dan dikaitkan dengan angka hasil eksperimen, sementara urutan soal dan implementasi utama tetap dipertahankan.

## Metode

- StandardScaler, K-Means, silhouette score, PCA, GridWorld, Q-Learning, dan fungsi visualisasi utama diimplementasikan menggunakan NumPy.
- Pandas digunakan untuk membaca dataset, membuat tabel, dan merangkum hasil.
- Matplotlib digunakan untuk grafik dan visualisasi.
- Scikit-learn hanya digunakan pada bagian bonus untuk membandingkan hasil.
- Seluruh eksperimen utama menggunakan `RANDOM_STATE = 58`.

## Ringkasan hasil

### A. K-Means — data pelanggan kopi

- Dataset berisi 120 pelanggan dengan dua fitur.
- Jumlah cluster yang dipilih adalah **4**, dengan silhouette score tertinggi **0,6325**.
- Inertia terbaik dari 10 inisialisasi untuk K=4 adalah **23,6910**.
- Profil cluster menunjukkan empat pola: rutin hemat, jarang berkunjung, reguler menengah, dan premium sesekali.
- Pelanggan baru P5 memiliki jarak dua centroid terdekat yang paling berdekatan (selisih sekitar **0,169**), sehingga posisinya paling dekat dengan batas cluster.

### B. PCA + K-Means — data smartphone

- Dataset berisi 120 smartphone dan tujuh fitur.
- Dua komponen utama mempertahankan **78,95%** variasi data. Tiga komponen diperlukan untuk melewati 80%, dengan total **85,81%**.
- Jumlah cluster terpilih pada ruang PCA adalah **4**.
- Setelah label cluster disejajarkan secara optimal, **2 dari 120 smartphone** memiliki pengelompokan berbeda antara model PCA dan model tujuh fitur.
- Segmen yang terbentuk adalah menengah serbaguna, performa dan baterai, flagship kamera, serta entry-level.

### C. Q-Learning — labirin

- Ukuran labirin adalah **7 × 9**.
- Jalur manual terpendek melalui lumpur membutuhkan 8 langkah dengan reward **4** (reward lumpur -10). Jalur tanpa lumpur membutuhkan 10 langkah dengan reward **11**.
- Random agent pada 1.000 episode menghasilkan 53 goal, 919 hole, dan 28 timeout.
- Rata-rata reward Q-Learning meningkat dari **-44,04** pada 50 episode pertama menjadi **9,88** pada 50 episode terakhir.
- Agent greedy hasil training mencapai goal dalam **10 langkah** dengan reward **11**.
- Reward lumpur yang membuat dua jalur manual setara adalah **-3**.
- Pada eksperimen alpha, `alpha=0.01` belum menemukan jalur goal dalam 500 episode, sedangkan `alpha=0.1` dan `alpha=0.5` berhasil.
- Pada eksperimen epsilon decay, `epsilon_decay=0.999` mempertahankan eksplorasi lebih lama dan menghasilkan reward training yang lebih rendah.

## Isi folder

```text
uas-machine-learning-241011401458-final/
├── README.md
├── tugas_UAS_final.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Cara menjalankan

1. Pastikan Python 3 dan Jupyter Notebook atau JupyterLab sudah terpasang.
2. Simpan notebook bersama ketiga file CSV dalam satu folder.
3. Buka `tugas_UAS_final.ipynb` melalui Jupyter.
4. Pilih **Run All** untuk menjalankan seluruh sel dari awal sampai akhir.

Library utama:

```bash
pip install numpy pandas matplotlib jupyter
```

Untuk menjalankan bagian bonus, instal scikit-learn:

```bash
pip install scikit-learn
```

## Catatan

Notebook final telah dijalankan ulang dari awal sampai akhir. Output tabel dan grafik tersimpan di dalam file `.ipynb`. Dataset CSV disertakan tanpa perubahan.
