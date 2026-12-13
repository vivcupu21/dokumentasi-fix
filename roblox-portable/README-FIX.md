# README-FIX — RobloxPortable v9 (single-instance)

Dokumentasi fix/status per 13 Des 2026. File ini dokumentasi saja —
exe, source (.c), dan zip TIDAK diubah saat file ini ditulis, dan
README-FIX.md TIDAK ada di dalam zip mana pun (md5 di bawah tetap berlaku).
Folder ini (`~/workspace/roblox-launcher/portable/`) adalah staging/source
RobloxPortable; file ini khusus v9, bukan GameMenu yang juga ada di sini.

## Versi terakhir

Dua zip v9 (6 Des 2026), exe yang sama di keduanya:

- `RobloxPortable-v9-single.zip` — paket lengkap buat Ade (8 file:
  `RobloxPortable.exe`, `donasi.txt`, `popup.txt`, `roblox-logo.png`,
  `buat_kunci.py`, `BuatKunci.exe`, `UbahTimer.exe`, `README-ADE.txt`)
  - Lokasi: `~/workspace/your_files/RobloxPortable-v9-single.zip`, 356.594 byte
  - **MD5: `11b04c2476ff56d40d68b2c9c548948b`** (dihitung 13 Des 2026)
- `RobloxPortable-v9-user.zip` — paket buat user (5 file:
  `RobloxPortable.exe`, `donasi.txt`, `popup.txt`, `roblox-logo.png`,
  `README-USER.txt`)
  - Lokasi: `~/workspace/your_files/RobloxPortable-v9-user.zip`, 147.524 byte
  - **MD5: `1974a4f106da5129e1395274e1beeb41`** (dihitung 13 Des 2026)
- Source: `RobloxPortable-v9-single.c` + `make_v9_single.py` di folder ini;
  exe staging `RobloxPortable-v9-single.exe`.

## Apa yang fix

- **v9:** hanya 1 `RobloxPortable` yang bisa jalan dalam satu waktu per PC
  (mutex). Buka dari mana pun (GameMenu/folder/copy lain), yang kedua
  langsung ditolak sebelum popup donasi. Sebelum v9 user bisa membuka
  2 bahkan 10 copy sekaligus. Kunci hardware tidak berubah (hanya mengatur
  timer/teks/popup donasi, bukan jalan/tidaknya launcher).
- **v8 (dibawa ke v9):** update tidak lagi pakai installer resmi
  (installernya no-op: mengira versi sudah terbaru lalu membuka app lama —
  terbukti 3 Des 2026). v8/v9 download 21 file zip versi baru langsung dari
  `setup.rbxcdn.com` (~160 MB) dan ekstrak otomatis ke folder portable.
  Kalau download/ekstrak gagal, versi lama tetap jalan dan update dicoba
  lagi saat dibuka berikutnya.
- Popup donasi 60 detik tiap buka (hardcode); `donasi.txt`/`popup.txt`
  hanya aktif kalau ada kunci hardware valid (1 kunci = 1 hardware).

## Cara pasang / pakai

- Buat Ade: tutup Roblox, rename exe lama jadi cadangan, copy
  `RobloxPortable.exe` dari zip single ke folder portable
  (mis. `F:\Game Online\RobloxMuse`), jalankan sekali, cek
  `RobloxPortable.log` ada `[setup] RobloxPortable v9`.
- Buat user: extract SEMUA isi zip user ke satu folder (jangan dipisah),
  jalankan `RobloxPortable.exe`, login di dalam client, main.
- Update pertama sesudah ada versi baru agak lama (download ~160 MB) —
  biarkan sampai selesai, jangan ditutup/dimatikan.
- Ganti link donasi contoh (`saweria.co/namamu`) di `donasi.txt` dengan
  link asli sebelum disebar; timer bawaan diubah pakai `UbahTimer.exe`
  (0–300 detik, 0 = popup tidak pernah muncul) — khusus Ade.

Detail: `README-ADE.txt` (zip single) dan `README-USER.txt` (zip user).

## Cara tes

Di 1 PC dulu:

1. Pasang v9, jalankan: Roblox terbuka, popup donasi 60 detik tampil,
   log menunjukkan `[setup] RobloxPortable v9`.
2. Selagi jalan, buka copy kedua (dari folder/GameMenu lain): harus
   langsung ditolak, tidak ada instance kedua, tidak ada popup kedua.
3. Tutup Roblox, buka lagi: harus jalan normal.
4. Kalau ada update versi Roblox: biarkan download selesai, cek log
   `[upd8] Update selesai via download langsung`, player versi baru jalan.
5. Catat hasil + log kalau gagal (`RobloxPortable.log` di sebelah exe).

## Yang gagal / jangan dipakai

- **JANGAN kasih zip single ke user.** `BuatKunci.exe`/`buat_kunci.py`
  berisi rahasia kunci hardware (siapa pun bisa bikin kunci sendiri) dan
  `UbahTimer.exe` bisa menghilangkan popup donasi. User hanya dapat zip user.
- Repo GitHub source (`vivcupu21/RobloxPortable`) WAJIB tetap private —
  source mengandung rahasia kunci hardware.
- Versi sebelum v9 jangan dipakai lagi: v7 ke bawah update-nya muter
  (installer no-op), v8 ke bawah bisa dibuka berkali-kali sekaligus.
- Jangan utak-atik folder `RobloxData` dan `WebView2Data`; jangan rename
  `RobloxPortable.exe`. Log/`version.json`/`RobloxPortable.player.txt`
  boleh dihapus, terbentuk lagi sendiri.
- Catatan hubungan paket lain: `Blog-Batch-Collection` memakai pola v9
  (single-instance, `--app`, protokol) dalam bentuk bat — exe v9 sendiri
  tidak diubah di sana. Roblox Sekali Klik v10 adalah jalur bat terpisah.

## Status tes live

- Per catatan yang ada: perilaku installer no-op terbukti 3 Des 2026
  (dasar fix v8), dan v9 dirilis 6 Des 2026 sebagai single-instance.
- **Tidak ada catatan tes live v9 di PC warnet** (hasil screenshot/log
  penerimaan) dalam dokumentasi yang dicek 13 Des 2026 — jadi statusnya
  **belum terkonfirmasi live**, bukan "sudah terbukti". Tes 1 PC sesuai
  langkah di atas sebelum disebar luas, lalu catat hasilnya di sini.
