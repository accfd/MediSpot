# Folder Proyek QGIS

Gunakan folder ini untuk menyimpan file kerja QGIS Anda, seperti:
- File proyek QGIS (`.qgz` / `.qgs`)
- Dataset mentah (`.csv`, `.xlsx`, `.shp`, `.gpkg`)
- Style layer QGIS (`.qml`)

**Catatan Ekspor ke WebGIS:**
Saat mengekspor layer dari QGIS ke WebGIS MediSpot:
1. Klik kanan layer di QGIS -> **Export** -> **Save Features As...**
2. Format: **GeoJSON**
3. CRS: **EPSG:4326 - WGS 84** (Wajib untuk Leaflet.js!)
4. Simpan hasilnya di folder `../data/`:
   - Layer titik fasilitas kesehatan: `data/hospitals.geojson`
   - Layer buffer jangkauan 5 km: `data/buffer_5km.geojson`
