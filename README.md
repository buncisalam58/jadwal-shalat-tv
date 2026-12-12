# Jadwal Shalat TV v7.0 — Masjid Daarussalaam Ganjuran

Aplikasi Android (STB / Android TV) untuk menampilkan jam digital, jadwal shalat metode **Kemenag RI**, cuaca,
hitung mundur adzan & iqomah, animasi sedang shalat, murottal, slide foto/info, agenda, QR donasi, hadits, dan hari penting Islam.
Semua diatur dari **HP / browser PC** lewat Back Office (BO). Paket aplikasi sama dengan versi lama (`com.masjid.jadwalstb`).

## 1. Membuat file APK
Folder ini adalah proyek Android Studio. Pilih salah satu cara:

**A. GitHub Actions (tanpa install apa pun)**
1. Buat repository GitHub (boleh private), unggah seluruh isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions → Build APK → Run workflow**.
3. Setelah selesai (±5 menit), unduh artifact **JadwalShalat-debug-apk** → berisi `app-debug.apk`.

**B. Android Studio** (Hedgehog atau lebih baru, JDK 17): *File → Open* folder ini, tunggu sinkronisasi,
lalu *Build → Build APK(s)*. Hasil: `app/build/outputs/apk/debug/app-debug.apk`.

**C. Command line**: `./gradlew assembleDebug` (butuh Android SDK platform 34).

## 2. Memasang di STB
- Via ADB: `adb connect IP-STB` lalu `adb install -r app-debug.apk`, atau salin APK ke flashdisk dan buka dengan File Manager STB.
- Jika sebelumnya sudah ada aplikasi lama dengan tanda tangan berbeda, **hapus (uninstall) dulu** versi lama.

## 3. Pengaturan pertama kali (sekali saja)
1. Buka aplikasi. Layar menampilkan alamat BO, mis. `http://192.168.1.20:8080`.
   (Alamat ini hanya muncul sampai pengaturan pertama disimpan. Kapan pun, tekan **OK/Enter** di remote untuk menampilkannya 20 detik.)
2. Dari HP/PC yang terhubung ke WiFi yang sama, buka alamat itu. Password awal **123456** — segera ganti di menu *Keamanan*.
3. Atur nama masjid, logo, lokasi (cari kota), iqomah, dll., lalu tekan **Simpan & Terapkan ke TV**.

## 4. Agar otomatis jalan saat STB dinyalakan
- Aplikasi memasang penerima *BOOT_COMPLETED*. Pada **Android 10 ke atas**, sistem melarang aplikasi membuka layar sendiri saat boot
  kecuali diberi izin **“Tampil di atas aplikasi lain”** — aplikasi akan meminta izin ini sekali saat pertama dibuka (Setelan → Aplikasi → Jadwal Shalat → izinkan).
- **Cara paling andal:** di BO, menu *Keamanan & Perangkat* → centang **“Jadikan aplikasi ini layar utama (launcher)”** → Simpan.
  Lalu tekan tombol **Home** di remote, pilih *Jadwal Shalat* → **Selalu**. STB akan langsung masuk aplikasi setiap dinyalakan.
- Beberapa STB/TV punya manajer “Autostart” atau penghemat baterai sendiri: izinkan Jadwal Shalat di sana.

## 5. Fitur Back Office
| Menu | Isi |
|---|---|
| Pratinjau & Tes | Jadwal hari ini, tombol tes adzan→iqomah→shalat, tes murottal & bel |
| Identitas | Nama, alamat, logo besar, tulisan pita bawah |
| Lokasi & Jadwal | Cari kota, zona waktu WIB/WITA/WIT, ihtiyat, koreksi per waktu, koreksi Hijriah |
| Iqomah & Shalat | Jeda adzan→iqomah **per waktu shalat**, lama layar shalat per waktu, pengaturan Jumat, mode layar penuh/panel/hitam |
| Adzan & Murottal | Upload MP3 adzan (umum + khusus Subuh), murottal playlist (upload/link), mulai X menit sebelum adzan, per waktu shalat |
| Foto, Info, Agenda, QR | Slideshow pamflet, slide info, agenda, QR/QRIS donasi |
| Hadits | Daftar hadits/kutipan |
| Hari Penting Islam | Hitung mundur Isra Mi’raj, Ramadhan, Idul Fitri, Idul Adha, dll. + acara khusus |
| Tampilan | Latar, kepekatan kotak, teks berjalan |
| Keamanan & Perangkat | Ganti password, jadikan launcher, cadangan/pulihkan, reset |

## 6. Catatan penting
- **Jadwal dihitung langsung di STB (offline)** memakai hisab Kemenag: Subuh −20°, Isya −18°, Ashar bayangan 1×, ihtiyat +2 menit, Imsak = Subuh −10 menit. Internet hanya dipakai untuk cuaca.
  Angka di mockup desain sama dengan hisab **tanpa** ihtiyat; jika ingin persis seperti itu, set *Ihtiyat = 0* di BO. Bandingkan dengan jadwal resmi Bimas Islam untuk kota Anda dan sesuaikan *Koreksi manual* bila perlu.
- Tanggal Hijriah memakai kalender Umm al-Qura (sesuai desain: 11 Des 2026 = 2 Rajab 1448). Bisa digeser ±2 hari dari BO.
- File **adzan tidak disertakan** — unggah MP3 adzan Anda sendiri dari BO. Tanpa file, aplikasi membunyikan bel.
- Hadits bawaan berupa terjemahan ringkas; mohon diperiksa/diganti sesuai rujukan masjid.
- Data (pengaturan, foto, audio) tersimpan di memori internal STB; tidak ikut hilang saat STB mati.

## 7. Pratinjau di komputer (opsional)
```
mkdir out && javac -d out app/src/main/java/com/masjid/jadwalstb/BoServer.java tools/DevServer.java
java -cp out com.masjid.jadwalstb.DevServer app/src/main/assets/web data-uji 8080
```
Buka `http://localhost:8080/display.html` (layar TV) dan `http://localhost:8080/bo.html` (Back Office).
