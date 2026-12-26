<div align="center">

# Clay Woods

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge.svg)](https://themes.omarchy.org/themes/clay-woods)

</div>

A cozy, dark Omarchy theme inspired by stop-motion claymation and Pacific Northwest woodland wildlife. Built on matte forest loam with warm clay syntax colors, a 7-color woodland active window border, and 15 original 4K wallpapers.

Companion biome edition: [Clay Jungle](https://github.com/salmun-nister/omarchy-clay-jungle-theme).

## Preview

![Clay Woods on a live Omarchy desktop](preview.png)

## Install

The installer clones this repository into `~/.config/omarchy/themes/clay-woods`, replacing any existing copy of that name, and switches to it immediately. Save local changes first.

```bash
omarchy theme install https://github.com/salmun-nister/omarchy-clay-woods-theme
```

Then switch between the 15 included wallpapers with:

```bash
omarchy theme bg next
```

To return to a previously installed theme, run `omarchy theme set <theme-name>`.

*Tested on Omarchy 4.6.3.*

## The palette

![Clay Woods core palette card: exact swatches from colors.toml with roles, names, hex values, and keys](screenshots/palette.png)

| Role | Name | Hex | `colors.toml` key |
|---|---|---|---|
| Deepest canvas | Deep Fir Shadow | `#121714` | `darker_background` |
| Sidebars / panes | Wet Cedar Shadow | `#181F1B` | `dark_background` |
| Base canvas / terminal | Damp Douglas-Fir Loam | `#1E2622` | `background` |
| Raised surface | Mossy Cedar Bark | `#2A352F` | `lighter_background` |
| Selection fill | La Pine Ponderosa | `#824E23` | `selection` |
| Comments / dim text | Misty Lichen | `#8E9E93` | `dark_foreground` |
| Primary text / cursor | Paper Birch Putty | `#EAE5D6` | `foreground` |
| Active accent / strings | Sword Fern Moss | `#7BC47F` | `accent`, `green` |
| Errors / alerts | Salmonberry Coral | `#E36B62` | `red` |
| Warnings / constants | Banana Slug Gold | `#E8C55A` | `yellow` |
| Numbers / highlights | Cedar Chanterelle | `#E6964E` | `orange` |
| Types / mist | Creek Mist Teal | `#5CBFB5` | `cyan` |
| Functions / info | Steller's Jay Blue | `#6CA6DF` | `blue` |
| Keywords / berries | Mountain Huckleberry | `#C984B8` | `magenta` |
| Earth / bark accents | Western Red Cedar | `#B88258` | `brown` |
| Active window border | 7-Stop Woodland Clay Rainbow (`45deg`) | `#7BC47F` → `#C984B8` | `hyprland_active_border` |

## Wallpapers

![Contact sheet of all 15 Clay Woods wallpapers, labeled by filename (not a desktop screenshot)](screenshots/wallpapers.jpg)

*Labeled contact sheet of the 15 delivered wallpapers (14 woodland scenes plus 1 holiday bonus); not a desktop screenshot. Every image in `backgrounds/` is a 3840 × 2160 (16:9) 4K sRGB WebP.*

| # | Wallpaper | Scene |
|---|---|---|
| 01 | [Golden Elk](backgrounds/01-golden-elk.webp) | A gentle sculpted bull Roosevelt elk with carved chocolate mane and branching ivory antlers framed against warm golden-hour forest bokeh |
| 02 | [Pine Porcupine](backgrounds/02-pine-porcupine.webp) | A round, goofy clay porcupine with blunt cream-tipped quills clinging to cinnamon jigsaw-bark ponderosa pine in Central Oregon high-desert dusk |
| 03 | [Otter Drift](backgrounds/03-otter-drift.webp) | A grinning clay river otter floating on its back in dark silky teal ripples, kicking up its webbed paws while hugging a speckled clay pebble |
| 04 | [Sasquatch Peek](backgrounds/04-sasquatch-peek.webp) | A shy, friendly clay Sasquatch peeking mischievously around a mossy Western red cedar trunk against misty evergreen bokeh |
| 05 | [Jay Perch](backgrounds/05-jay-perch.webp) | A spunky cobalt-and-charcoal clay Steller's jay with a jaunty sculpted crest perched on a lichen-tufted Douglas fir twig with a hanging pinecone |
| 06 | [Slug Dewdrop](backgrounds/06-slug-dewdrop.webp) | A bright chanterelle-yellow clay Pacific banana slug gliding along a curved sword fern frond to inspect a single hanging dewdrop |
| 07 | [Birch Bandit](backgrounds/07-birch-bandit.webp) | A mischievous clay raccoon perched on a peeling white paper birch log, holding a wet speckled river pebble with a tiny hanging droplet |
| 08 | [Beaver Chew](backgrounds/08-beaver-chew.webp) | A chubby buck-toothed clay beaver with a cross-hatched paddle tail sitting on crossed mossy cedar logs while hugging a freshly gnawed birch stick |
| 09 | [Salmon Leap](backgrounds/09-salmon-leap.webp) | A determined silver-teal and coral clay Chinook salmon breaching low over a mossy clay boulder and sculpted splash against dark river bokeh |
| 10 | [Berry Cub](backgrounds/10-berry-cub.webp) | A chunky matte-charcoal clay black bear cub with a purple berry smudge on its snout holding a leafy sprig of salmonberries and huckleberries |
| 11 | [Squirrel Stash](backgrounds/11-squirrel-stash.webp) | A wide-eyed clay Douglas squirrel perched on a mossy cedar stump clutching a Douglas fir cone beside a glowing cluster of golden chanterelles |
| 12 | [Raccoon Crew](backgrounds/12-raccoon-crew.webp) | Three playful clay raccoons gathered on a peeling paper birch log, one holding a sword fern umbrella and another hanging upside-down from a fir branch |
| 13 | [Frost Fox](backgrounds/13-frost-fox.webp) | A cozy burnt-orange clay red fox curled warmly inside a dry cedar-root hollow beneath a snow-dusted sword fern on a frosty mossy floor |
| 14 | [Moonlit Owl](backgrounds/14-moonlit-owl.webp) | A fluffy clay barred owl tucked cozily inside a moss-rimmed Douglas fir hollow gazing out across moonlit twilight forest bokeh |
| 15 | [Christmas Elk](backgrounds/15-christmas-elk.webp) *(Bonus)* | The bull Roosevelt elk decked out for the holidays with glowing multicolor clay string lights draped across its ivory antlers |

## Credits

All wallpapers are original work created by Salmun-Nister using Nano Banana (Gemini) and upscaled with Upscayl.

Released under the [MIT License](LICENSE). Copyright (c) 2026 Salmun-Nister.
