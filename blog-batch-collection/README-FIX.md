# README-FIX — Blog Batch Collection (learningbytutz, label Batch Command)

Dokumentasi fix/status per 13 Des 2026. File ini dokumentasi saja —
zip dan bat/vbs TIDAK diubah saat file ini ditulis, dan README-FIX.md
TIDAK ada di dalam zip (md5 zip di bawah tetap berlaku).

## Versi terakhir

- Paket: `Blog-Batch-Collection.zip` (10 Des 2026, tanpa nomor versi)
- Lokasi: `~/workspace/your_files/Blog-Batch-Collection.zip`
- Ukuran: 12.213 byte
- **MD5: `dad864ff5fcf6b58dbb483e333defe83`** (dihitung ulang 13 Des 2026, cocok catatan)
- Staging: `~/workspace/your_files/Blog-Batch-Collection/`
- Isi zip: `Roblox-Diskless-Launcher\` (launcher gabungan blog +
  RobloxPortable v9, `Update-Registry.bat`, `CARA-PASANG.txt`),
  `Vfun-Launcher\` (Lost Saga Origin), `Disable-Device.bat`, `Set-DNS.bat`,
  `Anti-ARP.bat`, `Cek-Proses.bat`, `Ganti-Wallpaper.bat`,
  `Invisible-Launcher.vbs`, `Chrome-Portable-Default.vbs`, `CARA-PASANG.txt`.

## Apa yang fix (dari blog aslinya)

- **Roblox launcher:** loop cari versi terbaru v2 di blog sintaksnya rusak
  (koma + kurung ngaco) → ditulis ulang. Target junction relatif → absolut
  + `cd /d %~dp0`; junction lama dibersihkan dulu; cek admin (auto-elevate);
  launch `RobloxPlayerBeta.exe` langsung + `--app` (bukan shortcut .lnk);
  protokol `roblox-player://` didaftarkan ke player terbaru; cek
  single-instance + WebView2. RobloxPortable v9 exe TIDAK diubah — ini
  versi batch gabungannya.
- **Vfun launcher:** perintah PowerShell di blog terpotong baris (wrap) →
  ditulis satu baris utuh; baris RegAsm `loginSNS.dll` (komentar di blog)
  tidak dipakai; tambah cek admin.
- **Cek-Proses:** blok `else` di blog rusak → ditulis ulang benar.
- **Chrome VBS:** baris nyasar `Dim oFS0` dibersihkan.
- **Set-DNS / Anti-ARP / Disable-Device:** tambah cek admin (blog hanya
  bilang "run as admin").

## Placeholder — WAJIB diganti user sebelum dipakai

File-file ini TIDAK boleh dijalankan sebelum placeholdernya diganti nilai
PC/warnet sendiri:

- `Disable-Device.bat`: `device_instance_path` → DIP dari Device Manager.
- `Set-DNS.bat`: `"Local Area Connection"` → nama interface sebenarnya
  (cek `netsh interface show interface`); DNS `8.8.8.8`/`8.8.4.4` sesuaikan.
- `Anti-ARP.bat`: gateway `192.168.1.1` dan MAC `63-d1-54-07-f5-f9` masih
  placeholder → ganti IP + MAC gateway beneran (cek `arp -a`) dan nama interface.
- `Cek-Proses.bat`: `smartbillingclient.exe` + path-nya → proses yang diawasi.
- `Ganti-Wallpaper.bat`: `D:\test\test.png` → path gambar sendiri.
- `Invisible-Launcher.vbs`: `C:\Batch Files\test.bat` → path bat sendiri.
- `Chrome-Portable-Default.vbs`: taruh di folder Chrome Portable,
  double-click, ketik `REGISTER`.

## Cara pasang / pakai

- Umum: extract zip, ganti placeholder di atas, jalankan bat yang
  utak-atik registry/junction/jaringan sebagai administrator (cek admin
  sudah ada di dalam bat).
- Roblox diskless: setup sekali di server (install + main sekali, pindah
  folder Roblox ke GameDisk, bikin folder `local`, pindah
  `%LocalAppData%\Roblox` + `C:\ProgramData\Roblox`, jalankan
  `Update-Registry.bat` sekali → `roblox.reg`), copy folder ke GameDisk
  client dengan huruf drive yang SAMA di semua client, arahkan tile
  GameMenu ke `Roblox-Launcher.bat`. Detail:
  `Roblox-Diskless-Launcher\CARA-PASANG.txt`.
- Login Roblox blank/putih: taruh
  `MicrosoftEdgeWebView2RuntimeInstallerX64.exe` di sebelah launcher,
  jalankan lagi.

## Cara tes

Tes 1 PC dulu, satu file sekali jalan (jangan borongan):

1. Ganti placeholder file yang mau dites, baca ulang isinya di Notepad.
2. Jalankan, cek efeknya persis (DNS berubah / ARP statis terpasang /
   wallpaper ganti / proses diawasi / Roblox terbuka 1 instance).
3. Reboot PC (diskless), ulangi — efek yang harus permanen lewat
   share/registry harus tetap ada.
4. Catat file mana yang lolos/gagal + error persisnya. Baru sebar yang lolos.

## Yang gagal / jangan dipakai

- Blog sumber 2018–2023: path/nama file Windows sekarang bisa beda.
  Kalau path tidak ketemu, STOP — sesuaikan dulu, jangan dipaksa.
- Jangan jalankan `Anti-ARP.bat` / `Set-DNS.bat` / `Disable-Device.bat`
  dengan placeholder bawaan: bisa salah interface, salah gateway/MAC,
  atau men-disable device yang salah.
- Baris rename `prochook.dll` dari blog sengaja TIDAK dipakai (warnet ini
  pakai GameMenu, bukan GBilling).
- Huruf drive GameDisk harus sama di server dan semua client (registry +
  junction pakai path absolut) — beda huruf = launcher rusak.

## Status tes live

- **BELUM DITES** di PC warnet (per 13 Des 2026). Fix di atas adalah
  perbaikan sintaks/logika dari blog, bukan bukti jalan live.
  Wajib tes 1 PC dulu per file sebelum dipakai luas.
