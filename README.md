# retroSoC publication media

Shared, versioned assets for retroSoC publications. The main SoC repository
checks out this independent repository at `publications/media` and locks an
exact commit in its dependency lock.

## Contents

- `fonts/inter`: the existing datasheet's Inter 4.001 variable upright and
  italic fonts, copied byte-for-byte from the maintainer's installed fonts.
- `fonts/fira-code`: Fira Code 6.002, patched by Nerd Fonts 3.1.1, used only
  for ordinary monospace signal names and addresses.
- `fonts/noto-sans-cjk`: Noto Sans CJK SC Bold 2.004 (SIL OFL 1.1), for the
  Rill Chinese brand label; exact upstream revision and font hash are recorded
  in that directory.
- `datasheets/mini/originals`: three original, unmodified SVG illustrations
  retained for provenance. They describe the old design and are not current
  Mini architecture figures.
- `assets.json`: SHA-256 inventory. Update it whenever an asset changes.

Font versions were read from each font's internal name table. Inter is from
<https://github.com/rsms/inter/tree/v4.1>; Fira Code is from
<https://github.com/tonsky/FiraCode/tree/6.2> with Nerd Fonts
<https://github.com/ryanoasis/nerd-fonts/tree/v3.1.1>. Font-specific license
files are stored alongside the fonts and take precedence for those files.
The Inter license is SIL OFL 1.1; see Fira Code's OFL and the Nerd Fonts
license inventory for its source fonts and symbol sets.

The SVG illustrations are original retroSoC project material and retain the
project's Mulan PSL v2 license. Editable current engineering figures are
Typst/CeTZ source in the main repository, not raster assets in this repository.

Validate every file hash in `assets.json` before publication. Do not replace
this repository with a moving download URL or strip the font license files.
