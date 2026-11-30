# MediSpot — WebGIS Pemetaan dan Analisis Jangkauan Fasilitas Kesehatan

Tugas Besar OR II RDBI (Opsi C: Geographic Information System / GIS) — Tema Kesehatan.

## Struktur Proyek

```text
MediSpot/
├── index.html              # Aplikasi WebGIS lengkap (HTML + CSS + JS dalam 1 file)
├── README.md               # Dokumentasi cara menjalankan & konfigurasi
├── data/
│   ├── hospitals.geojson   # Layer titik fasilitas kesehatan (ekspor dari QGIS, EPSG:4326)
│   └── buffer_5km.geojson  # Layer poligon radius jangkauan 5 km (opsional, ekspor dari QGIS)
└── qgis/
    └── README.md           # Tempat menyimpan file proyek QGIS (.qgz) dan data mentah
```

## Cara Menjalankan Secara Lokal

Karena browser memblokir pembacaan file GeoJSON lokal melalui protokol `file://` (kebijakan CORS), jalankan proyek melalui local HTTP server:

1. **Menggunakan VS Code Live Server (Disarankan):**
   - Instal ekstensi **Live Server** (Ritwick Dey) di VS Code.
   - Klik kanan `index.html` lalu pilih **Open with Live Server**.
2. **Menggunakan Python (Alternatif via Terminal):**
   ```bash
   python -m http.server 8000
   ```
   Lalu buka `http://localhost:8000` di browser.

## Menghubungkan Data GeoJSON Hasil QGIS

1. Di QGIS, ekspor layer ke format **GeoJSON** dengan CRS **EPSG:4326 - WGS 84**:
   - Simpan layer titik sebagai `data/hospitals.geojson`.
   - Simpan layer buffer (opsional) sebagai `data/buffer_5km.geojson`.
2. Buka `index.html` lalu sesuaikan bagian `MEDISPOT_CONFIG.fields` (di sekitar baris 1104) dengan nama kolom/atribut pada file GeoJSON hasil ekspor QGIS Anda.
