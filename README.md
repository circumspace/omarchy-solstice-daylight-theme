# Solstice Daylight for Omarchy

A Solaris CDE-inspired light theme with grey-lavender chrome, a warm cream
canvas, and rose accents.

![Solstice Daylight](preview.png)

## Install

```sh
omarchy theme install https://github.com/circumspace/omarchy-solstice-daylight-theme
```

## Backgrounds

Eleven CDE-inspired wallpapers are included. Cycle through them with
`omarchy theme bg next`.

![Solstice Daylight backgrounds]

The 6K backdrops are generated from
[NsCDE](https://github.com/NsCDE/NsCDE) XPM tile patterns and recolored to the
Solstice Daylight palette.

## Palette

| Role | Color |
| --- | --- |
| Background | `#FFF7E9` |
| Foreground | `#000000` |
| Chrome | `#AEB2C3` |
| Accent | `#B24D7A` |
| Recessed surface | `#9497A6` |

Omarchy generates terminal, editor, and application themes from
[`colors.toml`](colors.toml).

## CDE details

The theme includes a matching Chromium frame tint. GTK applications pick up
the chrome, selection, and accent colors from `colors.toml` through Omarchy's
generated templates, like the stock themes.

Detailed color values and their provenance are documented in

## Solstice family

- [Solstice Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme)
  — dark violet and rose
- [Solstice Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme)
  — original Solaris CDE Crimson4 palette

## Credits

- Solaris 9 CDE desktop captures
- [B00merang Project's Solaris 9 theme](https://github.com/B00merang-Project/Solaris-9)
- [NsCDE](https://github.com/NsCDE/NsCDE)

## License

MIT — see [LICENSE](LICENSE).