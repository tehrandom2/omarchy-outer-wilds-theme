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

## Ten more views

[Interloper at perihelion](backgrounds/09-interloper-perihelion.png) · [Inside the Interloper](backgrounds/10-interloper-core.png) · [The orbits](backgrounds/11-orbits.png) · [Giant’s Deep](backgrounds/12-giants-deep.png) · [The Stranger](backgrounds/13-stranger-eclipse.png)

[The river overhead](backgrounds/14-stranger-river.png) · [The dam](backgrounds/15-stranger-dam.png) · [Dream hall](backgrounds/16-dreamworld-flame.png) · [Dark Bramble](backgrounds/17-dark-bramble.png) · [Quantum Moon](backgrounds/18-quantum-moon.png)

## Install

Requires Omarchy 4.6 or newer, which plays a still's intro and loop from `backgrounds/intros/` and `backgrounds/loops/`.

```sh
omarchy theme install https://github.com/tehrandom2/omarchy-outer-wilds-theme
```

Installing applies the theme immediately. Save your work first.

## Backgrounds

`backgrounds/` holds 28 PNG stills, so the picker lists stills. Each still has its motion in `backgrounds/loops/` under the same name (`loops/01-timber-hearth-a.mp4` for `01-timber-hearth-a.png`), which Omarchy plays continuously in the still's place on AC power and falls back to the still on battery or with animations off. A still can also have an intro in `backgrounds/intros/` under the same name, played when that background or the theme is selected. The original set has sixteen landscapes and two Dreamworld portraits. Numbers 09 through 18 add ten landscapes, each in a different style.

The 26 landscapes are 3840×2160 and the two portraits are 2160×3840. The original set uses Real-ESRGAN x4plus and recomposition. The ten new landscapes use a Lanczos enlargement of original AI-assisted artwork with procedural layers rendered at the output size. A still shows the opening moment of its loop.

Each loop is 30 seconds of H.264 at 1920×1080 (1080×1920 for the portraits), 8-bit BT.709, with one keyframe, no B-frames, a locked camera and no audio. Its first frame is its still, and its last frame leads back into it. Fire, water, particles and celestial elements move within the scene. Compression can cause a faint change in texture at the loop boundary.

The approved five-second campfire intro is retained at 1920×1080, re-encoded to the same H.264 format with its picture unchanged. It is matched to the first background. Other scenes have no intro. Portrait backgrounds are included alongside landscapes; choose the composition appropriate for your display.

## Palette and icons

`colors.toml` provides the shared app palette. `icons.theme` selects Yaru from Omarchy's installed icon themes. `preview.png` is a real desktop capture of the theme, with no private windows included.

## Credits

Original AI-assisted artwork and animation, made for this theme. No game assets, extracted textures, game screenshots or game audio are included.

This is an unofficial fan theme inspired by Outer Wilds. It is not affiliated with or endorsed by Mobius Digital or Annapurna Interactive. Outer Wilds belongs to its respective owners.

License: MIT. See `LICENSE`. The palette and original artwork are covered by the same license as the rest of the theme.
