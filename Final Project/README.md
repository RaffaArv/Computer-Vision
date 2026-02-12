Feature Detection & Matching using SIFT (Scale-Invariant Feature Transform)

Deskripsi Proyek
Proyek ini mengimplementasikan deteksi dan pencocokan fitur (feature matching) menggunakan algoritma SIFT (Scale-Invariant Feature Transform) dengan bantuan library OpenCV di Python.  

SIFT digunakan untuk mengekstraksi keypoint dan descriptor dari citra, yang kemudian digunakan untuk mencocokkan fitur antar gambar. Metode ini sangat robust terhadap perubahan skala, rotasi, pencahayaan, dan sudut pandang.

Proyek ini bertujuan untuk:
- Memahami konsep kerja SIFT
- Mengimplementasikan ekstraksi fitur
- Melakukan pencocokan fitur antara 2 atau 3 gambar
- Menampilkan hasil visualisasi matching

---

Tujuan
- Mengimplementasikan algoritma SIFT menggunakan OpenCV.
- Melakukan feature matching menggunakan Brute Force Matcher.
- Memvisualisasikan hasil pencocokan fitur.
- Memahami konsep keypoint, descriptor, dan invariansi skala & rotasi.

---

Konsep Dasar

1. SIFT (Scale-Invariant Feature Transform)
SIFT adalah algoritma pendeteksian fitur lokal yang bersifat invariant terhadap skala dan rotasi, sehingga mampu mendeteksi fitur yang stabil pada berbagai transformasi citra.

2. Keypoint
Keypoint merupakan titik-titik penting pada citra yang memiliki karakteristik unik, seperti sudut, tepi tajam, atau pola tekstur tertentu.

3. Descriptor
Descriptor adalah vektor numerik yang merepresentasikan karakteristik lokal di sekitar keypoint. Descriptor inilah yang digunakan dalam proses pencocokan fitur.

4. Feature Matching
Feature matching dilakukan untuk menemukan pasangan keypoint yang paling mirip antar dua atau lebih citra menggunakan algoritma Brute Force Matching dengan Euclidean Distance (L2 Norm).

---

Tools & Library
- Python 3.x
- OpenCV
- NumPy
- Matplotlib
- Kaggle

---

Struktur File
```
project-folder
│
├── final-project-sift.ipynb   # Notebook implementasi utama
├── README.md                  # Dokumentasi proyek
```

---

Cara Menjalankan Program

1. Buka kaggle notebook
  -  Masuk ke https://www.kaggle.com
  -  tekan create lalu import notebook 

Alur Kerja Program
1. Membaca gambar input.
2. Konversi citra ke grayscale.
3. Deteksi keypoint dan ekstraksi descriptor menggunakan SIFT.
4. Melakukan pencocokan fitur menggunakan BFMatcher.
5. Menyeleksi pasangan fitur terbaik menggunakan Lowe's Ratio Test.
6. Menampilkan visualisasi hasil feature matching.

---

Contoh Output
Output berupa:
- Visualisasi keypoint pada gambar
- Hasil feature matching antar dua atau tiga citra
- Perbandingan kualitas pencocokan fitur

---

Hasil dan Analisis
Metode SIFT terbukti:
- Stabil terhadap perubahan skala dan rotasi
- Robust terhadap noise ringan
- Cocok untuk tugas pengenalan objek, stitching, dan tracking

Namun, SIFT memiliki kompleksitas komputasi tinggi, sehingga relatif lebih lambat dibanding metode modern seperti ORB atau AKAZE.

---

Kesimpulan
Algoritma SIFT sangat efektif dalam mendeteksi dan mencocokkan fitur citra, terutama pada kondisi perubahan sudut pandang dan skala. Implementasi ini menunjukkan bahwa SIFT mampu memberikan hasil pencocokan yang akurat dan stabil.

---

Author
Nama: Raffa Arvel Nafi'Nadindra  
Topik: Computer Vision Feature Detection & Matching  
Metode: SIFT   

---

Referensi
- Computer Vision Course by Oddy Virgantara Putra 
  https://github.com/virgantara/Computer-VisionCourse/tree/master/courses/week07
- Dataset https://www.kaggle.com/datasets/raffaarvel/test-sift
- OpenCV Feature Matching — SIFT Algorithm (Scale 
  Invariant Feature Transform) by durga prasad 
  https://medium.com/analytics-vidhya/opencv-feature-matchingsift-algorithm-scale-invariant-feature-transform-16672eafb253

