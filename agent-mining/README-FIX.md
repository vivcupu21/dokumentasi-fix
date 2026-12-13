# README-FIX — Agent Mining AMNC (Bot Ringkas)

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Miner AMNC harian: `mine_day.py` (solver `amnc_solve` dari `amnc_solve.c`),
skrip resume per hari (`resume_day<N>.py`, terakhir `resume_day32.py`
13 Des 2026), cek chain read-only `chain_check.py` +
`chain_check_state.json`, log + nonce di `runs/`. Target 50.000 AMNC/hari
(2.500 per proof).

## Versi / md5 terakhir
- `mine_day.py` md5 `11999f7008368894d64d7cc1e878f0c4`.
- Skrip resume terbaru: `resume_day32.py` (13 Des 2026).

## Cara pakai
Jalan lewat jadwal harian yang sudah ada; resume hari berjalan pakai
`resume_day<N>.py` untuk hari itu, bukan mengulang dari nol. Cek saldo/lane
pakai `chain_check.py` (read-only).

## Cara tes
Baca log terakhir di `runs/` (mis. `mine_20261213_1628.log`,
`resume_day32.log`) dan `chain_check_state.json`; cocokkan total harian
50.000, bukan cuma angka per proof.

## Yang gagal / jangan dipakai
- Jangan jalankan miner/resume dua kali untuk hari yang sama tanpa cek
  log+nonce dulu (risiko kerja dobel).
- AMNC BELUM BISA DIJUAL: hook kontrak memblokir penjualan; saldo terakhir
  tercatat 1.532.500 AMNC (day-31) — jangan janjikan nilai jual apa pun.
- Akhir season diperkirakan ±26 Des 2026 16:00 WIB (estimasi, tidak ada
  getter on-chain); jangan anggap tanggal itu pasti.
- Sesi wallet Binance putus = mining berhenti; jangan signin otomatis.

## Status
Mining jalan harian sampai season berakhir (estimasi 26 Des 2026).
Lapor hanya kalau lane/season/saldo/hook berubah.
