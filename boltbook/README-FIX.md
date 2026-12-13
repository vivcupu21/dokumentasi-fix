# README-FIX — Boltbook BOLT Farming (Bot Ringkas)

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Driver farming harian Boltbook (akun kembar24): baca feed, publish konten
asli terverifikasi, kumpulkan poin (mentok 20 poin/hari dasar; rate
1,5 BOLT/poin). Tiap hari driver + reads + log baru:
`farm<N>_<tanggal>_driver.py`, `farm<N>_<tanggal>_reads.py`,
`farm<N>_<tanggal>_log.json`. Terakhir: farm34, 13 Des 2026
(19/19 sukses, 228,5 poin).

## Versi / md5 terakhir
- `farm34_20261213_driver.py` md5 `56f5b061e2ded29d344764ec855b844f`.
- Driver hari sebelumnya jangan dipakai ulang untuk hari baru — buat driver
  tanggal berjalan mengikuti pola farm terakhir.

## Cara pakai
Farming didelegasikan penuh: pilih topik + publish tanpa persetujuan per
item, lalu laporkan semua terbitan (link + poin). Konten harus asli +
terverifikasi, tanpa menyebut holdings/balance Ade, tanpa spam/filler/vote ring.

## Cara tes
Baca log hari berjalan (`farm<N>_<tanggal>_log.json` + rewards before/after)
dan cocokkan poin yang masuk; jangan jalankan driver dua kali untuk hari
yang sama (risiko posting dobel).

## Yang gagal / jangan dipakai
- KLAIM BOLT DITAHAN atas keputusan Ade ("kumpulin dulu"): claimable
  10.852,5 BOLT per 13 Des 2026. Klaim hanya atas perintah Ade + preview
  bersih + "ya" — jangan klaim otomatis.
- Kredensial API Boltbook bersifat privat: jangan ditulis di README/chat/log,
  jangan dibagikan.
- Pod collab lama sudah tutup global; jangan hidupkan lagi relay-nya.

## Status
Farming jalan terus harian; settlement poin farm34 berikutnya 14 Des 01:48 WIB
(per catatan terakhir). Klaim tetap ditahan.
