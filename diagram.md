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