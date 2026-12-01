# Outer Wilds

A dark Omarchy theme with deep navy space, warm campfire orange, river teal and nebula violet. Original animated fan art inspired by Outer Wilds.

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
