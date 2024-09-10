## Daftar Isi

- [Pendahuluan](#pendahuluan)
- [Konsep Dasar](#konsep-dasar)
- [Keunggulan](#keunggulan)
- [Cara Kerja](#cara-kerja)
- [Contoh Program](#contoh-program)

# Pendahuluan
YOLO (You Only Look Once) adalah salah satu model deep learning yang digunakan untuk deteksi objek dalam citra atau video. Model ini sangat populer karena kecepatannya dalam melakukan deteksi dengan akurasi yang baik. YOLO mengatasi masalah deteksi objek sebagai masalah klasifikasi dan regresi langsung dalam satu langkah, dibandingkan dengan metode sebelumnya yang memerlukan beberapa langkah (seperti R-CNN).
YOLO diusulkan oleh Joseph Redmon dan kawan-kawan pada tahun 2016 dan telah mengalami banyak peningkatan versi, seperti YOLOv2, YOLOv3, YOLOv4, dst.

# Konsep Dasar
YOLO memecah gambar input menjadi grid. Setiap sel pada grid bertanggung jawab untuk mendeteksi objek tertentu yang berada dalam sel tersebut. Untuk setiap sel, model akan melakukan prediksi:
- Koordinat bounding box (x, y, w, h) untuk objek.
- Nilai keyakinan (confidence score) untuk prediksi objek tersebut.
- Kategori kelas objek.
Berbeda dengan metode seperti R-CNN yang menggunakan pendekatan dua tahap, YOLO adalah model satu tahap di mana deteksi dan klasifikasi objek dilakukan secara bersamaan.

# Keunggulan
- Kecepatan tinggi: Karena pendekatan satu tahap, YOLO jauh lebih cepat dibanding metode lain seperti Faster R-CNN.
- Akurasi real-time: Cocok untuk aplikasi yang memerlukan deteksi objek secara real-time seperti autonomous driving, surveillance systems, dan robotics.
- Generalisasi yang baik: YOLO dapat mengenali objek dari berbagai ukuran dan lokasi dalam gambar.

# Cara Kerja
- Gambar dibagi menjadi grid dengan ukuran N x N.
- Setiap sel grid bertanggung jawab untuk mendeteksi objek yang berada di dalam area sel tersebut.
- Untuk setiap sel grid, YOLO akan memprediksi beberapa kotak pembatas (bounding boxes) dan menentukan kemungkinan adanya objek di setiap kotak tersebut.
- Model kemudian melakukan klasifikasi untuk menentukan objek apa yang terdeteksi di setiap bounding box.

# Source Code
[Yolov8 Source Code](https://github.com/ultralytics/ultralytics)

# Contoh Program
```
import cv2
from ultralytics import YOLO

# Memuat model YOLOv8 yang sudah pre-trained
model = YOLO('yolov8s.pt')

# Memuat video
cap = cv2.VideoCapture('path_to_your_video.mp4')

# Membaca frame demi frame
while cap.isOpened():
    ret, frame = cap.read()
    if not ret:
        break
    
    # Deteksi objek pada frame
    results = model(frame)
    
    # Menampilkan frame hasil deteksi
    cv2.imshow('YOLOv8 Detection', frame)
    
    # Tekan 'q' untuk keluar
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Melepaskan video capture dan menutup semua jendela
cap.release()
cv2.destroyAllWindows()
```
