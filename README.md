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

Requires Omarchy 4.5 with video backgrounds and HEVC Main10 playback support.

```sh
omarchy theme install https://github.com/tehrandom2/omarchy-outer-wilds-theme
```

Installing applies the theme immediately. Save your work first.

## Backgrounds

All 18 scenes have a matching PNG still and animated MP4 directly in `backgrounds/`. The shared number and name sort each pair together in Omarchy's picker. There are two variations of each of eight worlds plus two Dreamworld portrait compositions.

The 16 landscapes are 3840×2160 and the two portraits are 2160×3840. These are AI-upscaled 4K artworks, not native 4K paintings: Real-ESRGAN x4plus enhances the original art before recomposition, with the soft lighting and glow restored. Animation is rendered from layers and procedural tracks at output resolution, rather than upscaling an encoded movie.

Each wallpaper video is 30 seconds, HEVC Main10, with one keyframe, a locked camera and no audio. Fire, water, particles and celestial elements move within the scene. Hardware HEVC 10-bit decoding is recommended. There is a very faint texture change once per video-file loop; independent review accepted the measured residuals.

The approved five-second campfire intro is retained unchanged at 1920×1080; it has not been upscaled in this update. It is matched to the first background. Other scenes have no intro. Portrait backgrounds are included alongside landscapes; choose the composition appropriate for your display.

## Palette and icons

`colors.toml` provides the shared app palette. `icons.theme` selects Yaru from Omarchy's installed icon themes. `preview.png` is a real desktop capture of the theme, with no private windows included.

## Credits

Original AI-assisted artwork and animation, made for this theme. No game assets, extracted textures, game screenshots or game audio are included.

This is an unofficial fan theme inspired by Outer Wilds. It is not affiliated with or endorsed by Mobius Digital or Annapurna Interactive. Outer Wilds belongs to its respective owners.

License: MIT. See `LICENSE`. The palette and original artwork are covered by the same license as the rest of the theme.
