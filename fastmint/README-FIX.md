# README-FIX — Fastmint (Toolkit Mint FCFS)

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Toolkit mint/claim FCFS dari Binance Agentic Wallet (baw) di BSC:
`recon.sh`/`recon.js` (recon cepat: kontrak, fungsi mint, waktu mulai,
simulasi eth_call), `fire.js` (tembak tepat saat buka), `lib.js`,
log + lock anti-dobel di `runs/`. Panduan lengkap + rel pengaman di
`SKILL.md` folder ini — baca itu sebelum menjalankan apa pun.

## Versi / md5 terakhir
- `fire.js` md5 `ea86c78421cc6866299a15bff08eea4a`.
- `recon.js` md5 `fee5d0caa109c2fec9a63f77170ddc6d`.

## Cara pakai
1. Recon: `cd ~/workspace/fastmint && ./recon.sh <url-situs>`
   (tambah `--contract 0x...` kalau CA sudah tahu).
2. Fire (background): `node fire.js --to 0x... --sig "claimFreeShare()" --start 23:00`
   — untuk mint terjadwal, jadwalkan job 2–3 menit SEBELUM buka; worker
   memantau jam chain dan menembak begitu startTime lewat.
3. Free mint terverifikasi (value 0, gas saja) langsung ditembak tanpa
   ringkasan/tunggu "ya" (perintah tetap Ade); yang berbayar selalu skip
   kecuali Ade menyebut nominal eksplisit (`--value` + `--maxValue`).

## Cara tes
`node fire.js ... --dry` — rehearsal penuh termasuk preview baw, berhenti
sebelum execute. Sim sebelum buka yang revert `NotStarted` itu normal;
`SoldOut`/`FreeGone`/`AlreadyTaken` = berhenti dan lapor.

## Yang gagal / jangan dipakai
- Satu broadcast saja: lock di `runs/` menolak to/data/value yang sama.
  Jangan hapus lock / retry otomatis setelah execute (termasuk saat revert)
  tanpa perintah baru eksplisit dari Ade.
- Jangan akali blokir risiko Binance (351803) / flag RISK / perubahan
  allowance di preview — berhenti dan lapor.
- Jangan jalankan `baw auth signin` otomatis; sesi putus = berhenti, minta Ade.
- Calldata jangan pernah diketik manual: generate via script, arg uint256
  tepat 64 hex char, assert panjang total. Setelah eksekusi, baca event log
  + getter on-chain dan cocokkan harga/amount sebelum lapor sukses.
- baw ada di `~/workspace/baw-cli/node_modules/.bin/baw`, bukan di PATH.

## Status
Toolkit aktif dipakai untuk free mint FCFS. Rel pengaman on-chain Ade
(`~/workspace/safety-rails.md`) tetap berlaku di atas README ini.
