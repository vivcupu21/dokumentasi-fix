# Dashboard Monitoring PC Klien — README-FIX

Dokumentasi per 13 Desember 2026. Folder proyek ada: `~/workspace/your_files/monitoring-pc-klien/` (goal: `monitoring-pc-klien-jink-net-dashboard`).

## Apa yang fix / isi final

`monitoring-pc-klien.html` (7 Des 2026): dashboard monitoring PC klien Jink.Net sebagai **preview standalone satu file HTML dengan data contoh** — grid PC, Kasir POS, Manajemen PC, Data Member, Paket & Tarif, F&B, Katalog Game, Statistik, Log Transaksi, Kelola Operator, Pengaturan. Ini tampilan/preview untuk menilai layout dan fitur, BUKAN sistem live: koneksi nyata butuh agent kecil di tiap PC + server.

Catatan garis keturunan: preview ini kemudian jadi dasar penggabungan dashboard+billing ke GameMenu v33.48 (folder `~/workspace/gamemenu-billing-v34/`, zip server/client terpisah) — itu proyek berbeda, jangan dicampur dengan file preview ini.

## File terakhir (md5 dihitung 13 Des 2026)

| File | md5 |
|---|---|
| `monitoring-pc-klien.html` (92.291 byte, 7 Des 2026) | `6ef498fab54f2ec9bd003f74cc516bba` |

## Cara pakai

Buka `monitoring-pc-klien.html` di browser (klik 2x / seret ke Chrome). Jelajahi menu-menu di atas untuk menilai tampilan. Angka/PC yang tampil adalah data contoh — jangan dipakai untuk operasional kasir/billing sungguhan.

## Cara tes

Buka di Chrome ukuran layar kasir: cek grid PC terbaca, semua menu (Kasir, Manajemen PC, Member, Paket & Tarif, F&B, Katalog Game, Statistik, Log, Operator, Pengaturan) bisa dibuka tanpa error/tampilan pecah, dan tidak ada teks overflow. Catat menu/fitur yang mau diubah sebelum digabung ke sistem live.

## Yang gagal / jangan dipakai

- Jangan anggap data contoh sebagai data PC/kasir nyata; file ini tidak terhubung ke PC klien mana pun.
- Jangan pakai preview ini sebagai billing live — jalur live-nya adalah gabungan GameMenu v33.48+billing (belum tes live juga, tes bertahap server + 1 client dulu, jangan jalankan lama+baru bersamaan).
- Jangan edit file ini untuk fitur live (agent/server) tanpa keputusan Ade; perubahan tampilan preview dan sistem live harus tetap terpisah jelas.

## Status tes live

Preview selesai 7 Des 2026. TIDAK live/tidak terhubung ke PC warnet. Status live menunggu keputusan Ade soal jalur agent+server / hasil tes gabungan billing.
