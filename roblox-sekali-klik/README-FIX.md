# README-FIX — Roblox Sekali Klik v10

Dokumentasi fix/status per 13 Des 2026. File ini dokumentasi saja —
zip, bat, dan ps1 TIDAK diubah saat file ini ditulis, dan README-FIX.md
TIDAK ada di dalam zip (md5 zip di bawah tetap berlaku).

## Versi terakhir

- Paket: `Roblox-Sekali-Klik.zip` (v10, 10 Des 2026)
- Lokasi: `~/workspace/your_files/Roblox-Sekali-Klik.zip`
  (symlink ke `~/workspace/goals/roblox-portable-launcher/files/Roblox-Sekali-Klik.zip`)
- Ukuran: 100.422 byte
- **MD5: `8beab203f231f935bbc5058da5e80d4d`** (dihitung ulang 13 Des 2026, cocok catatan)
- Staging: `~/workspace/roblox-sekali-klik/` (`Roblox.bat`, `Cari-Roblox.ps1`,
  `WebView2Loader.dll`, `CARA-PASANG.txt` — keempatnya harus satu folder)
- Isi zip: 4 file yang sama seperti staging.

## Apa yang fix

- **v9 (terbukti jalan):** `Cari-Roblox.ps1` menemukan install Roblox yang
  benar-benar jalan (versi `version-a6be9dc9d0dd480e`, beda dari hasil
  download `version-70bb79661b974de9` yang tidak jalan) lalu menyalinnya.
  Screenshot Ade 10 Des 2026 17:26 WIB: player
  `RobloxData\Versions\version-a6be9dc9d0dd480e\RobloxPlayerBeta.exe`,
  tulisan "Roblox JALAN", jendela login Roblox terbuka.
- **v10 (fix dari v9):** cek diagnostik 10 detik + `pause` + baca log
  DIHAPUS. Bat langsung membuka Roblox, lalu jendela hitam menutup sendiri.
- Sync hanya SEKALI (klik pertama): cari install Roblox yang sudah ada
  (semua profil `C:\Users`, Program Files, Program Files (x86), ProgramData,
  ikon desktop) → copy ke `RobloxData` di sebelah bat (folder asli tidak
  dihapus/dipindah); kalau tidak ada install, download zip resmi Roblox
  (installer .exe tidak bisa dipakai, server menjawab 403 Forbidden).
  Lalu export registry ke `roblox.reg` dan bikin junction
  `%LOCALAPPDATA%\Roblox` → `RobloxData`. Klik berikutnya langsung main,
  tidak mencari/download lagi. Folder (bat + `RobloxData` + `roblox.reg`)
  full portable, bisa dicopy ke mana saja.

## Cara pasang / pakai

1. Extract zip, copy keempat file ke folder Roblox (mis. `F:\Game Online\Roblox`
   atau folder share server). Jangan dipisah.
2. Klik kanan `Roblox.bat` → **Run as administrator** (butuh admin untuk
   mklink + registry; klik 2x biasa bisa gagal naik ke admin dan tidak
   membuka apa-apa).
3. Klik pertama = sync sekali (agak lama, file besar). Sesudah itu tiap
   klik langsung main. Login terbuka di dalam client (`--app`).
4. Login blank/putih = butuh WebView2 Runtime: taruh
   `MicrosoftEdgeWebView2RuntimeInstallerX64.exe` (dari Microsoft) di sebelah
   `Roblox.bat`, jalankan bat lagi — terinstall otomatis.
5. Kalau Roblox sudah jalan, klik bat lagi tidak membuka dua kali.

Detail lengkap: `CARA-PASANG.txt` di folder ini / di dalam zip.

## Cara tes

Di 1 PC warnet dulu (jangan langsung semua client):

1. Extract zip ke folder tujuan, Run as administrator.
2. Klik pertama: pastikan sync selesai, `RobloxData` + `roblox.reg` terbentuk,
   jendela login Roblox terbuka, dan jendela hitam bat menutup sendiri (v10).
3. Login + main sebentar, tutup Roblox.
4. Klik kedua: harus langsung main tanpa sync/download ulang.
5. Reboot PC (diskless), klik lagi: harus tetap langsung main dari folder share.
6. Catat hasil + screenshot; kalau gagal, catat pesan error persisnya.

## Yang gagal / jangan dipakai

- Versi sebelum v9: berulang kali gagal (nebak jalur install/download);
  hasil download versi `70bb79661b974de9` terbukti tidak jalan. Jangan dipakai.
- Installer .exe resmi Roblox sebagai jalur sync: server menjawab
  403 Forbidden — jalur itu sudah ditinggalkan, diganti download zip resmi.
- Jangan hapus/pindah folder install Roblox asli di PC — bat hanya menyalin.
- Kalau sync rusak: hapus folder `RobloxData`, jalankan bat lagi (sync ulang
  sekali). Jangan utak-atik junction manual kecuali paham.

## Status tes live

- **v9: TERBUKTI** — screenshot Ade 10 Des 2026 17:26 WIB ("Roblox JALAN",
  jendela login terbuka).
- **v10: BELUM DITES** di PC warnet (per 13 Des 2026). Perubahan v10 hanya
  menghapus cek diagnostik/`pause`/baca log, tapi itu belum bukti jalan —
  tetap tes 1 PC dulu sebelum disebar.
