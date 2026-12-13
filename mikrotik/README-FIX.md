# MikroTik Jink.Net v4 — README-FIX

Dokumentasi per 13 Desember 2026.

## Apa yang fix

`jinknet-300M-100M-v4.rsc`: Simple Queue + PCQ SAJA (tanpa Queue Tree/mangle) untuk paket 300M/100M. Total dibatasi 285M down / 95M up (95% dari 300/100, supaya antrean tidak numpuk di modem ISP). Warnet per-PC 50M down / 10M up prioritas 2; hotspot per-user 10M down / 3M up prioritas 5 (di bawah warnet). Script sekalian menghapus queue v3 lama supaya tidak tumpang tindih, dan tipe PCQ dibuat dengan cek duplikat (aman diulang). Alasan desain ada di komentar kepala file: Queue Tree + mangle tutorial klasik itu ROS v6/port game lama, tidak cocok buat Roblox di ROS 7 (UDP ephemeral).

## File terakhir (md5 dihitung 13 Des 2026)

| File | md5 |
|---|---|
| `jinknet-300M-100M-v4.rsc` (5.986 byte, 23 Nov 2026) — YANG DIPAKAI | `b5ea37b6c471f838fb1354de71da9b03` |
| `jinknet-300M-100M-v3.rsc` — jangan dipakai | `fa0997044f8e43eed74baa7f784c5f65` |

## Cara pakai

Ade memasukkan sendiri ke router — TIDAK ada remote dari Muse.

1. Ukur speedtest dulu; kalau total nyata beda jauh dari 300/100, sesuaikan angka total di file sebelum import.
2. FASTTRACK HARUS MATI, kalau nyala Simple Queue tidak jalan. Cek: `/ip firewall filter print where action=fasttrack-connection` (baris mematikannya ada di file, masih dikomentari — hapus tanda `#` kalau sudah dicek).
3. Pilih satu: (A) upload `.rsc` via WinBox > Files lalu di Terminal `/import jinknet-300M-100M-v4.rsc`, atau (B) copy semua isi file, paste di New Terminal WinBox.
4. Jangan isi rate-limit di profil hotspot (double-limit dengan queue, hasilnya sulit ditebak).
5. Format `max-limit`/`limit-at` = upload/download, jangan kebalik.
6. Cara hapus/rollback: `/queue simple remove [find name~"JinkNet-"]` lalu `/queue type remove [find name~"jink-pcq-"]`.

## Cara tes

Setelah import: `/queue simple print` dan `/queue type print where name~"jink-pcq-"` (sudah ada di akhir script) → speedtest dari 1 PC warnet (target ±50M/10M) dan 1 HP hotspot (±10M/3M) → speedtest bersamaan beberapa PC, total tidak lewat ±285M/95M → main game (Roblox) cek latency stabil saat PC lain download.

## Yang gagal / jangan dipakai

- v2 (`jinknet-300M-100M-v2.rsc`/`.txt`, hasil `build_rsc.py` dari spreadsheet EGA) dan v3 — JANGAN diimport lagi; queue tumpang tindih untuk subnet sama = limit ganda. Baris penghapus queue v2 ada di file v4 tapi masih dikomentari, aktifkan hanya kalau v2 memang masih terpasang.
- `limit-300M-100M.rsc` dan `jinknet-perpc-50M-fix.rsc` — file lama/parsial, jangan dicampur dengan v4.
- IdlePay DILARANG di PC warnet (perintah Ade; pernah ada insiden port-scanner). Jangan pasang.
- Jangan import saat warnet ramai tanpa memberi tahu; perubahan queue langsung terasa ke klien.

## Status tes live

v4 adalah versi current menurut catatan, dimasukkan Ade sendiri tanpa remote. Belum ada konfirmasi hasil tes live (angka speedtest/latency sesudah import) yang tercatat di folder ini — laporkan hasil tes di atas kalau sudah dijalankan.
