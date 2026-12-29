# Luna Bliss

A light [Omarchy](https://omarchy.org/) theme inspired by Windows XP’s Luna Blue desktop. A royal blue bar, cream panels and white windows sit above green fields near Etyek, Hungary.

![Luna Bliss with Fastfetch and Neovim open](preview.png)

## Install

```sh
omarchy theme install https://github.com/Matt1656/omarchy-luna-bliss-theme
```

To switch back after trying another theme, run `omarchy theme set "Luna Bliss"`.

## Colors

| Element | Color |
| --- | --- |
| Bar and active window accent | `#0054E3` |
| Menu selection | `#316AC5` |
| Panels | `#ECE9D8` |
| Tooltips | `#FFFFE1` |
| Terminal selection | `#B7D3FC` |
| Window and text | `#FFFFFF` and `#000000` |

The palette draws on the [Windows XP Visual Guidelines](https://aresluna.org/ui-style-guides/Windows/Windows%20XP%20Visual%20Guidelines%20%282001%29/colors.htm) and [Luna system colors](https://libwinui.com/background/themes/luna/). Terminal selections use a lighter blue to keep dark text readable.

Omarchy generates application colors from `colors.toml`. The included `shell.toml` styles the bar, menus, tooltips and panels. Tested on Omarchy 4.6.3.

## Credits

Theme by [Matt1656](https://github.com/Matt1656). The configuration, based on Omarchy’s defaults, is distributed under [GPL-3.0](LICENSE).

[Hungary, Etyek, Windows XP, Bliss, 2.jpg](https://commons.wikimedia.org/wiki/File:Hungary,_Etyek,_Windows_XP,_Bliss,_2.jpg) by **Random photos 1989** (2 May 2020) is distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The original JPEG is included unchanged under the filename `backgrounds/1-etyek.jpg`. The desktop preview shows a cropped, scaled view of the photograph with application windows and the Omarchy bar over it. The preview is also licensed under CC BY-SA 4.0.
