V1.0.1
- Mode ROOT untuk HP ber-root (Magisk / KernelSU / SuperSU): Settings â†’ ROOT aktif â€” status root,
  Enable root access (minta izin su, balik OFF bila ditolak), Use for Android/[data|obb],
  File operations, Fix SELinux context. Halaman ROOT langsung menampilkan status (tanpa paragraf
  penjelasan panjang).
- Dengan root aktif: jelajah `/` sampai `/data` dan `Android/data|obb`, shortcut Root di dropdown,
  badge ROOT, tombol â† dan `..` sampai root (Back Android di home tetap keluar aplikasi),
  copy/cut/paste/delete/rename/mkdir, buka file, share, ekstrak & buat arsip ke/dari folder root.
- About: tombol Close sekarang berfungsi.
- Highlight (ripple) rounded di semua tombol dialog, bottom sheet, menu dan ikon toolbar; popup menu
  (titik tiga kanan atas, View/Sort) dibuat lebar penuh dan dijepit di dalam layar supaya tidak kepotong.
- In-archive browser: bisa menandai file/folder (klik ikon atau tombol Multi-select); tap file = Open + Extract,
  tap tahan = Copy + Information; mode tandai: tap = Extract, tap tahan = Copy + Information.
- Toolbar arsip: tombol Multi-select (Select all / Invert selection / Deselect all) dan View
  (Detailed / Compact / Grid + sort + hidden).
- Menu arsip: Extract all / Extract (yang ditandai), Create (folder/file baru di dalam ZIP),
  Add (Add files / Add folder ke dalam ZIP), Settings, Information (arsip, atau item yang ditandai).
- Extract / Extract all kini mirip Copy/Cut: arsip langsung ditutup, Back jadi X untuk cancel,
  FAB jadi ikon Extract here untuk mengekstrak ke folder aktif.
- Open di dalam arsip mengekstrak entri ke cache lalu membukanya (viewer gambar, editor teks, installer
  APK, atau aplikasi sistem); dialog password muncul bila diperlukan.
- Ekstraksi parsial (hanya entri terpilih) untuk ZIP, ZIP AES, RAR, 7z, TAR; tambah entri ke ZIP
  (plain, ZipCrypto, AES-256) tanpa mengubah entri lama.
- Multi-select di menu â‹® (di luar arsip) membuka menu konteks Select all / Invert selection / Deselect all.

V1.0.0
- Native file manager for Android (Kotlin, no Flutter / AndroidX): release APK about 700 KB.
- Create and extract ZIP: Store / Deflate, ZipCrypto, AES-128, AES-256, Zip64 and split volumes (.z01 ... .zip).
- Extract and test RAR (RAR4 / RAR5), 7z (LZMA / LZMA2 / AES), tar, tar.gz, tar.bz2 and tar.xz.
- In-archive browser with password lock badge, image viewer and text editor.
- Install .apk files straight from the app (including the "Install unknown apps" flow).
- Share sheet shows the real file name and the app / file-type icon.
- Copy / cut paste mode: Back becomes x, Search becomes (+) new folder and the FAB becomes paste.
- Shortcut directory dropdown with USB OTG detection, saved passwords, dark ZArchiver-style UI.
- Built-in update check against the GitHub releases of the project.
