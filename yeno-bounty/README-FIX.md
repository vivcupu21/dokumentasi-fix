# README-FIX — YeNo Bug Bounty Recon

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
- `RECON.md` — laporan recon fase 1 (read-only, 28 Nov 2026) untuk bounty YeNo
  ($10.000 USDC pool, yeno.market): prediction market + perps Solana +
  Polymarket builder. Isi: ringkasan platform, scope, stack, kontrak,
  alur akun/uang, permukaan serangan, kandidat temuan.
- `raw/` — bahan mentah recon (app.js, home.html, sitemap, llms.txt, dll).

## Versi / md5 terakhir
- `RECON.md` md5 `4a3837152e10be82ff0912452b258c53` (22.095 byte, 28 Nov 2026).

## Cara pakai
Baca `RECON.md` dari atas; bagian scope (§2) wajib dibaca sebelum langkah apa pun.
Fase 2 (verifikasi temuan + draf laporan) hanya jalan setelah ada balasan scope
resmi dari pihak YeNo.

## Cara tes
Tidak ada yang perlu dijalankan. Cek kesegaran: bandingkan isi RECON dengan
situs live — data recon per 28 Nov 2026, bisa sudah berubah.

## Yang gagal / jangan dipakai
- TIDAK ADA halaman scope resmi saat recon (tidak ada /security, security.txt,
  severity table). Jangan testing aktif / exploit / PoC sebelum scope dikonfirmasi.
- `yenomarket.live` tampak situs tiruan/claim-scam — jangan disentuh.
- `yeno.pro` produk lain, bukan YeNo yang ini.
- Indonesia (ID) ada di daftar region-block client-side; jangan uji bypass geo
  tanpa scope tertulis.
- Gmail Ade sudah diputus dari Muse (29 Nov 2026); balasan YeNo disampaikan
  Ade sendiri. Jangan cek/kirim email tanpa perintah eksplisit Ade.

## Status
Fase 1 selesai. Email konfirmasi scope sudah dikirim 28 Nov 2026; fase 2
menunggu balasan mereka. Belum ada akun, submit, KYC, atau transaksi apa pun.
