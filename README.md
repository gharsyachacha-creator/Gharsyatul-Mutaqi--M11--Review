# Review-M11-Gharsyatul Mutaqin 
# Review Paper dan GitHub: Deteksi Multi-Label Ujaran Kebencian dan Bahasa Kasar pada Twitter Bahasa Indonesia

**Nama:** Gharsyatul Mutaqin  
**NPM:** 1052600018  
**Mata kuliah:** Implementasi AI - Pertemuan 11  

## 1. Permasalahan
Media sosial Twitter di Indonesia sering menjadi tempat penyebaran ujaran kebencian (*hate speech*) dan bahasa kasar (*abusive language*), terutama terkait isu sosial, politik, maupun identitas kelompok. Moderasi konten secara manual oleh manusia sulit mengimbangi volume cuitan berbahasa Indonesia yang sangat besar dan penuh dengan bahasa tidak baku (*slang*). Jika sistem dapat mengenali ujaran kebencian beserta kategori, target, dan tingkat keparahannya secara otomatis dari teks menggunakan *Machine Learning*, proses pemantauan dan mitigasi konten berbahaya di ruang digital bisa dilakukan jauh lebih cepat.

**Jenis data:** teks (cuitan Twitter berbahasa Indonesia)

## 2. Referensi

| Komponen | Keterangan |
| :--- | :--- |
| **Judul paper** | Multi-Label Hate Speech and Abusive Language Detection in Indonesian Twitter |
| **Penulis & tahun** | Muhammad Okky Ibrohim & Indra Budi (2019) |
| **Jurnal/konferensi** | Proceedings of the Third Workshop on Abusive Language Online (ALW3), ACL, hlm. 46–57 |
| **DOI / link paper** | https://aclanthology.org/W19-3506/ |
| **Repositori GitHub** | https://github.com/okkyibrohim/id-multi-label-hate-speech-and-abusive-language-detection |

## 3. Metode
Penelitian ini memakai *Supervised Machine Learning* dengan pendekatan **klasifikasi multi-label** (*multi-label classification*). Berbeda dari penelitian biasa yang hanya membedakan "ujaran kebencian" atau "bukan", paper ini mendeteksi 12 label sekaligus—mulai dari apakah cuitan mengandung *hate speech* atau *abusive language*, targetnya (individu atau kelompok), kategorinya (agama, ras, fisik, gender, lainnya), hingga levelnya (lemah, sedang, kuat).

Penulis membandingkan beberapa algoritma klasik—seperti **Support Vector Machine (SVM)**, **Naïve Bayes (NB)**, dan **Random Forest Decision Tree (RFDT)**—yang dikombinasikan dengan teknik transformasi multi-label seperti *Binary Relevance* (BR) dan *Label Powerset* (LP). Hasil terbaik diperoleh menggunakan **Random Forest Decision Tree (RFDT)** dengan pendekatan *Label Powerset* (LP).

## 4. Alur Proses
1. **Data:** Dataset publik berisi **13.169 cuitan** berbahasa Indonesia dari Twitter yang dianotasi secara manual ke dalam kategori *hate speech*, *abusive language*, target, kategori, dan tingkat keparahan.
2. **Pra-pemrosesan:** Pembersihan teks bahasa Indonesia meliputi pengubahan huruf kecil (*lowercasing*), penghapusan URL, *username*, tanda baca, serta normalisasi kata tidak baku (*slang/alay*) menggunakan kamus *alay* dan penghapusan *stopword* bahasa Indonesia.
3. **Pemodelan:** Ekstraksi fitur menggunakan kombinasi *character n-gram*, *word n-gram*, dan fitur leksikon. Selanjutnya dilatih menggunakan algoritma **SVM, Naïve Bayes, dan Random Forest** dengan strategi multi-label (*Binary Relevance* & *Label Powerset*) serta skema evaluasi *10-fold cross-validation*.
4. **Evaluasi:** Performa diukur menggunakan metrik **Accuracy** dan **F1-Score**. Kombinasi **RFDT dengan *Label Powerset*** memberikan performa paling tinggi untuk klasifikasi multi-label pada dataset ujaran kebencian bahasa Indonesia tersebut (akurasi sekitar **66,12%** untuk skema multi-label kompleks).

## 5. Kelebihan
* **Fokus pada konteks Bahasa Indonesia:** Dataset dan kamus normalisasi kata tidak baku (*kamus alay*) dirancang khusus untuk karakter bahasa media sosial Indonesia.
* **Klasifikasi multi-label yang mendalam:** Tidak hanya menandai teks berbahaya, tetapi juga memetakan target, kategori (agama, ras, fisik, gender), dan tingkat keparahan ujaran kebencian.
* **Dataset terbuka:** Data mentah, kamus normalisasi, dan *kamus abusive* tersedia bebas di GitHub sehingga sangat bermanfaat untuk riset NLP bahasa Indonesia.

## 6. Keterbatasan
* **Bahasa tidak baku yang terus berkembang:** Munculnya istilah gaul baru (*slang*), plesetan, dan sindiran/sarkasme di Twitter membuat kamus normalisasi statis perlu diperbarui secara berkala.
* **Ketidakseimbangan antar-label:** Beberapa kategori *hate speech* spesifik memiliki jumlah sampel jauh lebih sedikit dibanding kategori lain sehingga lebih sulit dipelajari model.
* **Tergantung pada konteks kalimat:** Pendekatan *Machine Learning* klasik berbasis *n-gram* belum memahami konteks kalimat panjang sebaik arsitektur *Deep Learning* modern berbasis *Transformer* (seperti IndoBERT).

## 7. Insight
Dari review paper ini, saya memahami bahwa menangani data teks media sosial berbahasa Indonesia jauh lebih menantang karena banyaknya singkatan, salah ketik, dan kata tidak baku (*slang*). Tahap **pra-pemrosesan dan normalisasi kata** menjadi kunci utama sebelum masuk ke tahap pemodelan. Selain itu, klasifikasi *multi-label* memberikan informasi yang jauh lebih berguna bagi moderator konten dibanding sekadar label biner (*ya/tidak*), meskipun secara teknis membutuhkan penanganan data dan evaluasi yang lebih teliti.

## 8. Uji Coba di Google Colab
**Notebook / file yang dicoba:** File dataset dan skrip dari repositori `okkyibrohim/id-multi-label-hate-speech-and-abusive-language-detection` yang dibuka melalui Google Colab.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/600c069a-5a56-4424-ae8f-218d4ff4d11f" />

**Catatan uji coba:**  
Pada repositori resmi penulis (`okkyibrohim/id-multi-label-hate-speech-and-abusive-language-detection`), hanya tersedia file dataset CSV (`data.csv`) dan kamus pendukung tanpa file notebook `.ipynb` bawaan. Oleh karena itu, saya membuat 1 notebook baru di Google Colab untuk memuat file CSV tersebut menggunakan `pandas` dan menampilkan jumlah data (`13.169` baris, `13` kolom) beserta contoh isi cuitan bahasa Indonesia melalui `df.head()`. Seluruh proses berjalan lancar tanpa error.

## 9. Sumber
1. Ibrohim, M. O., & Budi, I. (2019). Multi-Label Hate Speech and Abusive Language Detection in Indonesian Twitter. *Proceedings of the Third Workshop on Abusive Language Online*, 46–57. https://aclanthology.org/W19-3506/
2. Repositori GitHub Penulis: https://github.com/okkyibrohim/id-multi-label-hate-speech-and-abusive-language-detection
