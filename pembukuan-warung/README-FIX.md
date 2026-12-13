# README-FIX — Pembukuan Warung (Preview)

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Preview web aplikasi pembukuan warung untuk Jink.Net: ringkasan hari ini
(penjualan, pengeluaran, laba bersih, piutang), grafik arus kas 7 hari,
form catat transaksi (penjualan/pengeluaran/utang), buku utang pelanggan,
dan riwayat transaksi yang bisa difilter. Isi awalnya data contoh warung
kelontong.
- Sumber halaman: `~/workspace/ts-spaces/pembukuan-warung/index.html`
  (slug `pembukuan-warung`, static, entry `index.html`).
- Folder goal ini (`goals/pembukuan-warung-preview/`) hanya berisi GOAL.md;
  folder `files/` kosong — tidak ada file kiriman terpisah.

## Versi / md5 terakhir
- `index.html` md5 `d2ed083283474c690ee53d6667c0c016` (33.333 byte, 30 Nov 2026).
- Tidak ada nomor versi; ini preview, bukan rilis permanen.

## Cara pakai
Buka preview-nya, coba catat transaksi lewat form, lihat ringkasan + grafik
+ buku utang berubah. Semua tombol dan hitungan di halaman berfungsi.

## Cara tes
1. Catat 1 penjualan, 1 pengeluaran, 1 utang — cek ringkasan hari ini berubah.
2. Filter riwayat per jenis (Semua/Penjualan/Pengeluaran/Utang).
3. Refresh halaman — data kembali ke data contoh (memang begitu, lihat bawah).

## Yang gagal / jangan dipakai
- PREVIEW SAJA: catatan hanya tersimpan selama halaman terbuka, hilang saat
  refresh/tutup. Jangan dipakai mencatat keuangan beneran.
- Data di dalamnya data contoh, bukan data warung asli.
- Jangan hand-edit bundle di `ts-spaces/pembukuan-warung/.space-build/`;
  perubahan lewat jalur web-artifact builder.

## Status
Preview selesai sejak 30 Nov 2026. Versi permanen (data tersimpan beneran)
menunggu feedback Ade — belum dibangun.
