# Media

All taken with omabox, in a box (nothing from a real desktop), on 2026-09-27 unless noted.

| File | What | How |
|---|---|---|
| `desktop.webp` | A box's bare desktop, Tokyo Night, stock bar | `omabox up -b site --stock-bar`, `omabox run -b site -- omarchy-theme-set tokyo-night`, `omabox shot` |
| `term-tokyo-night.webp` | foot with fastfetch, in tokyo-night | `omabox keys super+return`, `omabox keys -t 'clear; fastfetch --structure OS:Kernel:WM:Terminal:Font:Colors' Return`, `omabox shot` (no Title line: it showed the user and host names) |
| `menu.webp` | Omarchy's launcher, Retro 82 | `omabox keys super+alt+space`, `omabox shot` |
| `interactive.webp` | An interactive box next to its terminal | from the omabox repo, `docs/media/interactive.png` (made by `docs/demo.sh`) |
| `clip.mp4`, `clip-poster.webp` | The 43 s clip (0.2.0, 2026-09-29): an agent testing an app on your desktop, then in a box | from the omabox repo, `docs/media/clip-0.2.0.mp4` and `clip-0.2.0.png` (the 55 s demo it replaced, from 0.1.0, was dropped on 2026-10-01) |
| `avatar-*.jpg` | GitHub avatars of code contributors, for the artifact (the build fetches fresh ones into `dist/media/avatars/`) | `https://avatars.githubusercontent.com/u/<id>?s=96` |
| `og.png` | The link card (1200x630), 2026-12-16 (the home page's headline of that day, frame 14), no version on it | `og/make.mjs` builds it from the home page (mark, headline, the hero's live scene), shot in a box with chromium `--kiosk`: `og/README.md` |
| `monitors.webp` | One box, three monitors (2026-10-09, omabox 0.5.2): the app menu on 1920x1080, Neovim on `~/.config/hypr/monitors.lua` on a 2560x1440 at scale 1.6 below it, `hyprctl monitors` on a portrait 1080x1920 beside them | `omabox up --theme tokyo-night --stock-bar --monitor 2560x1440,scale=1.6,below --monitor 1080x1920,1920,0`, a foot on each, `omabox shot` (4800x3168), the gaps around the monitors made transparent, `magick … -resize 1600x -quality 80` |
| `dux2-control-center.webp` | Dux Shell 2.0 in a plain box (a spike of the coming `--desktop plain`, `desk-plain` at 76aa761), its control center open, 2026-10-26: `user @ omabox`, network "Not connected", no Bluetooth adapters, no output device (a box has no system bus) | taken with `--clean`, so the user is `user @ omabox`; Dux's weather, host CPU/RAM and uptime turned off in the box's `~/.config/dms/settings.json`; `omabox shot`, `magick … -resize 1280x -quality 78`. Not the Spotlight launcher: its search lists the host's apps |
| `check-report.webp` | A real `omabox check` report (476x310, not resized), 2026-10-27, omabox 1.0 candidate (port-rust f4f13bb): a plain GTK4 "Preferences" window whose Save button moved 6 px down; the report's header, the `tree: moved +0,+6 button "Save"` line, and the baseline beside the changed crop, the region in red brackets | baseline from `omabox check run --approve -- ./check-visual.sh` (three clean boxes), then `omabox check run -- ./check-visual.sh` with the button moved; `report.png` converted with `magick report.png -quality 78 check-report.webp`. The approve run's `baseline.png` overview prints the baseline folder's path (it can name the user): never publish that one |
| `look-app.webp` | A file manager's Preferences dialog in a box (`/uses#apps`), 2026-11-25, omabox 1.5.3 | `omabox look app --fresh --clean --keys "ctrl+comma" --after 1s -o app.png -- nautilus` (the window shot, 1896x1030; the box HOME holds only the box's logs), then `magick app.png -resize 1280x -quality 78 look-app.webp` |
| `icon.svg` | The favicon: the mark in Tokyo Night green | the page's `<symbol id="m">` path |
| `plain-dms.webp` | A plain box with DankMaterialShell 1.6.3 as its shell and a foot terminal, 2026-11-25, omabox 1.5.3: DMS's first-run welcome (a box is always a first run), `user@omabox` | `omabox up --desktop plain --clean --shell 'dms run'`, `omabox run -d --wait -- foot`, `omabox shot` (the foot window covers the `--clean` magenta) |

Shots are 1920x1080, converted with `magick <png> -resize 1280x -quality 78 <webp>`.
Don't put fastfetch's hardware lines or the Title line in a public shot.
