# pertemuan-13

# B.1 Pemeriksaan Artefak Baseline P12 
- Direktori sumber: `pertemuan-12/` - Status aplikasi: Dapat dijalankan - Tampilan profil dan navigasi: Berfungsi - Formulir Kontak: Dapat ditampilkan - Fitur READ: Data kontak berhasil ditampilkan - Fitur CREATE: Data kontak baru berhasil disimpan 
 
- Catatan hasil pemeriksaan: 
Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_2622500019` berhasil 
ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru. 
 
- Status pemeriksaan: Berhasil 
Catatan kendala: Tidak ada

# B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan 

**Lokasi direktori proyek:** 
`C:\laragon\www\2622500019-PWD-DEWANGGA ANUGRAHA-26270\2622500019-PWD-SI1A-26270\pertemuan-13` 
 
**Hasil pemeriksaan struktur direktori:** 
 - `index.php`: [Sesuai] 
 - `fungsi.php`: [Tersedia] 
 - `koneksi.php`: [Tersedia] 
 - `script.js`: [Tersedia] 
 - `style.css`: [Tersedia] 
 - `README.md`: [Tersedia] 
 - `db_pwd_2622500019.sql`: [Tersedia] 
 - `foto-profil.jpg`: [Tersedia] 
 
**Hasil pemeriksaan layanan:** 
 - Apache: [Berjalan] - MySQL: [Berjalan] 
 
**Alamat aplikasi P13:** 
`http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-13/` 
 
**Hasil pengujian aplikasi:** 
 - Halaman utama: [Dapat diakses] 
 - Tampilan profil dan navigasi: [Sesuai] 
 - Formulir Kontak: [Dapat ditampilkan] 
 - Penyajian data kontak: [Data berhasil ditampilkan] 
 
**Catatan hasil pemeriksaan:** 
[aplikasi P13 dapat diakses melalui localhost dan data kontak dapat ditampilkan.]
 
**Status pemeriksaan:** [Berhasil] 
 
**Catatan kendala:** 
["Tidak ada".] 

## B.3 Pemeriksaan Basis Data dan Tabel Kontak 

- Nama basis data: db_pwd_2622500019 
- Nama tabel: tbl_kontak_2622500019 
- Atribut primary key: id 
- Tipe data id: INT 
- AUTO_INCREMENT: Ya 
- Jumlah record saat pemeriksaan: [3] 
- Record yang tersedia untuk pengujian: [3] 

Hasil pemeriksaan: 

- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya

Catatan: [Tidak ada] 

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key 
 
**Hasil pemeriksaan tautan Edit:** 
 
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil | 
|---|---|---|---| 
| 1| Dipilih | `id=1` | [Sesuai] | 
| 2 | Dipilih | `id=2` | [Sesuai] | 
 
**Contoh URL yang dihasilkan:** 
 - Record ID 1: `http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-13/index.php?id=1#contact` 
 - Record ID 2: `http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-13/index.php?id=2#contact` 
 
**Catatan hasil pengujian:** 
 
[Semua data yang di input dan diperiksa telah sesuai dengan data awal.] 
 
**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
["Tidak ada".] 

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET 
 
**Hasil pengujian:** 
 
| Parameter ID | Kondisi yang Diuji       | Hasil Aktual             | 
| ------------ | ------------------------ | ------------------------ | 
| `9`          | Bilangan bulat positif   | [Lolos validasi] | 
| `abc`        | Bukan bilangan bulat     | [Ditolak]       | 
| `0`          | Di bawah batas minimal 1 | [Ditolak]       | 
 
**Contoh URL yang diuji:** 
 - ID valid: `http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-13/index.php?id=1#contact` 
 - ID tidak valid: `http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-13/index.php?id=abc#contact` 
 - ID tidak valid: `http://localhost/2622500019-PWD-DEWANGGA%20ANUGRAHA-26270/2622500019-PWD-SI1A-26270/pertemuan-13/index.php?id=0#contact` 
 
**Catatan hasil pengujian:** 
[Hasil pengujian valid apabila menggunakan bilangan bulat positif maka selain itu hasil tidak valid.] 
 
**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
["Tidak ada".] 

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement 
 
### 1. Kueri SELECT 
 
Kueri yang digunakan untuk mengambil satu record berdasarkan primary key: id
 
```sql 
SELECT * FROM tbl_kontak_2622500019 WHERE id = ? 
``` 
 
### 2. Penggunaan MySQLi Prepared Statement 
 - `mysqli_prepare()`: menyiapkan statement SELECT. 
 - `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer). 
 - `mysqli_stmt_execute()`: menjalankan statement. 
 - `mysqli_stmt_get_result()`: mengambil hasil kueri. 
 - `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif. 
 - `mysqli_free_result()`: melepaskan hasil kueri. - `mysqli_stmt_close()`: menutup statement. 
 
### 3. Penanganan Kondisi 
 
| Kondisi                   | Pesan aplikasi                           | 
| ------------------------- | ---------------------------------------- | 
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan.  | 
| Eksekusi kueri gagal      | Kueri pengambilan data gagal dijalankan. | 
| Hasil kueri gagal dibaca  | Hasil pengambilan data gagal dibaca.     | 
| Record tidak ditemukan    | Data dengan ID tersebut tidak ditemukan. | 
| Record ditemukan          | Data berhasil ditemukan.                 | 
 
### 4. Hasil Pengujian 
 
| ID yang Diuji | Kondisi Record        | Pesan Aktual                 | Hasil                 | 
| ------------- | --------------------- | ---------------------------- | --------------------- | 
| 9             | Record tersedia       | [Data tidak ditemukan] | [Sesuai] | 
| 122           | Record tidak tersedia | [Data berhasil ditemukan] | [Sesuai] | 
 
### 5. Catatan Hasil Pengujian 
[ aplikasi berhasil mengambil record berdasarkan ID dan menampilkan pesan yang sesuai ketika record tidak ditemukan.] 
 
**Status pengujian:** [Berhasil]
**Catatan kendala:** 
["Tidak ada".] 

## G.1 Penentuan Sumber Nilai Formulir 
 
**Variabel yang digunakan:** 
 
| Variabel           | Fungsi                                                     | 
| ------------------ | ---------------------------------------------------------- | 
| `$modeEdit`        | Menentukan apakah URL memuat parameter `id`                | 
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT | 
| `$nilaiForm`       | Menentukan sumber nilai awal formulir                      | 
| `$oldInput`        | Mempertahankan masukan sebelumnya pada formulir tambah     | 
 
**Hasil pemeriksaan kode:** 
 - Kode pengambilan `$oldInput` dari session: [Tetap tersedia] 
 - Deklarasi `$modeEdit`: [Sesuai] 
 - Deklarasi `$recordDitemukan`: [Sesuai] 
 - Penentuan `$nilaiForm`: [Sesuai] 

**Catatan hasil pemeriksaan:** 

[$nilaiForm menggunakan $dataEdit apabila record ditemukan, sedangkan pada kondisi lainnya 
menggunakan $oldInput .] 
 
**Status pemeriksaan:** [Sesuai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## G. 2 Pengolahan Data Minat untuk Checkbox 
 
**Kode pengolahan:** 
 
```php 
$minatForm = $recordDitemukan 
    ? array_map("trim", explode(",", $dataEdit["minat"])) 
    : ($oldInput["minat"] ?? []); 
``` 
 
**Hasil pemeriksaan kode:** 
 - Sumber data mode edit: `$dataEdit["minat"]` 
 - Pemisah data: koma (`,`) 
 - Fungsi pemisah teks: `explode()` 
 - Fungsi penghapus spasi: `array_map("trim", ...)` 
 - Sumber data mode tambah: `$oldInput["minat"]` 
 
**Contoh perubahan data:** 
 
Data teks: `HTML, CSS` 
Hasil larik: `["HTML", "CSS"]` 
 
**Catatan hasil pemeriksaan:** 
[Tidak ada perubahan yang spesifik hanya merubah kolom pada teks.] 
 
**Status pemeriksaan:** [Sesuai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## G.3 Penerapan Nilai Awal pada Input dan Textarea 
 
**Elemen formulir yang diperbarui:** 
 
| Elemen   | Sumber nilai             | Pengamanan keluaran | 
| -------- | ------------------------ | ------------------- | 
| Nama     | `$nilaiForm["nama"]`     | `bersihkan()`       | 
| Email    | `$nilaiForm["email"]`    | `bersihkan()`       | 
| Semester | `$nilaiForm["semester"]` | `bersihkan()`       | 
| Tanggal  | `$ nilaiForm["tanggal"]`  | `bersihkan()`       | 
| Pesan    | `$nilaiForm["pesan"]`    | `bersihkan()`       | 
 
**Hasil pemeriksaan kode:** 
 - Input nama: [Sesuai] 
 - Input email: [Sesuai] 
 - Input semester: [Sesuai] 
 - Input tanggal: [Sesuai] 
 - Textarea pesan: [Sesuai/] 
 
**Catatan hasil pemeriksaan:** 
 
[Pada data nama , semester , email, tanggal , pesan telah di ubah menggunakan data nilai form.] 

**Status pemeriksaan:** [Sesuai] 
 
**Catatan kendala:** 
["Tidak ada".] 

## G.4 Pengujian Prefill Radio, Checkbox, dan Select 
 
**Data pilihan pada record yang diuji:** 
 - ID record: [1,2] 
 - Jenis pesan: [Pertanyaan] 
 - Minat: [CSS] 
 - Program studi: [Sistem Informasi] 
 
**Hasil pemeriksaan formulir edit:** 
 
| Elemen               | Data pada record        | Hasil tampilan        | 
| -------------------- | ----------------------- | --------------------- | 
| Radio jenis pesan    | [1]                     | [ Sesuai] | 
| Checkbox HTML        | [Dipilih]               | [Sesuai] | 
| Checkbox CSS         | [Tidak dipilih]         | [Sesuai] | 
| Select program studi | [1]                     | [Sesuai] | 
 
**Pemeriksaan formulir tambah:** 
 - Radio jenis pesan: [Sesuai] 
 - Checkbox minat: [Sesuai] 
 - Select program studi: [Sesuai] 
 
**Catatan hasil pengujian:** 
[Data yang dujikan sesuai dengan yang di harapkan.] 
 
**Status pengujian:** [Berhasil] 
 
**Catatan kendala:** 
["Tidak ada".] 

## G.5 Pengujian Mode Formulir Tambah dan Edit 

### 1. Mode Tambah - 
- Tombol Kirim: [Ditampilkan] 
- Tombol Batal: [Ditampilkan] 
- Validasi JavaScript: [Berfungsi] 
### 2. Mode Edit - 
- Data awal formulir: [Sesuai] 
- Tombol Kirim: [Tidak ditampilkan] 
- Tombol Batal: [Tidak ditampilkan] - 
- Keterangan penyimpanan perubahan P14: [Ditampilkan] - 
- Pengiriman formulir edit: [Dicegah] 

**Catatan hasil pengujian:** 
[Data hanya dalam mode edit tidak bisa dikirim] 

**Batas implementasi P13:** 
Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan 
pada P14. 

**Status pengujian:** [Berhasil] 
**Catatan kendala:** 
["Tidak ada".] 