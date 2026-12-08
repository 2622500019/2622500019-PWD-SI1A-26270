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
