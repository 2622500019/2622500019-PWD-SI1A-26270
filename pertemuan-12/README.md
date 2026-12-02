# pertemuan-12 P12 - CRUD CREATE: Penyimpanan Data dengan MySQLi Prepared Statement

## Deskripsi
Dokumentasi pengembangan halaman web pada P12. Di P11 aplikasiku baru bisa membaca data kontak dari MySQL (READ). Nah, di P12 aku naik level: formulir Kontak sekarang bisa menyimpan data baru ke tabel tbl_kontak_nim (CREATE) pakai MySQLi Prepared Statement. Prosesnya mencakup validasi sisi peladen (PHP), normalisasi input, pengolahan checkbox, pola Post-Redirect-Get (PRG), flash message dengan session, dan old input value supaya pengguna nggak perlu ngisi ulang formulir kalau ada yang salah.

## fitur dan Pengembangan 
- Baseline dari P11: Seluruh berkas dan folder pertemuan-11/ disalin ke pertemuan-12/ supaya fitur profil, navigasi, formulir Kontak, dan tampilan data dari database tetap jalan seperti di P11. Semua pekerjaan P12 dilakukan di salinan ini.
- Persiapan direktori dan lingkungan: Menjalankan Laragon (Start All), memastikan Apache dan MySQL aktif, lalu membuka aplikasi lewat http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-12/.
- Pemeriksaan database dan tabel: Lewat phpMyAdmin, memastikan database db_pwd_nim dan tabel tbl_kontak_nim ada. Tabel punya 9 atribut: id (int, primary key, AUTO_INCREMENT), nama varchar(50), email varchar(255), semester tinyint, tanggal date, jenis_pesan varchar(20), minat varchar(50), prodi varchar(2), pesan varchar(300).
- Session (session_start()): Ditulis paling atas di index.php, sebelum require_once dan sebelum keluaran HTML apa pun. Session dipakai untuk menyimpan pesan kesalahan, pesan sukses, dan nilai input lama.
- Pemeriksaan metode POST: Pemrosesan formulir hanya jalan kalau $_SERVER["REQUEST_METHOD"] === "POST". Jadi kalau halaman dibuka biasa (GET), kode pemrosesan dilewati. Array $errors disiapkan untuk menampung pesan kesalahan validasi.
- Pengambilan dan normalisasi data: Setiap nilai teks diambil dari $_POST dengan is_string() + trim() (kalau bukan teks jadi string kosong). Jadi spasi di awal/akhir dibuang dulu sebelum divalidasi.
- Validasi sisi peladen: Tujuh aturan validasi di PHP:

Nama: 3 sampai 50 karakter
Email: filter_var() dengan FILTER_VALIDATE_EMAIL
Semester: bilangan bulat 1 sampai 14 (FILTER_VALIDATE_INT)
Tanggal: format YYYY-MM-DD dicek dengan preg_match() lalu checkdate()
Jenis pesan: hanya pertanyaan atau saran
Program studi: hanya SI atau TI
Pesan: wajib diisi, maksimal 300 karakter.

- Pengolahan checkbox: Nilai minat[] diterima sebagai array, dicek dengan is_array(), di-loop dengan foreach, dan hanya nilai HTML atau CSS yang diterima (in_array() mode strict). Minimal satu topik harus dipilih. Pilihan valid digabung jadi satu teks pakai implode(", ", ...), misalnya HTML, CSS.
- Kueri INSERT: Kueri memakai 8 placeholder ? untuk 8 kolom (nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan). Kolom id tidak ikut karena diisi otomatis oleh AUTO_INCREMENT.
- Flash message: Pesan sukses disimpan di $_SESSION["status_validasi"], pesan gagal di $_SESSION["form_errors"]. Setelah redirect, pesan diambil lalu langsung di-unset() supaya hanya tampil sekali.
- Old input value: Input pengguna disimpan di $_SESSION["old_input"] saat validasi atau penyimpanan gagal, lalu dipakai untuk mengisi ulang formulir (teks, radio, checkbox, select, dan textarea).
- Verifikasi lewat READ: Data yang baru disimpan langsung muncul di bagian "Data Kontak dari Basis Data" (fitur READ dari P11).
- CSS tambahan: Kelas .form-feedback-success (hijau) dan .form-feedback-error (merah) untuk tampilan pesan hasil validasi.


## Pengujian dan pengembangan.
- Baseline P11 di folder P12
Langkah: buka pertemuan-12/ di browser, cek profil, navigasi, formulir Kontak, dan data kontak dari tabel tbl_kontak_nim.
- Layanan dan akses aplikasi
Langkah: Laragon → Start All, pastikan Apache dan MySQL hijau, buka alamat aplikasi P12.
- Database dan tabel
Langkah: phpMyAdmin → db_pwd_nim → tbl_kontak_nim → tab Structure (cek 9 atribut, primary key, AUTO_INCREMENT) dan tab Browse (cek data).
- session_start()
Langkah: periksa bagian awal index.php, pastikan ada sebelum require_once dan sebelum HTML.
- Metode POST
Langkah: buka halaman biasa (GET) lalu kirim formulir (POST).
Hasil yang diharapkan: GET menampilkan halaman tanpa memproses form; POST diproses.
- Validasi sisi peladen dan old input
Persiapan: untuk menembus validasi JavaScript, ubah sementara data-validation="contact" menjadi data-validation="nonaktif" pada formulir di index.php. Setelah selesai, kembalikan ke contact.
- Checkbox minat
Langkah: kirim dengan 1 topik, 2 topik, lalu 0 topik.
Hasil yang diharapkan: 1 topik → HTML; 2 topik → HTML, CSS; 0 topik → pesan kesalahan.
- Penyimpanan data (INSERT)
Langkah: isi formulir dengan data valid, kirim, lalu cek tabel tbl_kontak_nim di phpMyAdmin.
Hasil yang diharapkan: muncul pesan "Data berhasil disimpan ke database." dan ada tepat satu record baru dengan nilai kolom sesuai input.
- PRG dan flash message
Langkah: kirim data valid, lihat browser kembali ke bagian Kontak, lalu tekan refresh (F5).
Hasil yang diharapkan: pesan sukses tampil sekali, refresh tidak mengirim ulang POST dan tidak menambah data dobel.
- Penanganan kegagalan INSERT
Cara: kegagalan mysqli_stmt_execute() tidak aku paksakan (struktur tabel dan data tidak diubah/dihapus). Aku hanya memeriksa kodenya: ada cabang else yang menyimpan "Data gagal disimpan ke database." dan old input ke session.
Status: hasil pemeriksaan kode, bukan pengujian kegagalan yang berhasil dilakukan.
- PRG dan flash message
Langkah: kirim data valid, lihat browser kembali ke bagian Kontak, lalu tekan refresh (F5).
Hasil yang diharapkan: pesan sukses tampil sekali, refresh tidak mengirim ulang POST dan tidak menambah data dobel.
- Hal yang Aku Pelajari
Data dari formulir tidak boleh langsung dimasukkan ke SQL. Pakai placeholder ? dan bind_param.
Validasi di JavaScript saja tidak cukup, karena bisa dilewati. PHP harus tetap memvalidasi.
Tanpa PRG, refresh setelah submit bisa menyimpan data dobel. Dengan redirect, masalah itu hilang.
Flash message itu "pesan sekali tampil" yang disimpan di session lalu dihapus.
Urutan dan jumlah tipe di bind_param ("ssisssss") harus cocok dengan placeholder dan variabelnya.

## Riwayat pengembangan 

[ ] menyalin artefak pertemuan-11 ke pertemuan-12 sebagai baseline: menyalin seluruh berkas P11 ke P12 dan memeriksa bahwa aplikasi masih berjalan.
[ ] menyiapkan direktori dan lingkungan pengembangan pertemuan-12: memastikan Laragon, Apache, MySQL, dan alamat aplikasi P12 berfungsi.
[ ] memeriksa kesiapan basis data dan tabel kontak P12: memeriksa db_pwd_nim dan tbl_kontak_nim di phpMyAdmin.
[ ] mengaktifkan session pada halaman utama P12: menambahkan session_start() di awal index.php.
[ ] menambahkan pemeriksaan metode POST pada P12: pemrosesan hanya saat request POST, menyiapkan $errors.
[ ] mengambil dan menormalisasi data formulir P12: pengambilan $_POST dengan is_string() dan trim().
[ ] menerapkan validasi sisi peladen pada formulir P12: validasi nama, email, semester, tanggal, jenis pesan, prodi, dan pesan.
[ ] mengolah dan memvalidasi pilihan checkbox P12: validasi minat[] dan implode().
[ ] menguji validasi dan normalisasi data formulir P12: pengujian valid dan tidak valid, atribut data-validation dikembalikan.
[ ] menentukan kueri INSERT data kontak P12: kueri dengan 8 placeholder.
[ ] mengikat parameter kueri INSERT menggunakan MySQLi: mysqli_stmt_bind_param() dengan "ssisssss".
[ ] menjalankan kueri INSERT menggunakan MySQLi: mysqli_stmt_execute() dengan cabang berhasil dan gagal.
menjalankan kueri INSERT menggunakan MySQLi: mysqli_stmt_execute() dengan cabang berhasil dan gagal.
[ ] menguji penyimpanan data dan penanganan INSERT P12: uji data valid dan verifikasi di phpMyAdmin.
[ ] Menerapkan PRG flash message dan old input P12: redirect, flash message, old input, dan pengamanan htmlspecialchars().