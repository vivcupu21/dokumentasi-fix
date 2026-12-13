# README-FIX — Win10 Tweak Video (18 bat terpisah)

Dokumentasi fix/status per 13 Des 2026. File ini dokumentasi saja —
zip dan bat TIDAK diubah saat file ini ditulis, dan README-FIX.md
TIDAK ada di dalam zip (md5 zip di bawah tetap berlaku).

## Versi terakhir

- Paket: `Win10-Tweak-Video.zip` (10 Des 2026, tanpa nomor versi)
- Lokasi: `~/workspace/your_files/Win10-Tweak-Video.zip`
- Ukuran: 13.550 byte
- **MD5: `517a8c10fe28435eec66195282062e80`** (dihitung ulang 13 Des 2026, cocok catatan)
- Staging: `~/workspace/win10-tweak-video/` (18 bat `01-…` s.d. `18-…` +
  `CARA-PASANG.txt`)
- Isi zip: 18 bat yang sama + `CARA-PASANG.txt` (19 file).

## Apa yang fix / isi

- Isi video tweak Windows 10 (14 Okt 2016) dijadikan 18 bat TERPISAH,
  tidak digabung, atas perintah Ade "buatin yang di dalam vidio itu jadi
  file bat tapi terpisah jangan digabung". Nilai registry dicek ke sumber;
  yang tidak jelas di video tidak ditebak.
- Daftar: 01 desktop icons, 02 disable services, 03 disable scheduled
  tasks, 04 disable startup, 05 QoS bandwidth 0%, 06 logon policy,
  07 turn off Defender, 08 registry UIPI/audit, 09 taskbar small buttons,
  10 notifications off, 11 snap/multitasking, 12 UAC never notify,
  13 firewall, 14 power high performance, 15 visual effects best
  performance, 16 startup/recovery, 17 remote off, 18 hibernate off.
  Detail per file: `CARA-PASANG.txt`.
- Yang sengaja TIDAK dibuatkan bat: default apps (Windows mengunci pakai
  hash), unpin tile Start, Ethernet adapter Advanced (nilai di video tidak
  terbaca jelas), update driver monitor, ikon tray per-aplikasi (format
  biner), dan pagefile — di video pagefile ternyata TIDAK berubah
  (tetap System managed 1152 MB), jadi tidak ada bat-nya.
- Catatan jujur di paket: 06 classic logon/welcome screen adalah policy
  lama tanpa efek di Win10; 08 nilai UIPI/audit tidak ada efek
  terdokumentasi, disertakan apa adanya sesuai video.

## PERINGATAN — Defender / Firewall / Update mati

- Bat **02, 07, 13** mematikan **Windows Defender, Windows Firewall, dan
  Windows Update** (02 juga mematikan service Bluetooth/Hyper-V/Fax/dll;
  12 menurunkan UAC ke Never notify; 13 mematikan firewall Public total).
  Itu memang isi videonya (tweak performa 2016), tapi PC jadi tanpa
  pelindung. **Jangan jalankan di PC server.** Pikir dulu sebelum
  menjalankan ketiganya di PC mana pun; bat lain bisa dipilih satu-satu
  karena memang terpisah.
- Kalau service Defender gagal dimatikan, matikan dulu Tamper Protection
  di Windows Security (sesuai `CARA-PASANG.txt`).

## Cara pasang / pakai

1. Copy semua file ke 1 folder di PC (mis. Desktop).
2. Klik kanan tiap bat → **Run as administrator** (yang HKCU saja —
   01, 09, 10, 11, 15 — jalan biasa juga bisa).
3. Urutan 01 sampai 18, restart PC di akhir. Lewati bat yang tidak mau
   dipakai (terutama 02/07/13) — tidak wajib semua.

## Cara tes

Tes 1 PC dulu (PC client, BUKAN server):

1. Catat kondisi awal (Defender/Firewall/Update nyala, service jalan).
2. Jalankan bat satu-satu sesuai urutan, restart, cek efek tiap kelompok:
   ikon desktop, taskbar kecil, notifikasi mati, power plan, hibernate off
   (`powercfg /a`), dan — kalau 02/07/13 ikut dijalankan — status
   Defender/Firewall/Update benar-benar mati.
3. Cek fungsi warnet tetap normal: GameMenu, billing, game, jaringan/share.
4. Reboot lagi (diskless): pastikan tweak yang harus nempel tetap nempel
   atau memang harus dijalankan ulang tiap boot — catat mana yang mana.
5. Catat hasil per nomor bat sebelum disebar.

## Yang gagal / jangan dipakai

- **Jangan di PC server** (Defender/Firewall/Update mati = server terbuka).
- Jangan anggap 06 (classic logon) dan 08 (UIPI/audit) berpengaruh —
  sudah dicatat tidak ada efeknya di Win10.
- Tidak ada bat pagefile/default-apps/unpin-tile/ethernet-advanced —
  itu klik manual, jangan dicari di zip ini.
- Video sumber dari 2016: sebagian tweak bisa beda perilaku di build
  Win10 sekarang — itu alasan tes 1 PC dulu, bukan langsung semua client.

## Status tes live

- **BELUM DITES** di PC warnet (per 13 Des 2026). Belum ada bukti live
  per bat; statusnya baru "sesuai video + nilai registry dicek ke sumber".
