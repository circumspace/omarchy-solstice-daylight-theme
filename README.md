# Solstice — Tundra

A sage desktop with deep teal focus and bar surfaces, apricot selections, and stone and teal wallpapers, based on the [CDE Tundra palette](https://github.com/cdesktopenv/cde/blob/master/cde/programs/palettes/Tundra.dp). The theme replaces Tundra’s apricot active border with deep teal.

![Solstice Tundra with Neovim, btop, a terminal and Folio on the stone and deep teal Solyaris wallpaper](preview.png)

## Install

```bash
omarchy theme install https://github.com/circumspace/omarchy-solstice-tundra-theme
```

Select **Solstice Tundra** in the theme picker. For a manual install, clone the repository instead:

```bash
git clone https://github.com/circumspace/omarchy-solstice-tundra-theme ~/.config/omarchy/themes/solstice-tundra
omarchy theme set solstice-tundra
```

## Palette

| Role | Color |
| --- | --- |
| Canvas | `#A6BDA0` |
| Body text | `#000000` |
| Focused window and terminal selection | `#1F463F` |
| Selected terminal text | `#FFFFFF` |
| Inactive window | `#6B8681` |
| Prompts and btop selected text | `#1F463F` |
| btop selected row | `#F1BC7F` |
| Bar background | `#12332D` |
| Bar text | `#F3F7EC` |

Omarchy generates the app palettes from [`colors.toml`](colors.toml); the theme’s [`shell.toml`](shell.toml) overrides the bar colors. Terminal hues use deeper ink for emphasis. The lowest contrast among the terminal colors is 4.68:1 on the canvas. Selected text in btop has 6.10:1 contrast against its row, and bar text has 12.57:1 contrast against its bar.

## Wallpapers and bar

The preview shows **Solyaris** with Omarchy’s stock top bar set to opaque and four equally sized, undimmed windows. The theme leaves your bar layout, fonts, window corners and opacity settings alone. Use `omarchy bar background opaque` for a solid deep-teal bar; clear and glassy bars depend on the wallpaper behind them.

The [eleven 6K wallpapers](backgrounds/) use [NsCDE](https://github.com/NsCDE/NsCDE) tile patterns at 8× scale. All eleven wallpapers use the same two-color pair: warm stone `#D8C29B` and deep teal `#3E6B63`. Cycle wallpapers with `omarchy theme bg next`. For a busy personal photo, use `omarchy bar background opaque`. Use `omarchy bar background none` to return to a clear bar.

Captured with [Omarchy Theme Photograph](https://github.com/andreas-bylund/omarchy-theme-photograph).

## Wallpaper showcase

Each wallpaper is the theme’s own two-color NsCDE pattern. Click a thumbnail for the full 6K image.

<table>
<tr><td><a href="backgrounds/1-Solyaris.png"><img src="backgrounds/1-Solyaris.png" width="300" alt="Solyaris"></a></td><td><a href="backgrounds/2-Dune.png"><img src="backgrounds/2-Dune.png" width="300" alt="Dune"></a></td><td><a href="backgrounds/3-Toronto.png"><img src="backgrounds/3-Toronto.png" width="300" alt="Toronto"></a></td><td><a href="backgrounds/4-SandLight.png"><img src="backgrounds/4-SandLight.png" width="300" alt="SandLight"></a></td></tr>
<tr><td><a href="backgrounds/5-CircuitBoards.png"><img src="backgrounds/5-CircuitBoards.png" width="300" alt="CircuitBoards"></a></td><td><a href="backgrounds/6-Lattice.png"><img src="backgrounds/6-Lattice.png" width="300" alt="Lattice"></a></td><td><a href="backgrounds/7-PinStripe.png"><img src="backgrounds/7-PinStripe.png" width="300" alt="PinStripe"></a></td><td><a href="backgrounds/8-RicePaper.png"><img src="backgrounds/8-RicePaper.png" width="300" alt="RicePaper"></a></td></tr>
<tr><td><a href="backgrounds/9-RakedSand.png"><img src="backgrounds/9-RakedSand.png" width="300" alt="RakedSand"></a></td><td><a href="backgrounds/10-Wooly.png"><img src="backgrounds/10-Wooly.png" width="300" alt="Wooly"></a></td><td><a href="backgrounds/11-Ankh.png"><img src="backgrounds/11-Ankh.png" width="300" alt="Ankh"></a></td></tr>
</table>

## Other Solstice themes

[Crimson](https://github.com/circumspace/omarchy-solstice-crimson-theme) · [Nightwatch](https://github.com/circumspace/omarchy-solstice-nightwatch-theme) · [Reef](https://github.com/circumspace/omarchy-solstice-reef-theme) · [Duskwatch](https://github.com/circumspace/omarchy-solstice-duskwatch-theme)

## License

MIT — see [LICENSE](LICENSE).
