# Outer Wilds

<p align="center"><img src="previews/campfire.webp" width="960" alt="Animated campfire beside the lake in Timber Hearth"></p>

A dark Omarchy theme with deep navy space, warm campfire orange, river teal and nebula violet. Original animated fan art inspired by Outer Wilds.

## Worlds

Choose a thumbnail to open its full 4K still. Both variations and the Dreamworld portrait compositions are included in the background picker.

<table>
<tr>
<td align="center"><a href="backgrounds/01-timber-hearth-a.png"><img src="previews/timber-hearth.jpg" width="240" alt="Timber Hearth"></a><br>Timber Hearth</td>
<td align="center"><a href="backgrounds/02-ash-twin-a.png"><img src="previews/ash-twin.jpg" width="240" alt="Ash Twin"></a><br>Ash Twin</td>
<td align="center"><a href="backgrounds/03-brittle-hollow-a.png"><img src="previews/brittle-hollow.jpg" width="240" alt="Brittle Hollow"></a><br>Brittle Hollow</td>
<td align="center"><a href="backgrounds/04-sun-station-a.png"><img src="previews/sun-station.jpg" width="240" alt="Sun Station"></a><br>Sun Station</td>
</tr>
<tr>
<td align="center"><a href="backgrounds/05-ember-twin-a.png"><img src="previews/ember-twin.jpg" width="240" alt="Ember Twin"></a><br>Ember Twin</td>
<td align="center"><a href="backgrounds/06-attlerock-a.png"><img src="previews/attlerock.jpg" width="240" alt="Attlerock"></a><br>Attlerock</td>
<td align="center"><a href="backgrounds/07-scout-a.png"><img src="previews/scout.jpg" width="240" alt="Scout"></a><br>Scout</td>
<td align="center"><a href="backgrounds/08-dreamworld-a.png"><img src="previews/dreamworld.jpg" width="240" alt="Dreamworld"></a><br>Dreamworld</td>
</tr>
</table>

## Install

Requires Omarchy 4.6 or newer, which plays a still's intro and loop from `backgrounds/intros/` and `backgrounds/loops/`.

```sh
omarchy theme install https://github.com/tehrandom2/omarchy-outer-wilds-theme
```

Installing applies the theme immediately. Save your work first.

## Backgrounds

`backgrounds/` holds only the 18 PNG stills, so the picker lists stills. Each still has its motion in `backgrounds/loops/` under the same name (`loops/01-timber-hearth-a.mp4` for `01-timber-hearth-a.png`), which Omarchy plays continuously in the still's place on AC power and falls back to the still on battery or with animations off. A still can also have an intro in `backgrounds/intros/` under the same name, played when that background or the theme is selected. There are two variations of each of eight worlds plus two Dreamworld portrait compositions.

The 16 landscapes are 3840×2160 and the two portraits are 2160×3840. These are AI-upscaled 4K artworks, not native 4K paintings: Real-ESRGAN x4plus enhances the original art before recomposition, with the soft lighting and glow restored. Animation is rendered from layers and procedural tracks, rather than upscaling an encoded movie.

Each loop is 30 seconds of H.264 at 1920×1080 (1080×1920 for the portraits), 8-bit BT.709, with one keyframe, no B-frames, a locked camera and no audio. Its first frame is its still, and its last frame leads back into it. Fire, water, particles and celestial elements move within the scene. There is a very faint texture change once per loop; independent review accepted the measured residuals.

The approved five-second campfire intro is retained at 1920×1080, re-encoded to the same H.264 format with its picture unchanged. It is matched to the first background. Other scenes have no intro. Portrait backgrounds are included alongside landscapes; choose the composition appropriate for your display.

## Palette and icons

`colors.toml` provides the shared app palette. `icons.theme` selects Yaru from Omarchy's installed icon themes. `preview.png` is a real desktop capture of the theme, with no private windows included.

## Credits

Original AI-assisted artwork and animation, made for this theme. No game assets, extracted textures, game screenshots or game audio are included.

This is an unofficial fan theme inspired by Outer Wilds. It is not affiliated with or endorsed by Mobius Digital or Annapurna Interactive. Outer Wilds belongs to its respective owners.

License: MIT. See `LICENSE`. The palette and original artwork are covered by the same license as the rest of the theme.
