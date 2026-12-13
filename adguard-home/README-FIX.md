# AdGuard Home — Panduan Maksimal Warnet — README-FIX

Dokumentasi per 13 Desember 2026.

## Apa yang fix / isi panduan

`adguard-home-maksimal-warnet.md` (2 Des 2026): panduan blokir iklan, tracker, malware, porno, dan judol seketat mungkin di Jink.Net tanpa bikin game rusak. Isi final: tambah 3 blocklist HaGeZi (Multi PRO, Threat Intelligence Feeds, NSFW; URL dicek hidup 2 Des 2026), pertahankan AdGuard DNS filter + OISD Big + Judol Guard, hapus ABPindo, upstream DNS 1.1.1.1/1.0.0.1/8.8.8.8 parallel queries, cache 8 MB, DNSSEC OFF, safe search + parental control ON, dan perintah MikroTik agar semua DNS client lewat AdGuard (10.10.10.2) + opsi paksa port 53. Cara unblock domain game yang ke-block lewat Query log juga ada di panduan.

## File terakhir (md5 dihitung 13 Des 2026)

| File | md5 |
|---|---|
| `~/workspace/your_files/adguard-home-maksimal-warnet.md` (3.414 byte, 2 Des 2026) | `11a734ad1886f6b75d8c2891fd3ca6a6` |

## Cara pakai

Ikuti panduan urut dari atas: (1) backup `AdGuardHome.yaml` di box AdGuard dulu, (2) tambah 3 blocklist di `http://10.10.10.2:3000` → Filters → DNS blocklists, (3) DNS settings + General settings sesuai panduan, (4) jalankan perintah MikroTik satu-satu di Winbox → New Terminal, (5) client reconnect (PC: `ipconfig /release` lalu `/renew`; HP: disconnect/connect WiFi) supaya dapat DNS baru.

## Cara tes

Sesuai bagian "Cek hasil" di panduan: dashboard AdGuard harus menampilkan tiap PC warnet dan tiap HP hotspot satu-satu (bukan cuma gateway); buka `doubleclick.net` dan situs porno → harus ke-block; login Steam + Roblox, main 1 match → harus normal. Kalau masih kebaca IP gateway, client belum dapat DNS baru — reconnect lagi.

## Yang gagal / jangan dipakai

- ABPindo di level DNS hampir tidak berguna — hapus, jangan dipertahankan.
- DNSSEC jangan di-ON-kan (beberapa domain bisa gagal resolve).
- TIF itu 17 MB: kalau box AdGuard lemot/RAM kecil, lepas TIF dulu (PRO + NSFW + OISD sudah cukup) — jangan paksakan semua list.
- Peringatan panduan: kalau DNS cuma AdGuard, box mati = semua client tidak ada internet. DNS kedua gateway (192.168.1.1) lebih aman tapi sebagian query lolos blokir — pilih sadar, jangan asal.
- Kalau game/aplikasi rusak, jangan lepas list-nya: unblock domain spesifik dari Query log / allow rule `@@||domain^`.
- **Update v1.0.2 disarankan, belum konfirmasi** — jangan anggap panduan ini sudah mencakup perubahan v1.0.2 sebelum Ade konfirmasi update terpasang dan hasil tes ulang.

## Status tes live

Panduan selesai 2 Des 2026 (URL blocklist terverifikasi hidup saat itu). Belum ada konfirmasi tercatat bahwa semua langkah sudah diterapkan + lolos tes blokir/game di warnet, dan update v1.0.2 belum konfirmasi. Laporkan hasil tes di atas kalau sudah dijalankan.
