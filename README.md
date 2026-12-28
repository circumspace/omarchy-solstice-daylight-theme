# Solstice — Daylight

An ivory desktop with lavender panels and rose highlights, inspired by Solaris 9 screenshots and the [B00merang Solaris 9 theme](https://github.com/B00merang-Project/Solaris-9). Sage additions and steel-blue paths stand apart in the terminal.

![Solstice Daylight with Neovim, btop, a terminal and Folio on the lavender and dusty rose Solyaris wallpaper](preview.png)

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-daylight-theme
```

Select **Solstice Daylight** in the theme picker. For a manual install, clone the repository instead:

```bash
git clone https://github.com/circumspace/omarchy-solstice-daylight-theme ~/.config/omarchy/themes/solstice-daylight
omarchy theme set solstice-daylight
```

## Palette

| Role | Color |
| --- | --- |
| Canvas | `#FFF7E9` |
| Body text | `#000000` |
| Focused window and terminal selection | `#B24D7A` |
| Selected terminal text | `#FFFFFF` |
| Inactive window | `#9497A6` |
| Prompts and btop selected text | `#843860` |
| btop selected row | `#DAC3D3` |

Omarchy generates the terminal, editor and shell palettes from [`colors.toml`](colors.toml). The six standard terminal hues and their six bright variants use deeper ink for emphasis. The lowest contrast among these twelve colors is 4.80:1 on the canvas. Selected text in btop has 4.69:1 contrast against its row.

## Wallpapers and bar

The preview shows **Solyaris** with the transparent top bar and four equally sized, undimmed windows. The theme leaves your bar layout, fonts, window corners and opacity settings alone.

The [eleven 6K wallpapers](backgrounds/) use [NsCDE](https://github.com/NsCDE/NsCDE) tile patterns at 8× scale. Their colors keep the clock, logo and workspace indicators visible through a clear bar. Cycle wallpapers with `omarchy theme bg next`. For a busy personal photo, try `omarchy bar background glassy` or `omarchy bar background opaque`. Use `omarchy bar background none` to return to a clear bar.

Captured with [Omarchy Theme Photograph](https://github.com/andreas-bylund/omarchy-theme-photograph).

## Other Solstice themes

[Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme) · [Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme) · [Reef](https://github.com/circumspace/omarchy-solstice-reef-theme) · [Duskwatch](https://github.com/circumspace/omarchy-solstice-duskwatch-theme)

## License

MIT — see [LICENSE](LICENSE).
