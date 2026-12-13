---
title: Catatan_Tahapan_Project_Deteksi_Suara_Kebocoran_Gas (2).md

---

# Catatan Tahapan Pengerjaan Project: Sistem Deteksi Suara Kebocoran Gas/Pipa Berbasis Random Forest dengan Noise Reduction dan Klasifikasi Multikelas

Sumber: notebook *Deteksi Suara.ipynb* (Google Colab), hasil audit artefak proyek, dan paket aplikasi web `deteksi_suara_siap_deploy_kelompok_7.zip`. Grafik ada di Lampiran A (Gambar 1–9) dan struktur folder proyek di Lampiran B.

## Gambaran Umum

**Tujuan.** Membangun aplikasi yang menggabungkan pengurangan kebisingan (noise reduction) dengan pengenalan sumber suara, sehingga dapat mendeteksi suara kebocoran gas/pipa (desis) dari rekaman audio. Sistem memakai fitur MFCC dan fitur spektral, model Random Forest, dan dipasang di aplikasi web. Rancangan ini dimaksudkan lebih kuat daripada klasifikasi Random Forest 2 kelas atau 4 kelas saja.

**Dua model klasifikasi.** Proyek memiliki dua model dengan dataset, jumlah fitur, dan tujuan evaluasi berbeda, sehingga hasilnya tidak boleh dicampur:

- **Model biner Bocor/Normal:** Random Forest 200 pohon, 50 fitur, dilatih dari dataset 725 segmen.
- **Model 4 kelas AC/Desis manusia/Kipas/Ular:** Random Forest 200 pohon, 52 fitur, dilatih dari 3.973 segmen. Model ini memberi konteks sumber suara dan tidak menggantikan hasil deteksi kebocoran.

**Alur pengerjaan.** Persiapan → pengumpulan data → segmentasi → ekstraksi fitur → pembagian data dan model biner → uji suara pengecoh (4 kategori) → optimasi → uji noise → integrasi web → audit dataset dan eksperimen biner → pemulihan artefak model 4 kelas → ringkasan akurasi dan hasil uji → status dan pekerjaan yang belum selesai.

| Percobaan | Hasil utama |
| --- | --- |
| Normal vs Bocor (uji 221 segmen) | Akurasi 100% |
| Normal vs Bocor, 5-fold StratifiedGroupKFold | Rata-rata akurasi 99,87% |
| 4 kategori suara pengecoh (uji 889 segmen) | Akurasi 80,54%, F1 macro 59,74% |
| Optimasi hyperparameter (CV 3 fold) | F1 macro 41,22% → 43,71% |
| Uji noise SNR 20 / 10 / 5 / 0 dB | Akurasi 82,79 / 69,18 / 7,76 / 7,54% |

Validitas angka di atas dibahas pada Tahap 10 sampai 12.

## Tahap 1 — Persiapan Lingkungan

- Pustaka: librosa 0.11.0, soundfile, scipy, scikit-learn, matplotlib, seaborn, pandas.
- Folder proyek: `dataset/normal`, `dataset/bocor`, `hasil`.
- Konfigurasi audio: sample rate 16.000 Hz, segmen 1 detik, `N_FFT` 512, frame 400 sampel (25 ms), hop 160 sampel (10 ms), 20 MFCC, 40 mel band.

## Tahap 2 — Pengumpulan dan Pemeriksaan Data (Dataset Biner)

- **Kelas bocor:** 18 rekaman suara gas bocor (mp3/wav) dari `gas bocor.zip`, sebagian bernama `freesound_community-...`.
- **Kelas normal:** folder *no leak acoustic data*. Nama file menunjukkan jenis pipa (PE, PVC, steel, ductile iron) dan sensor (hydrophone, noise logger).
- Jumlah dataset dicek sebelum dilanjutkan: awalnya bocor 18 dan normal 0, lalu kelas normal diisi dari data *no leak*.
- Durasi audio diperiksa dengan ffprobe: rekaman di bawah 1 detik dan di atas 60 detik diidentifikasi, dan file yang gagal dibaca dilaporkan.

## Tahap 3 — Segmentasi dan Preprocessing

- Audio dipotong per **1 detik**, lalu setiap segmen dinormalisasi amplitudonya (dibagi nilai absolut maksimum).
- Hasil awal: **725 segmen** (normal 386, bocor 339).
- Pemeriksaan segmen senyap (RMS < 0,001): 23 segmen.
- Setiap segmen disimpan bersama metadata (nama file, kelas, nomor segmen, RMS). Metadata ini penting untuk pembagian per kelompok rekaman.
- Audit lanjutan terhadap segmentasi ini ada pada Tahap 10.9.

## Tahap 4 — Ekstraksi Fitur dan Eksplorasi

- Fitur per segmen: MFCC 1–20 (mean dan std) ditambah zcr, rms, centroid, bandwidth, rolloff, dan flatness (mean dan std). Versi awal memiliki 50 fitur, versi akhir **52 fitur** (penambahan bandwidth mean dan std).
- Eksplorasi (Gambar 1):
  - `flatness_mean` dan `flatness_std`: kelas bocor jauh lebih tinggi, kelas normal hampir 0.
  - `mfcc_8_mean`: bocor sekitar −15, normal sekitar −39.
  - `mfcc_2_mean`: bocor sekitar −25, normal sekitar 108.
- Kedua kelas terlihat sangat terpisah pada banyak fitur.

## Tahap 5 — Pembagian Data dan Model Normal vs Bocor

- Data dibagi **per kelompok rekaman** agar segmen dari rekaman yang sama tidak muncul di training dan testing sekaligus. Hasil pemeriksaan di notebook: kelompok tumpang tindih = 0 (tidak ada group leakage). Seed final 20.
- Data uji: 221 segmen (normal 113, bocor 108).
- Model: Random Forest, 200 pohon, `class_weight='balanced'`.
- Hasil: akurasi 100%, tanpa salah prediksi (Gambar 3).
- StratifiedGroupKFold 5 fold: rata-rata akurasi **99,87%**, fold 1 sekitar 99,3% dan fold lain 100% (Gambar 4).
- Fitur terpenting: `flatness_mean`, `flatness_std`, `mfcc_8_mean`, `mfcc_2_mean`, `mfcc_7_mean` (Gambar 2).
- **Uji diagnostik:** pohon keputusan berkedalaman 1 yang hanya memakai `flatness_mean` juga mencapai akurasi 1,0. Artinya kedua kelas sangat mudah dipisahkan.
- *Catatan penyusun (interpretasi, bukan kesimpulan notebook):* dengan hasil sesempurna ini, kemungkinan penyebabnya adalah perbedaan sumber rekaman kedua kelas (suara gas dari Freesound vs rekaman sensor pipa), bukan sulitnya mengenali kebocoran. Temuan audit karakteristik audio (Tahap 10.9) sejalan dengan dugaan ini: seluruh audio normal berformat 8 kHz mono, sedangkan audio bocor beragam.
- Validitas pembagian data dan hasil 100% ini diaudit pada Tahap 10.

## Tahap 6 — Uji Lanjutan: 4 Kategori Suara Pengecoh

**Dataset.** Dataset multikelas terdiri dari 68 audio awal dengan 64 hash unik (4 kelompok duplikasi). Ke-64 audio distandarkan menjadi WAV mono 16 kHz PCM16. Hasil segmentasi adalah 3.973 segmen 1 detik dari 63 rekaman asli (satu file berdurasi 0,914312 detik tidak menghasilkan segmen penuh), semuanya valid.

| Kategori | Segmen | Rekaman asli |
| --- | --- | --- |
| AC | 863 | 14 |
| Desis manusia | 453 | 23 |
| Kipas | 2.526 | 16 |
| Ular | 131 | 10 |

- Potongan sisa di bawah 1 detik (63 file, rata-rata 0,37 detik, minimum 0,00075 detik, maksimum 0,984 detik) disimpan terpisah dan tidak dipakai sebagai segmen.
- Ekstraksi 52 fitur (40 statistik MFCC dan 12 statistik fitur spektral lain) disimpan ke `dataset_fitur_audio.csv`.
- **Pembagian final (StratifiedGroupKFold, random state 25):** training 3.084 segmen (51 rekaman), testing 889 segmen (12 rekaman, 22,38%), data leakage 0. Testing: AC 174, Desis manusia 68, Kipas 631, Ular 16.

**Random Forest baseline** (200 pohon, `class_weight='balanced'`, `random_state=42`, waktu latih 4,8 detik):

| Metrik | Nilai |
| --- | --- |
| Akurasi training | 100% |
| Akurasi testing | 80,54% |
| Precision macro | 82,78% |
| Recall macro | 59,16% |
| F1 macro | 59,74% |
| F1 weighted | 74,91% |

- Recall per kelas: Desis manusia 100%, Kipas 98,4%, Ular 25% (4 dari 16), **AC hanya 13,2%** (23 dari 174).
- Kesalahan terbesar: 145 segmen AC diprediksi Kipas, dan 12 segmen Ular diprediksi Desis manusia (Gambar 7).
- Fitur terpenting: `mfcc_4_mean`, `zcr_mean`, `rms_mean`, `mfcc_2_mean`, `rolloff_mean`, `centroid_mean` (Gambar 8).
- Akurasi training 100% vs testing 80,54% menandakan **overfitting**.
- Analisis bentuk gelombang dan RMS per frame (ambang −30, −35, −40 dB) dipakai untuk memeriksa bagian rekaman yang benar-benar berbunyi (Gambar 5 dan 6).

## Tahap 7 — Optimasi Hyperparameter dan Kestabilan

- RandomizedSearchCV: 30 kombinasi × 3 fold (StratifiedGroupKFold) = 90 pelatihan (sekitar 489 detik).
- Parameter terbaik sementara: `n_estimators=300`, `min_samples_split=10`, `min_samples_leaf=2`, `max_features='sqrt'`, `max_depth=10`, `class_weight='balanced'`.
- F1 macro CV naik dari 41,22% ke **43,71%** (+2,49 poin), peningkatan kecil. Model hasil optimasi belum ditetapkan sebagai model final.
- Cek kestabilan:
  - F1 training 0,9966 vs validasi 0,4371.
  - F1 validasi per fold: 0,30 / 0,62 / 0,39, sangat bergantung pada rekaman yang masuk tiap fold.
- Audit fold menemukan ukuran fold timpang (425, 689, dan 1.970 segmen). Dicari pembagian StratifiedGroupKFold yang lebih seimbang (random state 1935, skor keseimbangan 0,0699).
- Validasi 2 fold memberi akurasi sekitar 58–66%.

## Tahap 8 — Ketahanan terhadap Noise

Noise (Gaussian white noise) ditambahkan ke audio uji pada beberapa tingkat SNR: 889 segmen per kondisi, total 4.445 baris fitur (disimpan di `hasil_fitur_eksperimen_noise.csv`).

| Kondisi | Akurasi | F1 macro |
| --- | --- | --- |
| Bersih | 80,54% | 59,74% |
| SNR 20 dB | 82,79% | 62,92% |
| SNR 10 dB | 69,18% | 38,89% |
| SNR 5 dB | 7,76% | 8,77% |
| SNR 0 dB | 7,54% | 3,50% |

- Model masih bertahan di SNR 20 dB, mulai turun di 10 dB, dan **runtuh** di 5 dB ke bawah.
- Pada SNR 5 dan 0 dB hampir semua segmen diprediksi "Desis manusia" (Gambar 9).
- Semua angka ini dihitung **tanpa** noise reduction. Evaluasi noise reduction dan perbandingan sebelum-sesudahnya belum dilakukan.

## Tahap 9 — Integrasi ke Aplikasi Web

**Implementasi.**

- Model Random Forest dipindahkan ke JavaScript, dan ekstraksi fitur dibuat ulang di JS: STFT, window Hann 400 dengan zero padding ke 512, mel filterbank, DCT-II orthonormal, dan filter bandpass 300–7500 Hz untuk model biner.
- Hasil JS dibandingkan secara numerik dengan Python (selisih window, STFT, MFCC) supaya fiturnya sama.
- Aplikasi memuat dua model: biner (`random_forest_model.json`, 50 fitur) dan 4 kelas (`random_forest_model_baru.json`, 52 fitur).
- Antarmuka (`index.html`, `js/app.js`, `js/audio-processing.js`, `js/predictor.js`) menyediakan rekam lewat mikrofon, unggah audio, unggah sampel noise untuk Noise Reduction, hasil deteksi kebocoran (Bocor/Normal), identifikasi sumber suara (AC, Desis manusia, Kipas, Ular), serta riwayat deteksi (waktu, deteksi, P(Bocor), P(Normal), sumber suara, dan 4 probabilitas) dengan tombol hapus riwayat.
- Setiap perubahan file JS dibuatkan backup lebih dulu.

**Revisi 01.**

- Validasi jumlah fitur di aplikasi diperbaiki dari 50 menjadi 52 untuk model 4 kelas.
- Preprocessing dasar model 4 kelas diselaraskan dengan konfigurasi Cell 317 (tanpa bandpass tambahan dan tanpa normalisasi amplitudo tambahan).
- Probabilitas 4 kelas dipindahkan ke kartu hasil; unggah audio ditambahkan (file diproses per segmen lengkap 1 detik).
- Belum termasuk: Noise Reduction, dan model biner 52 fitur yang belum dibuat ulang (aplikasi masih memakai model biner lama 50 fitur).

**Revisi 02.**

- Implementasi FFT radix-2 dan STFT sesuai referensi ekstraksi: `n_fft=512`, `hop_length=160`, `frame_length=400`, window Hann, menghasilkan 97 frame untuk audio 1 detik.
- Noise Reduction berbasis spectral subtraction dengan profil noise dari file referensi lingkungan (minimal 1 detik). Fitur ini tidak aktif secara default dan baru dapat diaktifkan setelah profil noise berhasil dimuat, untuk alur unggah audio maupun mikrofon.
- Event listener kontrol yang duplikat dihapus.

**Validasi teknis yang sudah dijalankan.**

- Sintaks `audio-processing.js`, `app.js`, dan `predictor.js` lolos.
- Ekstraksi 52 fitur pada audio referensi vs nilai yang diharapkan: galat absolut maksimum sekitar 1,56e-8, rata-rata sekitar 3,58e-10.
- Model JSON berhasil dimuat (200 pohon, 52 fitur, 4 kelas) dan menghasilkan probabilitas empat kelas pada vektor uji.

**Batas validasi.** Uji browser langsung (izin mikrofon, decoding berbagai format audio, deployment GitHub Pages) belum dilakukan, dan dampak Noise Reduction terhadap akurasi belum divalidasi. Sampel referensi noise harus berisi noise lingkungan saja (tanpa suara target), dan Noise Reduction tidak boleh dianggap otomatis menaikkan akurasi.

## Tahap 10 — Audit Dataset dan Eksperimen Biner

Audit ini menelusuri integritas dataset, konsistensi artefak, dan validitas pembagian data pada eksperimen model biner. Semua pemeriksaan bersifat read-only: tidak ada pelatihan ulang dan tidak ada perubahan pada dataset, split, atau model. Kode audit dirujuk dengan awalan "Audit" (misalnya Audit 6R.38) agar tidak tertukar dengan nomor tahap di catatan ini.

### 10.1 Inventaris arsip, model, dan dataset (Audit 1–4)

- Arsip utama berukuran sekitar 75,88 MB dan berhasil diekstrak (1.218 entri), berisi file audio, model, JSON, JavaScript, file web, dan backup.
- Ditemukan dua model: model biner (200 pohon, 50 fitur) dan model 4 kelas (200 pohon, 52 fitur, format JSON di aplikasi web).
- File model web di folder `github_pages_final` dan `web` identik.
- Dataset normal memiliki 356 audio unik, sedangkan folder `dataset/normal` memiliki 386 WAV (30 file berlebih/duplikat). Seluruh 356 audio unik pada `normal_bersih` juga ada di `normal`.
- Sebelas WAV kebocoran terbaca dan tidak ada duplikat berdasarkan hash.

### 10.2 Inventaris rekaman dan pengelompokan nama file (Audit 5–6A)

- Dataset kebocoran: 11 WAV berbeda dan 6 MP3 tambahan. Dataset normal: 356 WAV dalam 71 kelompok nama (setelah akhiran angka dihilangkan).
- Nama file normal memuat jenis pipa, zona, hydrophone, noise logger, dan interval rekaman, tetapi belum cukup untuk memastikan file berasal dari rekaman sumber yang sama.
- Pola akhiran angka sudah ada pada nama file di dalam arsip ZIP, bukan akibat proses ekstraksi.
- Pengelompokan nama hanya petunjuk awal, bukan bukti satu rekaman sumber.

### 10.3 Hash dan kemiripan spektrum (Audit 6B–6C)

- 356 WAV normal memiliki 356 hash SHA256 unik. Setiap nama file ada di dua lokasi arsip (`dataset/normal` dan `dataset_bersih/normal`), dan seluruh 71 kelompok nama sudah ada sebelum ekstraksi.
- Tidak ditemukannya hash identik tidak membuktikan rekaman berbeda: file bisa berasal dari rekaman yang sama dengan potongan waktu berbeda.
- Analisis 356 WAV (semuanya 1 detik) memakai RMS, ZCR, centroid, bandwidth, rolloff, dan kemiripan profil PSD Welch. Banyak pasangan dalam kelompok yang sama sangat mirip (hingga sekitar 0,999), sebagian lebih rendah, dan sebagian kelompok memiliki variasi RMS dan centroid yang lebar.
- Kemiripan spektrum hanya menunjukkan kemiripan distribusi frekuensi, bukan bukti waveform atau rekaman sumber yang sama.

### 10.4 Kemiripan waveform dan spektral antar pasangan file (Audit 6D–6K)

| Audit | Pemeriksaan | Hasil utama |
| --- | --- | --- |
| 6D | Korelasi waveform ±10 ms, ambang 0,90, 1.430 pasangan | 0 pasangan identik; 1 pasangan ≥0,90 (korelasi 0,913570: `pe-NA-NA-NA-noise logger_0-1_15.wav` dan `_22.wav`) |
| 6E | Dua file target (8.000 Hz, 1 detik), tiga salinan tiap file | Salinan tiap file identik (SHA256), kedua file tidak identik satu sama lain, offset 0. Keterbatasan: audio 1 detik hanya membandingkan satu posisi |
| 6F | 92 window (0,10–0,50 detik) | Semua korelasi ≥0,90, maksimum 0,938223, posisi terbaik berbeda-beda; 92 hasil bukan bukti independen karena window tumpang tindih |
| 6G | Konsistensi offset | Window 0,10 detik: 26,32%; 0,25 detik: 37,50%; 0,50 detik: 54,55% (6 dari 11 window). Tidak ada pola offset konsisten |
| 6H | Kemiripan spektral | Rata-rata posisi sama / terbaik: 0,9344 / 0,9463 (0,10 detik), 0,9750 / 0,9770 (0,25 detik), 0,9846 / 0,9852 (0,50 detik) |
| 6I | Pola spektrum antar-frame (61 frame) | Rata-rata 0,9153, median 0,9552, 42 dari 61 frame ≥0,90 (68,85%); korelasi energi 0,9918, korelasi perubahan energi 0,9967 |
| 6J | Kontrol pergeseran waktu (41 posisi, −20 sampai +20) | Posisi sejajar 0,9153 vs rata-rata kontrol 0,8472 (selisih 0,0681); shift terbaik selain 0 (−0,032 detik) bernilai 0,9056. Kedua file ditetapkan sebagai kandidat sumber rekaman yang sama |
| 6K | 23 file, 253 pasangan dalam kelompok nama sama | 5 pasangan identik berdasarkan SHA256 (`_5`/`_7`, `_10`/`_17`, `_11`/`_16`, `_12`/`_9`, `_14`/`_18`); `_15` dan `_22` berhash beda dengan korelasi waveform 0,9136 dan kemiripan spektral 0,9133. Dari 23 file, ada 18 audio unik secara byte |

Kesimpulan: duplikasi nyata terbukti pada lima pasangan, dan satu pasangan lain hanya berstatus kandidat (kemiripan kuat belum membuktikan satu rekaman sumber). Jika duplikat diperlakukan sebagai rekaman independen, ada risiko data leakage saat salinannya masuk ke training dan testing terpisah.

### 10.5 Pelacakan salinan dan inventaris audio (Audit 6L–6M)

- Pada 23 file target ditemukan 59 file fisik, 18 hash unik, 21 nama file dengan lebih dari satu salinan, dan tidak ada perbedaan isi antar lokasi untuk nama yang sama. Lima kelompok hash lintas nama membuktikan beberapa file bernama berbeda berisi audio identik.
- Inventaris 1.120 WAV dari lima folder dataset menemukan 367 konten audio unik (hasil di `hasil_audit_6M.csv`) dan 753 salinan fisik tambahan.
- Jumlah file fisik maupun jumlah nama file tidak dapat dianggap sebagai jumlah rekaman independen. Temuan ini belum membuktikan leakage karena keanggotaan audio di training dan testing belum dicocokkan.

### 10.6 Artefak pembagian data (Audit 6N–6R.12)

- Artefak ditemukan: `checkpoint/dataset_seed20.csv` (497.366 byte) dan `checkpoint/split_seed20.npz` (1.631 byte). Folder Drive utama tidak tersedia pada sesi Colab, tetapi salinan proyek hasil ekstraksi ditemukan.
- Hash SHA256: CSV `87bd07ddeab8bd8b11782888a8547823997a1c984864a332c95573f5c324b817`, NPZ `cd37b6556c575a50664764f9b04439da2134091aaefe9bc415a279350fd0d697`.
- CSV berisi 725 baris, 57 kolom, 403 nama file, dan 85 `group_id`, tersusun dalam blok training (504) dan testing (221). NPZ berisi `idx_train` 504 dan `idx_test` 221 (725 indeks unik, tanpa indeks hilang).
- Berdasarkan kolom `split` CSV: 59 group di training, 26 group di testing, tanpa group tumpang tindih.
- Berdasarkan indeks NPZ yang dipetakan langsung ke CSV: 136 indeks train mengarah ke baris testing CSV dan 136 indeks test mengarah ke baris training CSV, sehingga ditemukan 9 nama file dan 45 group yang muncul di train dan test.
- Pencarian kode sumber (notebook dan script Python) tidak menemukan kode asli eksperimen.
- Jika urutan NPZ ternyata sama dengan CSV, hasil ini mengindikasikan kebocoran. Kesamaan urutan belum terbukti.

### 10.7 Model dan metadata eksperimen biner (Audit 6R.13–6R.17)

- Ditemukan 35 artefak model, JSON, dan pendukung aplikasi. Tiga model JOBLIB identik berdasarkan SHA-256 (RandomForestClassifier, 200 pohon, 50 fitur, kelas bocor dan normal, `random_state=42`, `class_weight='balanced'`, bootstrap aktif).
- Semua 200 pohon memakai 504 sampel bootstrap (rata-rata sampel unik per pohon 318,17), sehingga jumlah sampel training terkonfirmasi 504. Identitas baris training belum diketahui.
- Metadata eksperimen menyebut GroupShuffleSplit, seed 20, 484 training, 211 testing, 50 fitur, dan akurasi 100%. Jumlah ini berbeda dari CSV dan NPZ (504 dan 221). Kedua salinan metadata identik sehingga bukan bukti independen.
- `data_testing.json` (223.370 byte) berisi `X_test` 221 baris × 50 fitur dan `y_test` 221 label, tanpa identitas rekaman, nomor segmen, group ID, maupun indeks asal CSV. `hasil_testing_javascript.json` berisi 221 prediksi dan 221 probabilitas.

### 10.8 Pencocokan data uji dan konsistensi Python–JavaScript (Audit 6R.18–6R.21)

- Pencocokan `X_test` dengan CSV: 203 sampel cocok unik (semuanya di split testing CSV dengan label sesuai `y_test`), 18 sampel cocok ambigu, tidak ada yang tidak cocok. Pemeriksaan label memuat 239 baris testing sedangkan `X_test` hanya 221, sehingga selisih ini masih perlu ditelusuri.
- Perbandingan Python dan JavaScript pada model biner lama: 221 dari 221 prediksi sama, MAE probabilitas 0, dan semua prediksi sama dengan `y_test`. Ini membuktikan konsistensi implementasi pada input yang diuji, bukan validitas eksperimen atau ketiadaan data leakage.
- Pencarian artefak training menemukan 11 kandidat, tetapi tidak ada `X_train` atau `y_train` terpisah. `referensi_fitur.json` hanya menyimpan satu contoh identitas audio dan 50 fitur.
- Referensi ekstraksi di `github_pages_final` dan `web` identik. Dua versi terbaru memakai 52 fitur dan versi lama 50 fitur (tambahan: bandwidth mean dan std), sehingga perbedaan skema fitur harus diperhatikan saat mengaudit kompatibilitas model dan aplikasi.

### 10.9 Identitas split, group_id, dan kebocoran data (Audit 6R.22–6R.57)

- **Identitas file.** Dari 403 nama file di CSV (284 training, 119 testing), nama WAV yang cocok 397 dan 6 nama tanpa pasangan (semuanya MP3). Dengan 1.132 file fisik dan 373 hash unik, tidak ada nama file atau hash yang tersebar di kedua split berdasarkan kolom `split` CSV. Ada 30 kelompok hash dengan nama berbeda, tetapi semuanya berada dalam satu split.
- **Konsistensi group_id.** Tidak ada nama file dengan lebih dari satu `group_id`, tidak ada group di lebih dari satu split atau satu kelas, dan nomor segmen serta durasi konsisten (tidak ada duplikat atau nomor hilang). Sebanyak 51 group menggabungkan lebih dari satu nama file (jumlah segmen per group 1–95). Dasar pembentukan `group_id` belum terbukti; belum pasti apakah file dalam satu group adalah rekaman berbeda dengan sumber atau kondisi sama, hasil pemisahan atau penggantian nama, salinan rekaman yang sama, atau rekaman independen dengan pola nama serupa.
- **Hasil bila acuan split adalah indeks NPZ.**
  - 45 dari 85 group muncul di train dan test (364 baris train dan 187 baris test, total 551 dari 725 baris atau 76,00%): bocor 6 group (224 baris: 164 training dan 60 testing), normal 39 group (327 baris: 200 training dan 127 testing).
  - 9 nama file lintas split, semuanya kelas bocor. Contoh: `274752__kwahmah_02__gas-leak.wav` (segmen 18–83 di training, segmen 1–17 di testing). Untuk sembilan rekaman ini terdapat 224 baris yang tercatat training di CSV tetapi dibagi menjadi 164 train dan 60 test oleh NPZ. Salah satu group, `bocor_audio_kebocoran_gas`, menggabungkan empat file dengan 95 segmen (67 train dan 28 test). Tidak ada duplikasi segmen yang identik.
  - Sebanyak 629 dari 725 baris berhasil dipetakan ke WAV (96 baris belum ditemukan file sumbernya). Ada 18 hash audio lintas split (6 bocor dan 12 normal) yang melibatkan 181 baris (126 training dan 55 testing), serta 3 group (semuanya normal) dengan lebih dari satu hash. Angka 551 dan 181 mengukur hal berbeda dan tidak boleh disamakan.
- **Hasil bila acuan split adalah kolom `split` CSV (Audit 6R.56).** Tidak ada hash, nama file, maupun group_id yang tersebar di kedua split, sehingga tidak ditemukan indikasi kebocoran berdasarkan identitas file dan group_id. Dua salinan `dataset_seed20.csv` identik (SHA-256, 725 baris, 57 kolom, 504 training dan 221 testing, normal 386, bocor 339).
- **Penetapan dataset final (Audit 6R.57).** Direktori `/content/drive/MyDrive/deteksi_suara/dataset` dipilih sebagai sumber utama karena memuat seluruh 403 nama file. Manifest dibuat dengan 725 baris, 403 nama unik, dan 373 hash unik (629 WAV dan 96 MP3), tanpa mengubah data asli, dan pembagian training/testing dipertahankan. Seluruh nama file memiliki 2, 4, atau 6 kandidat lokasi dengan isi identik berdasarkan SHA-256, sehingga hash lebih andal daripada nama file atau lokasi.
- **Kesimpulan.** Perbedaan hasil audit bergantung pada acuan split: kolom `split` CSV tampak bersih, sedangkan indeks NPZ menunjukkan irisan group dan hash. Split mana yang benar-benar dipakai saat pelatihan model biner belum terbukti, sehingga kebocoran data aktual belum dapat dipastikan dan akurasi 100% belum dapat dipercaya sebagai bukti generalisasi.

### 10.10 Karakteristik audio dan segmentasi dataset biner (Audit 7A–7C)

- **Segmentasi.** 725 segmen (normal 386, bocor 339) dengan bandpass 300–7500 Hz dan ambang RMS 0,0001 (segmen senyap dibuang). Terdapat 71 kelompok sumber normal dan 14 kelompok sumber bocor. Pembagian memakai GroupShuffleSplit dengan 1.000 kandidat seed, dan 997 di antaranya memenuhi syarat kedua kelas ada di training dan testing.
- **Karakteristik audio (7A).** Dari 403 audio, 386 berformat 8 kHz dan sisanya 16–48 kHz; 392 mono dan 11 stereo. Seluruh audio normal berformat 8 kHz mono, sedangkan audio bocor memiliki sample rate lebih tinggi dan variasi channel. Preprocessing yang konsisten diperlukan untuk mengurangi pengaruh perbedaan teknis rekaman.
- **Audio sumber dan segmen (7B).** 403 audio sumber menghasilkan 725 segmen dengan nomor segmen berurutan. Sebanyak 386 audio hanya satu segmen, dan 17 audio (semuanya kelas bocor) memiliki lebih dari satu segmen, sehingga distribusi jumlah segmen perlu diperhatikan agar evaluasi tidak didominasi rekaman panjang.
- **Kualitas sinyal (7C).** Seluruh 403 audio terbaca, tanpa sinyal kosong, nilai non-finite, maupun amplitudo seluruhnya nol. Dua file memiliki selisih jumlah segmen: `audio_kebocoran_gas_02.mp3` (29 segmen penuh, 27 dipakai, 2 dibuang) dan `audio_kebocoran_gas_03.mp3` (12 segmen penuh, 10 dipakai, 2 dibuang). Keempat segmen yang dibuang memiliki RMS 0,00000000, sehingga selisih berasal dari filter RMS dan bukan kesalahan penghitungan.

## Tahap 11 — Pemulihan Artefak dan Verifikasi Model 4 Kelas

**Hasil yang sudah diperoleh.**

- Model JSON 4 kelas memiliki 200 pohon, 52 fitur, dan kelas AC, Desis manusia, Kipas, Ular. Nama dan urutan fitur sesuai daftar fitur, dan struktur dasar seluruh pohon berhasil diperiksa.
- Ekstraksi fitur Python dan JavaScript konsisten pada data referensi (selisih maksimum 0, rata-rata selisih 0).
- Metadata model 4 kelas ditemukan, dan artefak lama dua kelas berhasil dibedakan dari artefak penelitian empat kelas.

**Yang belum terselesaikan.**

- Asal-usul dan bukti pelatihan model 4 kelas belum sepenuhnya ditemukan. Belum jelas apakah JSON di web adalah model baseline (80,54%) atau model hasil optimasi.
- Konfigurasi pembagian dataset 4 kelas belum terbukti, dan riwayat eksperimen model perlu ditelusuri.
- Kesesuaian preprocessing saat pelatihan dengan preprocessing aplikasi masih perlu diverifikasi.
- `metadata_model.json` di aplikasi masih menulis GroupShuffleSplit seed 20 dengan rasio 0,6964 / 0,3036. *Catatan penyusun:* rasio itu setara 484/695, yaitu sisa eksperimen biner, bukan split 4 kelas (3.084 training dan 889 testing, StratifiedGroupKFold). Parameter lain juga belum seragam (random state split 25 pada Tahap 6 vs seed 20 pada metadata).

Kesimpulan: struktur model 4 kelas sesuai konfigurasi yang diharapkan dan ekstraksi fiturnya konsisten, tetapi tahap pemulihan belum dapat dinyatakan selesai sebelum asal-usul model dan konfigurasi eksperimennya terbukti.

## Tahap 12 — Ringkasan Akurasi dan Hasil Uji

| Model | Data uji | Akurasi | Catatan |
| --- | --- | --- | --- |
| Biner Bocor/Normal (50 fitur) | 221 segmen | 100% (CV 5-fold 99,87%) | Dicurigai: satu fitur saja sudah cukup, validitas split belum final (Tahap 10.9) |
| 4 kelas baseline (52 fitur) | 889 segmen, 12 rekaman | 80,54% (training 100%) | F1 macro 59,74%; overfitting |
| 4 kelas hasil optimasi | hanya CV 3 fold | - | F1 macro CV 41,22% naik ke 43,71%; belum final |

- **Recall per kelas (4 kelas):** Desis manusia 100%, Kipas 98,4%, Ular 25%, AC 13,2%.
- **Uji noise (white noise):** bersih 80,54%, SNR 20 dB 82,79%, 10 dB 69,18%, 5 dB 7,76%, 0 dB 7,54%, tanpa Noise Reduction (Tahap 8).
- **Python vs JavaScript:** model biner 221/221 prediksi sama; ekstraksi 52 fitur galat maksimum sekitar 1,56e-8. Ini hanya membuktikan implementasi JS sama dengan Python, bukan bahwa modelnya akurat.
- **Uji aplikasi web (dari tangkapan layar):** 8 deteksi berurutan (satu segmen per detik, rekaman mikrofon sekitar 8 detik, Noise Reduction tidak aktif karena belum ada profil noise) semuanya **BOCOR** (P(Bocor) 98,00–99,50%) dengan sumber **Kipas** (53,50–63,00%). Probabilitas lain: AC 13,00–26,50%, Desis manusia 11,50–22,50%, Ular 2,50–7,50%. Jenis suara sebenarnya tidak dicatat, sehingga akurasi aplikasi web belum bisa dihitung. Jika yang direkam adalah kipas, model biner memberi false alarm 8 dari 8. Jika yang direkam adalah kebocoran gas, model 4 kelas wajar memilih salah satu dari 4 kelas yang tersedia (tidak ada kelas "bocor"), sehingga hasil "Kipas" tidak informatif.

## Tahap 13 — Status dan Pekerjaan yang Belum Selesai

**Status.**

| Bagian | Status |
| --- | --- |
| Audit arsip, model, dataset, hash, kemiripan audio, dan split (Tahap 10) | Selesai sampai Audit 6R.57 dan 7C |
| Pemulihan artefak model 4 kelas (Tahap 11) | Belum selesai |
| Noise Reduction (implementasi di web ada, evaluasi belum) | Belum dievaluasi |
| Penetapan model Random Forest final | Belum final |
| Integrasi dan pengujian aplikasi web | Belum selesai |
| Dokumentasi akhir | Belum selesai |

**Hal yang masih kurang, berurutan dari yang paling penting.**

1. **Uji web belum terstruktur.** Perlu tabel uji (sumber suara sebenarnya, prediksi biner, prediksi sumber suara, benar/salah) untuk gas bocor, kipas, AC, desis manusia, ular, dan ruangan sunyi, melalui mikrofon dan unggah file, lalu hitung akurasi dan jumlah false alarm.
2. **Akurasi gabungan dua model belum ada**, begitu juga aturan keputusan jika kedua model tidak sejalan, ambang P(Bocor), dan penggabungan beberapa segmen (misalnya voting) agar hasil tidak berubah-ubah tiap detik.
3. **Akurasi 100% model biner belum terbukti valid.** Perlu ditetapkan split mana yang benar (CSV vs NPZ), lalu model dilatih ulang dengan split per rekaman yang bersih dan sample rate yang seragam. Data bocor juga sangat sedikit (sekitar 14 group, termasuk 6 file MP3), dan dugaan bahwa model mengenali perbedaan perangkat rekam (bukan kebocoran) perlu diuji.
4. **Model 4 kelas di web perlu dibuktikan sama dengan yang dievaluasi.** Jalankan model JSON pada 889 segmen uji dan bandingkan dengan 80,54%, lalu perbaiki `metadata_model.json`.
5. **Evaluasi model 4 kelas masih lemah.** Uji hanya memakai 12 rekaman dengan 16 segmen Ular; belum ada precision dan F1 per kelas maupun hasil per rekaman; AC (recall 13,2%) dan Ular (25%) nyaris tidak dikenali; Kipas mendominasi data (2.526 dari 3.973 segmen); belum ada model final.
6. **Noise Reduction perlu dievaluasi.** Bandingkan akurasi dan F1 macro dengan dan tanpa Noise Reduction pada SNR 20, 10, 5, dan 0 dB, memakai noise nyata (kipas, jalan, ruangan) dan bukan hanya white noise, serta atur parameter `kekuatan` dan `batasLantai`.
7. **Uji browser dan penyajian.** Uji mikrofon, format audio, HP, dan deployment GitHub Pages; ganti gambar placeholder; tambahkan grafik hasil uji web dan perbandingan sebelum-sesudah Noise Reduction.

*Saran penyusun (belum ada di notebook):* tambah rekaman bocor yang lebih beragam, tambah data kelas minoritas (Ular), dan latih dengan augmentasi noise.

**Prinsip validasi akhir.** Aplikasi web tidak boleh dinyatakan valid hanya karena berhasil menampilkan hasil prediksi. Validasi harus membuktikan bahwa model yang dipakai adalah model final, jumlah dan urutan fitur sama, preprocessing, noise reduction, segmentasi, dan ekstraksi fitur sama dengan saat pelatihan, prediksi dan probabilitas konsisten, hasil uji berasal dari data yang benar, dan evaluasi bebas kebocoran berdasarkan rekaman sumber. Semua hasil harus berasal dari pengujian aktual dan dapat ditelusuri.

## Poin Penting yang Perlu Diingat

1. Pembagian data harus **per rekaman (group)**, bukan per segmen, supaya tidak ada kebocoran data.
2. Akurasi 100% pada tahap awal perlu dicurigai karena satu fitur saja sudah cukup memisahkan kelas.
3. Saat diuji dengan suara pengecoh, performa turun ke 80,54% (F1 macro 59,74%), dan kelas AC dan Ular paling sulit.
4. Optimasi hyperparameter hanya menaikkan F1 sedikit, sedangkan selisih training vs validasi tetap besar (overfitting).
5. Model sangat sensitif terhadap noise di bawah SNR 10 dB.
6. Fitur di Python dan JavaScript harus identik agar prediksi web sama dengan model di Colab.
7. Jumlah file fisik atau jumlah nama file bukan jumlah rekaman independen, dan hash identik atau kemiripan audio yang tinggi harus dibedakan dari bukti satu rekaman sumber.
8. Hasil model biner dan model 4 kelas tidak boleh disamakan.

## Lampiran A — Kumpulan Grafik

**Gambar 1 — Perbandingan fitur Normal vs Bocor (Tahap 4).** `flatness_mean` dan `flatness_std` pada kelas normal hampir 0, sedangkan bocor lebih tinggi. `mfcc_8_mean` dan `mfcc_2_mean` juga terpisah jelas.

![image alt](g1.png)

**Gambar 2 — 15 fitur terpenting Random Forest Normal vs Bocor (Tahap 5).** `flatness_mean` dan `flatness_std` paling berpengaruh.

![image alt](g2.png)

**Gambar 3 — Confusion matrix Normal vs Bocor (Tahap 5).** 113 normal dan 108 bocor semuanya benar, tanpa salah prediksi.

![image alt](g3.png)

**Gambar 4 — Akurasi StratifiedGroupKFold 5 fold (Tahap 5).** Fold 1 sekitar 99,3%, fold 2–5 mencapai 100%, rata-rata 99,87%.

![image alt](g4.png)

**Gambar 5 — Bentuk gelombang contoh rekaman (Tahap 6).** Menunjukkan bagian rekaman yang berbunyi dan yang senyap.

![image alt](g5.png)

**Gambar 6 — RMS per frame dalam dB dengan ambang −30, −35, −40 dB (Tahap 6).** Garis di atas ambang menandai bagian yang aktif.

![image alt](g6.png)

**Gambar 7 — Confusion matrix Random Forest 4 kategori (Tahap 6).** AC banyak diprediksi Kipas (145 dari 174), Ular banyak diprediksi Desis manusia (12 dari 16).

![image alt](g7.png)

**Gambar 8 — 20 fitur terpenting Random Forest 4 kategori (Tahap 6).** `mfcc_4_mean`, `zcr_mean`, dan `rms_mean` teratas.

![image alt](g8.png)

**Gambar 9 — Ketahanan terhadap noise (Tahap 8).** Akurasi dan F1 macro turun tajam di SNR 5 dB ke bawah. Grafik ini dibuat ulang dari tabel hasil notebook, bukan gambar asli notebook.

![image alt](g9.png)

## Lampiran B — Struktur Folder Proyek

```
📁 checkpoint
📁 dataset_bersih
  📁 bocor
    📄 038561-gas-leaking-sound.mp3
    📄 audio_kebocoran_gas.mp3
    📄 audio_kebocoran_gas_02.mp3
    📄 audio_kebocoran_gas_03.mp3
    📄 freesound_community-fuitedegaz-107543.mp3
    📄 freesound_community-short-gas-leak-98286.mp3
  📁 normal
📁 dokumentasi
  📁 evaluasi
    📄 confusion_matrix.png
    📄 dokumentasi_parameter_eksperimen.json
    📄 feature_importance.png
    📄 groupkfold_accuracy.png
📁 github_pages_final
  📁 css
    📄 style.css
  📁 js
    📄 app.js
    📄 audio-processing.js
    📄 predictor.js
  📁 model
    📄 daftar_fitur.json
    📄 metadata_model.json
    📄 random_forest_model.json
    📄 random_forest_model_baru.json
    📄 referensi_ekstraksi_js.json
    📄 referensi_preprocessing_js.json
  📄 index.html
📁 model
  📄 daftar_fitur.json
  📄 data_testing.json
  📄 hasil_testing_javascript.json
  📄 metadata_model.json
  📄 predictor.js
  📄 random_forest_model.joblib
  📄 random_forest_model.json
  📄 referensi_ekstraksi_js.json
  📄 referensi_fitur.json
  📄 referensi_preprocessing_js.json
  📄 uji_fitur_lain.js
  📄 uji_preprocessing.js
📁 web
  📁 css
    📄 style.css
  📁 js
    📄 app.js
    📄 audio-processing.js
    📄 predictor.js
  📁 model
    📄 daftar_fitur.json
    📄 metadata_model.json
    📄 random_forest_model.json
    📄 random_forest_model_baru.json
    📄 referensi_ekstraksi_js.json
    📄 referensi_preprocessing_js.json
  📄 index.html
📄 confusion_matrix.png
📄 dokumentasi_lengkap_random_forest.zip
📄 dokumentasi_parameter_eksperimen.json
📄 feature_importance.png
📄 groupkfold_accuracy.png
📄 uji_ekstraksi.js
📄 uji_konfigurasi.js
📄 uji_predictor_browser.js
📄 uji_validasi_fitur.js
```
