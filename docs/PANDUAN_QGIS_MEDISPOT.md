# Panduan Pengerjaan QGIS untuk MediSpot (Dari Nol Sampai Jadi)

Panduan ini disusun mengikuti ketentuan **Tugas Besar OR II RDBI (Opsi C: GIS)** dan materi QGIS praktikum. Tujuannya biar alur kerja kamu rapi, semua syarat pengumpulan terpenuhi (dataset asli, Shapefile, file `.qgz`, dan GeoJSON untuk WebGIS), dan kamu paham prosesnya saat presentasi.

---

## 0. Persiapan Bahan Sebelum Buka QGIS

Dataset utama kamu yang sudah ACC dari HDX (`Indonesia - Health Facilities`) sudah diunduh ke workspace:
- **Arsip asli (untuk dikumpulkan):** `qgis/dataset_asli/IDN_health_facilities_hospital.zip`
- **Shapefile siap pakai:** `qgis/shapefile/IDN_health_facilities_hospital/IDN_hospital_point.shp`
  - Jumlah data: **1.616 titik rumah sakit** di **33 provinsi** (sudah memenuhi syarat ≥ 500 titik)
  - CRS bawaan: **EPSG:4326 (WGS 84)**
  - Kolom atribut: `Name`, `Address`, `Type`, `Class`, `District`, `Province`, `Lat`, `Long`, `Hospital`

Bahan tambahan (opsional tapi sangat direkomendasikan agar nyambung dengan materi praktikum):
- **Batas Wilayah Administrasi Indonesia (Shapefile GADM)**
  - Buka [gadm.org](https://gadm.org) → menu **Data** → pilih **Indonesia** → unduh format **Shapefile**.
  - Ekstrak ke `qgis/gadm/`, lalu gunakan `gadm41_IDN_1.shp` (batas **Provinsi** Level 1).

---

## 1. Buat Project Baru & Pasang Basemap

1. Buka **QGIS**, buat project baru (`Project → New`).
2. Langsung simpan dulu biar aman: `Project → Save As...` → simpan di `qgis/MediSpot.qgz`.
3. Cek pojok kanan bawah QGIS, pastikan CRS project adalah **EPSG:4326** (WGS 84). Kalau belum, klik kode EPSG di pojok kanan bawah, cari `4326`, lalu pilih **WGS 84**.
4. Tambahkan peta dasar (*basemap*) supaya titik kamu nanti kelihatan jatuh di lokasi yang benar:
   - Di panel **Browser** (sebelah kiri), buka bagian **XYZ Tiles** → klik dua kali **OpenStreetMap**.
   - Layer `OpenStreetMap` akan muncul di panel **Layers**.

---

## 2. Masukkan Layer ke QGIS

Di project MediSpot, susunan layer yang kita pakai ada 4 (dari bawah ke atas):

1. `OpenStreetMap` (Basemap)
2. `batas_wilayah_kepadatan` (Poligon GADM + jumlah faskes per wilayah — nilai plus sesuai materi)
3. `buffer_5km` (Poligon radius jangkauan 5 km hasil analisis *Buffering*)
4. `hospitals` (Titik fasilitas kesehatan ≥ 500 titik)

### A. Masukkan Layer Batas Wilayah (GADM)
1. Klik menu `Layer → Add Layer → Add Vector Layer...`
2. Pada **Vector Dataset(s)**, pilih file `gadm41_IDN_1.shp` (atau Level 2) yang sudah diekstrak.
3. Klik **Add**, lalu **Close**.

### B. Masukkan Dataset Titik Rumah Sakit (Shapefile HDX)
Karena dataset ACC kamu sudah berbentuk **Shapefile** (`EPSG:4326`), tidak perlu lagi langkah konversi CSV:
1. Klik menu `Layer → Add Layer → Add Vector Layer...`
2. Pada **Vector Dataset(s)**, pilih `qgis/shapefile/IDN_health_facilities_hospital/IDN_hospital_point.shp`.
3. Klik **Add**, lalu **Close**.
4. Cek sekilas di kanvas peta: ke-1.616 titik rumah sakit akan langsung muncul tersebar di seluruh Indonesia.
5. Klik kanan layer `IDN_hospital_point` → **Open Attribute Table** untuk mengecek kolom `Name`, `Province`, `District`, `Class`, `Type`, dan `Address`.

---

## 3. Analisis Spasial di QGIS

Ada dua analisis utama yang langsung menjawab judul **MediSpot** dan materi praktikum:

### A. Analisis 1 — Buffer Radius Jangkauan 5 km
> **Penting:** Jangan langsung menjalankan *Buffer* saat layer masih di `EPSG:4326`, karena satuannya derajat (bukan meter). Kita *reproject* dulu ke CRS meteran.

1. **Reproject layer titik ke meter:**
   - Buka menu `Vector → Data Management Tools → Reproject Layer...`
   - **Input layer:** `hospitals`
   - **Target CRS:** pilih `EPSG:3857 - WGS 84 / Pseudo-Mercator` (atau zona UTM wilayah kamu jika hanya 1 provinsi).
   - Klik **Run**. Akan muncul layer sementara `Reprojected`.
2. **Jalankan Buffer 5 km:**
   - Buka menu `Vector → Geoprocessing Tools → Buffer...`
   - **Input layer:** `Reprojected`
   - **Distance:** isi `5000` dengan satuan **meters** (= 5 km).
   - **Segments:** biarkan `5` atau ubah ke `16` biar lingkarannya lebih halus.
   - **Dissolve result:** biarkan **tidak dicentang** kalau ingin tiap buffer tetap punya popup nama RS masing-masing di WebGIS (atau centang kalau ingin area jangkauan digabung jadi satu poligon besar).
   - Klik **Run**.
3. **Simpan hasil Buffer sebagai Shapefile:**
   - Klik kanan layer `Buffered` → `Export → Save Features As...`
   - **Format:** `ESRI Shapefile`
   - **File name:** `qgis/shapefile/buffer_5km.shp`
   - **CRS:** kembalikan ke `EPSG:4326 - WGS 84`
   - Klik **OK**, lalu hapus layer sementara `Reprojected` dan `Buffered`.

### B. Analisis 2 — Kepadatan Faskes per Wilayah (Opsional, Nilai Plus)
Ini sesuai materi praktikum (*Join / Count Points in Polygon* + *Graduated Symbology*):

1. Buka menu `Vector → Analysis Tools → Count Points in Polygon...`
2. **Polygons:** pilih layer GADM (`gadm41_IDN_1` atau Level 2).
3. **Points:** pilih layer `hospitals`.
4. **Count field name:** isi `jumlah_faskes`.
5. Klik **Run**.
6. Simpan hasilnya (`Count`) ke `qgis/shapefile/wilayah_kepadatan.shp` (CRS `EPSG:4326`), lalu hapus layer sementara `Count` dan layer GADM mentah biar panel Layers tetap bersih.

---

## 4. Atur Simbologi di QGIS

Supaya file `.qgz` terlihat rapi dan siap dicek saat presentasi:

1. **Layer `hospitals` (Categorized):**
   - Klik kanan `hospitals` → **Properties** → tab **Symbology**.
   - Ubah dari *Single Symbol* ke **Categorized**.
   - **Value:** pilih kolom `kategori` (misal RS Umum, RS Khusus, Puskesmas).
   - Klik **Classify**, atur warna dan ukuran titik secukupnya → **OK**.
2. **Layer `buffer_5km` (Single Symbol Transparan):**
   - Klik kanan `buffer_5km` → **Properties** → **Symbology**.
   - Pilih warna hijau/teal lembut, turunkan **Opacity** ke sekitar `25%`, dan garis tepi putus-putus (*Dash Line*).
3. **Layer `wilayah_kepadatan` (Graduated — jika dibuat):**
   - Klik kanan `wilayah_kepadatan` → **Properties** → **Symbology**.
   - Ubah ke **Graduated**, **Value:** `jumlah_faskes`, **Color ramp:** misal `YlGnBu` atau `Reds`.
   - **Mode:** `Natural Breaks (Jenks)`, **Classes:** `5` → klik **Classify** → **OK**.
4. Atur urutan layer di panel **Layers** (drag ke atas/bawah):
   - Paling atas: `hospitals`
   - Tengah: `buffer_5km`
   - Bawah: `wilayah_kepadatan`
   - Paling bawah: `OpenStreetMap`
5. Tekan **Ctrl + S** untuk menyimpan proyek `qgis/MediSpot.qgz`.

---

## 5. Ekspor ke GeoJSON untuk WebGIS (`index.html`)

Leaflet.js hanya membaca format **GeoJSON** dengan koordinat **EPSG:4326**.

1. **Ekspor Titik Fasilitas Kesehatan:**
   - Klik kanan layer `hospitals` → `Export → Save Features As...`
   - **Format:** `GeoJSON`
   - **File name:** arahkan ke `data/hospitals.geojson` (timpa file sampel).
   - **CRS:** wajib `EPSG:4326 - WGS 84`.
   - Klik **OK**.
2. **Ekspor Buffer 5 km:**
   - Klik kanan layer `buffer_5km` → `Export → Save Features As...`
   - **Format:** `GeoJSON`
   - **File name:** arahkan ke `data/buffer_5km.geojson` (timpa file sampel).
   - **CRS:** wajib `EPSG:4326 - WGS 84`.
   - Klik **OK**.

---

## 6. Hubungkan ke `index.html` & Cek Hasilnya

1. Buka `data/hospitals.geojson` sebentar di VS Code, lalu lihat nama-nama kolom di dalam `"properties": { ... }`.
2. Buka `index.html`, cari bagian `MEDISPOT_CONFIG.fields` (sekitar baris 1120).
3. Masukkan nama kolom dari GeoJSON kamu di bagian paling depan tiap daftar, contohnya:
   ```js
   fields: {
     name:     ['NAMA_RS', 'nama'],
     category: ['JENIS_FASKES', 'kategori'],
     province: ['PROVINSI', 'provinsi'],
     city:     ['KAB_KOTA', 'kota'],
     address:  ['ALAMAT', 'alamat'],
   }
   ```
4. Klik kanan `index.html` di VS Code → **Open with Live Server**.
5. Pastikan semua titik, filter, pencarian, statistik, dan toggle buffer berjalan normal tanpa error.

---

## 7. Checklist Pengumpulan (`NIM_Nama_GIS.zip`)

Sebelum dikumpulkan, pastikan isi folder ZIP kamu lengkap:
- [ ] **Dataset asli** (`raw_hospitals.csv` atau file mentah hasil unduhan)
- [ ] **Shapefile lengkap** (jangan cuma `.shp` saja! Sertakan `.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`)
- [ ] **File project QGIS** (`MediSpot.qgz`)
- [ ] **Link repository GitHub** yang berisi `index.html` dan folder `data/*.geojson` (taruh di file `link_repo.txt` atau di `README.md`)
- [ ] **Catatan 3–5 insight** untuk bahan presentasi & tanya jawab (wilayah faskes terbanyak vs tersedikit, dominasi kategori, dan area yang belum terjangkau radius 5 km).
