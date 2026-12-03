# Art

Sources for the six wallpapers in `backgrounds/`. The first four were made for this theme by
Parker Brown with ChatGPT on 2026-10-19, at 1672×941. The last two are public-domain photographs
of Byzantine works from Wikimedia Commons, added 2026-12-03; the files here are byte-identical to
the Commons originals (SHA-1 below).

| Wallpaper | Source |
|---|---|
| `1-the-meek-warrior.webp` | `the-meek-warrior.png` |
| `2-the-cell.webp` | `the-cell.png` |
| `3-the-lamp.webp` | `the-lamp.png` |
| `4-praus.webp` | `praus.png` |
| `5-anastasis.webp` | `chora-anastasis.jpg` — the Anastasis fresco, parekklesion of the Chora Church, Istanbul, about 1315–1321. Photographed by GunnarBach, public domain. https://commons.wikimedia.org/wiki/File:Chora_Anastasis1.jpg (2288×1712, SHA-1 `49677d9d2441bfa9224dc128d300dc1e0ad7a650`) |
| `6-pantocrator.webp` | `sinai-pantocrator.jpg` — Christ Pantocrator, encaustic icon, 6th century, Saint Catherine's Monastery, Sinai. Public domain, scanned from K. Weitzmann, *Die Ikone*. https://commons.wikimedia.org/wiki/File:Christ_Icon_Sinai_6th_century.jpg (801×1528, SHA-1 `1ab1bb02681b5048327e8a1c2915b7906169dbe1`) |

## One repair

In the knight's source, the round window under the cross lets in light shaped like a skull. The
shipped wallpaper paints that shape out: the glyph is covered with the wall's own stone colour
and a plain lit disc in the window's sky colour takes its place, about 400 pixels of the
original. `the-meek-warrior.png` is kept exactly as made.

## The grade

Each image is upscaled with Lanczos to fill 3840×2160, then brightness and saturation are scaled
and the black point lifted, so the shadows land on the palette's true black.

| Wallpaper | Brightness | Saturation | Black point | Mean luma, source → graded |
|---|---|---|---|---|
| The Meek Warrior | 92% | 90% | 3% | 9.3% → 6.6% |
| The Cell | 96% | 92% | 2% | 6.6% → 5.1% |
| The Lamp | 100% | 94% | 1% | 2.9% → 2.3% |
| ΠΡΑΫΣ | 100% | 95% | 1% | 4.0% → 3.2% |
| Anastasis | 52% | 72% | 4% | 48.8% → 25.8% |
| Pantocrator | 85% | 90% | 2% | → 5.8% on the black field |

The Anastasis is a 2006 camera photograph of a bright fresco, so it stays the brightest of the
set: darker than about a quarter luma, the plaster turns to mud. It is cropped to 16:9 from the
top, keeping the ΑΝΑΣΤΑΣΙΣ inscription and losing the row of saints below the arch, and its
colour is smoothed before the upscale (a blur on the Lab a/b channels, a light one on L), because
enlarging and darkening it otherwise brings out the camera's colour noise and JPEG blocks in the
white mandorla. The Pantocrator is a tall panel, so rather than crop it to a face it stands full
height (2000 px) on the palette's black; the scan's white page and the panel's worn edge are cut
off with a fixed 25-pixel inset.

From the repository root, with ImageMagick 7. The knight takes the repair first; the seed makes
the stone's grain, and so the file, reproducible.

```sh
magick art/the-meek-warrior.png -crop 120x120+990+140 +repage -colorspace Gray -threshold 55% -morphology Dilate Disk:2 \( -size 1672x941 xc:black \) +swap -geometry +990+140 -compose over -composite -blur 0x1 /tmp/praus-skullmask.png
```
```sh
magick art/the-meek-warrior.png \( -size 1672x941 xc:'#141413' -seed 1 -attenuate 0.25 +noise Gaussian /tmp/praus-skullmask.png -alpha off -compose CopyOpacity -composite \) -compose over -composite \( -size 1672x941 xc:none -fill '#CDDAE1' -draw 'circle 1037,186 1037,171' -blur 0x1.4 \) -compose over -composite /tmp/praus-knight.png
```
```sh
magick /tmp/praus-knight.png -filter Lanczos -resize 3840x2160^ -gravity center -extent 3840x2160 -modulate 92,90,100 -level 3%,100% -strip -quality 90 -define webp:method=6 backgrounds/1-the-meek-warrior.webp
```
```sh
magick art/the-cell.png -filter Lanczos -resize 3840x2160^ -gravity center -extent 3840x2160 -modulate 96,92,100 -level 2%,100% -strip -quality 90 -define webp:method=6 backgrounds/2-the-cell.webp
```
```sh
magick art/the-lamp.png -filter Lanczos -resize 3840x2160^ -gravity center -extent 3840x2160 -modulate 100,94,100 -level 1%,100% -strip -quality 90 -define webp:method=6 backgrounds/3-the-lamp.webp
```
```sh
magick art/praus.png -filter Lanczos -resize 3840x2160^ -gravity center -extent 3840x2160 -modulate 100,95,100 -level 1%,100% -strip -quality 90 -define webp:method=6 backgrounds/4-praus.webp
```

```sh
magick art/chora-anastasis.jpg -crop 2288x1287+0+0 +repage -colorspace Lab -channel G,B -blur 0x3 +channel -channel R -blur 0x0.7 +channel -colorspace sRGB -filter Lanczos -resize 3840x2160^ -gravity center -extent 3840x2160 -modulate 52,72,100 -level 4%,100% -strip -quality 90 -define webp:method=6 backgrounds/5-anastasis.webp
```
```sh
magick art/sinai-pantocrator.jpg -crop 753x1475+25+25 +repage -filter Lanczos -resize x2000 -modulate 85,90,100 -level 2%,100% \( -size 3840x2160 xc:black \) +swap -gravity center -compose over -composite -strip -quality 90 -define webp:method=6 backgrounds/6-pantocrator.webp
```

The word is ΠΡΑΫΣ, the capital form of πραΰς as the lexicon gives it (Strong's 4239); the
lettering in `praus.png` was checked letter by letter, diaeresis included.
