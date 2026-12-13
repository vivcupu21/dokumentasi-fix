# README-FIX — GameLoop ML Launcher (Mobile Legends launcher + reset ID)

Dokumentasi fix/status per 13 Des 2026. File ini dokumentasi saja —
zip dan bat TIDAK diubah saat file ini ditulis, dan README-FIX.md
TIDAK ada di dalam zip (md5 zip di bawah tetap berlaku).

## Versi terakhir

- Paket: `GameLoop-ML-Launcher.zip` (10 Des 2026, tanpa nomor versi)
- Lokasi: `~/workspace/your_files/GameLoop-ML-Launcher.zip`
- Ukuran: 3.452 byte
- **MD5: `dfeefa4a3fdd563c4da6579a678782d2`** (dihitung ulang 13 Des 2026, cocok catatan)
- Staging: `~/workspace/your_files/GameLoop-ML-Launcher/`
- Isi zip: `Mobile Legends\MobileLegends.bat` (launcher + reset ID),
  `UI\Reset-ML-ID.bat` (reset ID saja), `Update-Registry.bat` (bikin
  `final.reg`, sekali jalan), `CARA-PASANG.txt`.

## Apa yang fix / sumber

- Dibuat mengikuti blog learningbytutz (2018–2019) persis, atas perintah
  Ade "tinggal ikutin yang lu baca" — versi simple, diskless only menurut blog.
- Ini BUKAN kelanjutan GameLoop Tools (pengembangan umumnya berhenti);
  ini paket bat sederhana launcher + reset ID Mobile Legends saja.
- Belum ada fix pasca-rilis: belum ada hasil tes yang memicu revisi.

## Cara pasang / pakai

1. Setup awal sekali: pindahkan folder `AndroidTbox` dari `C:\Program Files`
   ke dalam folder `TxGameAssistant`, lalu di regedit ubah
   `HKLM\SOFTWARE\Wow6432Node\AndroidTBox` → `InstallPath` ke path baru
   (mis. `D:\Manual Game\txgameassistant\AndroidTbox`).
2. Copy `Update-Registry.bat` ke folder `TxGameAssistant`, jalankan sekali →
   muncul `final.reg`.
3. Copy folder `Mobile Legends` ke dalam `TxGameAssistant`.
4. Copy `Reset-ML-ID.bat` ke `TxGameAssistant\UI`.
5. Pakai launcher: double-click `TxGameAssistant\Mobile Legends\MobileLegends.bat`
   — ID direset dulu, lalu GameLoop + ML terbuka.
6. Reset manual: buka GameLoop, login ML sampai skin/map terdownload semua,
   keluar dari ML, jalankan `TxGameAssistant\UI\Reset-ML-ID.bat` selagi
   GameLoop masih jalan, lalu keluar dan buka lagi GameLoop untuk mengecek.

Detail: `CARA-PASANG.txt` di folder ini / di dalam zip.

## Cara tes

Di 1 PC warnet dulu:

1. Ikuti langkah pasang di atas persis; catat kalau nama/lokasi folder
   GameLoop sekarang beda dari blog 2018–2019 (kalau beda, edit path di bat
   pakai Notepad — jangan asal jalan).
2. Jalankan launcher: GameLoop + ML harus terbuka, ML minta login ulang
   (ID ter-reset), tidak stuck di akun lama.
3. Login akun ML yang sudah di-bind (Moonton/FB/Google), main sebentar.
4. Tes `Reset-ML-ID.bat` manual sesuai langkah 6.
5. Reboot PC (diskless), ulangi launcher — harus tetap jalan.
6. Catat hasil + screenshot/error persisnya sebelum disebar ke client lain.

## Yang gagal / jangan dipakai

- Blog sumbernya dari 2018–2019: path/nama file GameLoop sekarang bisa beda.
  Kalau folder/file tidak ketemu, STOP dan sesuaikan path di bat — jangan
  dipaksa, jangan nebak path.
- Reset ID menghapus data login ML + Google + Facebook di emulator.
  Akun yang belum di-bind bisa hilang aksesnya — pastikan akun sudah di-bind
  sebelum reset.
- Jangan pasang ke semua client sebelum 1 PC terbukti jalan.

## Status tes live

- **BELUM DITES** di PC warnet (per 13 Des 2026). Tidak ada bukti jalan
  live; statusnya baru "sesuai blog + CARA-PASANG.txt".
