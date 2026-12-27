# segment-zero-skill-pack — arsip pribadi

Repo privat untuk menyimpan salinan paket **Coded Shorts – Segment Zero style** (v1.2.0)
yang dibeli, plus panduan €69 dan demo videonya. Isinya apa adanya dari ZIP asli,
tanpa modifikasi.

Milik satu orang (pembeli). Bukan untuk dibagikan, bukan untuk di-clone orang lain.
Lihat `segment-zero-style/LICENSE.md` — lisensinya "one purchase, one person".

## Struktur

| Path | Isi |
|---|---|
| `segment-zero-style/` | plugin Claude Code: `.claude-plugin/`, 7 skill di `plugin/skills/`, engine three.js (~250 modul), look_pack 32 gambar |
| `segment-zero-style/demo/` | `demo-shot.mp4` (4,63 s) dan `golden-spike.mp4` (17,43 s) patokan kualitas |
| `GUIDE.md` | panduan teks versi €69 (128 KB) |
| `MISSING.md` | catatan tiga item tier €69 yang tidak ikut di ZIP (Studio, video course, PDF) |

## Install plugin

```
/plugin marketplace add <path-ke>/segment-zero-skill-pack/segment-zero-style
/plugin install segment-zero-style@segment-zero-style
```

Fallback: copy 7 folder dari `plugin/skills/` ke `~/.claude/skills/`.

## Syarat render

- Claude Code, Node.js ≥ 20, ffmpeg (libx264 + aac + loudnorm), Python ≥ 3.11, Chrome
- **three@0.170.0** dipatok — versi lebih baru gagal dengan
  `ERROR: 'unpackRGBAToDepth' : no matching overloaded function found`
- ~20 GB disk

## Render episode contoh

```
node tools/new-episode.mjs my-film --example golden-spike
node tools/render.mjs episodes/my-film/index.html --q "s=1" --out out/my-film.mp4 --t0 0 --t1 17.43
```

`s=1` preview cepat (~0,25 s/frame), `s=2` kualitas final (~4,5 s/frame).
