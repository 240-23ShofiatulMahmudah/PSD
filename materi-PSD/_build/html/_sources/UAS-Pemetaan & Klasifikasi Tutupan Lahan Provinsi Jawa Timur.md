---
title: UAS-Pemetaan & Klasifikasi Tutupan Lahan Provinsi Jawa Timur (Sentinel-2A Band 8A–11–4)

---

# UAS-Pemetaan & Klasifikasi Tutupan Lahan Provinsi Jawa Timur Menggunakan Citra Satelit Sentinel-2A dan Random Forest

## 1. Business Understanding

### 1.1 Latar Belakang
Provinsi Jawa Timur memiliki dinamika perubahan tutupan lahan yang sangat cepat, mulai dari perluasan kawasan perkotaan dan industri (*Built-up*), penyusutan lahan sawah produktif (*Farmland*), hingga tekanan pada ekosistem pesisir **Hutan Mangrove** dan **Hutan Daratan**. Pemantauan perubahan lahan secara manual membutuhkan waktu dan biaya besar, sehingga diperlukan pemetaan otomatis berbasis citra satelit dan *machine learning*.

### 1.2 Rumusan Masalah
1. Bagaimana mengakuisisi dan mengekstrak citra satelit **Sentinel-2A** untuk cakupan **Provinsi Jawa Timur**?
2. Bagaimana memisahkan **5 kelas tutupan lahan** (*Built-up*, *Farmland*, *Water body*, *Forest*, *Mangrove*), khususnya membedakan **Hutan Mangrove** dari **Hutan Daratan** biasa menggunakan kombinasi **Band 8A – 11 – 4**?
3. Bagaimana membangun dan mendeploy peta WebGIS interaktif berbasis **Leaflet** dan **Streamlit** dengan filter independen per kelas?

### 1.3 Tujuan Proyek
1. Memetakan permukaan bumi wilayah **Jawa Timur** menggunakan citra satelit **Sentinel-2A SR Harmonized**.
2. Melatih model klasifikasi **Random Forest** pada piksel asli GeoTIFF dengan fitur spektral Band 8A, Band 11, dan Band 4 beserta indeks turunannya.
3. Menyajikan hasil klasifikasi dalam bentuk **5 layer `ImageOverlay` Leaflet** di atas citra satelit yang dideploy di **Streamlit Community Cloud**.

---

## 2. Data Understanding & Akuisisi Data (Google Earth Engine)

### 2.1 Spesifikasi Citra Sentinel-2A & Pemilihan Band 8A–11–4
Data diambil dari koleksi **`COPERNICUS/S2_SR_HARMONIZED`** melalui Google Earth Engine (periode musim kemarau Mei–Oktober 2025, filter awan `< 15%`, skala `250 m`).

| Band Sentinel-2A | Nama Spektral | Panjang Gelombang | Fungsi Utama dalam Klasifikasi |
| :--- | :--- | :--- | :--- |
| **Band 8A** | Narrow NIR | 865 nm | Sensitif terhadap struktur daun dan kerapatan biomassa vegetasi |
| **Band 11** | SWIR-1 | 1610 nm | Peka terhadap kelembapan/air; membedakan **Mangrove** (berair) vs **Hutan Daratan** (kering) dan menonjolkan **Built-up** |
| **Band 4** | Red | 665 nm | Menangkap serapan klorofil tanaman untuk indeks vegetasi (NDVI) |

### 2.2 Skrip Akuisisi Google Earth Engine
```javascript
var regionJatim = ee.Geometry.Rectangle([111.0, -8.80, 114.65, -6.70]);
var jatim = ee.FeatureCollection("FAO/GAUL/2015/level1")
  .filter(ee.Filter.eq("ADM1_NAME", "Jawa Timur"));

function maskS2clouds(image) {
  var qa = image.select("QA60");
  var mask = qa.bitwiseAnd(1 << 10).eq(0).and(qa.bitwiseAnd(1 << 11).eq(0));
  return image.updateMask(mask).divide(10000);
}

var s2 = ee.ImageCollection("COPERNICUS/S2_SR_HARMONIZED")
  .filterBounds(regionJatim)
  .filterDate("2025-05-01", "2025-10-31")
  .filter(ee.Filter.lt("CLOUDY_PIXEL_PERCENTAGE", 15))
  .map(maskS2clouds);

var kompositJatim = s2.median().select(["B8A", "B11", "B4"]).clip(jatim);
```

### 2.3 Definisi 5 Kelas & Digitasi ROI Jawa Timur
Sampel *Region of Interest* (ROI) didigitasi dalam format **GeoJSON** (`sample_jatim_5kelas.geojson`) sebanyak **25 poligon** (5 poligon per kelas) tersebar di berbagai kabupaten/kota Jawa Timur:

| Kelas | Warna Layer | Deskripsi | Lokasi ROI Sampel (Jawa Timur) |
| :--- | :--- | :--- | :--- |
| **Built-up** | `#e74c3c` (Merah) | Bangunan, permukiman, kawasan industri, infrastruktur | Surabaya, Sidoarjo, Malang, Kediri, Madiun |
| **Farmland** | `#f1c40f` (Kuning) | Lahan pertanian, sawah irigasi, area budidaya | Lamongan, Ngawi, Bojonegoro, Jember, Banyuwangi |
| **Water body** | `#2980b9` (Biru) | Lautan, selat, danau, waduk, dan sungai besar | Waduk Karangkates, Selorejo, Wonorejo, Bening, Sutami |
| **Forest** | `#27ae60` (Hijau) | Hutan daratan dataran tinggi & pegunungan | Bromo-Semeru, Arjuno, Wilis, Meru Betiri, Kawah Ijen |
| **Mangrove** | `#8e44ad` (Ungu) | Hutan bakau ekosistem pesisir & muara berair | Teluk Pangpang, Ujung Pangkah, Wonorejo, Probolinggo, Pamekasan |

---

## 3. Data Preparation & Ekstraksi Fitur

### 3.1 Ekstraksi Piksel GeoTIFF & Pure-Pixel Filtering
Piksel asli dari `sentinel2_jatim_8a_11_4.tif` diekstrak menggunakan `rasterio.mask`. Dari 25 poligon ROI diperoleh **703 piksel asli**, lalu dilakukan **pure-pixel filtering** dan penyeimbangan jumlah sampel per kelas menjadi **210 piksel** latih & uji agar sawah basah tidak tertukar dengan badan air maupun perkotaan.

| Kelas | Aturan Filter Piksel Murni |
| :--- | :--- |
| **Built-up** | `NDVI_8A < 0.32` dan `B11 > 0.14` |
| **Farmland** | `0.15 <= NDVI_8A <= 0.58` |
| **Water body** | `B8A < 0.12` dan `B11 < 0.10` |
| **Forest** | `NDVI_8A > 0.45` |
| **Mangrove** | `NDVI_8A > 0.25` |

### 3.2 Rekayasa Fitur Spektral (7 Fitur)
```python
def hitung_indeks_spektral(df):
    eps = 1e-6
    out = df.copy()
    out["NDVI_8A"] = (out["B8A"] - out["B4"]) / (out["B8A"] + out["B4"] + eps)
    out["LSWI"] = (out["B8A"] - out["B11"]) / (out["B8A"] + out["B11"] + eps)
    out["NDBI"] = (out["B11"] - out["B8A"]) / (out["B11"] + out["B8A"] + eps)
    out["Rasio_8A_11"] = out["B8A"] / (out["B11"] + eps)
    return out
```

---

## 4. Modeling & Evaluasi

### 4.1 Pelatihan Model Random Forest
Dataset dibagi menjadi **80% data latih** dan **20% data uji** secara *stratified*, kemudian dilatih menggunakan `RandomForestClassifier` dengan 250 *trees* dan pembobotan kelas seimbang.

```python
clf = RandomForestClassifier(
    n_estimators=250,
    max_depth=12,
    min_samples_leaf=3,
    class_weight="balanced",
    random_state=42,
    n_jobs=-1,
)
clf.fit(X_train, y_train)
```

### 4.2 Hasil Evaluasi
- **Total Piksel Terekstrak:** 703 piksel asli GeoTIFF → **210 piksel** seimbang setelah *pure-pixel filtering*.
- **Jumlah Fitur:** 7 fitur spektral (`B8A`, `B11`, `B4`, `NDVI_8A`, `LSWI`, `NDBI`, `Rasio_8A_11`).
- **Akurasi Model (Random Forest):** **85.71%**.
- **Feature Importance:** Fitur **`NDVI_8A`**, **`B4`**, dan **`B8A`** menjadi kontributor tertinggi dalam membedakan kerapatan vegetasi, sementara **`B11`** dan **`LSWI`** berperan kunci memisahkan hutan mangrove pesisir, hutan daratan, dan area terbangun.

---

## 5. Deployment (Streamlit + Leaflet WebGIS)

### 5.1 Overlay Layer Klasifikasi di Atas Citra Satelit
Seluruh piksel citra Jawa Timur yang telah diprediksi dikonversi menjadi **5 layer gambar PNG transparan (`ImageOverlay`)** dan ditumpuk di atas basemap **Citra Satelit Esri** dan **OpenStreetMap** menggunakan `folium` + `streamlit-folium`. Panel **Layer Control** di pojok kanan atas peta memungkinkan pengguna mencentang/menyembunyikan kelas secara independen (misalnya hanya menampilkan *Farmland / Sawah* saja).

```python
for k, info in KELAS_INFO.items():
    png_url = grid_ke_png_data_url(kelas_grid, k, info["rgb"], alpha=alpha_val)
    folium.raster_layers.ImageOverlay(
        image=png_url,
        bounds=bounds,
        name=info["label"],
        show=info["default_show"],
    ).add_to(m)

folium.LayerControl(collapsed=False, position="topright").add_to(m)
```

### 5.2 Tautan Aplikasi Live
- **WebGIS Klasifikasi Jawa Timur (Streamlit):** [https://klasifikasi-jawa-timur-86zwj7xv7k27zdevh8wcju.streamlit.app/](https://klasifikasi-jawa-timur-86zwj7xv7k27zdevh8wcju.streamlit.app/)