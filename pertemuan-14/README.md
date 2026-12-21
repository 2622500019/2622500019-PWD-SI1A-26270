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

## G..1 Pemeriksaan Keberadaan Record 

 - Berkas: `index.php`
 - Variabel kueri: `$sqlCek` 
 - Tabel: `tbl_kontak_2622500019` 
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


## G.2 Penyusunan Kueri UPDATE

- Berkas: `index.php`
- Tabel: `tbl_kontak_2622500019`
- Kolom yang diperbarui: `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, dan `pesan`
- Kondisi: `WHERE id = ?`
- Primary key: `$idUpdate`

**Hasil pemeriksaan kode:**

Kueri UPDATE menggunakan delapan placeholder untuk nilai atribut dan satu placeholder untuk primary key. Kondisi `WHERE id = ?` membatasi perubahan pada satu record berdasarkan ID yang telah divalidasi.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## G.3 Persiapan Kueri UPDATE

- Fungsi: `mysqli_prepare()`
- Koneksi: `$koneksi`
- Kueri: `$sqlUpdate`
- Variabel statement: `$stmtUpdate`

**Hasil pemeriksaan kode:**

Kueri UPDATE disiapkan menggunakan `mysqli_prepare($koneksi, $sqlUpdate)`. Hasil persiapan diperiksa melalui kondisi `if ($stmtUpdate)` sebelum parameter diikat dan kueri dijalankan.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## G.4 Pengikatan Parameter UPDATE

- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`

**Hasil pemeriksaan kode:**

Delapan nilai atribut diikat sesuai urutan placeholder pada kueri, kemudian nilai primary key `$idUpdate` diikat sebagai parameter terakhir. String tipe `ssisssssi` terdiri dari sembilan karakter.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## G.5 Eksekusi Kueri UPDATE

- Fungsi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan keberhasilan: `$_SESSION["status_validasi"]`
- Pesan kegagalan: `$_SESSION["form_errors"]`
- Pemertahanan nilai masukan: `$_SESSION["old_input"]`
- Penutupan statement: `mysqli_stmt_close()`

**Hasil pemeriksaan kode:**

Eksekusi UPDATE diperiksa melalui nilai balik `mysqli_stmt_execute()`. Jika berhasil, aplikasi menyimpan pesan keberhasilan dan menghapus session kesalahan serta input lama. Jika gagal, aplikasi menyimpan pesan kesalahan dan nilai masukan sebelumnya. Statement ditutup setelah digunakan.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## G.6 Penanganan Hasil dan Kegagalan UPDATE

**Hasil pemeriksaan kode:**

- Record tidak ditemukan atau tidak dapat diperiksa: Ditangani.
- Kueri UPDATE gagal disiapkan: Ditangani.
- Eksekusi UPDATE gagal: Ditangani.
- Eksekusi UPDATE berhasil: Ditangani.
- Nilai masukan dipertahankan ketika gagal: Ya.
- Statement ditutup: Ya.
- Kode CREATE P13 tetap dipertahankan: Ya.

**Catatan hasil pemeriksaan:**

Cabang UPDATE memeriksa keberadaan record terlebih dahulu, menyiapkan kueri dengan prepared statement, mengikat sembilan parameter, menjalankan kueri, dan menangani hasil berhasil maupun gagal. Cabang CREATE tetap menggunakan perintah INSERT.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## H.1 Memahami Pola PRG

- Metode pengiriman formulir: POST.
- Metode setelah redirect: GET.
- Fungsi redirect: `header()`.
- Penghentian pemrosesan: `exit`.
- Penyimpanan pesan sementara: Session.

**Hasil pemeriksaan kode:**

Pemrosesan POST dilakukan sebelum HTML ditampilkan. Setelah pemrosesan selesai, aplikasi mengarahkan peramban menggunakan `header()` dan menghentikan proses menggunakan `exit`.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## H.2 Penentuan Tujuan Redirect

- Variabel pemeriksaan: `$updateGagal`.
- Kondisi: Aksi `update` dan terdapat pesan kesalahan pada session.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`.
- Tujuan ketika UPDATE berhasil: `index.php#contact`.
- Fungsi redirect: `header()`.
- Penghentian pemrosesan: `exit`.

**Hasil pemeriksaan kode:**

Tujuan redirect dibedakan berdasarkan hasil proses UPDATE. Ketika UPDATE gagal, ID yang sama disertakan agar pengguna kembali ke konteks edit. Ketika UPDATE berhasil, peramban diarahkan ke halaman utama bagian Kontak.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## H.3 Pemertahanan Konteks Edit

**Hasil pemeriksaan kode:**

- Kondisi kegagalan UPDATE: Sesuai.
- Primary key disertakan pada tujuan redirect ketika gagal: Ya.
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`.
- Tujuan redirect ketika berhasil: `index.php#contact`.

**Catatan hasil pemeriksaan:**

Parameter ID dipertahankan pada redirect ketika proses UPDATE gagal sehingga record yang sama dapat dimuat kembali untuk diperbaiki.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## H.4 Menampilkan Flash Message

**Hasil pemeriksaan kode:**

- Pesan kesalahan dibaca dari `$_SESSION["form_errors"]`.
- Pesan keberhasilan dibaca dari `$_SESSION["status_validasi"]`.
- Pesan ditampilkan menggunakan variabel `$errorForm` dan `$statusValidasi`.
- Keluaran pesan menggunakan fungsi `bersihkan()`.

**Catatan hasil pemeriksaan:**

Pesan kesalahan dan keberhasilan ditampilkan pada bagian Kontak setelah peramban menyelesaikan redirect.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## H.5 Pengelolaan Flash Message dan Session

**Hasil pemeriksaan kode:**

- Pengambilan `form_errors`: Sesuai.
- Pengambilan `status_validasi`: Sesuai.
- Pengambilan `old_input`: Sesuai.
- Pemeriksaan `hasOldInput`: Sesuai.
- Pengambilan `blokir_form`: Sesuai.
- Penghapusan session setelah diambil: Sesuai.

**Catatan hasil pemeriksaan:**

Nilai session diambil sebelum dihapus. Variabel lokal tetap tersedia untuk menampilkan pesan, mengisi kembali formulir, dan menentukan apakah formulir perlu diblokir.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## I.1 Penyimpanan Nilai Masukan ke Session

**Hasil pemeriksaan kode:**

- Validasi gagal: Tersedia.
- Record tidak ditemukan: Tersedia.
- Kueri UPDATE gagal disiapkan: Tersedia.
- Eksekusi UPDATE gagal: Tersedia.

**Catatan hasil pemeriksaan:**

Nilai formulir disimpan melalui `$_SESSION["old_input"]` pada kondisi kegagalan agar masukan terakhir dapat digunakan kembali setelah redirect.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## I.2 Pengambilan Nilai Masukan dari Session

**Hasil pemeriksaan kode:**

- Pengambilan `$oldInput`: Sesuai.
- Deklarasi `$hasOldInput`: Sesuai.
- Penghapusan `$_SESSION["old_input"]`: Sesuai.
- Urutan penempatan kode: Sesuai.

**Catatan hasil pemeriksaan:**

Aplikasi mengambil data input lama dan memeriksa keberadaannya sebelum menentukan sumber nilai formulir. Session kemudian dihapus agar nilai lama hanya digunakan pada satu kali pemuatan halaman setelah redirect.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## I.3 Penentuan Sumber Nilai Formulir

**Hasil pemeriksaan kode:**

- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat input lama: Sesuai.
- `$nilaiForm` menggunakan `$oldInput` ketika input lama tersedia: Sesuai.
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai.

**Catatan pemeriksaan:**

Data dari basis data digunakan sebagai nilai awal formulir edit. Jika proses sebelumnya gagal dan session `old_input` tersedia, nilai masukan terakhir diprioritaskan.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## I.4 Pengujian Pemertahanan Nilai Formulir

**Elemen formulir yang menggunakan sumber nilai:**

| Elemen formulir | Sumber nilai |
|---|---|
| Nama | `$nilaiForm["nama"]` |
| Email | `$nilaiForm["email"]` |
| Semester | `$nilaiForm["semester"]` |
| Tanggal | `$nilaiForm["tanggal"]` |
| Radio jenis pesan | `$nilaiForm["jenis_pesan"]` |
| Checkbox minat | `$minatForm` |
| Select program studi | `$nilaiForm["prodi"]` |
| Pesan | `$nilaiForm["pesan"]` |

**Catatan pemeriksaan kode:**

Seluruh elemen formulir telah menggunakan variabel sumber nilai yang disediakan. Pengujian melalui browser tetap perlu dilakukan untuk memastikan seluruh nilai benar-benar tampil kembali setelah validasi gagal.

**Status pemeriksaan kode:** Sesuai.  
**Status pengujian browser:** Belum dikonfirmasi.

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan

**Hasil pemeriksaan kode:**

- Primary key tidak valid: Ditangani melalui pesan kesalahan, pengosongan input lama, dan `blokir_form`.
- Record tidak ditemukan: Ditangani melalui pesan kesalahan dan redirect kembali ke konteks ID.
- Tombol Simpan Perubahan: Hanya ditampilkan ketika mode edit aktif dan record ditemukan.

**Catatan pemeriksaan:**

Kondisi primary key tidak valid dibedakan dari kondisi ID valid tetapi record tidak ditemukan. Pengujian kedua kondisi melalui browser perlu dilakukan dan dicatat berdasarkan hasil aktual.

**Status pemeriksaan kode:** Sesuai.  
**Status pengujian browser:** Belum dikonfirmasi.

## J.1 Memastikan Pemisahan Aksi Formulir

**Hasil pemeriksaan formulir tambah:**

- Nilai `aksi`: `tambah`.
- Primary key: Tidak dikirimkan.

**Hasil pemeriksaan formulir edit:**

- Nilai `aksi`: `update`.
- Primary key: Dikirimkan melalui input tersembunyi `id`.

**Hasil pemeriksaan record tidak ditemukan:**

- Aksi UPDATE: Tidak dikirimkan.
- Primary key UPDATE: Tidak dikirimkan.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## J.2 Memastikan Formulir Edit Hanya Diproses untuk Record yang Ditemukan

**Hasil pemeriksaan kode:**

- Mode edit ditentukan melalui parameter GET `id`.
- Record dicari menggunakan prepared statement.
- Formulir edit hanya ditampilkan apabila `$recordDitemukan` bernilai benar.
- Input tersembunyi `aksi=update` dan `id` hanya dibuat ketika record ditemukan.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.

## J.3 Menerapkan dan Menguji Kondisi Penampilan Formulir

**Hasil pemeriksaan kode:**

- Mode tambah: Formulir tambah ditampilkan selama tidak diblokir.
- Mode edit dengan record ditemukan: Formulir edit dan tombol Simpan Perubahan ditampilkan.
- Mode edit dengan record tidak ditemukan: Formulir edit tidak ditampilkan.
- Primary key tidak valid: Formulir diblokir melalui session `blokir_form`.
- Tautan Batal pada mode edit: Mengarah ke `index.php#contact`.

**Status pemeriksaan kode:** Sesuai berdasarkan pemeriksaan berkas PHP.  
**Status pengujian browser:** Belum dikonfirmasi.

## J.4 Memverifikasi Hasil UPDATE melalui READ

**Data record yang diuji:**

- ID record: [Isi berdasarkan pengujian aktual]
- Nama sebelum UPDATE: [Isi berdasarkan data awal]
- Nama setelah UPDATE: [Isi berdasarkan data terbaru]

**Hasil pengujian:**

- Proses UPDATE: [Isi berdasarkan pengujian aktual]
- Pesan keberhasilan: [Ditampilkan/Tidak ditampilkan]
- Data terbaru pada READ: [Ditampilkan/Tidak ditampilkan]
- Kesesuaian data hasil READ: [Sesuai/Tidak sesuai]

**Catatan hasil pengujian:**

Data kontak ditampilkan kembali melalui operasi READ menggunakan kueri SELECT. Setelah UPDATE berhasil, periksa record dengan ID yang sama dan bandingkan nilai sebelum serta sesudah perubahan.

**Status pengujian:** Belum dikonfirmasi.

## Catatan Akhir Pengembangan P14

Berdasarkan pemeriksaan kode, implementasi P14 mencakup penerimaan formulir POST, validasi primary key, normalisasi dan validasi data masukan, pemeriksaan keberadaan record, UPDATE menggunakan MySQLi Prepared Statement, PRG, flash message, serta pemertahanan nilai masukan ketika proses gagal.

Pengujian langsung melalui browser dan verifikasi isi basis data perlu dilakukan sebelum seluruh status pengujian dinyatakan berhasil. Ekspor basis data `db_pwd_2622500019.sql` juga harus dibuat dari basis data hasil praktikum yang sebenarnya.

### Perintah Git

Setelah setiap tahap diperiksa dan dokumentasinya diperbarui, simpan perubahan menggunakan Git:

```bash
git add .
git commit -m "menyelesaikan implementasi dan dokumentasi P14"
git push