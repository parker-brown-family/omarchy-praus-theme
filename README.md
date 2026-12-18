# Praus

> Praus means meekness. A great warrior knows when to draw his sword and does not exert his power upon others unless called upon to do so. Submission of the will and humility are what allows the great ones to serve.
>
> — Parker Brown

An Omarchy theme for the Eastern warrior-monk: Vantablack's black, olive cloth, linen text, and a little bronze.

![Praus: The Meek Warrior, a hooded monk with a spear and censer in a stone corridor, with the palette card in the corner](preview.png)

![Praus on a desktop: system information, the palette preview and btop over The Meek Warrior](screenshots/desktop-terminals.png)

## Install

```
omarchy theme install https://github.com/parker-brown-family/omarchy-praus-theme
```

Omarchy names it `praus` and applies it on install. Later:

```
omarchy theme set praus
```

It is a colours-only theme. The terminal, btop, Neovim, Hyprland borders, the bar and the lock screen all come from [`colors.toml`](colors.toml) through Omarchy's own templates.

## Palette

| Colour | Hex | Where it lands | On black |
|---|---|---|---|
| Vantablack | `#000000` | every surface | — |
| Iron | `#292F2B` | unfocused window borders | surface only |
| Monastic olive | `#536049` | comments, dim text | 3.14:1 |
| Worn sage | `#86917B` | accent, the focused window | 6.35:1 |
| Aged linen | `#D4D0BF` | body text | 13.57:1 |
| Ancient bronze | `#A18C60` | warnings, search matches | 6.44:1 |
| Dried blood | `#B05F55` | errors, bar alerts | 4.61:1 |

Dried blood started as `#813B35`, which measures 2.61:1 on black and cannot be read as error text, so the terminal red is lifted. The other terminal colours (verdigris, slate iron, bruised wine, leather, and the lamp flame as bright yellow) are derived to sit on the same material and measure 4.9:1 to 6.8:1.

## Backgrounds

<table>
<tr>
<td width="50%" align="center"><a href="backgrounds/1-the-meek-warrior.webp"><img src="backgrounds/1-the-meek-warrior.webp" alt="The Meek Warrior"></a><br><b>1 · The Meek Warrior</b><br>the primary</td>
<td width="50%" align="center"><a href="backgrounds/2-the-cell.webp"><img src="backgrounds/2-the-cell.webp" alt="The Cell"></a><br><b>2 · The Cell</b></td>
</tr>
<tr>
<td width="50%" align="center"><a href="backgrounds/3-the-lamp.webp"><img src="backgrounds/3-the-lamp.webp" alt="The Lamp"></a><br><b>3 · The Lamp</b></td>
<td width="50%" align="center"><a href="backgrounds/4-praus.webp"><img src="backgrounds/4-praus.webp" alt="ΠΡΑΫΣ"></a><br><b>4 · ΠΡΑΫΣ</b><br>the word</td>
</tr>
<tr>
<td width="50%" align="center"><a href="backgrounds/5-anastasis.webp"><img src="backgrounds/5-anastasis.webp" alt="Anastasis"></a><br><b>5 · Anastasis</b><br>the Resurrection fresco, Chora Church, Constantinople, about 1315–1321</td>
<td width="50%" align="center"><a href="backgrounds/6-pantocrator.webp"><img src="backgrounds/6-pantocrator.webp" alt="Pantocrator"></a><br><b>6 · Pantocrator</b><br>sixth-century icon of Christ, Saint Catherine's Monastery, Sinai</td>
</tr>
</table>

The first four were made for this theme by Parker Brown with ChatGPT in October 2026. The last two are photographs of Byzantine works, both in the public domain, from Wikimedia Commons. All six are graded onto the palette's black at 3840×2160; the originals and the exact grade are in [`art/`](art/).

## License

MIT, covering the theme and wallpapers 1–4. See [`LICENSE`](LICENSE). Wallpapers 5 and 6 are public domain; their sources are in [`art/README.md`](art/README.md).
