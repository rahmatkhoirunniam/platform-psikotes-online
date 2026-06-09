# Rencana & Timeline Pengembangan: Platform Psikotes Online

Timeline ini disusun berdasarkan analisis kebutuhan di [analisis_sistem.md](file:///d:/Project/Platform%20psikotes%20online/analisis_sistem.md) dan diagram alur di [diagram.md](file:///d:/Project/Platform%20psikotes%20online/diagram.md). Proyek ini direncanakan selesai dalam **6 Minggu** dengan pembagian kerja secara terstruktur.

---

## Ringkasan Fase Project (Gantt Chart Sederhana)

| Fase | Deskripsi Kerja | Durasi | Estimasi Jadwal |
| :--- | :--- | :---: | :---: |
| **Fase 1** | Inisiasi, Desain Database & Setup Boilerplate | 1 Minggu | Minggu 1 |
| **Fase 2** | Fitur Core Master Admin (Test Builder & Bank Soal) | 1 Minggu | Minggu 2 |
| **Fase 3** | Fitur Core Klien (Manajemen Project & Laporan Excel) | 1 Minggu | Minggu 3 |
| **Fase 4** | Ruang Ujian Peserta & Sistem Proteksi (Proctoring Engine) | 1,5 Minggu | Minggu 4 - 5 (Awal) |
| **Fase 5** | Testing Lintasan Perangkat, Uji Keamanan & Bug Fixing | 0,5 Minggu | Minggu 5 (Akhir) |
| **Fase 6** | Deployment (Hosting Owner) & Handover Dokumentasi | 1 Minggu | Minggu 6 |

---

## Detail Pekerjaan Mingguan

### 📅 MINGGU 1: Inisiasi Proyek & Desain Database (Fase 1)
*Fokus pada pondasi arsitektur sistem, skema data, dan keamanan login.*

- [ ] **Setup Project & Desain Sistem**:
  - Inisialisasi repositori backend dan frontend.
  - Setup boilerplate framework (misalnya NodeJS/Express + React/NextJS).
  - Setup sistem styling dengan CSS Netral (monokromatik, bebas animasi berlebih, responsif).
- [ ] **Rancangan Basis Data (Database Design)**:
  - Membuat skema database untuk tabel: `users` (admin/klien/peserta + data biodata peserta), `clients`, `projects` (setting proctoring & kode project), `tests`, `questions` (detail tipe & bobot skoring), `test_packages`, `answers`, dan `proctoring_logs`.
- [ ] **Sistem Autentikasi (Auth JWT & Middleware Roles)**:
  - Setup registrasi/login untuk Master Admin, Klien, dan Peserta (pendaftaran akun & autentikasi JWT).
  - Pembuatan *Authorization Middleware* untuk membatasi akses menu sesuai role (Admin, Klien, Peserta).

---

### 📅 MINGGU 2: Modul Master Admin - Test & Question Builder (Fase 2)
*Fokus pada pembuatan fitur "rumah tes kosongan" di mana admin mengonstruksi tes secara dinamis.*

- [ ] **Manajemen Klien**:
  - Dashboard statistik klien.
  - Form tambah/edit klien (dengan opsi status kuota peserta dan penanda tipe donatur/pro-bono).
- [ ] **Alat Tes Builder (Instrument Construction)**:
  - CRUD Alat Ujian (nama, petunjuk pengerjaan).
  - Pengaturan formula skoring dinamis & kategori hasil (Rendah/Sedang/Tinggi).
- [ ] **Manajemen Soal Rinci**:
  - Input soal manual satu per satu (teks, gambar, pilihan ganda, skala psikologi).
  - Pengaturan detail soal (tipe, bobot nilai per opsi, pengelompokan sub-tes, batas waktu).
  - Fitur parser untuk **Import Soal via CSV/Excel** secara massal.
- [ ] **Manajemen Paket Tes**:
  - Fitur penggabungan beberapa alat tes ke dalam satu paket (misal: Paket Rekrutmen X = Tes A + Tes B).

---

### 📅 MINGGU 3: Modul Klien - Campaign & Reporting (Fase 3)
*Fokus pada dashboard instansi klien untuk mengelola peserta dan mengunduh data laporan.*

- [ ] **Dashboard Klien**:
  - Informasi sisa kuota ujian, project aktif, dan donasi.
- [ ] **Manajemen Project (Campaign)**:
  - Form pembuatan project baru (nama, deskripsi, jadwal ujian).
  - Pemilihan paket tes yang disediakan oleh Master Admin.
  - **Setting Detail Proctoring**: Toggle kamera wajib, force fullscreen, dan batas toleransi keluar tab.
- [ ] **Manajemen & Distribusi Peserta**:
  - Fitur import/tambah peserta (opsional).
  - Generate/Distribusi **Kode Project** atau **Link Pendaftaran Project** bagi peserta mandiri untuk bergabung ke ujian.
- [ ] **Laporan & Export Data**:
  - Halaman hasil ujian peserta berupa skor akhir dan psikogram.
  - **Unduh Hasil Excel**: Eksport data mentah jawaban dan hasil asesmen dengan filter project, rentang tanggal, status pengerjaan, dsb.
  - **Review Proctoring Logs**: Menampilkan log pelanggaran peserta dan dokumentasi snapshot kamera depan.

---

### 📅 MINGGU 4 - 5 (Awal): Ujian Peserta & Proctoring Engine (Fase 4)
*Fokus pada halaman ruang ujian peserta yang steril, responsif di HP, dan terintegrasi sistem anti-curang browser.*

- [ ] **Gerbang Masuk, Registrasi & Login Peserta**:
  - Halaman Registrasi Mandiri (form pembuatan akun dan input biodata lengkap).
  - Halaman Login Peserta (autentikasi email & password).
  - Halaman Dashboard Peserta (input Kode Project, daftar ujian aktif, dan riwayat ujian).
- [ ] **Verifikasi Perangkat & Perizinan (Fail-safe)**:
  - Integrasi kamera depan (meminta izin browser dan menampilkan preview langsung) & Halaman S&K Ujian.
  - Fitur pemicu layar penuh (*Fullscreen API*).
  - Pengecekan status kesiapan: jika kamera/fullscreen tidak diizinkan atau tidak aktif, tombol "Mulai" diblokir.
- [ ] **Halaman Ujian (Responsif & Anti-Distraksi)**:
  - Render soal (teks & gambar) dengan font bersih (Inter/Outfit).
  - Mekanisme **Simpan Jawaban Otomatis** ke server setiap kali opsi diklik (antisipasi putus koneksi).
  - Timer hitung mundur per sub-tes / per soal.
- [ ] **Proctoring Engine (Anti-Kecurangan)**:
  - *Page Visibility API* & `window.onblur` untuk mendeteksi ganti tab/minimize.
  - Pengambilan foto/snapshot wajah secara acak atau saat terdeteksi pelanggaran.
  - Logika hitung pelanggaran: Jika melanggar > batas toleransi $\rightarrow$ paksa tutup ujian (*auto-submit*).

---

### 📅 MINGGU 5 (Akhir): Pengujian Sistem & QA Lintasan Device (Fase 5)
*Fokus pada uji coba performa, kompatibilitas perangkat, dan uji keamanan.*

- [ ] **Uji Kompatibilitas Perangkat**:
  - Pengujian ruang ujian di berbagai browser HP (Chrome Android, Safari iOS), Tablet, dan Laptop.
  - Optimasi ukuran gambar soal dan layout agar tidak berantakan di layar kecil.
- [ ] **Simulasi Beban (Load Testing)**:
  - Menguji performa API simpan jawaban otomatis saat diakses ratusan peserta secara bersamaan.
- [ ] **Uji Coba Proctoring**:
  - Simulasi kecurangan (menekan tombol Esc, berpindah tab, mematikan kamera secara sengaja saat ujian) untuk memastikan *Auto-Submit* dan pencatatan log berfungsi 100%.

---

### 📅 MINGGU 6: Deployment & Handover (Fase 6)
*Fokus pada penyerahan produk ke owner project dan launching server.*

- [ ] **Deployment Produksi**:
  - Migrasi aplikasi dan database ke VPS / Server Cloud yang disediakan oleh *owner project* (sesuai domain milik owner).
  - Setup SSL (HTTPS) gratis via Let's Encrypt (wajib agar kamera depan bisa diakses browser).
- [ ] **Migrasi & Inisialisasi Database**:
  - Membersihkan data dummy testing dan menyiapkan database kosong (*empty shell*) siap pakai.
- [ ] **Handover & Pelatihan**:
  - Penyerahan dokumentasi panduan administrasi Master Admin dan Klien.
  - Penyerahan *source code* dan dokumentasi API.

---

## Kriteria Kunci Keberhasilan (Milestones)

1. **Milestone 1 (Akhir Minggu 2)**: Master Admin berhasil membuat alat tes baru secara dinamis dan mengunggah soal lewat file Excel.
2. **Milestone 2 (Akhir Minggu 3)**: Klien berhasil membuat project ujian dengan aturan keamanan kustom dan mengimpor data peserta.
3. **Milestone 3 (Akhir Minggu 5)**: Peserta dapat mengerjakan ujian secara penuh dan sistem berhasil melakukan *auto-submit* saat peserta melanggar batas keluar tab.
4. **Milestone 4 (Akhir Minggu 6)**: Platform online dideploy di server owner, berjalan lancar di HTTPS, dan siap digunakan untuk donatur/klien.
