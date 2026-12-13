# README-FIX — YT Downloader (Jink.Net)

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Aplikasi Windows download YouTube jadi MP4 atau MP3: paste link (video
biasa/Shorts/youtu.be, bisa banyak link satu per baris), pilih mode +
kualitas (video Terbaik/1080p/720p/480p/360p; MP3 320/192/128 kbps),
klik Download, hasil masuk folder "Download" di sebelah aplikasi.
Isi paket: `YTDownloader.exe` (C++ Win32 static) + `yt-dlp.exe` +
`ffmpeg.exe` + source `YTDownloader.cpp`. Detail pemakaian di `README.md`
folder ini.

## Versi / md5 terakhir
- `YTDownloader.exe` md5 `49ff38fa23781ddacc4a66a31bbbe9a0`.
- `YTDownloader-lengkap.zip` md5 `22a796604405c50397700346b7afe58b`
  (identik dengan salinan di `~/workspace/your_files/`).
- yt-dlp di paket: 2026.11.23.

## Cara pakai
Ekstrak zip, jalankan `YTDownloader.exe`. Kalau YouTube minta login
("Sign in to confirm you're not a bot"), centang "Pakai login YouTube di
Chrome" (syarat: pernah login YouTube di Chrome di PC yang sama).
Klik "Update yt-dlp" sesekali karena YouTube sering berubah.

## Cara tes
Di PC Windows: download 1 Shorts sebagai MP4 720p dan 1 video sebagai MP3,
cek file hasil di folder Download bisa diputar. (Belum ada catatan tes
warnet di folder ini — anggap belum teruji di PC Ade sampai dia coba.)

## Yang gagal / jangan dipakai
- Ketiga exe (YTDownloader + yt-dlp + ffmpeg) wajib tetap satu folder,
  jangan dipisah/dipindah sendiri-sendiri.
- Playlist: yang ke-download cuma 1 video dari link itu, bukan se-playlist.
- Buat pemakaian pribadi; jangan sebarkan ulang konten orang lain.

## Status
Paket lengkap siap kirim (zip + exe di your_files). Menunggu tes Ade di PC
Windows kalau mau dipastikan jalan di warnet.
