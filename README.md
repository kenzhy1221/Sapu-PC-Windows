<p align="center"><img src="assets/logo.png" width="140" alt="Logo Sapu PC"></p>
<h1 align="center">Sapu PC Windows</h1>
<p align="center">Aplikasi pembersih dan perawatan PC Windows · Versi <b>Beta (Ujicoba) </b> · oleh <b>Jany Loji</b></p>

> Aplikasi ini masih Beta. Buat titik System Restore dan cadangkan data penting sebelum memakai fitur yang menghapus atau mengubah sesuatu.

![Ringkasan](docs/ringkasan.png)

*Semua tangkapan layar memakai data contoh dan diambil dari lingkungan pengembangan (project ini di testing di Linux mint), jadi tampilan di Windows anda bisa sediki berbeda dari yang aslinya yah.*

## Daftar isi
- [Kebutuhan](#kebutuhan)
- [Cara install](#cara-install)
- [Cara menggunakan](#cara-menggunakan)
- [Uninstall](#uninstall)
- [Masalah umum](#masalah-umum)
- [Build dari kode sumber](#build-dari-kode-sumber)

## Kebutuhan
- Windows 10 atau 11 (64-bit)
- `winget` untuk halaman Pembaruan
- Hak administrator untuk sebagian fitur

Bahasa program yang saya gunakan dalam aplikasi ini menggunakan bahasa python, Python **tidak perlu** dipasang jika memakai installer.

## Cara install
1. Buka [halaman Releases](https://github.com/polibedahkwaingga-bot/SapuPC/releases).
2. Unduh **SapuPC-Setup.exe**.
3. Jalankan file tersebut. Installer belum bertanda tangan digital, sehingga Windows SmartScreen bisa memberi peringatan. Jika file diunduh dari halaman resmi di atas, klik **More info > Run anyway**.
4. Pilih pemasangan untuk semua pengguna atau hanya Anda, jika ditanya.
5. Klik **Lanjut**, lalu pilih folder pemasangan.
6. Centang **Buat ikon di Desktop** bila perlu, lalu klik **Pasang**.
7. Jalankan **Sapu PC** dari Desktop atau Start Menu.

Untuk memperbarui, tutup Sapu PC lalu jalankan installer versi baru.

## Cara menggunakan
Pilih menu di sidebar kiri. Untuk fitur yang memerlukan administrator, klik kanan ikon Sapu PC lalu pilih **Run as administrator**.

### Ringkasan
Menampilkan total, terpakai, dan sisa penyimpanan drive sistem. Klik **Periksa sampah** untuk langsung menganalisis.

### Pembersih
![Pembersih](docs/pembersih.png)

1. Tutup Chrome, Edge, dan Firefox.
2. Centang yang ingin dibersihkan.
3. Klik **Analisis** untuk melihat ukurannya.
4. Klik **Bersihkan**, lalu konfirmasi. Penghapusan file bersifat **permanen**.

**Clear Cache Browser** menghapus cache dari semua waktu. Riwayat, cookie, password, dan bookmark tidak dihapus. File sementara yang dibersihkan hanya yang lebih tua dari batas di Pengaturan (bawaan 24 jam). **Recycle Bin** tidak dicentang secara bawaan.

### Hapus Temp
![Hapus Temp](docs/hapus-temp.png)

1. Pilih lokasi: Temp pengguna, Temp Windows (admin), atau laporan crash.
2. Pilih umur file, lalu klik **Pindai**.
3. Pilih item (Ctrl/Shift untuk beberapa), lalu **Hapus terpilih**, atau klik **Hapus semua**.

Penghapusan bersifat permanen. File yang sedang dipakai akan dilewati. Selesaikan instalasi atau update lain lebih dulu.

### Startup
![Startup](docs/startup.png)

Pilih program, lalu klik **Aktifkan / Nonaktifkan**. Yang ditampilkan hanya entri registry `Run`. Entri `HKLM` memerlukan administrator.

### Uninstall
![Uninstall](docs/uninstall.png)

Pilih program, klik **Uninstall**, lalu ikuti petunjuk uninstaller program tersebut.

### Analisis Disk
![Analisis Disk](docs/analisis-disk.png)

Klik **Pilih folder** untuk melihat isi mana yang paling besar. Tidak ada file yang dihapus.

### File Duplikat
![File Duplikat](docs/file-duplikat.png)

Klik **Pilih folder** untuk mencari file dengan isi yang sama. Aplikasi hanya menampilkan daftarnya.

### Registry
![Registry](docs/registry.png)

Klik **Pindai**, pilih entri, lalu **Perbaiki terpilih**. Cadangan `.reg` disimpan di `%APPDATA%\SapuPC`. Klik dua kali file cadangan untuk memulihkannya.

### Pembaruan
![Pembaruan](docs/pembaruan.png)

Klik **Pindai**, pilih program, lalu **Update terpilih**. Ikuti proses di jendela perintah.

### Ekstensi
![Ekstensi](docs/ekstensi.png)

Menampilkan ekstensi Chrome dan Edge. Untuk menonaktifkan atau menghapus, ketik `chrome://extensions` atau `edge://extensions` di browser.

### System Restore
![System Restore](docs/system-restore.png)

Jalankan sebagai administrator. Gunakan **Pindai** untuk melihat titik pulih, **Buat titik pulih**, atau **Buka Restore**. System Protection harus aktif di Windows.

### Hapus Permanen
![Hapus Permanen](docs/hapus-permanen.png)

Pilih drive lalu klik **Mulai**. Hanya **ruang kosong** yang ditimpa, file yang masih ada tidak disentuh. Prosesnya bisa berjam-jam, dan pada SSD hasilnya tidak dijamin.

### Pengaturan
![Pengaturan](docs/pengaturan.png)

Atur mode gelap, Recycle Bin, dan umur minimum file sementara. Klik **Simpan**, lalu buka ulang aplikasi.

### Tentang
![Tentang](docs/tentang.png)

## Uninstall
Aktifkan kembali dulu program startup yang Anda nonaktifkan lewat Sapu PC. Setelah itu buka **Settings > Apps > Installed apps > Sapu PC > Uninstall**. Pengaturan dan cadangan registry tetap ada di `%APPDATA%\SapuPC`.

## Masalah umum
| Masalah | Solusi |
|---|---|
| Akses ditolak | Jalankan sebagai administrator |
| Sebagian file tidak terhapus | Tutup aplikasi yang memakainya, lalu ulangi |
| Halaman Pembaruan gagal | Pastikan `winget` tersedia (App Installer dari Microsoft Store) |
| Tampilan terlalu besar | Periksa skala di **Settings > System > Display** |

Menemukan bug? Buat laporan di tab **Issues** beserta tangkapan layarnya.

## Build dari kode sumber
```
pip install -r requirements.txt
python sapu_pc.py
```
Installer dibuat otomatis oleh GitHub Actions (`.github/workflows/build.yml`) setiap ada push ke `main`, lalu diterbitkan ke Releases.

## Catatan penggunaan
Aplikasi ini digunakan untuk kalangan sendiri dan tidak dikomersilkan. Silakan gunakan dengan bijak.

Instagram: [@kz.jany.loji](https://www.instagram.com/kz.jany.loji)
