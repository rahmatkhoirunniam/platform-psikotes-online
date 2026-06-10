# Analisis Kebutuhan Sistem: Platform Psikotes Online

Dokumen ini berisi analisis peran pengguna (*user roles*), struktur menu, sub-menu, serta alur sistem untuk Platform Psikotes Online sesuai dengan kebutuhan dan batasan yang telah ditentukan.

---

## 1. Karakteristik & Batasan Umum Sistem
- **Desain & Estetika**: Responsif (dapat diakses di HP, tablet, dan laptop) dengan palet warna netral (minimalis, tidak mencolok/meriah, minim animasi) agar peserta tes dapat fokus sepenuhnya tanpa distraksi visual.
- **Model Bisnis**: Bersifat *pro bono* atau berbasis donasi khusus untuk tipe klien tertentu.
- **Keamanan Tes (Proctoring)**: Fitur keamanan ketat untuk peserta (kamera aktif, otomatis *fullscreen*, deteksi ganti tab/minimize).
- **Fleksibilitas Alat Tes**: Sistem bersifat *empty shell* (kosong di awal). Semua instrumen tes, jenis soal, skoring, dan pengelompokan dibuat secara dinamis dari sisi Master Admin.
- **Infrastruktur**: Penyediaan domain dan hosting didelegasikan sepenuhnya oleh *owner project* (mitra/pemilik).

---

## 2. Peran Pengguna (User Roles)

Sistem ini memiliki 3 level otorisasi utama:

```mermaid
graph TD
    A[Sistem Psikotes Online] --> B(Master Admin / Super Admin)
    A --> C(Klien / Mitra Instansi)
    A --> D(User / Peserta Tes)
    
    B -->|Kelola Klien, Alat Tes, Master Data| A
    C -->|Kelola Project, Peserta, Laporan| A
    D -->|Registrasi, Kerjakan Ujian| A
```

### A. Master Admin (Super Admin)
*   **Deskripsi**: Pengelola tertinggi sistem. Bertanggung jawab atas ketersediaan sistem, manajemen klien, pembuatan alat tes (kontruksi psikotes), serta konfigurasi global.
*   **Otoritas Utama**:
    *   Membuat akun klien baru dan mengatur masa aktif/kuota/donasi.
    *   Membuat, memperbarui, dan mengelola bank alat tes (kosongan di awal).
    *   Mengatur formula skoring untuk masing-masing alat tes secara dinamis.

### B. Klien (Client)
*   **Deskripsi**: Pihak ketiga (perusahaan, sekolah, universitas, psikolog mandiri) yang menggunakan platform untuk mengadakan asesmen psikotes.
*   **Otoritas Utama**:
    *   Membuat project psikotes (misal: "Rekrutmen Staff IT Juni 2026").
    *   Mengatur paket tes yang akan digunakan dalam project.
    *   Mengimpor data peserta (manual/Excel).
    *   Mengunduh laporan hasil tes (excel/PDF) dan melihat logs aktivitas proctoring peserta.

### C. User (Peserta Tes)
*   **Deskripsi**: Individu yang akan mengerjakan psikotes.
*   **Otoritas Utama**:
    *   Melakukan registrasi mandiri (membuat akun berupa email & password) serta mengisi biodata profil.
    *   Melakukan login dan bergabung ke project ujian menggunakan Kode Project yang diberikan oleh Klien.
    *   Mengerjakan rangkaian tes dalam lingkungan terkunci (kamera aktif, fullscreen, anti-kecurangan).

---

## 3. Matriks Akses Menu & Sub-Menu

| Nama Menu | Sub-Menu | Master Admin | Klien | Peserta | Keterangan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Dashboard** | Ringkasan Statistik & Ujian | ✓ | ✓ | ✓ | Tampilan berbeda (Peserta melihat daftar ujian & riwayat) |
| **Registrasi & Login** | Buat Akun Peserta, Form Biodata, Login | - | - | ✓ | Gerbang awal untuk peserta baru dan lama |
| **Manajemen Klien** | Daftar Klien, Tambah/Edit Klien | ✓ | - | - | Pengelolaan akun klien & donasi |
| **Manajemen Alat Tes** | Tambah Alat Tes, Kategori Soal, Parameter Skoring | ✓ | - | - | Konstruksi alat tes baru secara dinamis |
| **Manajemen Soal** | Bank Soal, Upload Excel/CSV, Input Manual | ✓ | - | - | Pengisian soal ke dalam Alat Tes |
| **Manajemen Paket** | Setup Paket Tes, Kombinasi Ujian | ✓ | - | - | Menggabungkan beberapa alat tes |
| **Manajemen Project** | Buat Project, Atur Jadwal, Atur Proctoring | - | ✓ | - | Klien membuat project asesmen sendiri |
| **Manajemen Peserta** | Daftar Peserta, Distribusi Kode Project, Unduh Hasil | - | ✓ | - | Memantau peserta dan menyebarkan kode ujian |
| **Ruang Ujian** | Verifikasi Kamera, Mulai Tes, Lembar Jawaban | - | - | ✓ | Halaman khusus peserta (Terkunci/Proctoring) |
| **Profil & Donasi** | Pengaturan Akun, Info Donasi | ✓ | ✓ | - | Informasi kontribusi & detail profil |

---

## 4. Struktur Menu & Sub-Menu Rinci (Per Role)

### A. Dashboard & Menu: Master Admin (Super Admin)

1.  **Dashboard**
    *   *Ringkasan*: Jumlah klien aktif, jumlah alat tes, statistik pengerjaan tes secara keseluruhan, status server.
2.  **Manajemen Klien**
    *   *Daftar Klien*: Tabel data klien (Nama Instansi, Email, Status Aktif, Jumlah Project).
    *   *Tambah Klien*: Form pembuatan username, password, limit kuota peserta, dan status donasi (klien tipe donatur/pro-bono).
    *   *Log Aktivitas Klien*: Catatan aktivitas penting klien.
3.  **Manajemen Alat Tes (Test Builder)**
    *   *Daftar Alat Tes*: Menampilkan daftar alat tes standar yang telah dikonstruksi (misal: Tes Kemampuan Kognitif, Tes Kepribadian/Skala Likert, dll).
    *   *Buat Alat Tes*: Form nama tes, deskripsi, petunjuk pengerjaan.
    *   *Parameter & Skoring*: Pengaturan bobot nilai, kategori hasil (misal: Rendah, Sedang, Tinggi), rumus konversi skor mentah ke norma alat tes.
4.  **Manajemen Soal**
    *   *Bank Soal*: Filter berdasarkan Alat Tes dan Sub-tes.
    *   *Tambah Soal Manual*: Form input soal teks, gambar, pilihan ganda, atau input esai dengan skor per jawaban.
    *   *Import Soal (CSV/Excel)*: Unggah massal dengan format template yang disediakan.
    *   *Pengaturan Detail Soal*: Konfigurasi detail tiap soal yang meliputi **tipe soal** (pilihan ganda, esai, skala psikologi), **jenis skoring** (bobot nilai per opsi jawaban), **pengelompokan soal** (kategori/sub-tes), serta **batas waktu pengerjaan** (bisa diatur per sub-tes atau per butir soal).
5.  **Manajemen Paket Tes**
    *   *Daftar Paket*: Menggabungkan beberapa alat tes (contoh: "Paket Staff Admin" berisi Tes Kognitif + Tes Kepribadian).
    *   *Buat Paket*: Menentukan urutan pengerjaan alat tes dalam paket tersebut.
6.  **Pengaturan Sistem (System Settings)**
    *   *Profil Admin*: Ubah password dan detail admin.
    *   *Konfigurasi Email*: Pengaturan SMTP untuk mengirim verifikasi atau link tes otomatis.

---

### B. Dashboard & Menu: Klien (Client)

1.  **Dashboard**
    *   *Ringkasan*: Jumlah project aktif, jumlah peserta terdaftar, grafik kehadiran/kelulusan pengerjaan tes, sisa kuota peserta.
2.  **Manajemen Project (Assessment Campaign)**
    *   *Daftar Project*: Riwayat project yang sedang berjalan atau sudah selesai.
    *   *Buat Project Baru*:
        *   Nama Project, Deskripsi, Tanggal/Waktu Akses.
        *   Pemilihan **Paket Tes** (memilih dari paket yang disediakan oleh Master Admin).
    *   *Setting Proctoring (Anti-Cheating)*:
        *   Toggle Kamera (Wajib Aktif / Tidak).
        *   Toggle Force Fullscreen (Wajib Fullscreen / Tidak).
        *   Toggle Batas Toleransi Keluar Tab (Jumlah maksimal pelanggaran sebelum tes otomatis terkunci).
3.  **Manajemen Peserta**
    *   *Daftar Peserta*: Pencarian dan pemantauan peserta yang terdaftar pada project.
    *   *Kode & Link Project*: Menyediakan Kode Project atau tautan pendaftaran project agar peserta dapat bergabung ke dalam project tersebut secara mandiri.
4.  **Laporan & Hasil (Reporting)**
    *   *Hasil Tes*: Menampilkan skor psikogram peserta yang telah selesai.
    *   *Unduh Data*: Ekspor data peserta dan hasil analisis psikotes ke dalam file Excel (.xlsx) yang dapat disaring (filter) berdasarkan Project, Waktu Ujian, Status Kelulusan, atau Status Kecurangan.
    *   *Proctoring Logs*: Melihat bukti foto tangkapan kamera/webcam peserta serta log pelanggaran (misalnya: "Meninggalkan tab sebanyak 3 kali").
5.  **Informasi Donasi / Pro Bono**
    *   *Log Kontribusi*: Halaman transparan untuk menampilkan nomor rekening/QRIS dan form konfirmasi donasi (unggah bukti transfer manual) untuk diverifikasi oleh Master Admin guna mendukung operasional web.

---

### C. Alur & Tampilan: User (Peserta Tes)

Tampilan peserta didesain sangat **bersih, minimalis (tanpa menu navigasi samping/atas yang mengganggu)**, serta responsif di HP/Tablet/Laptop.

```mermaid
flowchart TD
    Start([Mulai]) --> Land{"Akses Halaman Utama?"}
    
    Land -->|Belum punya akun| Reg["Halaman Registrasi <br><i>(Isi Email, Password, & Biodata)</i>"]
    Land -->|Sudah punya akun| Login["Halaman Login <br><i>(Email & Password)</i>"]
    
    Reg --> Login
    Login --> Dash["Dashboard Peserta"]
    
    Dash --> InputProj["Input Kode Project / Token <br><i>(Mendaftar ke Ujian)</i>"]
    InputProj --> ValidProj{"Kode Project Valid?"}
    
    ValidProj -- "Tidak" --> WarnProj["Tampilkan Error / Kode Tidak Ditemukan"]
    WarnProj --> Dash
    
    ValidProj -- "Ya" --> Step2["Tampilkan S&K & Persetujuan Ujian <br><i>(Sistem)</i>"]
    Step2 --> Dec1{"Setujui Izin Kamera & Fullscreen?<br><i>(Peserta)</i>"}
    
    Dec1 -- "Tidak" --> OptNo[Tampilkan Pesan 'Akses Ditolak'.<br>Kembali ke Dashboard.]
    OptNo --> Dash
    
    Dec1 -- "Ya" --> OptYes["Picu Request Kamera & Fullscreen <br><i>(Sistem/Kamera)</i>"]
    OptYes --> DecCam{"Kamera Aktif & Fullscreen Berhasil?<br><i>(Browser Verification)</i>"}
    
    DecCam -- "Tidak / Error" --> OptNo
    DecCam -- "Ya / Sukses" --> Step3["Tampilkan Petunjuk & Contoh Soal <br><i>(Sistem)</i>"]
    
    Step3 --> Step4["Klik 'Mulai Tes' <br><i>(Peserta)</i>"]
    Step4 --> Step5["*Masuk Mode Terkunci* <br><i>(Sistem)</i>"]
    
    Step5 --> LoopStart["Tampilkan Soal & Timer <br><i>(Sistem)</i>"]
    LoopStart --> LoopStep2["Pilih / Isi Jawaban <br><i>(Peserta)</i>"]
    LoopStep2 --> LoopStep3["Simpan Jawaban Otomatis <br><i>(Sistem)</i>"]
    
    %% Asynchronous Proctoring Check
    LoopStep3 --> Dec2{"Ganti Tab / Minimize Terdeteksi?<br><i>(Kamera & Sensor)</i>"}
    
    Dec2 -- "Ya" --> Violate["Ambil Foto & Catat Log Pelanggaran <br><i>(Sistem)</i>"]
    Violate --> DecLimit{"Jumlah Pelanggaran > Batas Toleransi?"}
    DecLimit -- "Ya" --> Finish["Simpan Hasil Akhir & Matikan Kamera <br><i>(Auto-Submit)</i>"]
    DecLimit -- "Tidak" --> WarnUser["Tampilkan Peringatan Pop-up <br><i>(Kembali ke Fullscreen)</i>"]
    WarnUser --> LoopStart
    
    Dec2 -- "Tidak" --> Dec3{"Waktu Habis / Klik Selesai?<br><i>(Sistem/Peserta)</i>"}
    Dec3 -- "Tidak" --> LoopStart
    Dec3 -- "Ya" --> Finish
    
    Finish --> ThankYou["Tampilkan Terima Kasih <br><i>(Ujian Selesai)</i>"]
    ThankYou --> EndSuccess(["Selesai <br><i>(Kembali ke Dashboard)</i>"])
    EndSuccess --> Dash
```

#### Komponen Halaman Peserta:
1.  **Halaman Registrasi Mandiri (Sign Up)**
    *   Form pendaftaran peserta: Email, Password, Nama Lengkap, No. HP, dan data profil/biodata wajib lainnya.
2.  **Halaman Login**
    *   Form masuk peserta menggunakan Email dan Password yang telah didaftarkan.
3.  **Halaman Dashboard Peserta**
    *   Menampilkan nama peserta dan status.
    *   Form input **Kode Project** untuk bergabung ke project ujian baru.
    *   Daftar Project Ujian Aktif yang bisa diikuti (menampilkan tombol "Mulai Persiapan").
    *   Daftar Riwayat Ujian yang telah diselesaikan.
4.  **Halaman Persiapan & Izin Perangkat (Pre-Test)**
    *   Pemeriksaan koneksi internet.
    *   Permintaan izin akses kamera depan (menampilkan preview kamera langsung agar peserta tahu posisinya pas).
    *   Penyajian Syarat & Ketentuan (S&K) ujian.
    *   Tombol "Aktifkan Mode Ujian" (yang akan memicu browser masuk ke mode *Full Screen*).
5.  **Halaman Petunjuk & Contoh Soal**
    *   Membaca instruksi pengerjaan per sub-tes secara detail. Ada simulasi singkat agar peserta paham mekanisme menjawab.
4.  **Halaman Pengerjaan (Ujian)**
    *   **Header**: Nama sub-tes yang sedang dikerjakan dan **Timer Hitung Mundur** yang jelas namun tidak berkedip mencolok.
    *   **Konten Tengah**: Soal (Teks/Gambar) dan Pilihan Jawaban. Tombol navigasi "Sebelumnya", "Ragu-Ragu", dan "Selanjutnya".
    *   **Sidebar/Footer Minimalis**: Peta nomor soal (bisa disembunyikan/slide-out pada HP) untuk melihat soal mana yang belum dijawab.
    *   **Floating Camera Preview**: Kotak kecil di sudut layar menunjukkan feed kamera aktif (opsional, bisa disembunyikan tapi kamera tetap merekam di background agar tidak mengganggu fokus peserta).

---

## 5. Spesifikasi Teknis Proteksi Ujian (Proctoring)

Untuk memenuhi kriteria keamanan ketat yang diminta, sistem front-end peserta akan menggunakan API Web Browser standar (tanpa perlu install aplikasi tambahan) sebagai berikut:

1.  **Otomatis Full Screen (Fullscreen API)**
    *   Menggunakan `document.documentElement.requestFullscreen()`.
    *   Jika peserta mencoba keluar dari mode fullscreen (menekan tombol `Esc`), sistem akan langsung memunculkan dialog peringatan besar di tengah layar dan menghentikan sementara timer pengerjaan (atau mencatatnya sebagai pelanggaran). Tes hanya bisa dilanjutkan setelah masuk ke mode fullscreen kembali.
    *   *Pengecualian iOS (iPhone)*: Safari di iPhone tidak mendukung Fullscreen API untuk elemen HTML selain video. Sistem akan mendeteksi perangkat iOS (iPhone) dan melewatkan (*bypass*) paksaan fullscreen agar peserta tidak terblokir. Sebagai gantinya, pengawasan difokuskan pada deteksi perpindahan tab dan kamera.
2.  **Anti Ganti Tab / Anti Minimize (Page Visibility API & Window Focus Events)**
    *   Mendeteksi jika tab tidak aktif menggunakan event listener `visibilitychange` (melalui `document.visibilityState === 'hidden'`) serta event `window.onblur`.
    *   Setiap kali peserta berpindah tab, membuka aplikasi lain, atau meminimize browser, sistem mencatat waktu kejadian pelanggaran.
    *   Sistem memberikan batas toleransi (misal: maksimal 3 kali ganti tab). Jika melebihi batas, ujian otomatis ditutup (*auto-submit*) dan status peserta ditandai sebagai "Dicurigai Curang" pada dashboard klien.
3.  **Kamera Depan Menyala (MediaDevices API / WebRTC)**
    *   Mengakses kamera depan menggunakan `navigator.mediaDevices.getUserMedia({ video: true })`.
    *   Foto tangkapan layar (snapshot) diambil secara acak setiap beberapa menit sekali selama ujian berlangsung.
    *   *Penanganan Foto Pelanggaran*: Karena keterbatasan OS mobile yang menghentikan akses kamera di latar belakang ketika tab tidak aktif, pengambilan foto pelanggaran (saat ganti tab) akan dipicu **segera setelah** peserta kembali membuka tab ujian (ketika status terdeteksi kembali menjadi `visible`). Foto-foto ini dikompresi dan disimpan di server untuk diverifikasi oleh Klien pasca-ujian.

---

## 6. Rekomendasi Palet Warna & Tipografi Netral

Sesuai dengan arahan agar tampilan netral, bersih, dan bebas gangguan (*distraction-free*), berikut adalah usulan desain UI:

*   **Tipografi**: Menggunakan font sans-serif bersih dan modern seperti **Inter** atau **Outfit** (melalui Google Fonts) yang memiliki keterbacaan tinggi baik di ukuran kecil (HP) maupun besar.
*   **Palet Warna (Monokromatik & Slate/Cool Gray)**:
    *   *Latar Belakang*: Putih bersih (`#FFFFFF`) untuk konten utama, dan abu-abu sangat muda (`#F8FAFC` atau `#F1F5F9`) untuk latar belakang aplikasi.
    *   *Teks Utama*: Slate Gelap (`#0F172A` atau `#1E293B`) yang kontras tinggi namun tidak sekeras warna hitam pekat.
    *   *Warna Aksen*: Biru Muted/Tenang (`#3B82F6` atau `#2563EB`) khusus untuk tombol aksi utama (Mulai, Selanjutnya, Kirim) agar mudah diidentifikasi tanpa mencolok.
    *   *Warna Peringatan (Proctoring)*: Amber hangat (`#D97706`) atau Merah Muted (`#DC2626`) khusus untuk indikator waktu sisa sedikit dan peringatan ganti tab.
*   **Animasi**: Transisi sebatas efek *hover* halus pada tombol (0.2s *ease-in-out*). Tidak ada animasi transisi halaman yang heboh, tidak ada elemen dekorasi bergerak, demi menjaga konsentrasi peserta dan memastikan performa super ringan di HP spesifikasi rendah.
