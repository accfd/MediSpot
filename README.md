# MediSpot — Sistem Informasi Geografis Pemetaan dan Analisis Jangkauan Fasilitas Kesehatan Berbasis WebGIS

Proyek **Tugas Besar OR II Laboratorium Rekayasa Data dan Business Intelligence (RDBI)** — Departemen Sistem Informasi, Universitas Andalas (Opsi C: Geographic Information System / Tema: Kesehatan).

- **Nama:** Fuadi Dhiyaulhaq (`2411522001`)
- **Sumber Dataset:** [Indonesia - Health Facilities (Kementerian Kesehatan RI via HDX, 2018)](https://data.humdata.org/dataset/indonesia-health-facilities) — 1.616 titik rumah sakit di 33 provinsi Indonesia.
- **Teknologi:** QGIS 3.44 (CRS `EPSG:4326`, *Reproject* `EPSG:3857` → *Buffer 5 km*, *Categorized Symbology*) & WebGIS *single-file* (`index.html`) berbasis **Leaflet.js**.

---

## Fitur Utama WebGIS (`index.html`)

- **Landing / Onboarding Interaktif:** Ringkasan cakupan data dan panduan singkat fitur sebelum menjelajahi peta.
- **Peta Interaktif Leaflet.js + Basemap Switcher:** Pilihan peta dasar *OpenStreetMap*, *Esri World Light Gray*, dan *Citra Satelit Esri* tanpa memerlukan backend/API key.
- **Pencarian & Filter Dinamis:** Cari berdasarkan nama rumah sakit, kota/kabupaten, provinsi, atau alamat, serta filter berdasarkan **Provinsi** dan **Kelas RS** (`Kelas A`, `B`, `C`, `D`, `Belum Terklasifikasi`, `Kelas Lainnya`).
- **Popup Informasi Detail:** Menampilkan nama RS, kelas, jenis RS (kode Kemenkes), wilayah, alamat, koordinat, tombol *Zoom Dekat*, dan tautan langsung ke *Google Maps*.
- **Kontrol Layer Spasial:** Toggle untuk layer titik rumah sakit (`data/hospitals.geojson`), zona radius jangkauan 5 km (`data/buffer_5km.geojson`), mode **Marker Clustering**, dan **Heatmap Kepadatan (Hotspot)**.
- **Analisis Jangkauan & GPS:** Deteksi lokasi pengguna melalui *HTML5 Geolocation API* (GPS) atau klik titik pada peta untuk menghitung jarak garis lurus (*Haversine*) ke RS terdekat, mengecek status jangkauan (≤ 5 km), dan membuka rute di Google Maps.
- **Statistik Ringkas Real-time:** Memperbarui jumlah fasilitas tampil, jumlah provinsi tercakup, dan distribusi kelas RS sesuai filter aktif.

---

## Struktur Proyek

```text
MediSpot/
├── index.html                                         # Aplikasi WebGIS lengkap (HTML + CSS + JS)
├── README.md                                          # Dokumentasi proyek
├── data/
│   ├── hospitals.geojson                              # 1.616 titik RS (ekspor QGIS, EPSG:4326)
│   └── buffer_5km.geojson                             # 1.616 poligon buffer 5 km (ekspor QGIS, EPSG:4326)
└── qgis/
    ├── MediSpot.qgz                                   # File proyek QGIS permanen
    ├── dataset_asli/
    │   └── IDN_health_facilities_hospital.zip         # Arsip dataset asli dari HDX
    └── shapefile/
        ├── IDN_health_facilities_hospital/            # Shapefile titik RS (.shp, .dbf, .shx, .prj, .cpg)
        └── buffer_5km.*                               # Shapefile hasil analisis buffer 5 km
```

---

## Cara Menjalankan Secara Lokal

Karena browser memblokir pemuatan file GeoJSON lokal melalui protokol `file://` (kebijakan CORS), jalankan proyek melalui server HTTP lokal:

1. **VS Code Live Server (Disarankan):** Klik kanan `index.html` → **Open with Live Server**.
2. **Python HTTP Server:**
   ```bash
   python -m http.server 8000
   ```
   Lalu buka `http://localhost:8000` di browser.
