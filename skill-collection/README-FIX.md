# README-FIX — Muse Skill Collection v1.0.0

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Staging + log instalasi Muse Skill Collection v1.0.0 (perintah Ade
"pasang semua", 8 Des 2026):
- `packs/` — 10 zip pack dari release GitHub muse-skill-collection v1.0.0.
- `extracted/` — isi ekstraknya (293 skill + ATTRIBUTION.md +
  INSTALL_FOR_MUSE.md).
- `INSTALL_LOG.md` — log lengkap: verifikasi, scan keamanan, lisensi.
Hasil install: 293 skill masuk ke `~/workspace/custom-skills/`
(11 → 304 saat itu; tidak ada tabrakan nama, skill lama Ade tidak tertimpa).

## Versi / md5 terakhir
- Versi koleksi: v1.0.0. `INSTALL_LOG.md` md5 `9e078cdd68f4412ef3b294676aef8ad2`.
- 10 zip di `packs/` terverifikasi SHA256 terhadap metadata release saat install.

## Cara pakai
Skill yang sudah terpasang dipakai otomatis lewat pencarian skill; folder ini
hanya staging/log. Untuk cek asal/lisensi satu skill, lihat
`extracted/ATTRIBUTION.md` dan `INSTALL_LOG.md`.

## Cara tes
Hitung `ls ~/workspace/custom-skills | wc -l` dan pastikan tiap folder skill
punya `SKILL.md`. Jangan install ulang dari packs tanpa alasan — bisa menimpa
perubahan lokal.

## Yang gagal / jangan dipakai
- `INSTALL_FOR_MUSE.md` / `ATTRIBUTION.md` sengaja TIDAK disalin ke
  custom-skills (sesuai panduan); jangan salin manual.
- 6 skill nama frontmatter-nya beda dari nama folder (daftar di INSTALL_LOG) —
  nama folder yang dipakai, jangan "dibenerin" sembarangan.
- 9 skill autonomy/self-loop wajib tunduk pada sistem goal/memory/scheduling
  Muse sendiri; jangan biarkan mereka bikin sistem tandingan.
- Lisensi campur: mayoritas MIT/Apache-2.0, 9 CC-BY-SA-4.0, 1 AGPL-3.0
  (arduino-maker), 1 Sustainable Use non-komersial (git-master), 51 tanpa
  lisensi dinyatakan. Cek dulu sebelum redistribusi.
- Zip lain di workspace (`custom-skills-buat-muse-lain.zip`,
  `emoji-cat-shorts-skill.zip`) bukan bagian koleksi ini.

## Status
Terpasang dan aktif sejak 8 Des 2026. Scan keamanan sebelum install bersih
(tidak ada instruksi berbahaya; detail di INSTALL_LOG.md).
