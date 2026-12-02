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

