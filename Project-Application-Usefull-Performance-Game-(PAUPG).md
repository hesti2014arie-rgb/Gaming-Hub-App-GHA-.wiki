
🎮 Gaming Hub (HBG) - Project Wiki

Selamat datang di repositori resmi Gaming Hub, sebuah aplikasi berbasis Kotlin Android yang dirancang untuk mengoptimalkan performa perangkat Android ke tingkat ekstrem saat bermain game, terintegrasi langsung dengan ekosistem Shizuku.

🚀 Fokus Pengembangan Saat Ini

Untuk memastikan kestabilan dan validasi performa pada tingkat inti sistem, fase pengembangan saat ini difokuskan sepenuhnya pada pengujian modul Helper Boost Game (HBG).
Beberapa fitur sekunder di bawah ini sengaja dikunci (dinonaktifkan sementara) agar proses evaluasi performa hardware berjalan tanpa hambatan:
• Perekam Layar (Screen Recorder): Dikunci (Fokus Tes Performa).
• Chat Room (WebSocket): Dikunci (Fokus Tes Performa).

🛠️ Fitur Utama Modul HBG (Helper Boost Game)

Modul HBG bekerja dengan memanfaatkan akses Shell tingkat tinggi melalui Shizuku (tanpa memerlukan akses Root penuh pada perangkat). Fitur utama yang diuji meliputi:
• Extreme Performance Governor: Memaksa profil CPU perangkat berjalan pada mode performance guna meminimalisir frame drop dan menjaga kestabilan FPS tinggi.
• Hardware Acceleration Bypass: Memaksa sistem Android mempercepat proses rendering grafis langsung melalui perangkat keras (setprop debug.egl.hw 1).
• SurfaceFlinger Optimization: Optimalisasi compositing layar untuk mengurangi latensi input visual saat bermain game intensif.

⚠️ PERINGATAN RISIKO KINERJA: Modul HBG akan memeras kapasitas CPU hingga batas maksimal perangkat Anda. Penggunaan fitur ini berpotensi meningkatkan temperatur hardware (panas). Segala risiko konsumsi baterai dan hardware ditanggung penuh oleh masing-masing penguji/pengguna.

📦 Sistem Integrasi Otomatis (CI/CD)

Proyek ini dikonfigurasi menggunakan GitHub Actions (.github/workflows/main.yml) dengan spesifikasi alur sebagai berikut:
1. Ekstraksi Otomatis: Membongkar arsip kode sumber flat-root secara otomatis di sisi server.
2. Environment: Menggunakan JDK 17 (Zulu Distribution) dan Gradle Wrapper 8.2 kompatibel Linux.
3. Output Hasil: Setiap push atau pull request ke branch main akan otomatis memicu proses kompilasi dan menghasilkan berkas siap pasang bernama Gaming_Hub-V1.apk pada menu Artifacts.

🔑 Persyaratan Sistem untuk Pengujian

Agar fitur optimasi performa HBG dapat dieksekusi dengan sukses di perangkat Anda, pastikan kondisi berikut terpenuhi:
1. Aplikasi Shizuku sudah terpasang dan berstatus Aktif di perangkat penguji (melalui Wireless Debugging / ADB).
2. Aplikasi Gaming Hub telah diberikan izin akses (Permission Granted) di dalam menu aplikasi Shizuku