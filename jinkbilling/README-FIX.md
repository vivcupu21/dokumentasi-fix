# README-FIX — JinkBilling (Dihentikan)

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Aplikasi billing warnet bikinan sendiri (server kasir + client lock screen
+ service watchdog, C++ Win32 static, port 18900, SQLite). Dua garis versi:
- v1.x — alur pra-bayar sederhana, tanpa login.
- v2.x — meniru alur CyberIndo Pro v1.8.6 (menu, tab, grid tile PC, login
  Manager/Operator).
Perbaikan terakhir di kedua garis: bug aplikasi keluar sendiri setelah
dialog ditutup (dialog modal memanggil PostQuitMessage) — diperbaiki di
v1.0.1 dan v2.0.1 (23 Nov 2026).

## Versi / md5 terakhir
- Terbaru v2: `v2/v2.0.1/JinkBilling-v2.0.1-portable.zip`
  md5 `79099fc1fb0cb38ce2726e34ffa026e0`;
  `v2/v2.0.1/JinkBillingSetup-v2.0.1.exe`
  md5 `a3b9c827844e8bf607e29461b5a0fdcd`.
- Terbaru v1: `v1.0.1/JinkBilling-v1.0.1-portable.zip`
  md5 `eec12a8d5fbb846ae11e79ab0ca49535`.
- README lengkap per versi ada di `README.md` (v1) dan `v2/README.md`.

## Cara pakai
Hanya kalau Ade menghidupkan lagi proyek ini: tes portable dulu di PC
cadangan (ekstrak zip, jalankan BillingServer di server + BillingClient di
1 PC, atur `billing-client.ini`), jangan langsung install ke semua PC.

## Cara tes
Portable 1 server + 1 PC cadangan: mulai sesi dari server, cek timer +
overlay client jalan, waktu habis = lock screen, dialog ditutup aplikasi
TIDAK keluar sendiri (itu bug yang diperbaiki v1.0.1/v2.0.1).

## Yang gagal / jangan dipakai
- PROYEK DIHENTIKAN — jangan ditawarkan/dihidupkan lagi tanpa perintah Ade.
- BUKAN pengganti CyberIndo; jangan sentuh instalasi CyberIndo yang jalan.
- File di root folder ini (`JinkBillingSetup.exe`, `JinkBilling-portable.zip`)
  adalah v1.0.0 lama yang masih punya bug keluar-sendiri — jangan dipakai.
  Begitu juga paket v2.0.0 di `v2/` (belum diperbaiki). Yang boleh hanya
  folder `v1.0.1/` dan `v2/v2.0.1/`.

## Status
Berhenti di v2.0.1 / v1.0.1 (23 Nov 2026). Billing yang dipakai warnet
tetap CyberIndo; garis GameMenu billing adalah proyek terpisah.
