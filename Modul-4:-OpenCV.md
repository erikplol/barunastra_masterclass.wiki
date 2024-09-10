## Daftar Isi

- [Pendahuluan](#pendahuluan)
- [Definisi](#definisi)
- [OpenCV-Python](#Opencv-Python)
- [Membaca dan Menampilkan Gambar](#membaca-dan-menampilkan-gambar)
- [Mengubah Warna Gambar](#mengubah-warna-gambar)
- [Deteksi Tepi dengan Canny Edge Detection](#deteksi-tepi-dengan-canny-edge-detection)
- [Menyimpan Gambar](#menyimpan-gambar)
- [Mengakses Kamera/Webcam](#mengakses-kamera/webcam)
- [Menambahkan Teks pada Video](#menambahkan-teks-pada-video)
- [Menampilkan FPS (Frame per Second)](#menampilkan-fps-frame-per-second)
- [Menggambar Bentuk (Shapes)](#menggambar-bentuk-shapes)

# Pendahuluan
Computer Vision adalah cabang dari kecerdasan buatan (Artificial Intelligence) yang memungkinkan komputer dan sistem untuk mengekstraksi informasi dari gambar, video, dan input visual lainnya, kemudian mengambil tindakan atau memberikan rekomendasi berdasarkan informasi yang diperoleh. Tujuan utama dari computer vision adalah untuk membuat komputer dapat "melihat" dan "memahami" dunia visual seperti manusia. 

**Kemampuan Computer Vision**
- Deteksi Objek (Object Detection): Menemukan dan mengidentifikasi objek tertentu dalam gambar atau video. Misalnya, mengenali mobil, pejalan kaki, atau rambu lalu lintas dalam sebuah gambar.

![image](https://github.com/user-attachments/assets/a9ee93d8-be9d-4e1a-bc03-37cc592c0546)
- Klasifikasi Gambar (Image Classification): Mengategorikan gambar berdasarkan kelas-kelas tertentu. Sebagai contoh, sistem bisa menentukan apakah sebuah gambar adalah gambar kucing atau anjing.

![image](https://github.com/user-attachments/assets/9177d42c-a6d3-422f-91a9-d3a35d758927)
- Segmentasi Gambar (Image Segmentation): Memisahkan setiap piksel dalam gambar berdasarkan area atau objek yang berbeda. Ini bisa digunakan untuk menandai batas objek tertentu dalam gambar.

![image](https://github.com/user-attachments/assets/d756bf2b-ebf3-4e8b-95d1-4be654c6daeb)
- Pengenalan Wajah (Facial Recognition): Sistem mengenali wajah individu dalam gambar atau video, sering digunakan dalam aplikasi keamanan dan autentikasi.

![image](https://github.com/user-attachments/assets/f7579a18-93bc-4970-a79f-dabee4757d2e)
- Pelacakan Objek (Object Tracking): Mengikuti pergerakan objek di dalam video. Ini penting dalam aplikasi seperti sistem pengawasan atau pemantauan lalu lintas.

![image](https://github.com/user-attachments/assets/0c27d005-2108-4648-a66f-e04a4440c4b1)
- Pengenalan Teks (Optical Character Recognition - OCR): Mengubah teks dalam gambar atau dokumen menjadi format yang bisa dibaca oleh komputer, seperti mengenali tulisan tangan atau teks cetak dalam gambar.

![image](https://github.com/user-attachments/assets/fbeaf36e-b88e-4956-9908-101c166c21e6)

# Definisi
OpenCV dibangun oleh Gary Bradski di Intel pada 1999, dan rilisan pertamanya keluar di tahun 2000. Vadim Pisarevsky bergabung dengan Gary Bradsky untuk memimpin tim perangkat lunak OpenCV Intel di Rusia. Pada tahun 2005, OpenCV digunakan pada Stanley, kendaraan yang memenangkan DARPA Grand Challenge 2005. Setelah itu, pengembangan aktif OpenCV dilanjutkan dengan dukungan dari Willow Garage, dengan Gary Bradsky dan Vadim Pisarevsky memimpin proyek ini. Saat ini, OpenCV mendukung berbagai algoritma terkait Computer Vision dan Pembelajaran Mesin (Machine Learning) yang terus berkembang setiap harinya.
![image](https://github.com/user-attachments/assets/8baf6321-ce65-4f15-8a40-c7d85c227b68)

# OpenCV-Python
OpenCV-Python adalah library untuk Python yang dirancang untuk menyelesaikan masalah Computer Vision. Python adalah bahasa pemrograman umum yang dimulai oleh Guido van Rossum dan menjadi sangat populer dengan cepat, terutama karena kesederhanaan dan keterbacaan kodenya. Python memungkinkan pemrogram untuk mengekspresikan ide dalam baris kode yang lebih sedikit tanpa mengurangi keterbacaan.
Dibandingkan dengan bahasa seperti C/C++, Python lebih lambat. Namun, Python dapat dengan mudah diperluas dengan C/C++, yang memungkinkan kita menulis kode yang membutuhkan komputasi intensif dalam C/C++ dan membuat pembungkus (wrapper) Python yang dapat digunakan sebagai modul Python. Ini memberikan dua keuntungan: pertama, kode secepat kode asli C/C++ (karena kode C++ asli yang bekerja di latar belakang), dan kedua, lebih mudah untuk menulis kode dalam Python dibandingkan C/C++.

# Instalasi
Karena kita membutuhkan library tambahan yaitu OpenCV, maka kita harus melakukan proses instalasi library tersebut ke dalam Python kita. Kita dapat menginstalnya dengan perintah berikut pada terminal:
```
pip install opencv-pyton
```

# Membaca dan Menampilkan Gambar
Salah satu tugas dasar dalam Computer Vision adalah membaca dan menampilkan gambar. Berikut adalah contoh kode sederhana untuk membaca dan menampilkan gambar menggunakan OpenCV:
```
import cv2

# Membaca gambar dari file
img = cv2.imread('path_to_image.jpg')

# Menampilkan gambar
cv2.imshow('Gambar', img)

# Menunggu tombol apapun untuk menutup jendela
cv2.waitKey(0)
cv2.destroyAllWindows()
```

# Mengubah Warna Gambar
OpenCV mendukung banyak konversi warna. Salah satu yang paling sering digunakan adalah konversi dari BGR ke Grayscale. Konversi gambar ke grayscale sering digunakan dalam OpenCV karena beberapa alasan utama:
1. Menyederhanakan Komputasi
Gambar berwarna biasanya terdiri dari tiga saluran (Red, Green, Blue - RGB), sehingga setiap piksel memiliki tiga nilai intensitas warna. Konversi ke grayscale mengubah gambar menjadi satu saluran saja, dengan satu nilai intensitas per piksel. Ini mengurangi kompleksitas data dan mempercepat komputasi dalam banyak algoritma.
![image](https://github.com/user-attachments/assets/6c7756c8-51db-4007-8b40-66385aaafec2)
2. Lebih fokus pada Informasi Intensistas cahaya
Banyak tugas dalam Computer Vision, seperti deteksi tepi atau segmentasi gambar, lebih bergantung pada informasi intensitas cahaya daripada warna. Dengan menggunakan gambar grayscale, kita dapat fokus pada perubahan intensitas cahaya yang lebih penting untuk beberapa aplikasi seperti deteksi objek.
![image](https://github.com/user-attachments/assets/d6485cf2-2b2b-4111-b1fc-1acbc015e5b5)
3. Kebutuhan Algoritma Tertentu
Banyak algoritma dalam pengolahan gambar, seperti deteksi wajah, deteksi tepi (Canny Edge Detection), dan pengenalan objek, bekerja lebih efektif dengan gambar grayscale. Penggunaan gambar berwarna sering kali tidak memberikan keuntungan tambahan pada algoritma ini.
4. Efisiensi Memory
Gambar grayscale membutuhkan lebih sedikit ruang memori dibandingkan gambar berwarna. Ini berguna untuk aplikasi dengan batasan memori atau ketika bekerja dengan dataset besar.

Berikut adalah contoh dari program untuk mengubah warna gambar:
```
# Konversi gambar menjadi grayscale
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Menampilkan gambar grayscale
cv2.imshow('Gambar Grayscale', gray_img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

# Deteksi Tepi dengan Canny Edge Detection
Deteksi tepi adalah teknik penting dalam Computer Vision. OpenCV menyediakan fungsi Canny() untuk mendeteksi tepi pada gambar.
```
# Melakukan deteksi tepi dengan algoritma Canny
edges = cv2.Canny(gray_img, 100, 200)

# Menampilkan hasil deteksi tepi
cv2.imshow('Deteksi Tepi', edges)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

# Menyimpan Gambar
Anda dapat menyimpan hasil gambar setelah proses pengolahan dengan menggunakan cv2.imwrite().
```
# Menyimpan gambar grayscale ke file baru
cv2.imwrite('gray_image.jpg', gray_img)
```
# Mengakses Kamera/Webcam
OpenCV memungkinkan kita untuk menggunakan kamera perangkat untuk melakukan streaming video secara real-time.
```
# Mengakses kamera (0 adalah default kamera pertama)
cap = cv2.VideoCapture(0)

while True:
    # Membaca frame dari kamera
    ret, frame = cap.read()
    
    # Menampilkan frame
    cv2.imshow('Video Streaming', frame)
    
    # Keluar jika tombol 'q' ditekan
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

# Melepaskan objek kamera dan menutup jendela
cap.release()
cv2.destroyAllWindows()
```

# Menambahkan Teks pada Video
Untuk menambahkan teks di atas video atau gambar, kita dapat menggunakan fungsi cv2.putText(). Berikut adalah contoh menambahkan teks "Hello OpenCV" di sudut kiri atas frame video:
```
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Menambahkan teks pada video
    font = cv2.FONT_HERSHEY_SIMPLEX
    cv2.putText(frame, 'Hello OpenCV', (10, 30), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

    cv2.imshow('Video Streaming', frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
Parameter cv2.putText():
* frame: Gambar atau frame di mana teks akan ditambahkan.
* 'Hello OpenCV': Teks yang ingin ditampilkan.
* (10, 30): Koordinat posisi teks pada gambar (x, y).
* font: Jenis font untuk teks.
* 1: Ukuran teks.
* (255, 255, 255): Warna teks dalam format BGR (putih dalam contoh ini).
* 2: Ketebalan garis teks.
* cv2.LINE_AA: Jenis garis yang digunakan (Anti-Aliasing).

# Menampilkan FPS (Frame per Second)
Untuk menampilkan FPS, kita bisa menghitung waktu yang dibutuhkan untuk memproses setiap frame dan kemudian menghitung FPS. Berikut contohnya:
```
import cv2
import time

cap = cv2.VideoCapture(0)

# Waktu awal untuk menghitung FPS
prev_frame_time = 0
new_frame_time = 0

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Menghitung FPS
    new_frame_time = time.time()
    fps = 1 / (new_frame_time - prev_frame_time)
    prev_frame_time = new_frame_time

    # Menampilkan FPS di video
    font = cv2.FONT_HERSHEY_SIMPLEX
    cv2.putText(frame, f'FPS: {int(fps)}', (10, 50), font, 1, (255, 0, 0), 2, cv2.LINE_AA)

    cv2.imshow('Video Streaming', frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
Penjelasan perhitungan FPS:
* new_frame_time diambil menggunakan time.time() untuk menangkap waktu saat ini.
* FPS dihitung sebagai kebalikan dari selisih waktu antara frame sebelumnya dan frame saat ini.

# Menggambar Bentuk (Shapes)
OpenCV menyediakan fungsi untuk menggambar bentuk seperti garis, lingkaran, persegi panjang, dll. Berikut contohnya:
```
import cv2

cap = cv2.VideoCapture(0)

while True:
    ret, frame = cap.read()
    if not ret:
        break

    # Menggambar persegi panjang
    cv2.rectangle(frame, (50, 50), (200, 200), (0, 255, 0), 3)

    # Menggambar lingkaran
    cv2.circle(frame, (300, 300), 50, (0, 0, 255), -1)

    # Menggambar garis
    cv2.line(frame, (100, 100), (400, 400), (255, 0, 0), 5)

    # Menampilkan video dengan shape
    cv2.imshow('Video Streaming with Shapes', frame)
    
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
Fungsi untuk menggambar shapes:
* cv2.rectangle(frame, start_point, end_point, color, thickness) untuk menggambar persegi panjang.
* cv2.circle(frame, center_point, radius, color, thickness) untuk menggambar lingkaran.
* cv2.line(frame, start_point, end_point, color, thickness) untuk menggambar garis.