# PWD – Pertemuan 14 (UPDATE II) 
 
## Identitas Pengembangan 
 
 - Mata kuliah: Pemrograman Web Dasar 
 - Pertemuan: 14 
 - Topik: CRUD 
 – UPDATE II: Validasi dan Penyimpanan Perubahan Data 
 - Direktori pengembangan: `pertemuan-14/` 
 - Baseline: Kode final P13 
 
## Ruang Lingkup P14 
 
Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan 
perubahan data melalui operasi UPDATE pada tabel `tbl_kontak_2622500019`. 
 
Ruang lingkup pengembangan meliputi: 
 
1. Pemrosesan formulir edit menggunakan metode POST. 
2. Validasi primary key dan data masukan di sisi peladen. 
3. Normalisasi masukan sebelum penyimpanan. 
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement. 
5. Penerapan PRG dan flash message berbasis session. 
6. Pemertahanan nilai masukan ketika validasi atau UPDATE tidak berhasil. 
7. Pengujian UPDATE dan verifikasi hasil melalui READ. 
8. Dokumentasi dan pengelolaan perkembangan kode menggunakan Git/GitHub. 
 
Operasi CREATE dan READ dari P13 tetap dipertahankan. Operasi DELETE tidak termasuk dalam pembahasan 
P14. 
 
## Catatan Tahapan Pengembangan 
 
**Tahap A – Pendahuluan** 
 - Posisi P14: Melanjutkan proses UPDATE dari pemilihan data dan formulir edit pada P13. 
 - Fokus pengembangan: Validasi dan penyimpanan perubahan data. 
 - Status: Ruang lingkup pengembangan telah dipahami. 
 - Perubahan kode: Belum dilakukan pada tahap ini. 

 ## B.1 Pemeriksaan Artefak P13 
 
 - Direktori sumber: `pertemuan-13/` 
 - Status aplikasi: [Dapat dijalankan] 
 - Tampilan profil dan navigasi: [Berfungsi] 
 - Fitur READ: [Data berhasil ditampilkan] 
 - Formulir edit: [Data record berhasil ditampilkan] 
 - Fitur CREATE: [Berhasil] 
 
**Catatan hasil pemeriksaan:** 
 
[data yang dikerjakan sesuai contoh dan tidak ada yang salah .] 
 
**Status pemeriksaan:** [Berhasil] 
 
**Catatan kendala:** 
[ "Tidak ada".] 

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan 
 
**Lokasi direktori proyek:** 
 
`C:\laragon\www\2622500019-PWD-DEWANGGA ANUGRAHA-26270\2622500019-PWD-SI1A-26270\pertemuan-14` 
 
**Hasil pemeriksaan struktur direktori:** 
 - `index.php`: [Tersedia] 
 - `fungsi.php`: [Tersedia] 
 - `koneksi.php`: [Tersedia] 
 - `script.js`: [Tersedia] 
 - `style.css`: [Tersedia/] 
 - `README.md`: [Tersedia] 
 - `database p13.sql`: [Tersedia] 
 - `foto-profil.jpg`: [Tersedia] 
 
**Hasil pemeriksaan layanan:** 
 - Apache: [Berjalan] 
 - MySQL: [Berjalan] 
 
**Alamat aplikasi P14:** 
`http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-14/` 
 
**Hasil pengujian aplikasi:** 
 - Halaman utama: [Dapat diakses] 
 - Tampilan profil dan navigasi: [Sesuai] 
 - Penyajian data kontak: [Data berhasil ditampilkan] 
 
**Catatan hasil pemeriksaan:** 
[Telah sesuai.] 
 
**Status pemeriksaan:** [Berhasil] 

**Catatan kendala:** 
["Tidak ada".] 

## B.3 Pemeriksaan Basis Data dan Tabel Kontak 
 - Nama basis data: `db_pwd_2622500019` 
 - Nama tabel: `tbl_kontak_2622500019` 
 - Atribut primary key: `id` 
 - Tipe data `id`: `INT` 
 - `AUTO_INCREMENT`: [Ya] 
 - Jumlah record saat pemeriksaan: [4] 
 - Record yang tersedia untuk pengujian: [1,2,3,4] 
 
**Hasil pemeriksaan:** 
 - Basis data tersedia: [Ya] 
 - Tabel kontak tersedia: [Ya] 
 - Struktur atribut sesuai: [Ya] 
 - Primary key dan `AUTO_INCREMENT` sesuai: [Ya]
  - Record kontak tersedia : [Ya] 
 
**Catatan hasil pemeriksaan:** 
 
[Record tampil dan berjumlah 4.] 
 
**Status pemeriksaan:** [Berhasil] 
 
**Catatan kendala:** 
["Tidak ada".] 

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data 
 
Materi yang telah dipelajari: 
 
1. Alur UPDATE tahap kedua. 
2. Pengiriman data formulir edit menggunakan POST. 
3. Pemeriksaan metode permintaan dan aksi formulir. 
4. Validasi primary key sebelum UPDATE. 
5. Normalisasi dan validasi data masukan. 
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement. 
7. Pola Post-Redirect-Get (PRG) dan flash message. 
8. Pemertahanan nilai masukan menggunakan session. 
9. Verifikasi perubahan melalui operasi READ. 
 
**Hasil pemahaman:** 
[Semua update telat sesuai.] 
 
**Status pembelajaran:** [Selesai] 
 
**Perubahan kode:** Belum ada.
Pembahasan bagian C berfokus pada pemahaman konsep dan alur pengembangan P14. 

## D.1 Pemeriksaan Struktur Formulir Edit 
 - Berkas yang diperiksa: `index.php` 
 - Elemen formulir: `#contactForm` 
 - Metode formulir: `POST` 
 - Tujuan pengiriman: `index.php` 
 - Pencegahan pengiriman pada mode edit: [Ditemukan] 
 - Data lama pada formulir edit: [Ditampilkan] 
 - Tombol formulir tambah: [Tersedia] 
 
**Hasil pemeriksaan aktual:** 
 
[Sesuai dengan contohnya.] 
 
**Status pemeriksaan:** [Selesai] 

## D.2 Mengaktifkan Pengiriman Formulir Edit 
 - Berkas: `index.php` 
 - Lokasi perubahan: Elemen pembuka `#contactForm` 
 - Metode pengiriman: `POST` 
 - Atribut `onsubmit="return false;"`: [Sudah dihapus] 
 
**Hasil pemeriksaan aktual:** 
 
[berkas telah dirubah] 
 
**Status:** [Selesai] 
 
**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key akan ditambahkan 
pada tahap berikutnya. 

## D.3 Menambahkan Aksi Formulir dan Primary Key 

 - Berkas: `index.php` 
 - Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form-feedback`. 
 - Input tersembunyi `aksi`: [Sudah ditambahkan] 
 - Input tersembunyi `id` pada mode edit: [Sudah ditambahkan] 
 
**Hasil pemeriksaan formulir edit:** 
 - Nilai `aksi`: [update] 
 - Nilai `id`: [1] 
 
**Hasil pemeriksaan formulir tambah:** 
 - Nilai `aksi`: [tambah] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## D.4 Pemisahan Tombol Formulir Tambah dan Edit 
 
**Hasil pemeriksaan formulir tambah:** 
 - Tombol Kirim: [Ditampilkan] 
 - Tombol Batal: [Ditampilkan] 
 
**Hasil pemeriksaan formulir edit:** 
 
 - Tombol Simpan Perubahan: [Ditampilkan] 
 - Tautan Batal: [Ditampilkan] 
 - Tujuan tautan Batal: [Sesuai] 
 
**Hasil pemeriksaan record tidak ditemukan:** 
 - Tombol pengiriman formulir: [Tidak ditampilkan] 
 
**Catatan hasil pengujian:** 
 
[Hasil nya sama seperti contoh kalau mode edit dan tambah.] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## E.1 Pemeriksaan Metode Permintaan 
 - Berkas: `index.php` 
 - Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"` 
 - Kondisi pemeriksaan: [Tetap tersedia]
 - Posisi pemeriksaan: Sebelum pemrosesan data formulir. 
 
**Hasil pemeriksaan aktual:** 
 
[sesuai] 
 
**Status:** [Selesai] 

## E.2 Pemeriksaan Aksi Formulir

 - Berkas: `index.php` 
 - Variabel aksi: `$aksiForm` 
 - Nilai yang diizinkan: `tambah` dan `update` 
 - Pemeriksaan menggunakan: `in_array()` 
 - Penanganan aksi tidak valid: Session, redirect, dan `exit`. 
 
**Hasil pemeriksaan aktual:** 
 
[Sesuai dengan contoh.] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## E.3 Validasi Primary Key 
 
 - Berkas: `index.php` 
 - Variabel masukan: `$idInput` 
 - Variabel hasil validasi: `$idUpdate` 
 - Sumber nilai: `$_POST["id"]` 
 - Fungsi validasi: `FILTER_VALIDATE_INT` 
 - Batas minimum: `1` 
 - Penanganan primary key tidak valid: Session, redirect, dan `exit`. 
 
**Hasil pemeriksaan aktual:** 
 
[Sudah sesuai.] 
 
**Status:** [Selesai] 

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid 
 
**Hasil pemeriksaan kode:** 
 - Aksi formulir tidak valid: [Ditangani] 
 - Primary key tidak valid: [Ditangani] 
 - Pesan kesalahan disimpan melalui session: [Ya] 
 - Redirect dilakukan: [Ya] 
 - Pemrosesan dihentikan menggunakan `exit`: [Ya] 
 - Urutan pemeriksaan: [Sesuai] 
 
**Catatan hasil pemeriksaan:** 
 
[// P14 : Memastikan aksi formulir sesuai dengan operasi yang diizinkan.
if (!in_array($aksiForm, ["tambah", "update"], true)) {
  $_SESSION["from_errors"] = [ "Aksi formulir tidak valid. Tidak ada perubahan yang dilakukan."];
  $_SESSION["blokir_form"] = true;
  header("Location: index.php#contact");
  exit;
}

// P14 : Memvalidasi primary key sebelum proses UPDATE.
if ($aksiForm === "update") {
  $idInput = is_string($_POST["id"] ?? null) ? trim($_POST["id"]) : "";
  $idValid = filter_var($idInput, FILTER_VALIDATE_INT, ["options" => ["min_range" => 1]]);

  if ($idUpdate === false) {
    $_SESSION["from_errors"] = ["ID Data tidak valid. Tidak ada perubahan yang dilakukan."];
    $_SESSION["old_input"] = [];
    $_SESSION["blokir_form"] = true;
    header("Location: index.php#contact");
    exit;
  }
}.] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## F.1 Pengambilan Data Masukan Formulir 

 - Berkas: `index.php` 
 - Sumber data: `$_POST` 
 - Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan. 
 - Data checkbox: `minat` 
 - Pemeriksaan tipe data: `is_string()` dan `is_array()` 
 - Pembatasan pilihan checkbox: `HTML` dan `CSS` 
 - Penghapusan pilihan ganda: `array_unique()` 
 
**Hasil pemeriksaan aktual:** 
 
[// Mengambil data teks dari formulir tambah maupun edit.
$nama = is_string($_POST["nama"] ?? null) ? trim($_POST["nama"]) : ""; 
$email = is_string($_POST["email"] ?? null) ? trim($_POST["email"]) : ""; 
$semesterForm = is_string($_POST["semester"] ?? null) ? trim($_POST["semester"]) : ""; 
$tanggal = is_string($_POST["tanggal"] ?? null) ? trim($_POST["tanggal"]) : ""; 
$jenisPesan = is_string($_POST["jenis_pesan"] ?? null) ? trim($_POST["jenis_pesan"]) : ""; 
$prodi = is_string($_POST["prodi"] ?? null) ? trim($_POST["prodi"]) : ""; 
$pesan = is_string($_POST["pesan"] ?? null) ? trim($_POST["pesan"]) : ""; 

  // Mengambil data checkbox. 
$minatInput = $_POST["minat"] ?? []; 
$minatValid = []; 
if (is_array($minatInput)) { 
  foreach ($minatInput as $pilihan) { 
    if (is_string($pilihan) && in_array($pilihan, ["HTML", "CSS"], true)) { 
      $minatValid[] = $pilihan; 
    } 
  } 
} .] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## F.2 Normalisasi Data Masukan 
 - Normalisasi teks: `trim()` 
 - Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS` 
 - Penghapusan duplikasi: `array_unique()` 
 - Penyusunan ulang indeks: `array_values()` 
 
**Hasil pemeriksaan aktual:** 
[$minatValid = array_values(array_unique($minatValid)); .] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## F.3 Validasi Data Masukan 
 
Validasi sisi peladen telah disesuaikan untuk memeriksa nama, email, semester, tanggal, jenis 
pesan, minat, program studi, dan pesan. 
 
**Hasil pemeriksaan aktual:** 

 - Nama: [Sesuai] 
 - Email: [Sesuai] 
 - Semester: [Sesuai] 
 - Tanggal: [Sesuai] 
 - Jenis pesan: [Sesuai] 
 - Minat: [Sesuai] 
 - Program studi: [Sesuai] 
 - Pesan: [Sesuai] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## F.4 Penyusunan Nilai Masukan 

 - Nama larik: `$oldInput` 
 - Jumlah elemen: 8 
 - Data yang disimpan: nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan. 
 
**Hasil pemeriksaan aktual:** 
 
[ $oldInput = [
    "nama"        => $nama,
    "email"       => $email,
    "semester"    => $semesterForm,
    "tanggal"     => $tanggal,
    "jenis_pesan" => $jenisPesan,
    "minat"       => $minatValid, // larik
    "prodi"       => $prodi,
    "pesan"       => $pesan,
  ];] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 

# F.5 Penanganan Kesalahan Validasi 

- Pemeriksaan kesalahan: `count($errors) > 0` 
- Session pesan kesalahan: `$_SESSION["form_errors"]` 
- Session nilai masukan: `$_SESSION["old_input"]` 
- Penghapusan pesan keberhasilan sebelumnya: `unset($_SESSION["status_validasi"])` 
- Proses penyimpanan hanya dilanjutkan jika tidak terdapat kesalahan. 

**Hasil pemeriksaan aktual:** 
[if (count($errors) > 0) { 
// Menyimpan pesan kesalahan dan input lama ke session. 
$_SESSION["form_errors"] = $errors; 
$_SESSION["old_input"] = $oldInput; 
unset($_SESSION["status_validasi"]); 
} ] 

**Status:** [Selesai] 
**Catatan kendala:** 
["Tidak ada".] 

## G.1 Pemeriksaan Keberadaan Record 

 - Berkas: `index.php`
 - Variabel kueri: `$sqlCek` 
 - Tabel: `tbl_kontak_nim` 
 - Kondisi pencarian: `WHERE id = ?` 
 - Variabel statement: `$stmtCek` 
 - Variabel hasil pemeriksaan: `$recordAda` 
 - Parameter: `$idUpdate` 
 - Tipe parameter: `i` 
 
**Hasil pemeriksaan aktual:** 
 
[} elseif ($aksiForm === "update") {
  // Memastikan primary key valid benar-benar menunjuk record yang ada. 
$sqlCek = "SELECT id FROM tbl_kontak_nim WHERE id = ?"; 
$stmtCek = mysqli_prepare($koneksi, $sqlCek); 
$recordAda = false; 
 
if ($stmtCek) { 
  mysqli_stmt_bind_param($stmtCek, "i", $idUpdate); 
 
  if (mysqli_stmt_execute($stmtCek)) { 
    $hasilCek = mysqli_stmt_get_result($stmtCek); 
    $recordAda = $hasilCek && mysqli_num_rows($hasilCek) === 1; 
 
    if ($hasilCek) mysqli_free_result($hasilCek); 
  } 
 
  mysqli_stmt_close($stmtCek); 
} .] 
 
**Status:** [Selesai] 
 
**Catatan kendala:** 
["Tidak ada".] 