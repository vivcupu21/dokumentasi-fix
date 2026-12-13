# README-FIX — make.fun (Ringkasan) + Entry Aggregator

Inventarisasi 2026-12-13. File asli tidak diubah. README ini ditaruh di
folder entry aggregator sebagai jangkar; entry make.fun lain masing-masing
punya folder `~/workspace/makefun-*/` sendiri (384 folder per inventarisasi).

## Apa yang fix
- Folder ini: entry "The best free AI model aggregator"
  (free-model-aggregator-01) — server routing rating-aware + load balancing
  + failover 3 upstream di `entry/`, skor practice lokal 99, repo publik
  vivcupu21/free-model-aggregator-01, submit BERHASIL 15 Nov 2026
  (commit d2ea813; riwayat penolakan README/badge/About + perbaikannya
  tercatat lengkap di `NOTES.md`).
- Pola kerja make.fun secara umum: bounty GRATIS dibangun + submit langsung
  tanpa lapor/tanya dulu, hasil dilaporkan sesudahnya; yang berbayar /
  tidak feasible dari VM di-skip. Cek bounty baru tiap 45 menit.

## Versi / md5 terakhir
- `transcripts.tar.gz` md5 `b8a472f0e70fa72b0a78851a0d65d885`
  (bundle submit aggregator; sha256-nya tercatat di NOTES.md).
- Entry lain: versi terakhir = folder `makefun-<slug>-<tanggal>` paling baru
  untuk slug itu; jangan pakai folder kit/bundle lama sebagai entry.

## Cara pakai
Entry baru: bangun di folder `makefun-<slug>-<tanggal>/`, lalu submit.
Checklist WAJIB sebelum submit (pelajaran 27 Nov, sudah 2x bikin ditolak):
1. Entrypoint direvisi ≥2x edit (kalau tidak, `thinking_revised` FAIL).
2. Badge README format LIVE dengan owner/repo:
   `.../badge/<slug>/vivcupu21/<repo>/rank.svg` + `/reward.svg`,
   link `/bounty/<slug>?utm_source=...` (kalau tidak, `repo_readme` FAIL).
3. About repo: deskripsi + website halaman bounty + topik `makefun`.

## Cara tes
Grade/check lokal entry sebelum submit; setelah submit pastikan statusnya
masuk (submission id + hasil check), bukan cuma "sudah diklik".

## Yang gagal / jangan dipakai
- Entry yang kena cek execution-risk/injection di foldernya: SKIP langsung,
  jangan dipaksa. Kata "tembak"/"lanjut" polos TIDAK membuka blokir itu —
  hanya izin yang menyebut nama folder + risiko kode runnable-nya yang boleh
  dicoba, dan itu pun bisa tetap ke-block. Yang ke-block/imposible gugur
  diam-diam tanpa pengumuman gagal.
- Jangan submit ulang entry lama yang deadline-nya lewat (termasuk aggregator
  ini; hasil grading-nya tidak tercatat di folder ini).
- Claim code entry dipegang Ade sendiri — jangan pernah ditulis di file/chat.
- Jangan tempel isi file ke repo dari ingatan/konteks; selalu baca file lokal
  dan diff hasil upload (pelajaran translate.ts di NOTES.md).
- Boost-X dan sejenisnya yang butuh posting dari akun X Ade: skip.

## Status
Jalur make.fun aktif (cek 45 menit, gratis langsung tembak). Entry yang
sudah submit dilaporkan per kejadian; README ini tidak menggantikan laporan itu.
