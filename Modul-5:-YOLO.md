## Daftar Isi

- [Pendahuluan](#pendahuluan)
- [Konsep Dasar](#konsep-dasar)
- [Keunggulan](#keunggulan)
- [Cara Kerja](#cara-kerja)
- [Contoh Program](#contoh-program)

# Pendahuluan
YOLO (You Only Look Once) adalah salah satu model deep learning yang digunakan untuk deteksi objek dalam gambar atau video secara real-time. Model ini sangat populer karena kecepatannya dalam melakukan deteksi dengan akurasi yang baik. YOLO dihadirkan oleh Joseph Redmon, Santosh Divvala, Ross Girshick, dan Ali Farhadi pada jurnal penelitian mereka yang berjudul [“You Only Look Once: Unified, Real-Time Object Detection”](https://arxiv.org/abs/1506.02640). YOLO telah mengalami banyak peningkatan versi, seperti YOLOv2, YOLOv4, YOLOv8, hingga YOLOv10. YOLO mengubah cara kerja deteksi objek tradisional yang sering kali terdiri dari beberapa tahapan. YOLO melakukan pendekatan berbeda dengan melihat gambar secara keseluruhan dalam sekali proses. Algoritma ini memprediksi semua bounding box dan kelas objek secara langsung dari seluruh gambar hanya dalam single convolutional neural network (CNN), itulah mengapa disebut "You Only Look Once".
![image](https://github.com/user-attachments/assets/1bb920b6-7b27-4d24-9a44-62e851cf1c83)

# Konsep Dasar
YOLO memecah gambar input menjadi grid. Setiap sel pada grid bertanggung jawab untuk mendeteksi objek tertentu yang berada dalam sel tersebut. Untuk setiap sel, model akan melakukan prediksi:
- Koordinat bounding box (x, y, w, h) untuk objek.
- Nilai keyakinan (confidence score) untuk prediksi objek tersebut.
- Kategori kelas objek (probabilitas kelas).
YOLO dilatih secara end-to-end, artinya seluruh jaringan saraf dilatih bersamaan dari input gambar sampai menghasilkan bounding box dan klasifikasi objek. Hal ini mempermudah model untuk belajar pola deteksi objek secara efisien. YOLO menggunakan fungsi kerugian (loss function) yang menggabungkan kesalahan dari lokasi bounding box (lokalisasi) dan kesalahan dalam klasifikasi objek.
![image](https://github.com/user-attachments/assets/c86b77ec-679b-4828-819c-f23c3a9f4b01)

# Keunggulan
- Kecepatan tinggi: Karena pendekatan satu tahap, YOLO jauh lebih cepat dibanding metode lain seperti Faster R-CNN.
- Akurasi real-time: Cocok untuk aplikasi yang memerlukan deteksi objek secara real-time seperti autonomous driving, surveillance systems, dan robotics.
- Generalisasi yang baik: YOLO dapat mengenali objek dari berbagai ukuran dan lokasi dalam gambar.
![image](https://github.com/user-attachments/assets/00adfc3e-cac0-485b-8f22-7a0792fca59a)

# Cara Kerja
- Gambar dibagi menjadi grid dengan ukuran N x N.
![image](https://github.com/user-attachments/assets/7c3edb05-ce2b-470a-84fa-bd196e7dafcb)
- Setiap sel grid bertanggung jawab untuk mendeteksi objek yang berada di dalam area sel tersebut.
![image](https://github.com/user-attachments/assets/a43aff0b-4a58-4afb-91d8-4e841e456407)
- Untuk setiap sel grid, YOLO akan memprediksi beberapa kotak pembatas (bounding boxes) dan menentukan kemungkinan adanya objek di setiap kotak tersebut.
![image](https://github.com/user-attachments/assets/3f29a620-d945-4d2b-aff9-79ab9d591296)
![image](https://github.com/user-attachments/assets/1445d059-76d7-4111-806f-4d9b247aa5cf)
- Model kemudian melakukan klasifikasi untuk menentukan objek apa yang terdeteksi di setiap bounding box.
![image](https://github.com/user-attachments/assets/280651e6-1ea5-47af-a37d-984e174c124b)

# Contoh Program
* [Yolov8 Source Code](https://github.com/ultralytics/ultralytics)
```
import cv2
from ultralytics import YOLO

# Load YOLOv8 model (YOLOv8n is the nano version, faster for real-time detection)
model = YOLO('yolov8n.pt')  # You can use other models like 'yolov8s.pt', 'yolov8m.pt', etc.

# Initialize the webcam
cap = cv2.VideoCapture(0)

# Check if the webcam opened correctly
if not cap.isOpened():
    print("Error: Could not open video.")
    exit()

while True:
    # Capture frame-by-frame
    ret, frame = cap.read()

    if not ret:
        print("Failed to grab frame")
        break

    # Perform object detection using YOLOv8
    results = model(frame)

    # Draw bounding boxes and labels on the frame
    annotated_frame = results[0].plot()

    # Display the resulting frame with bounding boxes and labels
    cv2.imshow('YOLOv8 Object Detection', annotated_frame)

    # Press 'q' to exit
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Release the webcam and close the window
cap.release()
cv2.destroyAllWindows()
```

# Source
* https://www.datacamp.com/blog/yolo-object-detection-explained
* [Google Image Search](https://www.google.com/search?sca_esv=8b98dd0f836117fc&sca_upv=1&sxsrf=ADLYWIKzzlQ4-oZqFH-DubGtl7KcFFrT1g:1725974825345&q=yolo+example&udm=2&fbs=AEQNm0DYVld7NGDZ8Pi819Yg8r6em07j6rW9d2jUMtr8MB7htoxbI0iAKNRPykigVf3e9aputkbr8jzmN5LYbANOqrq5HYnx4MjtyMxZ94LvgeHWmGBcuWUoydKfNaoB5JMdZlMtXmg2De2y5O7nn-eTbNdYHsRiT1RQ-pB6qp3ejXJ5VpdCk5NA1Jug5hVR16L7F-A1C1p-4xpfp7qj2HsGNaipPZQOiw&sa=X&ved=2ahUKEwjLlOyivbiIAxVM2TgGHfxdKRoQtKgLegQIDhAB&biw=712&bih=702&dpr=1.25)