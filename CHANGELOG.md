## [1.1.0] - 2026-12-30

### Diperbaiki
- **Engine SceneScript**:
  - `destroyLayer` kini benar-benar menyembunyikan layer statis (dan menghentikan video), sehingga intro wallpaper berjalan sekali lalu tetap di gambar akhir.
  - API wallpaper interaktif: `getLayerByID`, `createLayer` (objek dengan transform), `sortLayer`, mesh dinamis (`createModelData`/`applyData`), `setMaterialProperty` pada efek, posisi kursor dalam piksel, dan `engine.screenResolution` mengikuti ukuran monitor.
  - `localStorage` kini persisten per wallpaper (`%LOCALAPPDATA%\wallpaperku\script-storage\`), sehingga layar konfigurasi di dalam wallpaper tersimpan dan tidak muncul lagi saat dimulai ulang. Tombol **Atur ulang** menghapusnya.
  - Batas waktu eksekusi script dinaikkan (50 ms → 500 ms) agar script animasi berat tidak dinonaktifkan pada frame pertama.
- **Deteksi Wallpaper Engine**: saat opsi deteksi dimatikan, wallpaper bawaan/lokal Wallpaper Engine (`defaultprojects`, `myprojects`) tidak lagi muncul di tab Installed.
- **Warna teks changelog**: teks di popup pembaruan, tab About, dan Full changelog kini terbaca jelas.

### Diubah
- Pengaturan **langsung diterapkan tanpa tombol OK/Batal** (slider/folder memakai jeda singkat; menutup dialog menunggu perubahan tertunda). Subtitle header menampilkan "Menerapkan..." saat diterapkan.
  
## [1.0.1] - 2026-12-30

### Ditambahkan
- **Pembaruan otomatis (auto update)** dengan tombol **Nanti** / **Update Sekarang**, lalu popup progres unduhan (persen, ukuran terunduh/total, kecepatan internet, sisa waktu, Batalkan).
- Tab **About** di Pengaturan: versi aplikasi, rilis terbaru, changelog terbaru, tautan **Full changelog**, tombol **Periksa pembaruan**, dan toggle **Auto update** (default aktif).
- Mode auto update: saat aktif, pembaruan diunduh dan dipasang senyap ketika WallpaperKu dibuka, lalu notifikasi versi baru + changelog muncul sekali. Saat nonaktif.
- Pemasang update in-process (`WallpaperKu.exe --apply-update`) dengan cadangan/rollback otomatis, verifikasi SHA-256, dan pembersihan file sisa.


## [1.0.0] - 2026-12-30

Rilis pertama.

### Ditambahkan
- Katalog wallpaper: tab **Installed**dan tab **Workshop**.
- Unduh, pasang, dan hapus wallpaper Workshop langsung dari aplikasi, termasuk progress unduhan di jendela utama dan menu tray.
- Engine render Rust yang memutar wallpaper di belakang ikon desktop secara click-through.
- Tombol **Terapkan ke Desktop** di tab Workshop untuk wallpaper yang sudah terpasang.
- Pause otomatis: wallpaper membeku di bingkai terakhir saat ada jendela lain yang di-maximize, dan lanjut lagi saat tidak ada.
- Pengaturan per wallpaper: mute, volume, alignment, kecepatan, zoom, posisi, flip, stop-after, saturasi/nada/kecerahan/kontras/gamma.
- Pengaturan global: batas FPS (15/25/30/60), kualitas, mulai dengan Windows, mulai diminimalkan, bahasa Indonesia/English, efek transisi.
- Deteksi label wallpaper audio-reaktif dan pengikut kursor.
- Menu tray dengan sudut membulat dan kartu progress unduhan.
- UI gelap custom dengan kartu 16:9, deskripsi ringkas yang bisa dibuka penuh, dan dukungan bahasa Indonesia/English.

### Catatan
- Build framework-dependent (butuh .NET 10 Desktop Runtime terpasang).
