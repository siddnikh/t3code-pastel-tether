# Pastel Tether

A pixel-art cyberpunk theme for [T3 Code](https://github.com/pingdotgg/t3code). It has a navy-black base, a lavender accent, and small pops of yellow, pink and mint. Behind it is a pixel-art night city with a space-elevator tower, and the background moves slightly: climbers ride the cable, traffic flows, and windows switch on and off.

![Conversation](screenshots/conversation.png)
![New thread](screenshots/new-thread.png)

## Install

The theme is two files. Put both in T3 Code's themes folder, `~/.t3/userdata/themes/`:

```sh
mkdir -p ~/.t3/userdata/themes && cd ~/.t3/userdata/themes
curl -fsSLO https://raw.githubusercontent.com/siddnikh/t3code-pastel-tether/main/pastel-tether.json
curl -fsSLO https://raw.githubusercontent.com/siddnikh/t3code-pastel-tether/main/pastel-tether.webp
```

Then pick **Pastel Tether** under Theme in T3 Code's appearance settings. T3 Code finds new theme files on its own, so you don't need to restart it.

| File | What it is |
| --- | --- |
| `pastel-tether.json` | Colors and CSS. |
| `pastel-tether.webp` | The animated background. Without it, the theme still works on a plain background. |

Themes apply to the desktop and web apps. The mobile app doesn't use them.

## Notes

- The background is an animated WebP: 640×360 pixel art at 8 fps, looping every 16 seconds. CSS can't pause an animated image, so your system's "Reduce motion" setting doesn't stop it. For a still background, convert the first frame to `pastel-tether.png`, put it in the same folder, and delete the `.webp`.
- Code blocks use the theme's colors only with T3 Code's default code theme. With any other code theme, they keep that theme's colors.
- A few small details depend on page selectors that T3 Code doesn't promise to keep, such as the active-thread bar and the fade under the composer. An app update might drop one of them, and everything else would keep working.

## Credits

The pixel font used for labels and headings is a subset of [Departure Mono](https://departuremono.com) by Helena Zhang, under the SIL Open Font License 1.1 (see `FONT-LICENSE.txt`). The theme itself is under the MIT license.
