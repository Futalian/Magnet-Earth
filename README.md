# B04 · Earth Magnetic Field Visualizer

Aplikasi web (Flask + Three.js + Chart.js) untuk menghitung dan memvisualisasikan medan magnet Bumi dengan model dipol, lalu membandingkannya dengan data referensi IGRF.

## Fitur
- Model A (dipol sederhana) dan model B (dipol miring, IGRF-13 derajat 1)
- Grafik 2D, globe 3D, penjelasan langkah hitung
- Analisis lanjut: perbandingan tempat di seluruh dunia dengan data IGRF, RMSE, dan regresi kuadrat terkecil
- Flowchart algoritma di `/flowchart`, kuis, pusat bantuan, simpan dan unduh CSV

## Menjalankan di komputer
```
pip install -r requirements.txt
python main.py
```
Buka http://127.0.0.1:5000

## Deploy (Render)
1. Unggah folder ini ke GitHub.
2. Di render.com pilih New > Web Service, hubungkan repositori ini.
3. Build: `pip install -r requirements.txt`, Start: `gunicorn main:app`.
