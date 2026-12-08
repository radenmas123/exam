# Exam Browser (Android)

Aplikasi browser ujian untuk Android dengan:

- **Penyematan layar** (screen pinning / lock task) selama ujian berlangsung
- **Password masuk** untuk memulai ujian (diberikan ke siswa)
- **Password keluar** untuk mengakhiri ujian (dipegang pengawas), **bisa diganti kapan saja**
- Layar penuh, tombol Back dinonaktifkan, screenshot/rekam layar diblokir
- Navigasi dibatasi ke domain ujian (bisa ditambah domain lain atau dimatikan)
- Cookie, cache, dan data web dibersihkan saat keluar
- Penguncian 60 detik setelah 5 kali salah memasukkan password
- Password disimpan sebagai hash (PBKDF2 + salt), bukan teks biasa

## Password bawaan

| Jenis | Bawaan |
|---|---|
| Password masuk | `ujian123` |
| Password keluar | `keluar123` |

Ganti segera. Layar login menampilkan peringatan selama password masih bawaan.

## Cara memakai

1. Buka aplikasi, ketuk **Pengaturan (admin)**, masukkan **password keluar**.
2. Isi **URL ujian**, atur domain tambahan bila perlu, dan ganti kedua password. Simpan.
3. Siswa membuka aplikasi, memasukkan **password masuk**, lalu menekan **Mulai Ujian**.
4. Untuk mengakhiri, pengawas menekan tombol **Keluar** (pojok kanan atas) dan memasukkan **password keluar**.

Password masuk dan keluar tidak boleh sama (divalidasi saat menyimpan).

### Contoh Google Forms

URL ujian: `https://forms.gle/xxxx`
Domain tambahan: `docs.google.com, accounts.google.com, gstatic.com, googleusercontent.com`

## Cara mendapatkan APK

### Opsi A: GitHub Actions (tanpa install apa pun)

1. Upload seluruh isi folder ini ke repositori GitHub baru.
2. Buka tab **Actions** lalu jalankan workflow **Build APK** (atau cukup push ke `main`).
3. Setelah selesai, unduh artefak **ExamBrowser-debug-apk** (`app-debug.apk`).

### Opsi B: Android Studio

1. Buka folder ini di Android Studio (Hedgehog atau lebih baru, JDK 17).
2. Tunggu sinkronisasi Gradle selesai.
3. Menu **Build > Build APK(s)**. Hasil: `app/build/outputs/apk/debug/app-debug.apk`.

### Opsi C: Command line

Butuh JDK 17 dan Android SDK (`ANDROID_HOME`):

```
./gradlew assembleDebug
```

Instal ke perangkat: aktifkan *Install unknown apps* lalu salin APK, atau `adb install app-debug.apk`.

## Tingkat penguncian

### Mode standar (tanpa persiapan)

Aplikasi memanggil `startLockTask()`. Android bisa menampilkan konfirmasi penyematan; setujui. Pada mode ini
Android tetap mengizinkan siswa melepas pin dengan **menahan tombol Back + Overview** (atau gestur setara).
Aplikasi akan mencoba menyematkan ulang saat kembali ke layar, tetapi **ini bukan penguncian mutlak**.

### Mode Device Owner (kiosk penuh, disarankan untuk ujian serius)

Siswa tidak punya gestur untuk melepas pin; satu-satunya jalan keluar adalah password keluar di aplikasi.

Syarat: perangkat baru/reset dan **belum ada akun** (Google dll.) yang login. Dengan USB debugging aktif:

```
adb shell dpm set-device-owner com.examkit.exambrowser/.AdminReceiver
```

Untuk melepasnya: **Pengaturan (admin) > Lepas mode Device Owner** (tombol muncul otomatis saat mode aktif).
Jangan meng-uninstall aplikasi sebelum melepasnya.

## Batasan yang perlu diketahui

- Upload file dari halaman web (input `<input type="file">`) belum didukung.
- Lalu lintas `http://` (tanpa HTTPS) diizinkan agar server ujian lokal sekolah bisa dipakai.
- User agent ditambah ` ExamBrowser/1.0` sehingga server ujian bisa mendeteksi bahwa soal dibuka lewat aplikasi ini.
- Build yang dihasilkan adalah **debug** (ditandatangani kunci debug). Untuk distribusi luas, buat build release
  dengan keystore sendiri.

## Struktur kode

| File | Fungsi |
|---|---|
| `LoginActivity.kt` | Layar password masuk, akses ke pengaturan admin |
| `ExamActivity.kt` | WebView ujian, penyematan layar, immersive mode, keluar dengan password |
| `SettingsActivity.kt` | URL, domain, ganti password masuk/keluar, status Device Owner |
| `Prefs.kt` | Penyimpanan pengaturan, hash password, penguncian percobaan |
| `PasswordDialog.kt` | Dialog input password |
| `AdminReceiver.kt` | Diperlukan untuk mode Device Owner |
