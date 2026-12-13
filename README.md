# Kamera Pendeteksi Otomatis untuk Tunanetra

> **Arsitektur:** OpenCV + SVD + PCA + LDA + Least Squares + FastAPI WebSocket + TTS Bahasa Indonesia

## Struktur Proyek

```
blind-assist-cam/
├── requirements.txt          # Semua dependensi Python
├── calibrate_distance.py     # Kalibrasi Least Squares → models/calibration.json
├── train_model.py            # Pelatihan PCA + LDA → models/*.joblib
├── main_realtime.py          # Loop utama kamera + server telemetri
├── dashboard.html            # Web dashboard real-time (Chart.js, tanpa Node.js)
└── models/                   # Dibuat otomatis saat skrip dijalankan
    ├── calibration.json
    ├── pca_model.joblib
    ├── lda_model.joblib
    ├── label_names.json
    └── cluster_ref.json
```

## Urutan Menjalankan

```bash
# 1. Install dependensi
pip install -r requirements.txt

# 2. Kalibrasi Least Squares
python calibrate_distance.py

# 3. Latih PCA + LDA
python train_model.py

# 4. Jalankan kamera + server
python main_realtime.py
```

## Endpoint Server (port 8000)

| Endpoint | Deskripsi |
|---|---|
| `http://localhost:8000/` | Dashboard web real-time |
| `http://localhost:8000/video_feed` | MJPEG stream kamera live |
| `http://localhost:8000/telemetry` | JSON snapshot (REST polling) |
| `ws://localhost:8000/ws` | WebSocket push 10 Hz |

## Tombol Keyboard (di jendela OpenCV)

| Tombol | Fungsi |
|---|---|
| `S` | Toggle SVD denoising On/Off |
| `V` | Toggle split-screen (asli vs SVD) |
| `Spasi` | Paksa baca semua objek terdeteksi |
| `Q` | Keluar aman |

## Aljabar Linier yang Diterapkan

| Modul | Metode | Lokasi |
|---|---|---|
| SVD Denoising | `np.linalg.svd` + rank-k truncation | `main_realtime.py:svd_denoise()` |
| PCA Reduksi Dimensi | SVD internal scikit-learn | `train_model.py:train_pca()` |
| LDA Klasifikasi | Fisher's Criterion (S_W⁻¹ S_B) | `train_model.py:train_lda()` |
| Least Squares Kalibrasi | Normal Equation `(AᵀA)⁻¹Aᵀb` | `calibrate_distance.py:least_squares_normal_equation()` |
