# Fashion Proportion & Pose Studio

## 1. Deskripsi
Fashion Proportion & Pose Studio merupakan alat digital berbasis web yang digunakan untuk membantu pengguna mempelajari proporsi tubuh dan membuat variasi pose figur busana secara interaktif.

Pengguna dapat menggerakkan titik-titik pada figur untuk mengubah posisi tubuh sesuai kebutuhan desain busana.

## 2. Fitur Utama

- **Drag & Drop Pose**  
  Menggerakkan titik-titik tubuh untuk membuat variasi pose.

- **Posisi Terakhir Tersimpan Otomatis**  
  Setiap kali titik selesai digeser, posisi figur disimpan otomatis. Saat halaman dibuka kembali, figur tetap berada di posisi terakhir yang diubah, baik pose tersebut dicetak maupun tidak. Nama, kelas, serta pilihan tampil atau sembunyi garis tengah dan garis proporsi juga ikut tersimpan.

- **Simpan Pose**  
  Menyimpan pose pilihan pengguna pada browser yang sedang digunakan.

- **Muat Pose**  
  Membuka kembali pose yang sebelumnya disimpan melalui tombol Simpan Pose.

- **PDF Pose**  
  Mengunduh hasil pose dalam bentuk PDF.

- **PDF + Identitas**  
  Mengunduh hasil pose beserta nama dan kelas pengguna.

- **Cetak Pose**  
  Mencetak gambar figur saja, dalam ukuran A4.

- **Cetak + Identitas**  
  Mencetak gambar figur beserta nama, kelas, dan tanggal pengerjaan.

- **Garis Tengah**  
  Menampilkan atau menyembunyikan garis tengah tubuh.

- **Panduan Proporsi**  
  Menampilkan atau menyembunyikan garis bantu proporsi tubuh.

- **Reset Pose**  
  Mengembalikan figur ke posisi awal.

## 3. Cara Menggunakan

1. Buka halaman Fashion Proportion & Pose Studio.
2. Perhatikan figur tubuh yang tersedia.
3. Geser titik-titik pada bagian kepala, bahu, siku, pergelangan tangan, pinggang, pinggul, lutut, dan pergelangan kaki.
4. Atur posisi figur sesuai pose yang diinginkan.
5. Gunakan garis tengah dan panduan proporsi apabila diperlukan.
6. Masukkan nama dan kelas jika ingin mencantumkan identitas.
7. Klik **Simpan Pose** jika ingin menyimpan pose pilihan untuk dimuat kembali dengan **Muat Pose**.
8. Klik **PDF Pose** atau **PDF + Identitas** untuk mengunduh hasil pekerjaan.
9. Klik **Cetak Pose** atau **Cetak + Identitas** untuk mencetak hasil pekerjaan.

## 4. Penyimpanan Hasil

Aplikasi menggunakan fitur Local Storage pada browser dan menyimpan dua jenis data:

- **Posisi terakhir (otomatis)**  
  Tersimpan sendiri setiap kali pose, nama, kelas, atau pilihan garis diubah. Dimuat otomatis saat halaman dibuka kembali.

- **Pose tersimpan (manual)**  
  Tersimpan saat tombol **Simpan Pose** diklik dan dibuka dengan tombol **Muat Pose**. Pose ini tidak tertimpa oleh perubahan berikutnya.

Perlu diperhatikan:
- Data tersimpan pada browser dan perangkat yang digunakan.
- Data tidak otomatis tersimpan ke akun atau server.
- Pose yang disimpan tidak otomatis dapat dibuka di perangkat lain.
- Menghapus data browser dapat menyebabkan pose yang tersimpan hilang.
- Beberapa browser membatasi penyimpanan pada mode pribadi (incognito) atau pada halaman yang ditanam (embed).
- Unduh PDF atau cetak hasil pekerjaan untuk menyimpan salinan secara permanen.

## 5. Pengunduhan PDF dan Pencetakan

**PDF Pose**  
Mengunduh gambar figur tanpa identitas.

**PDF + Identitas**  
Mengunduh gambar figur beserta nama, kelas, dan tanggal pengerjaan.

Pengunduhan PDF memerlukan koneksi internet karena menggunakan pustaka jsPDF dari CDN.

**Cetak Pose**  
Membuka jendela cetak browser untuk gambar figur tanpa identitas.

**Cetak + Identitas**  
Membuka jendela cetak browser untuk gambar figur beserta nama, kelas, dan tanggal pengerjaan.

Catatan pencetakan:
- Titik-titik pengendali tidak ikut tercetak.
- Garis tengah dan garis proporsi tercetak sesuai kondisi yang sedang ditampilkan di layar.
- Pencetakan tidak mengubah pose di layar dan tidak memerlukan koneksi internet.
- Untuk menyimpan hasil cetak sebagai PDF, pilih **Simpan sebagai PDF** pada pilihan printer di jendela cetak.
- Jika jendela cetak tidak terbuka saat alat digunakan di dalam halaman lain (misalnya embed Genially), buka alat melalui tautan langsungnya.

## 6. Teknologi yang Digunakan

- HTML: membangun struktur halaman.
- CSS: mengatur tampilan, tata letak, dan tampilan cetak.
- JavaScript: mengatur interaksi dan fungsi aplikasi.
- SVG: menampilkan figur tubuh dan titik-titik yang dapat digerakkan.
- Local Storage: menyimpan pose pada browser.
- jsPDF: membuat dokumen PDF.

## 7. Cara Menjalankan

1. Siapkan file `index.html`.
2. Buka file menggunakan browser seperti Google Chrome atau Microsoft Edge.
3. Aplikasi dapat langsung digunakan.
4. Untuk penggunaan secara online, unggah file ke layanan hosting seperti Vercel.

## 8. Penggunaan di Genially

Aplikasi dapat digunakan sebagai pendukung aktivitas dalam Genially dengan cara memasukkan tautan website atau menggunakan fitur embed apabila tersedia.

Pengguna dapat membuka alat ini untuk membuat pose figur busana, kemudian mengunduh atau mencetak hasilnya.

**Catatan:** Pengunduhan PDF dan pencetakan hanya menyimpan hasil pada perangkat pengguna. Jika hasil pekerjaan perlu dikumpulkan kepada pengajar, diperlukan media pengumpulan terpisah, misalnya Google Forms yang menyediakan fitur unggah file.

## 9. Tujuan Penggunaan

Alat ini dikembangkan untuk membantu pengguna memahami proporsi tubuh, mengenali bagian-bagian tubuh dalam ilustrasi mode, serta mengeksplorasi berbagai variasi pose figur busana secara mandiri.
