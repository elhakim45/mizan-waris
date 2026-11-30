# Mizan Waris — Lab Fikih Waris HES UMS

Media pembelajaran dan kalkulator waris (faraid) untuk mata kuliah **Fikih Waris**
(HES3221250), Program Studi Hukum Ekonomi Syariah, Fakultas Agama Islam,
Universitas Muhammadiyah Surakarta.

Disusun mengikuti RPS Fikih Waris 2026.1 (pengampu: Fauzul Hanif Noor Athief,
L.c., M.Sc.): Pendahuluan dan Asas Ilmu Waris, Bagian Harta Ahli Waris,
Asobah–Mahjub–Aul–Radd, Kasus Warisan Tertentu dan Wasiat, serta Wasiat dan
Fikih Waris di Indonesia.

## Fitur

- Modul belajar mengikuti pertemuan RPS, lengkap dengan dalil (QS An-Nisa
  11, 12, dan 176), tabel bagian ahli waris (dzawil furudh), dan penjelasan
  asobah, mahjub, aul, serta radd
- Kalkulator waris: isi harta bersih peninggalan, pilih ahli waris yang masih
  hidup beserta jumlahnya, lalu aplikasi menghitung bagian tiap ahli waris
  lengkap dengan langkah perhitungan, asal masalah, dan nominal rupiah
- Latihan soal dan studi kasus hipotetikal per modul, dengan kunci jawaban
- Bisa dipakai tanpa internet setelah dibuka sekali

## Cara memakai

| Bentuk | Cara mendapatkan |
|---|---|
| **Web app** (semua perangkat) | Buka `https://elhakim45.github.io/mizan-waris/`, lalu pilih *Tambahkan ke layar utama* / *Instal aplikasi* di browser |
| **APK Android** | Unduh `MizanWaris-v1.0.x.apk` dari halaman [Releases](../../releases), buka di ponsel, izinkan instalasi dari sumber tidak dikenal |

## Struktur

```
www/                  aplikasi web (index.html)
scripts/              sign-apk.sh (menandatangani APK rilis)
capacitor.config.json konfigurasi aplikasi Android (Capacitor)
.github/workflows/    pages.yml (web) dan android.yml (APK)
```

Setiap *push* ke `main` otomatis menerbitkan ulang web app dan membuat rilis APK baru.

## Menerbitkan web app (sekali saja)

Di GitHub buka **Settings → Pages → Build and deployment → Source: GitHub Actions**.
Setelah itu push berikutnya (atau *Run workflow* pada "Terbitkan web app")
akan menayangkan situs.

## APK rilis bertanda tangan

Tanpa pengaturan tambahan, workflow menghasilkan APK **debug**. Untuk APK
**rilis** yang bertanda tangan:

1. Buat kunci keystore (misalnya `keytool -genkeypair -keystore mizan-waris.jks
   -alias mizanwaris -keyalg RSA -keysize 2048 -validity 10000`), lalu simpan
   salinan base64-nya.
2. Di GitHub buka **Settings → Secrets and variables → Actions** dan tambahkan:

   | Secret | Isi |
   |---|---|
   | `KEYSTORE_BASE64` | isi berkas `mizan-waris.jks.base64` |
   | `KEYSTORE_PASSWORD` | kata sandi keystore |
   | `KEY_ALIAS` | `mizanwaris` (atau alias yang Anda pilih) |
   | `KEY_PASSWORD` | kata sandi kunci; kosongkan bila sama dengan keystore |

3. Push ke `main`. Workflow akan membangun APK rilis, menandatanganinya, dan
   menerbitkannya di Releases.

Simpan `mizan-waris.jks` di tempat aman dan **jangan di-commit** (sudah
diabaikan oleh `.gitignore`). Bila kunci hilang, APK baru tidak bisa lagi
memperbarui APK lama. Nomor versi (`versionCode`) naik otomatis pada setiap
build.

Catatan peralihan: APK debug dan APK rilis memakai tanda tangan berbeda,
sehingga Android tidak mau menimpa yang satu dengan yang lain. Pengguna yang
beralih ke APK rilis perlu menghapus aplikasi lama terlebih dahulu.

## Build lokal (opsional)

Butuh Node.js 20+, JDK 21, dan Android SDK.

```bash
npm install
npx cap add android
npm run icons
npx cap sync android
npm run apk   # hasil: android/app/build/outputs/apk/debug/app-debug.apk
```

## Catatan

Ringkasan ketentuan di aplikasi adalah alat bantu belajar dan hitung. Untuk
kasus yang tidak lazim, rujuk naskah asli kitab fikih waris, Kompilasi Hukum
Islam, atau Pengadilan Agama setempat.
