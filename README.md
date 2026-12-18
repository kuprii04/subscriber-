# Prank Studio

Three harmless, 100% client-side prank sites in the style of a TikTok profile, plus a launcher menu. Pure HTML/CSS/vanilla JS with no libraries, no backend and no data collection. The only input is an `@username` display field.

| File | What it is |
|---|---|
| `index.html` | Hub menu that opens each site |
| `viral-wheel.html` | Spin-the-wheel “growth booster” (light) |
| `fyp-radar.html` | Dark-mode “algorithm mixer” with sliders and a live forecast chart |
| `creator-vault.html` | Profile card + hold-to-crack mystery capsules |

## How it works
- Cards in `index.html` open `site.html?menu=1`, which shows a `←` back link. The `↗` button opens the clean standalone link to send to a friend (no menu hint).
- After the final “waiting for sync” screen, a hidden timer triggers the prank reveal. To change the delay, edit `const PRANK_DELAY_MS = 60000;` at the top of each site's `<script>`.

## Deploy
Static files with relative links, so they work in any folder or on GitHub Pages (Settings → Pages → Deploy from branch `main`, root).
