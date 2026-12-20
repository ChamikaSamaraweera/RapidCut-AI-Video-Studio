# Remote Seasonal Banners (No App Update Required)

RapidCUT checks **`banners.json`** in this repository whenever the app opens, so you can change, schedule, or disable the Home Screen seasonal banner **instantly without releasing or installing a new `.exe`**.

---

## How to Change the Banner Directly on GitHub

1. Open [`banners.json`](../banners.json) in this repository.
2. Click the **Edit (pencil)** icon.
3. Update the text, dates, theme, or animation.
4. Click **Commit changes** to `main`.
5. Every user sees the new banner the next time they open RapidCUT (cached automatically for offline use).

---

## Available Themes & Animations

| `theme` | Visual Style |
| --- | --- |
| `christmas` | Pine & crimson festive gradient, twinkling fairy lights, glowing Christmas tree & gifts SVG |
| `new-year` | Midnight & champagne gold with animated firework bursts |
| `avurudu` | Warm Sri Lankan sunrise gold with glowing lantern artwork |
| `vesak` | Deep indigo & saffron with swaying Vesak lantern SVG |
| `halloween` | Violet & pumpkin orange with glowing embers |
| `promo` / `studio` | Clean RapidCUT Premiere blue (`#2d8cff`) promo card |

| `animation` | Effect |
| --- | --- |
| `snowfall` | 3-layer falling snowflakes |
| `fireworks` | Expanding festive firework rings |
| `lanterns` | Glowing ambient particles + floating lantern |
| `sparkles` | Twinkling ambient stars |
| `confetti` | Colorful falling confetti |
| `none` | Static banner (no particles) |

---

## Key Controls

- **Force a banner right now (ignore dates):** set `"forceActive": true` on that banner object.
- **Schedule automatically by date:** use recurring `"MM-DD"` (e.g., `"12-01"` to `"12-30"`, wrap-around `"12-31"` to `"01-10"`) or exact `"YYYY-MM-DD"`.
- **Disable all banners globally:** set `"globalEnabled": false` at the top of `banners.json`.
- **Use a custom background image:** upload the image to `assets/` in this repo and set `"imageUrl"` to its `https://raw.githubusercontent.com/ChamikaSamaraweera/RapidCut-AI-Video-Studio/main/assets/<file>` URL.