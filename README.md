TomatoVision AI (v0.2.0)
Sistem Deteksi Kematangan Buah Tomat Berbasis Computer Vision & Chatbot Agronomi Lokal (Dr. Lycopersicon AI)

perhatian oleh Kelompok 7 — Program Studi S1 ​​Ilmu Komputer, Universitas Bina Bangsa Getsempena .

Ringkasan Proyek
TomatoVision AI adalah aplikasi web berbasis Computer Vision dan Semantic Vector Search yang dirancang untuk mengidentifikasi serta mengklasifikasikan tingkat kematangan buah tomat secara otomatis, baik melalui Mode Upload Gambar maupun Mode Kamera Live Real-Time .

Aplikasi ini terintegrasi langsung dengan Dr. Lycopersicon AI , asisten agronomi lokal yang berjalan 100% offline tanpa bergantung pada API berbayar atau model bahasa eksternal. Dengan integrasi ini, pengguna tidak hanya mendapatkan hasil deteksi visual dan statistik kematangan buah, tetapi juga dapat langsung berkonsultasi mengenai rekomendasi panen, penyimpanan pasca-panen, nutrisi, hingga penanganan hama dan penyakit tanaman tomat berdasarkan hasil scan secara kontekstual.

Latar Belakang & Tujuan
Penentuan tingkat kematangan tomat secara manual sering kali bersifat subjektif, memakan waktu, dan kurang konsisten saat diterapkan pada jumlah buah yang banyak. Di sisi lain, petani maupun pelaku budidaya juga membutuhkan referensi agronomi yang cepat, akurat, dan bebas dari halusinasi AI terkait dosis pupuk atau pestisida.

TomatoVision AI hadir untuk menjawab kebutuhan tersebut melalui tiga tujuan utama:

Otomatisasi Inspeksi Visual: Mengklasifikasikan tingkat kematangan tomat secara cepat dan terukur menggunakan model deteksi objek YOLOv8 dengan lapisan penyaringan anti salah deteksi.
Analisis Kuantitatif & Real-Time: Menyajikan metrik jumlah buah, distribusi kelas kematangan, skor keyakinan ( confident ), dan spektrum warna RGB untuk mendukung keputusan panen serta pasca-panen.
Konsultasi Agronomi Offline yang Terkurasi: Menyediakan asisten chatbot lokal berbasis pengetahuan MySQL yang ringan, responsif, tahan terhadap salah ketik ( typo ), dan mengunci pada data agronomi yang valid.
Fitur Utama
1. Deteksi Kematangan Tomat ( Guarded YOLOv8 Engine )
Klasifikasi 3 Kelas Kematangan: Mendeteksi dan mengelompokkan buah tomat secara otomatis ke dalam tiga kategori utama — Matang , Setengah Matang , dan Muda/Mentah — lengkap dengan nilai Confidence Score pada setiap objek.
Filter Multi-Objek (Anti Salah Deteksi):
Menggunakan model pelindung ( yolov8n.pt) untuk menyaring objek non-tomat seperti manusia, botol, gelas, dan cangkir agar tidak ikut terklasifikasi.
Menerapkan aspek rasio filter bentuk buah dan batas luas area ( batas area kotak pembatas ) untuk menekan positif palsu .
Menggunakan agnostic_nms=Trueguna mencegah satu buah tomat yang sama dihitung ganda oleh kelas yang berbeda.
Mode Unggah Gambar ( /):
Mendukung unggah gambar melalui drag & drop maupun pemilihan file berformat JPG, JPEG, dan PNG.
Menampilkan ringkasan kartu KPI ( Key Performance Indicators ) untuk total buah dan rincian per kelas kematangan.
Menampilkan visualisasi Bounding Box , tabel rincian identifikasi per objek, grafik Spektrum Warna RGB , serta tombol unduh hasil analisis.
Mode Kamera Live Real-Time ( /live_view):
Mendukung tiga sumber kamera: Webcam Laptop ( 0) , Kamera USB HP ( 1) , dan IP Webcam URL .
Dilengkapi tombol Proses Analisis AI ( Start/Pause ) agar live stream kamera tetap ringan saat dalam kondisi standby .
Dilengkapi tombol Tangkap Hasil ( Snapshot ) untuk mengunci frame analisis terakhir dan meneruskannya ke sesi konsultasi chatbot.
Panel Penghitung Otomatis Real-Time yang memuat progres bar proporsi kematangan, rekomendasi panen/penyimpanan otomatis, serta tabel objek aktif yang tersinkronisasi penuh dengan chatbot.
2. Dr. Lycopersicon AI (Chatbot Agronomi 100% Offline)
Tanpa API Eksternal & Tanpa Ollama: Berjalan sepenuhnya secara lokal di mesin pengguna dengan konsumsi sumber daya ringan dan waktu respon instan, tanpa memerlukan koneksi internet maupun kunci API pihak ketiga.
Pencarian Vektor Semantik + Karakter Tri-Gram: Menggunakan algoritma Cosine Miripity yang memadukan pembobotan kata ( w_) dan fragmen 3 huruf ( karakter tri-gram g_ ). Pendekatan ini membuat chatbot tetap mampu memahami bahasa sehari-hari maupun pertanyaan yang mengandung salah ketik ( typo ).
125 Modul Pengetahuan Terkurasi: Seluruh dasar pengetahuan tersimpan rapi di database MySQL ( tomatovision_ai), mencakup topik hama, penyakit tanaman, kebutuhan nutrisi, teknik budidaya, hingga penanganan pasca-panen. Seluruh jawaban serta dosis pupuk dan pestisida tidak terkunci pada data terkurasi untuk mencegah halusinasi AI.
Sadar Konteks Hasil Scan: Terhubung langsung dengan hasil deteksi gambar maupun snapshot kamera live melalui tombol Analisis Scan dan Konsultasi Hasil Live , sehingga jawaban chatbot relevan dengan kondisi buah yang baru saja disponsori.
Alur Kerja Sistem
Input Visual: Pengguna mengunggah gambar buah tomat di Mode Gambar atau mengaktifkan kamera di Mode Kamera Live.
Inferensi & Penyaringan ( Guarded Pipeline ): Backend Flask menjalankan model kustom tomato_detector.ptbersama guard model yolov8n.pt , lalu penyaringan deteksi menggunakan aspek rasio filter, luas area, dan agnostic_nms=True.
Ekstraksi Statistik & Visualisasi: Sistem menghasilkan citra beranotasi Bounding Box , menghitung metrik jumlah per kelas kematangan, serta membuat grafik histogram Spektrum Warna RGB (pada Mode Upload Gambar).
Sinkronisasi Konteks ke Chatbot: Data ringkasan hasil deteksi atau snapshot langsung disimpan sebagai konteks sesi agar bisa langsung dijelaskan oleh Dr. Lycopersicon AI .
Pencarian Semantik Lokal: Saat pengguna mengirimkan pertanyaan ke /chat_ai, chat_service.pymengubah kueri menjadi vektor kata ( w_) dan tri-gram ( g_), menghitung kesamaan ( Cosine Samerity ) terhadap tabel knowledge_vectorsdi MySQL, lalu mengembalikan respons agronomi yang paling relevan serta mencatat riwayat ke chat_logs.
Teknologi yang Digunakan
Komponen	Teknologi	Peran dalam Sistem
Backend	Python 3.11, Flask	Server aplikasi web, routing API, manajemen live stream MJPEG, dan orkestrasi pipeline AI
Visi Komputer	Ultralytics YOLOv8, OpenCV ( cv2), NumPy, Matplotlib	Deteksi & klasifikasi kematangan tomat, guard filtering , pemrosesan frame kamera, dan grafik RGB
Mesin Chatbot	Pencarian Vektor Semantik Kustom ( Kesamaan Kosinus & Trigram )	Pencocokan permintaan lokal tahan typo tanpa ketergantungan LLM/API eksternal
Basis data	MySQL (Laragon / HeidiSQL)	Penyimpanan 125 modul pengetahuan ( knowledge_vectors), template respon, danchat_logs
Frontend	HTML5, CSS3, Bootstrap 5, Ikon Bootstrap, JavaScript Murni, SVG Kustom	antarmuka responsif untuk Mode Upload Gambar, Mode Kamera Live, dan Widget Chatbot
Struktur Proyek
sistem-pendeteksi-berbasis-chet-bot-AI-kelompok-7/
├── app.py                   # Server Flask, pipeline Guarded YOLOv8, live stream, & API routes
├── chat_service.py          # Mesin Semantic Vector Search Dr. Lycopersicon AI
├── pasang_chat.py           # Skrip bantu inisialisasi / integrasi modul chatbot
├── setup_model.py           # Skrip konfigurasi dan persiapan model deteksi
├── get_dataset.py           # Skrip pengambilan dataset pelatihan
├── download_yolo_data.py    # Skrip unduh dataset berformat YOLO
├── download_negatives.py    # Skrip unduh sampel negatif untuk mengurangi false positive
├── train_model.py           # Skrip pelatihan model deteksi
├── train_yolo.py            # Skrip pelatihan khusus arsitektur YOLOv8
├── yolov8n.pt               # Guard model YOLOv8 untuk penyaringan objek non-tomat
├── requirements.txt         # Daftar dependensi Python proyek
├── tomatovision_ai.sql      # Backup database MySQL (125 modul pengetahuan agronomi)
├── model/
│   └── tomato_detector.pt   # Model YOLOv8 kustom untuk deteksi kematangan tomat
├── templates/
│   └── index.html           # Antarmuka Mode Gambar, Mode Kamera Live, & Widget Chatbot
├── static/
│   ├── css/                 # Stylesheet kustom antarmuka aplikasi
│   ├── uploads/             # Penyimpanan sementara gambar input (diabaikan di Git)
│   └── results/             # Output bounding box & grafik spektrum RGB (diabaikan di Git)
├── runs/
│   └── detect/              # Direktori hasil evaluasi / inferensi YOLO
├── yolo_dataset/            # Struktur direktori dataset pelatihan YOLO
├── .gitignore               # Mengecualikan venv, cache Python, dan file hasil sementara
└── README.md                # Dokumentasi utama proyek
Panduan Instalasi & Jangkauan Lokal (Windows)
1. Prasyarat
Pastikan perangkat Windows Anda telah terpasang:

Python 3.11 (disarankan mencentang Add Python to PATH saat instalasi)
Laragon (atau server MySQL lokal lainnya) serta HeidiSQL
Git untuk mengkloning repositori
Model berkas model/tomato_detector.pt(atau best.pt) danyolov8n.pt
2. Kloning Repositori
Buka PowerShell atau Terminal , lalu jalankan perintah berikut:

git clone [https://github.com/taufikkkkkkk/sistem-pendeteksi-berbasis-chet-bot-AI-kelompok-7.git](https://github.com/taufikkkkkkk/sistem-pendeteksi-berbasis-chet-bot-AI-kelompok-7.git)
cd sistem-pendeteksi-berbasis-chet-bot-AI-kelompok-7
3. Buat Lingkungan Virtual & Instal Dependensi
Buat lingkungan virtual Python agar dependensi tidak bertabrakan dengan sistem paket, lalu pasang pustaka yang diperlukan:

python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Atau jika ingin menginstal paket inti secara manual:

pip install flask ultralytics opencv-python numpy matplotlib mysql-connector-python
4. Pengaturan Basis Data MySQL ( tomatovision_ai)
Buka aplikasi Laragon , lalu klik Start All untuk menjalankan layanan MySQL.
Klik tombol Database pada Laragon untuk membuka HeidiSQL .
Buat database baru dengan nama tomatovision_ai.
Klik database tomatovision_ai, lalu pilih menu File → Load SQL file... .
Pilih file tomatovision_ai.sqldari direktori proyek, lalu tekan F9 ( Run ) untuk mengimpor seluruh tabel ( knowledge_vectors, chat_logs, serta template respon).
5. Jalankan Aplikasi
Pastikan virtual environment ( venv) masih aktif, lalu jalankan server Flask:

python app.py
Setelah server aktif, buka browser dan akses:

Mode Unggah Gambar: http://127.0.0.1:5000
Mode Kamera Live: http://127.0.0.1:5000/live_view
Panduan Penggunaan Singkat
Mode Unggah Gambar
Buka http://127.0.0.1:5000.
Seret dan lepas ( drag & drop ) gambar tomat atau klik area unggah untuk memilih file ( JPG/ JPEG/ PNG).
Tunggu proses inferensi selesai untuk melihat Bounding Box , kartu KPI jumlah buah per kelas, tabel pengenalan, dan grafik Spektrum Warna RGB .
Klik Analisis Scan untuk mengirim ringkasan hasil deteksi langsung ke chatbot Dr. Lycopersicon AI , atau klik tombol unduh untuk menyimpan hasil visual.
Mode Kamera Langsung Waktu Nyata
Buka http://127.0.0.1:5000/live_view.
Pilih sumber kamera yang diinginkan: 0(Webcam Laptop), 1(Kamera USB HP), atau masukkan IP Webcam URL .
Klik Proses Analisis AI ( Start ) untuk mengaktifkan deteksi real-time dan menyatukan panel Penghitung Otomatis .
Klik Tangkap Hasil ( Snapshot ) untuk mengunci hasil frame terakhir, lalu klik Konsultasi Hasil Live untuk berdiskusi dengan Dr. Lycopersicon AI .
Daftar Endpoint API Utama
Metode	Titik akhir	Fungsi
GET	/	Menampilkan halaman utama Mode Upload Gambar
POST	/predict	Garis deteksi Guarded YOLOv8 pada gambar unggahan dan membuat grafik histogram RGB
GET	/live_view	Menampilkan halaman Mode Kamera Live & Penghitungan Otomatis
GET	/video_feed	Mengalirkan streaming kamera MJPEG secara real-time
POST	/set_camera	Mengganti sumber kamera aktif ( 0, 1, atau URL IP Webcam)
POST	/toggle_live_analysis	Memulai ( Start ) atau menjeda ( Pause ) proses analisis AI pada aliran kamera live
GET	/live_stats	Mengambil data jumlah dan detail objek yang terdeteksi secara real-time
POST	/capture_live	Mengunci analisis snapshot hasil kamera live ke dalam konteks chatbot
POST	/reset_live_stats	Mereset angka penghitung otomatis pada Mode Kamera Live
POST	/chat_ai	Endpoint konsultasi chatbot agronomi lokal Dr. Lycopersicon AI
Pemecahan Masalah Umum ( Troubleshooting )
Kamera tidak muncul di Mode Live: Pastikan tidak ada aplikasi lain yang sedang memakai webcam. Jika menggunakan kamera HP via USB, coba ubah sumber kamera dari 0ke 1, atau gunakan aplikasi IP Webcam dan masukkan URL stream yang sesuai.
Chatbot gagal merespons / error koneksi database: Pastikan layanan MySQL di Laragon sudah berstatus berjalan ( Start All ), database bernama persist tomatovision_ai, dan file tomatovision_ai.sqlsudah selesai diimpor tanpa error.
Model deteksi tidak ditemukan saat startup: Periksa kembali apakah file tomato_detector.pt(atau best.pt) sudah berada di dalam folder model/dan yolov8n.pttersedia di direktori root proyek.
PowerShell menolak aktivasi venv: Jika muncul kesalahan ExecutionPolicy saat menjalankan .\venv\Scripts\Activate.ps1, jalankan terlebih dahulu:
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
Tim Pengembang
Kelompok 7 — Program Studi S1 ​​Ilmu Komputer
Universitas Bina Bangsa Getsempena

Tidak	Nama Anggota
1	Hasdan Fauji
2	Muhammad Subhan
3	Taufik Rahman
4	Vira Adelia
5	Iman Zandra
