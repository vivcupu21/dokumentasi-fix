# README-FIX — GameMenu Billing v33.48 (+Monitoring)

GameMenu v33.48 + billing per PC (paket/open) + dashboard monitoring web.
Folder proyek: `~/workspace/gamemenu-billing-v34/`.
Dokumen pendamping: `CARA-PASANG.txt` (langkah pasang lengkap),
`BUILD_LOG.md` (keputusan desain + hasil build), `API.md` (kontrak API).
Terakhir diperbarui: 13 Des 2026.

> Ini cabang terpisah dari GameMenu umum/penjaga 1-game
> (`~/workspace/gamemenu-github/`, v33.57) dan dari GameMenu+
> (`~/workspace/gamemenu-chat-gabung/`). Penjaga 1-game v33.57 TIDAK
> ada di build billing ini; chat TIDAK ada di dashboard ini (chat tetap
> Chat-JinkNet terpisah). Jangan campur exe antar cabang.

## Versi terakhir

| Item | Nilai |
|---|---|
| Versi | **v33.48+Billing** (build 8 Des 2026) |
| Zip server | `GameMenuServer-v33.48-billing.zip`, md5 `b390464f66863002415a05c1adcba8a6` |
| Zip client | `GameMenuClient-v33.48-billing.zip`, md5 `8b7fe18d075830f9f08ced8702040e5d` |
| Lokasi zip | folder ini + salinan di `~/workspace/your_files/` (md5 sama, diverifikasi 13 Des 2026) |
| Source | `build/GameMenu-v33.48-billing.cpp` (basis source v33.48, md5 basis `c5a3f584d3e1e6f5393fed234c2ece7a`) |
| Dashboard | `http://192.168.1.2:18901` (IP server warnet; sesuaikan kalau IP server beda) |
| Port | 18899 TCP game/menu, 18901 HTTP dashboard+API, 18900 dipakai Chat-JinkNet (jangan dipakai) |

## Apa yang ada / fix di build ini

- Server HTTP port 18901 menyajikan `dashboard.html` + 19 route API JSON
  (18 dipakai dashboard; `node --check` JS dashboard OK, path fetch
  dicocokkan statis ke route C++).
- 9 tabel SQLite baru di `games.db` yang sama: paket, sesi, kasir,
  member, fnb, operator, utang, pengaturan, pc_state. Dibuat otomatis
  saat pertama jalan; `games.db` TIDAK disertakan di zip (mulai kosong,
  0 game — katalog diisi dari server seperti biasa).
- Client lapor program yang jalan tiap 3 detik (PROGS: exe |
  FileDescription | judul window — Chrome kebaca "Google Chrome" +
  judul tab). Nama PC dari `Data\pc-nama.txt` format `IP=nama`, dibaca
  fresh tanpa restart server.
- Gerbang sesi: game tidak bisa dibuka kalau tidak ada sesi aktif buat
  PC itu (operator mulai sesi dulu dari dashboard). Server tidak
  terjangkau = fail-open, game jalan seperti biasa.
- TIMEUP dicek client tiap ~30 detik: sesi paket habis → dialog
  "Waktu habis" di client. **Game yang sedang jalan TIDAK dimatikan**
  (beda dari CyberIndo yang mengunci PC — perilaku kunci vs dialog
  masih keputusan terbuka, belum dipilih Ade).
- Tarif seed dari demo dashboard: 1 jam Rp5.000, 2 jam Rp9.000,
  3 jam Rp12.000, 5 jam Rp18.000, Paket Malam Rp25.000, VIP
  8.000/20.000/30.000; open Rp5.000/jam (dibulatkan ke atas).
  Semua bisa diubah dari dashboard tanpa rebuild.
- Buku Utang tetap di `Data\utang.txt` (sumber utama, dialog GameMenu
  tidak berubah); tabel SQLite `utang` cuma cermin buat dashboard.
  Bayar utang via API cocok semua kolom kunci (bukan nama+barang saja)
  supaya tidak salah bayar barang yang sama dibeli 2x.
- Compile bersih 0 error 0 warning (MinGW g++ -O2 -mwindows; client
  + `-DGAMEMENU_CLIENT`). TIDAK static-link: 3 DLL
  (libgcc_s_seh-1, libstdc++-6, libwinpthread-1) wajib di sebelah exe.

## Cara pasang / pakai

Ringkas — langkah penuh di `CARA-PASANG.txt`:

1. Server (192.168.1.2): copy semua isi `Server\` ke folder server
   (mis. `D:\GameMenuServer\`), klik kanan
   `AllowFirewall-GameMenuServer.bat` → Run as administrator
   (buka TCP 18899 + 18901), jalanin
   `GameMenuServer-v33.48-billing.exe`. Status bar: "Server aktif:
   port 18899". `dashboard.html` WAJIB di sebelah exe server.
2. Isi `Data\pc-nama.txt` (`IP=nama`, mis. `192.168.1.4=PC 01`) —
   langsung berlaku tanpa restart.
3. Client (tiap PC): copy isi `Client\`, cek `server=192.168.1.2`
   di `Data\tampilan.txt`, jalanin client exe. Status bar: "Siap.
   N game dari server 192.168.1.2:18899."
4. Operator: buka `http://192.168.1.2:18901` → modul Monitoring →
   klik kartu PC → isi nama user + pilih paket/Open → Mulai.
   Berhenti/pindah PC/kunci-perbaikan dari kartu PC yang sama;
   kasir F&B + bayar utang dari modul Kasir/Log.

## Cara tes (live, di warnet)

1. Server nyala, status bar benar, dashboard kebuka dari PC lain satu LAN.
2. Kartu PC tampil dengan nama dari `pc-nama.txt` + program yang jalan
   (buka Chrome di client → kartu menunjukkan Google Chrome + judul tab,
   update ~3 detik).
3. Tanpa sesi aktif: klik game di client harus ditolak gerbang sesi.
   Mulai sesi paket pendek dari dashboard → game bisa dibuka, hitung
   mundur jalan di kartu PC.
4. Biarkan sesi habis: dialog "Waktu habis" muncul di client (≤~30 detik
   sesudah habis), game yang jalan tidak dimatikan, sesi belum dibayar
   jadi utang di modul Log.
5. Berhenti manual (Tunai/QRIS/Saldo Member/Belum bayar), pindah PC
   (sisa waktu ikut), kunci/perbaikan — cek satu-satu.
6. Matikan server: client tetap bisa buka game (fail-open).

## Status tes live

- **BELUM PERNAH diuji live.** Exe Windows tidak bisa jalan di VM Linux;
  yang terverifikasi cuma compile bersih, `node --check` dashboard, dan
  pencocokan statis route fetch vs C++. Runtime API vs dashboard belum
  teruji end-to-end.
- Tes live = Ade di PC warnet, bertahap server + 1 client dulu.
  Jangan klaim billing jalan sebelum ada hasil tes itu.

## Yang gagal / jangan dipakai

- Jangan pasang exe billing ini di instalasi GameMenu umum v33.57 atau
  GameMenu+ (dan sebaliknya) — cabang beda, fitur beda.
- Jangan hapus/pindah 3 DLL dan `dashboard.html` dari sebelah exe.
- Jangan pakai port 18900 buat apa pun di sini (Chat-JinkNet).
- `dashboard-simple.html` di folder ini adalah varian dashboard sederhana
  terpisah (grid PC/paket/log/utang) — bukan yang di dalam zip; zip
  berisi `dashboard.html` penuh. Jangan tertukar saat pasang.
- Perilaku sesi habis masih dialog saja; jangan janjikan kunci PC ala
  CyberIndo sebelum Ade memilih dan itu dibangun+diuji.
