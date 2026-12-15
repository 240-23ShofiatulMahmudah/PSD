---
title: UAS-Klasifikasi Kerapian Penyusunan Alas Kaki

---

---
title: UAS-Klasifikasi Kerapian Penyusunan Alas Kaki

---



# Klasifikasi Kerapian Alas Kaki

## Latar belakang dan permasalahan

Alas kaki yang diletakkan di depan ruangan sering tersusun tidak teratur. Menilai kerapiannya secara manual memakan waktu dan bersifat subjektif. Proyek ini menguji apakah foto area alas kaki dapat dinilai otomatis oleh komputer sebagai Rapi atau Berantakan, menggunakan ekstraksi fitur citra klasik dan Machine Learning (tanpa deep learning).

![image alt](GAMBAR1.jpg)

![image alt](GAMBAR2.jpg)

## Tujuan dan dua kelas

Tujuan : untuk menerima satu foto, lalu menghasilkan kelas beserta tingkat kepercayaan prediksinya.

| Kelas | Makna |
|---|---|
| **Rapi** | Alas kaki tersusun teratur, umumnya di rak atau berjajar. |
| **Berantakan** | Alas kaki tersebar, bertumpuk tidak teratur, atau berserakan di lantai. |

## Gambaran proses klasifikasi

```mermaid
flowchart TD
    N0["Foto"]
    N1["Preprocessing (128×128, grayscale)"]
    N2["Ekstraksi fitur (GLCM + warna)"]
    N3["StandardScaler"]
    N4["Random Forest"]
    N5["Rapi / Berantakan"]
    N0 --> N1 --> N2 --> N3 --> N4 --> N5
```




# Business Understanding

## Apa itu klasifikasi?

Klasifikasi adalah tugas *supervised learning*: model mempelajari pola dari data berlabel, lalu memprediksi kategori data baru. Pada proyek ini kategorinya hanya dua (klasifikasi biner): Rapi dan Berantakan.

## Klasifikasi citra

Klasifikasi citra memberi label pada sebuah gambar. Komputer tidak melihat objek seperti manusia, sehingga gambar diubah dahulu menjadi angka yang disebut fitur (misalnya tekstur dan warna). Fitur inilah yang dipelajari algoritma. Pendekatan ini disebut ekstraksi fitur klasik, berbeda dengan deep learning yang mempelajari fitur secara otomatis.


## Tujuan dan manfaat

**Tujuan:** membangun model klasifikasi dua kelas dari fitur citra klasik, membandingkan tiga algoritma, dan mengevaluasinya pada data uji terpisah.

**Manfaat:** memberi dasar sistem penilaian kerapian otomatis, serta bahan belajar 

# Data Understanding

## Sumber dan struktur dataset

Dataset berupa foto alas kaki yang dikelompokkan dalam folder kelas `RAPI` dan `BERANTAKAN`, masing-masing berisi subfolder Kelompok hingga sampai 7. Dataset dibaca dari berkas ZIP di Google Drive (`Klasifikasi_Alas_Kaki.zip`) lalu diperiksa otomatis oleh notebook.

## Hasil pemeriksaan dataset

| Pemeriksaan | Hasil (dari output notebook) |
|---|---|
| File ditemukan | 856 (Rapi 436, Berantakan 420) |
| Format file | `.jpg` 608, `.jpeg` 232, `.heic` 16 |
| File tidak didukung | 16 file `.heic` (semuanya kelas Rapi), dikeluarkan |
| File valid terbaca | 840 |
| Resolusi | lebar 720 sampai 9248 px, tinggi 720 sampai 6944 px |
| Duplikat persis (hash MD5) | 634 dibuang |
| **Dataset bersih** | **206 gambar unik** |

### Distribusi kelas setelah pembersihan

| Kelas | Jumlah gambar unik |
|---|---|
| Rapi | 102 |
| Berantakan | 104 |
| **Total** | **206** |

Kedua kelas hampir seimbang, sehingga tidak diperlukan *resampling*.

:::warning
Struktur folder di notebook terlihat **berlapis** (folder `KLASIFIKASI CITRA SEPATU` di dalam folder yang sama, dengan isi berulang). Karena itu 840 file valid hanya menghasilkan 206 gambar unik. Dataset efektif jauh lebih kecil dari angka 840.
:::

## Karakteristik data

Foto umumnya berasal dari kamera ponsel, dengan resolusi dan orientasi beragam, di area rak sepatu di depan pintu, dengan pencahayaan yang berbeda ada sinar matahari dan bayangan. Variasi ini membuat tugas tidak mudah.

![image alt](GAMBAR3.png)

## Pemeriksaan rusak dan duplikat

- **Rusak/tidak didukung:** setiap file dibuka dengan Pillow; file yang gagal dibaca atau berformat tidak didukung ditandai dan dikeluarkan. Satu-satunya temuan adalah 16 file HEIC.
- **Duplikat:** dihitung hash MD5 tiap file. Gambar identik hanya disimpan satu. Gambar identik yang berlabel berbeda dibuang seluruhnya karena labelnya meragukan.
- Tujuan pembersihan: mencegah foto yang sama muncul di data latih dan data uji, yang akan membuat akurasi tampak lebih baik dari kenyataan.



# Data Preparation



| No | Tahap | Fungsi dan tujuan |
|---|---|---|
| 1 | Pemeriksaan dan pemilihan gambar | Memastikan hanya format yang bisa dibaca yang diproses. |
| 2 | Pembersihan data | Mengeluarkan file rusak/tidak didukung (16 HEIC). |
| 3 | Penghapusan duplikat | Membuang 634 duplikat (MD5) agar data latih dan uji tidak bocor. |
| 4 | Pembacaan gambar | Membaca file dengan Pillow. |
| 5 | Koreksi orientasi EXIF | Foto ponsel sering disimpan miring dengan metadata rotasi. Koreksi membuat gambar tegak seperti yang terlihat pengguna. |
| 6 | Konversi ke RGB | Menyeragamkan mode warna (misalnya menghapus kanal alpha) menjadi 3 kanal. |
| 7 | Resize 128×128 piksel | Menyeragamkan ukuran dan menekan waktu komputasi. Memakai OpenCV `INTER_AREA`, cocok untuk memperkecil gambar. |
| 8 | Grayscale | Membuat citra 1 kanal untuk fitur tekstur (GLCM, HOG, statistik). |
| 9 | Normalisasi 0–1 | Membagi nilai piksel dengan 255. Pada contoh di notebook, rentang menjadi 0,0157 sampai 0,9765. |

![image alt](GAMBAR4.png)

Hasil preprocessing dua bentuk: `gray` (uint8, untuk GLCM/statistik) dan `rgb_norm` (float 0–1, untuk fitur warna dan HOG).

```python
from preprocessing import load_image_rgb, preprocess_image

rgb  = load_image_rgb("foto.jpg")                 # baca + koreksi EXIF + RGB
prep = preprocess_image(rgb, (128, 128))          # resize + grayscale + normalisasi
prep["gray"].shape, prep["rgb_norm"].shape        # (128, 128), (128, 128, 3)
```

:::info
Parameter preprocessing dan fitur didefinisikan di satu berkas (`config.py`) dan salinannya disimpan di dalam file model, sehingga aplikasi selalu memakai pengaturan yang sama dengan training.
:::

---

# Feature Extraction dan Seleksi Fitur

Ekstraksi fitur mengubah gambar menjadi deretan angka yang menggambarkan karakteristiknya. Notebook mengekstrak empat kelompok fitur dari setiap gambar:

| Kelompok | Jumlah fitur | Gambaran |
|---|---|---|
| GLCM | 15 | Tekstur |
| HOG | 1764 | Bentuk dan arah tepi |
| Color moments | 6 | Warna |
| Statistik | 4 | Intensitas dan tepi |

## 1. GLCM (Gray Level Co-occurrence Matrix)

GLCM menghitung seberapa sering pasangan piksel dengan tingkat abu-abu tertentu muncul bersebelahan. Dari matriks tersebut diturunkan ukuran tekstur. Pengaturan di notebook: 32 level abu-abu, jarak piksel 1, 3, 5, empat arah (0°, 45°, 90°, 135°) yang dirata-ratakan. Hasilnya 5 properti × 3 jarak = 15 fitur.

| Properti | Arti | Kaitan dengan alas kaki |
|---|---|---|
| Contrast | Perbedaan intensitas antar piksel bertetangga | Tinggi bila banyak tepi tajam (sepatu gelap di lantai terang) |
| Energy | Keseragaman tekstur | Tinggi pada area halus seperti lantai polos |
| Correlation | Keterkaitan linear intensitas piksel tetangga | Menggambarkan keteraturan pola |
| Homogeneity | Kedekatan nilai piksel bertetangga | Tinggi bila gambar mulus |
| Dissimilarity | Selisih rata-rata intensitas | Mirip contrast, lebih linear |

## 2. HOG (Histogram of Oriented Gradients)

HOG membagi gambar menjadi sel, menghitung arah gradien (arah tepi) tiap sel, lalu menormalkannya per blok. Pengaturan: 9 orientasi, `pixels_per_cell` 16×16, `cells_per_block` 2×2, normalisasi L2-Hys, menghasilkan **1764 fitur**. HOG menangkap bentuk dan arah tepi, misalnya garis rak atau kontur sepatu.

## 3. Color moments

Rata-rata dan simpangan baku kanal R, G, dan B (6 fitur). Rata-rata menunjukkan warna dominan, simpangan baku menunjukkan variasi warna.

## 4. Fitur statistik

Empat fitur dari citra grayscale: mean intensitas, standard deviation, entropy histogram intensitas (tingkat keragaman), dan edge density (proporsi piksel tepi hasil Canny).

## Seleksi kelompok fitur 

Tidak semua kelompok otomatis dipakai. Notebook menguji semua 15 kombinasi kelompok fitur dengan SVM (RBF, parameter bawaan) memakai 5-fold cross-validation pada data training saja (data uji tidak disentuh). Metrik: F1-macro.

| Peringkat | Kombinasi | Jumlah fitur | F1-macro CV | Std |
|---|---|---|---|---|
| 1 | glcm + warna | 21 | 0,717 | 0,032 |
| 2 | hog + statistik | 1768 | 0,711 | 0,038 |
| 5 | warna | 6 | 0,706 | 0,064 |
| 6 | glcm | 15 | 0,705 | 0,055 |
| 15 | statistik | 4 | 0,615 | 0,034 |


Kelompok yang terpilih: GLCM + warna (21 fitur). Interpretasi: selisih antara peringkat 1 dan peringkat 2 sampai 10 (sekitar 0,006 sampai 0,018) jauh lebih kecil daripada simpangan bakunya (0,03 sampai 0,06). Jadi keunggulan GLCM + warna tipis dan belum tentu nyata. Alasan praktis memilihnya: skor tertinggi, hanya 21 fitur (dibanding 1.700-an pada kombinasi berisi HOG), dan lebih sederhana. Fitur statistik sendirian paling lemah.

---

# Modeling

## Tahapan pembangunan model

1. **Penggabungan fitur terpilih**: GLCM (15) + warna (6) menjadi matriks 206 × 21.
2. **Stratified train-test split 80/20** (`random_state=42`): 164 gambar training (Rapi 81, Berantakan 83) dan **42 gambar testing** (Rapi 21, Berantakan 21). *Stratified* menjaga proporsi kelas sama di kedua bagian.
3. **Cross-validation** 5-fold (stratified) hanya pada data training, untuk memilih algoritma dan hyperparameter. Data testing tidak dipakai di tahap ini.
4. **StandardScaler di dalam Pipeline**: rata-rata dan simpangan baku dihitung hanya dari data training tiap fold, lalu diterapkan ke data validasi. Cara ini mencegah *data leakage*.
5. **Perbandingan algoritma + tuning** dengan `GridSearchCV` (skor F1-macro).
6. **Pemilihan model terbaik** dan training ulang pada seluruh 164 data training.

## Tiga algoritma yang dibandingkan

**Support Vector Machine (SVM).** Mencari batas pemisah (*hyperplane*) dengan margin terlebar antar kelas, kernel RBF memungkinkan batas yang melengkung.
- Kelebihan: kuat pada data berdimensi tinggi dan data kecil.
- Kekurangan: peka terhadap skala dan parameter (`C`, `gamma`), sehingga perlu scaler.

**K-Nearest Neighbors (KNN).** Menentukan kelas dari mayoritas *k* tetangga terdekat.
- Kelebihan: sederhana, tanpa proses training.
- Kekurangan: peka terhadap skala fitur dan fitur yang tidak relevan, lambat pada data besar.

**Random Forest.** Kumpulan banyak pohon keputusan yang dilatih pada sampel data dan fitur acak, hasilnya divoting. 
- Kelebihan: tahan terhadap *overfitting*, tidak peka terhadap skala, dapat memberi probabilitas.
- Kekurangan: model lebih besar dan kurang mudah ditafsirkan.

Ketiganya umum dipakai pada klasifikasi citra berbasis fitur klasik, terutama pada dataset kecil.

## Hasil perbandingan (CV pada data training)

| Algoritma | F1-macro CV | Std | Parameter terbaik |
|---|---|---|---|
| SVM | 0,761 | 0,039 | `C=100, gamma=0.001, kernel=rbf` |
| KNN | 0,738 | 0,072 | `metric=manhattan, n_neighbors=9, weights=distance` |
| **Random Forest** | **0,774** | 0,068 | `max_depth=10, min_samples_leaf=1, n_estimators=500` |

**Model terpilih: Random Forest** (500 pohon, kedalaman maksimum 10, `class_weight="balanced"`) di dalam pipeline dengan StandardScaler.


# Evaluation

Evaluasi memakai **42 gambar testing** yang sama sekali tidak dipakai saat pemilihan fitur, pemilihan algoritma, maupun tuning.

## Metrik yang digunakan

| Metrik | Arti |
|---|---|
| Accuracy | Proporsi prediksi benar dari seluruh data |
| Precision | Dari yang diprediksi suatu kelas, berapa yang benar-benar kelas itu |
| Recall | Dari semua gambar kelas itu, berapa yang berhasil ditemukan |
| F1-Score | Rata-rata harmonik precision dan recall |
| Confusion matrix | Tabel jumlah prediksi benar dan salah tiap kelas |

## Hasil

| Kelas | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| Rapi | 0,857 | 0,571 | 0,686 | 21 |
| Berantakan | 0,679 | 0,905 | 0,776 | 21 |
| Macro avg | 0,768 | 0,738 | 0,731 | 42 |

**Accuracy = 0,738 (73,8%)**, yaitu 31 dari 42 gambar benar.

![image alt](GAMBAR5.png)

| | Prediksi Rapi | Prediksi Berantakan |
|---|---|---|
| **Aslinya Rapi** | 12 | 9 |
| **Aslinya Berantakan** | 2 | 19 |

![image alt](GAMBAR6.png)

## Interpretasi

- **Model cenderung menebak "Berantakan".** Recall Berantakan tinggi (90,5%), tetapi recall Rapi hanya 57,1%: 9 dari 21 gambar Rapi salah diprediksi Berantakan, sedangkan hanya 2 gambar Berantakan yang meleset.
- **Precision Rapi tinggi (85,7%)**: jika model menyebut Rapi, hasilnya umumnya benar. Tetapi model terlalu "pelit" memberi label Rapi.
- Total **11 kesalahan** dari 42. Pada contoh kesalahan di bawah, beberapa gambar Rapi berupa rak berisi banyak sepatu yang tampak ramai; fitur warna dan tekstur tidak memahami susunan sebenarnya.
- F1-macro CV training (0,774) sedikit lebih tinggi daripada F1-macro uji (0,731). Selisih ini wajar karena data kecil.


# Deployment

## Penyimpanan model (`.pkl`)

Notebook menyimpan satu berkas `model/model_klasifikasi.pkl` (sekitar 580 KB) berisi sebuah *dictionary*: `pipeline` (StandardScaler + Random Forest), `selected_groups` (`glcm`, `warna`), `params` (pengaturan preprocessing dan fitur), `class_names` (`Rapi`, `Berantakan`), `test_metrics`, `info`, dan `versions`. Karena pengaturan disimpan bersama model, aplikasi tidak perlu menebak parameter. Model dilatih dengan **scikit-learn 1.6.1**, sehingga versi yang sama harus dipasang (`scikit-learn==1.6.1`).

## Alur prediksi

```mermaid
flowchart TD
    N0["Input gambar"]
    N1["Validasi (JPG/PNG, ≤10 MB)"]
    N2["Preprocessing 128×128"]
    N3["Ekstraksi 21 fitur"]
    N4["predict_proba"]
    N5["Kelas + kepercayaan"]
    N0 --> N1 --> N2 --> N3 --> N4 --> N5
```

```python
rgb  = load_image_rgb(file)                                          # baca + EXIF + RGB
vec  = extract_feature_vector(rgb, bundle["selected_groups"], bundle["params"])
p    = bundle["pipeline"].predict_proba(vec.reshape(1, -1))[0]       # [P(Rapi), P(Berantakan)]
label = bundle["class_names"][p.argmax()]                            # kelas terbesar
```

**Tingkat kepercayaan** adalah probabilitas kelas terpilih dari Random Forest (proporsi suara pohon). Nilainya mendekati 50% berarti model ragu.

## Aplikasi Streamlit 

Aplikasi menyediakan: unggah foto (JPG/PNG), pengambilan foto dengan kamera, tampilan kelas **Rapi/Berantakan** beserta probabilitasnya, tab informasi model, dan tombol pengambilan foto dari ESP32-CAM. Jalankan dengan `python -m streamlit run app.py`. Pengujian otomatis (21 tes) memverifikasi bahwa file model, preprocessing, urutan fitur, dan prediksi aplikasi sama dengan notebook keempat foto contoh diprediksi benar.

## Integrasi ESP32-CAM

ESP32-CAM bertugas **hanya mengambil foto** dan mengirimnya lewat Wi-Fi (`/capture`); klasifikasi tetap dilakukan di laptop oleh model yang sama. Tersedia firmware (`ShoeSense_CAM.ino`, untuk board AI-Thinker) dan klien Python di aplikasi.

![image alt](GAMBAR7.png)
