# README-FIX — Video Studio

Inventarisasi 2026-12-13. File asli tidak diubah.

## Apa yang fix
Kumpulan tooling video lokal di VM (`~/workspace/video-studio/`, ±4,2 GB
per 2 Des 2026): Remotion (`remotion-shorts/`), HyperFrames (`hf-test/`),
ffmpeg, Blender, EffectCraft, rea-video, PixelFX, repo Three.js/GSAP,
Lemo-Opuscar, 11 agent skill di `agent-skills/`, dan proyek scene
`gym-cat-scene/` (README-FIX sendiri di folder itu).
Status terverifikasi lengkap ada di `STATUS-2026-12-02.md` — itu sumber
kebenarannya, README ini ringkasannya.

## Versi / md5 terakhir
- `STATUS-2026-12-02.md` md5 `badd7a6ec594264f276897468f3bcbca`.
- Versi tool per 2 Des 2026: HyperFrames CLI 0.10.8, ffmpeg 8.1.2,
  Blender 4.0.2, EffectCraft 0.26.0, rea-video 0.1.0, three 0.187.0,
  gsap 3.15.1. Test render Remotion + HyperFrames (720x1280) terverifikasi.

## Cara pakai
- Remotion: `cd remotion-shorts && npm run render`
- HyperFrames: wajib dua workaround VM — `TMPDIR=$HOME/workspace/video-studio/.hf-tmp`
  dan `HYPERFRAMES_BROWSER_PATH=` menunjuk chrome-headless-shell milik
  Remotion (perintah lengkap di STATUS-2026-12-02.md).
- rea-video: `rea-video/.venv/bin/rea-video <cmd>`
- PixelFX: `cd pixelfx && node tools/render.mjs ice/frost-nova --sheet`

## Cara tes
Render ulang test yang sudah terbukti: Remotion `remotion-shorts/out/test-short.mp4`
dan HyperFrames `hf-test/renders/`; cek hasil pakai ffprobe (720x1280).

## Yang gagal / jangan dipakai
- `STATUS.md` lama SUDAH BASI — jangan dipakai, pakai STATUS-2026-12-02.md.
- Lemo-Opuscar: skill terpasang tapi deps BELUM (download Playwright timeout);
  film belum bisa render. Jangan jalankan `setup.sh deps` lagi tanpa Ade minta retry.
- HyperFrames tidak bisa download browser sendiri di VM ini (stall) — selalu
  pakai workaround HYPERFRAMES_BROWSER_PATH di atas.
- Blender terpasang tapi belum pernah test render.
- media.generate_video 403 permanen di region ini; jalur video gerak =
  studio ini / Wan 2.2 / puppet, bukan tool itu.

## Status
Tooling siap pakai per verifikasi 2 Des 2026, kecuali Lemo-Opuscar (deps
tertahan). Aturan Shorts AAK_204 tetap: tema beda tiap kali, background
berwarna tidak didominasi hitam, ≥20 detik target ±30, teks beat + watermark AAK.
