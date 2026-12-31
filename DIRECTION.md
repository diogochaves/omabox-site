# omabox.app: direction and decisions

The site for [omabox](https://github.com/diogochaves/omabox), launched with omabox **0.2.0** so people
can find it. The domain is `omabox.app` (omabox.com belongs to someone else). This folder is its own project on purpose: contributors to
omabox never have to deal with site code.

The page we iterate on is **`site/omabox.html`** with the pages beside it (draft 6, the 1.0 site,
live since 2026-10-27), published as a claude.ai artifact:
<https://claude.ai/artifact/8voq3KwYon5ub3h5V2kGid> (retired: draft 5,
<https://claude.ai/artifact/P1SN24Cvz4fqXJoUZo2M8d>; draft 4, the single page,
<https://claude.ai/artifact/TvfdLN5NpYnTR6VoLxc17d>). Older drafts are in `reference/`, to mine for
parts (see `reference/README.md`).

## Decisions (2026-12-16): what it is and what it's for, first (branch `site-clear`, in review)

Diogo: neither the site nor the README says in clear, simple terms what omabox is and what it can be
used for. The site goes first; the README follows its opening once Diogo has approved it.

- **Every page opens with what it is.** The home page's headline is a definition, not a promise ("A
  desktop of its own for every coding agent. Yours stays untouched."), and its lead names the
  category (a command-line tool for Linux with Hyprland) and the word "box" before any section uses
  it. This replaces the 2026-11-25 headline.
- **Home page order:** what it is, what you can use it for, how it works in three steps, the loop,
  the With/Without scene (the proof, no longer second), safety, MIT, install, new in.
- **Headings label their section** ("What you can use it for", "How it works"); the line with
  character comes after the colon.
- **No release history on evergreen pages** ("since 1.5", "new in 1.5"): that is `/changelog`'s.

## Decisions (2026-11-25): the 1.5 site, rewritten around why

Diogo: the site was a release behind (1.0.0; omabox was at 1.5.3) and didn't make clear what omabox
is or why someone would want it. The copy is `COPY-1.5.md`; built on branch `site-1.5`.

- **The promise stays the headline**: what only omabox does is leave your desktop alone while agents
  work. One line before it says why an agent should open windows at all: it gets UI work right when
  it can see it. Hero: "Let your agents see what they build. Your desktop stays yours." The
  With/Without scene comes right after it, as the proof.
- **Any Hyprland, today**: 1.3 shipped plain boxes and 1.4 your own desk, so `/next` and `/omarchy`
  became `/desktops`, and every page's "What's coming" strip became "Tell us your setup" (an issue).
- **Who it's for, by kind of work**: a desktop app, a web app or game, a shell/plugin/theme, your own
  desktop. `/uses` is the "why" page, first in the nav.
- **`/safety`** gathers what a box can touch, the guard, ports, the rules and ai-jail; `/compare`
  goes there. `/omarchy`, `/next`, `/compare` redirect (`functions/_middleware.js`).
- **"New in" off the home page again** (undoes 2026-10-27): one band for the latest release; the
  tabs live on `/changelog`.

## Decisions (2026-10-26): the site for omabox 1.0

omabox 1.0 is the Rust rewrite; it ships when Diogo has finished testing it, with no date promised.
The site is rewritten for it. The copy, page by page, is `COPY-1.0.md`; the look is
`looks/c-glass.html`. Neither is live yet.

- **For anyone on Hyprland who runs coding agents**, not only Omarchy users. 1.0 still needs
  Omarchy 4, and the hero says so in one line ("Today on Omarchy 4 · … · Plain Hyprland is coming").
  Omarchy keeps a page of its own, `/omarchy`: born there, fullest there.
- **Every page ends with what's coming**: plain Hyprland boxes, your own shell (Dux Shell first),
  your own Hyprland desktop in a box. Each is worded to what the spikes showed ("aimed at any distro
  with Hyprland 0.56+", never "runs on X"; one shell at a time, never "any rice"), with its own page,
  `/next`. This replaces the 2026-10-21 decision to keep the beyond-Omarchy research off the site,
  and the rule against saying "coming" (2026-10-01): that rule was about a third party's decision,
  and this one is Diogo's.
- **Agent-first, said plainly.** Any developer can type omabox's commands, but it is built for
  agents to drive. Even to drive a box yourself, the fastest way in is to ask your agent.
- **A shorter home page**: seven sections. The four steps go to `/how-it-works`, the "New in" tabs
  to `/changelog`, the FAQ to `/install`, Built by to the footer.
- **The look: Look C**, modelled on resend.com (tried beside A, today's look cleaned up, and B, a
  new take). It is a black stage with silver serif headings and a glass box in the hero. It keeps
  today's interactive pieces, with more motion. It replaces draft 4's visual system once polished;
  "lightweight is a feature" still holds, and it gets measured before it goes live.
- **omabox.app for agents**, from Resend: `/llms.txt`, a Markdown twin of every page, the same URL
  as Markdown on `Accept: text/markdown`, and `/install.md`, a setup guide for an agent installing
  omabox with its user.
- **Dux Shell's claims are on 2.0** (re-run on 2026-10-26 from the release files, nothing
  installed); `COPY-1.0.md`'s re-check list says what `/next` must not say.

## Decisions (2026-10-27): Look D, parallel boxes first, ai-jail only, MIT

Diogo, with the new <https://cua.ai> as his reference ("each section is like a mini workspace where
you can see something it does in action"):

- **Look D** (`looks/d-workspace.html`): Look C rebuilt so every section is a small live workspace,
  with cua.ai's fonts, icons and motion as the reference, not the model. `COPY-1.0.md`'s Visual
  direction has what was taken and kept. Not live; waiting on Diogo's review.
- **The flagship is parallel boxes**: several agents, each in its own box, testing on their own at
  the same time, nothing on your desktop. "The problem" lives on as the scene's Without switch.
- **No other project but ai-jail is named.** What it is not goes, and with it Cua (its product
  changed; tracking other projects isn't the site's job) and omarchy-in-omarchy. This replaces the
  2026-09-29 "link out generously" list. ai-jail stays and gets a home page section; `/compare`
  becomes omabox and ai-jail. "Not a security boundary" still goes wherever safety comes up.
- **MIT, every line**, said on the home page: anyone can fork it, change it, ship their own, and
  that is why omabox is leaving Omarchy-only.

## Decisions (2026-10-27, later): Look E, nothing borrowed from cua.ai

Diogo, on Look D: better, but it looked like a ripoff. Nothing of cua.ai's own visuals stays (its
keycaps, floating keys, bottom dock, font pair); the idea of each section showing omabox at work
does. The hero takes the full width and shows what omabox is in 3D: your desktop as the floor,
agents' boxes rising above it, small, more than one per agent when it needs, gone when done, with
the floor never touched. The side rail stays as Hyprland workspaces that name their sections. The
MIT and Coming copy changed (`COPY-1.0.md`). Look E: `looks/e-desk.html`.

## Decisions (2026-10-27, last): Look F, the home page's look

Diogo, on Look E: the big mark that shrinks into the menu and breaks on a click comes back, as an
homage to the site before; no install line in the hero; the hero's two columns share one top edge
and the promise reads as topics; a "New in" section on the home page again (this undoes moving it to
`/changelog` on 2026-10-26); a Uses page and section for what omabox does beyond testing. Look F
(`looks/f-home.html`) is meant to be the home page; the other pages move to its visual language
next.

## Draft 6 (2026-10-27): the 1.0 site, on branch `site-1.0`

Look H is the look (Diogo: "this is the final version"). `site/base.css` carries it, the home page
is Look H, and every page was rebuilt from `COPY-1.0.md` in it, with three new ones: `/uses`,
`/omarchy`, `/next`. `/compare` is omabox and ai-jail. Review artifact:
<https://claude.ai/artifact/8voq3KwYon5ub3h5V2kGid>. It stayed off `main` until 1.0 shipped; the
re-check list in `COPY-1.0.md` ran against v1.0.0 (omabox#390), and it went live on 2026-10-27, with
a side rail on every page (Diogo, at the last review).

## Draft 5 (2026-10-01): the site split into pages, like aijail.io

Diogo, after testing the four pages: the new pages had no clear way in (the top menu only jumped
within the home page), and the home page was too long. Modelled on <https://aijail.io>: its nav is
pages only (Do I need it?, How it works, Compare, Configure, Security, Download, Install); its home
page is a short tour where each section is a teaser that links to the page with the whole story;
every page ends with "Keep reading" and the same call to install.

Agreed: Diogo left the structure to us. Draft 5 was published as its own artifact (AGENTS.md,
"Publishing") and went live on omabox.app on 2026-10-01, with omabox 0.4.4.

- **Nav, on every page:** How it works · Commands · Develop · Compare · Changelog · Install · GitHub.
  Pages only; under 1000 px a Menu button (a `<details>`, no script). Written once in the home page.
- **Home (`/`), direct:** hero (unchanged); The problem (the side-by-side; "What it fixes" until
  2026-10-09); How it works in four steps (reach for a box, `up`, work in it, gone with the agent),
  linking to /how-it-works and /commands; parallel boxes (the lanes and `omabox ls`); New in (a tab
  per release, since 2026-10-09); What it is not (not a sandbox, not for your
  own desktop, not a whole machine, only for Omarchy), linking to /compare and /install; Keep reading
  (a card per page); FAQ; install and Built by; footer.
- **`/how-it-works`:** what it keeps off your desktop and how; what a box gets and what stays off
  until you ask; agents use it on their own (skill, guard, saves); one box per session; look inside
  (peek, interactive, the playable widget).
- **`/commands`:** the typed terminal and its peek, and "Your projects stay as they are", above the
  generated list.
- **`/compare`:** the four cards, then ai-jail with omabox (the diagram, the two recipes, the broker).
- **`/install`:** what you need (the GPU as "AMD, Intel or NVIDIA", Diogo 2026-10-01: no models or
  driver versions on the site), install and check, what setup does, update, remove, what a box can't
  do. Follows the omabox README on main.
- `/develop` and `/changelog` as before. Old anchors (`/#compare`, `/#jail`...) go to the new pages.

## What the site has to say

(Draft 4, the single page before draft 5; kept for its reasoning.)

Four pages since 2026-10-01 (Decisions 2026-10-01): the home page tells the story; `/commands`,
`/develop` and `/changelog` hold the rest. The other pages' nav: Overview, Commands, Develop,
Changelog, Install, GitHub, and a row of page links in their head (the nav is hidden on phones).
The home page links them from the Commands and Agents sections, the version under the big mark
(to `/changelog`) and the footer.

Home page order (since 2026-09-29). Nav: What it fixes, How it works, Commands, ai-jail, Compare,
Install, GitHub (with its mark).

1. **Hero: the promise.** The agent never takes control of your system. No windows appearing out
   of nowhere, your cursor never moves, no focus stolen mid-sentence, no password or keyring
   prompts, no notifications or tray icons left behind, no workspace switches.
2. **What it fixes, shown** (`#fixes`). The same five agent steps side by side, on your desktop
   (app on top of your editor, your keystrokes in its app, workspace switch, cursor yanked, pkexec
   prompt, notifications and tray icons left) and with omabox (your desktop still, all of it in the
   box). Counters: red on the left, 0 on the right. Plays once when scrolled to, replay button.
3. **The promise, how** (`#never`, "How it works"): each thing kept off (crossed out as it comes
   in), and how; then what a box gets and what stays off until you ask. Not a security boundary;
   points to ai-jail.
4. **The main idea: parallel boxes, like git worktrees.** A worktree keeps agents' code apart; a
   box keeps their screens, session buses and test runs apart. Each agent session gets its own box
   (named after its repo or worktree plus the session id, e.g. `app-tray-5cc72cdc`), so visual
   checks and desktop tests run side by side without seeing each other.
5. Agents use it on their own: the skill (Claude Code, Codex, OpenCode, pi, Hermes), the opt-in
   guard, saves ("sign in once, every box starts signed in"), a pointer to `/develop`, projects
   unchanged.
6. **Commands** (`#drive`): the typed terminal and its peek, then the commands agents use most
   (up/down, run, shot, keys/click, wait, windows), each with a real example, then "Every other
   command" → `/commands`. ("And the rest", a list of the others, moved there on 2026-10-01.)
7. How you look inside: peek, interactive mode, the bar widget (a playable copy).
8. **Better together: ai-jail + omabox.** Praise ai-jail (Fabio Akita, AkitaOnRails): it fences what the agent can touch, omabox decides where it draws. The
   tested recipe (ai-jail 2.2.1, omabox 0.4.3, re-run 2026-10-01): `omabox up; eval "$(omabox env)";
   ai-jail --gpu --rw-map "$WAYLAND_DISPLAY" --env WAYLAND_DISPLAY -- ./build/app` runs a jailed app
   on the box's screen. Since omabox 0.3.0 a jailed *agent* drives boxes of its own through
   `omabox broker on` (run by us on 2026-10-01 with ai-jail 2.2.1 and 2.6.2, omabox 0.4.4), with
   what it can't do (`host`, `peek`, interactive boxes, guard, config) said plainly.
9. **Is omabox what you need?** Link out generously and honestly:
   - **Cua** (<https://cua.ai>, <https://github.com/trycua/cua>) when you want an agent to drive
     *your own* desktop without fighting you for the cursor and focus. That is Cua's main selling
     point, and omabox does the opposite (keeps agents off your desktop).
   - **ai-jail** (<https://aijail.io>, <https://github.com/akitaonrails/ai-jail>) to limit what the
     agent itself can read, write and reach. omabox is not a sandbox; ai-jail is, and they stack.
   - **omarchy-in-omarchy** (<https://github.com/jankeesvw/omarchy-in-omarchy>) when you need a whole
     machine (the real installer, system services, a reboot).
   Cards only: the comparison table said the same things again and was dropped (2026-09-29); its
   facts (platforms, cost, security boundary) are in the cards.
10. Install, FAQ, contributors, footer.

Audience: Omarchy users who run coding agents; plugin, theme and app developers on Omarchy; people
arriving from the computer-use crowd (tell them early that omabox is Omarchy-only).

## Decisions (2026-10-04): every release, reviewed

Diogo: a release can change more than the changelog, and asking each time is easy to forget. Agreed:

- **The build keeps following releases by itself** (version, `/changelog`, `/commands`), daily.
- **The rest is reviewed per release, with `/sync-release`, in this repo** (not in omabox: the
  pages and the facts to keep right live here; omabox's tags and CHANGELOG.md are all it needs from
  there). `reviewed-release` records the last release reviewed, so skipping a few loses nothing.
- **A nudge:** the `release-check` workflow opens an issue when omabox has a newer release, and closes
  it when the marker reaches main.
- First run, 0.4.4 → 0.4.8: `omabox ports` on `/commands` (under You and your desktop); SECURITY.md
  linked from /how-it-works and /install; /how-it-works says boxes share your `127.0.0.1`, one box per
  port; the home page's `omabox ls` STATE column is 7 wide. The broker didn't change, so /compare's
  "tested with omabox 0.4.4" stands.

## Decisions (2026-10-09): 0.5.0 to 0.5.2, several monitors in a box

0.5.0 (released with 0.5.1 and 0.5.2 the same day) lets a box have as many monitors as a test needs.
Agreed with Diogo: **no new home page section** (draft 5 made the home page a short tour); the whole
story goes on `/develop`, and the home page gets a teaser that adds no length.

- **`/develop#monitors`, "Every desk you don't have"**, first on the page: a real shot of a box with
  three monitors (`media/monitors.webp`), `up --monitor` and `monitor add/remove`, `output drop
  --cycles` with `gdb` and the SHELL column ("find the crash before your users do"), and what an
  interactive box does with monitors (windows, scaled down; the pointer across them needs omabox's
  aquamarine build). The themes card has `--theme-dir` and `--theme`.
- **Home:** the hero's second tile is a box with three monitors (CSS, transform/opacity only), its
  peek the same shot; step 2 of How it works links `/develop#monitors`; the `omabox ls` panel has
  the SHELL column and an app-menu box of `3 monitors`; one line says git works in a box started from
  a worktree.
- **/how-it-works:** a card for `shot --changed` (6.7x fewer image tokens, the omabox changelog's
  measure) and `pixel`; the skill is about 4k tokens; nothing of `~/.config/omarchy` but plugins
  and themes reaches a box; the widget copy keeps every button slot and ignores a second Down within
  0.4 s, as `plugin/Panel.qml` does.
- **/install and /develop's limits:** a box's monitors are virtual, so real ones (modes, HDR, VRR, a
  real hotplug) and suspend don't run in one, and the lock screen runs but takes no real password.
  /install has `omabox config gpu`, `gpu release` and `omabox reload`.
- `/commands`: monitor, output, reload, pixel, gdb, scroll and which in `site/commands.json`.
- No highlight for the security fixes, the GPU picker and the rest; they land where a list was
  incomplete.

## Decisions (2026-10-09, later): "New in" on the home page

Diogo, after the 0.5.0 update: the home page gets a **"New in 0.5.0" section** that changes with each
release that has a cool feature, with a way back through every earlier one, a history of what omabox
gained. This replaces the rule "no 'new in' on the home page" (2026-10-01).

- **`#new`, after Parallel boxes, before What it is not.** A tab per release with something to show,
  newest first (0.5.0, 0.4.3, 0.4.2, 0.4.0, 0.3.0, 0.2.0, 0.1.1, 0.1.0); the heading says "New in"
  the chosen one. Each panel: the release, its date, a few words, a link to its `/changelog` entry,
  and two to four highlights (a title, a line, a command or a link to the page with the story).
  Fix-only releases (0.4.8, 0.4.7, 0.4.6, 0.4.5, 0.4.4, 0.4.1, 0.3.2, 0.3.1, 0.2.1, 0.1.2, 0.5.1,
  0.5.2) get no tab. Without script every release shows, one under the other.
- Hand-written in `site/omabox.html` (the artifact has no build); `/sync-release` adds a tab when a
  release has something worth one. Security fixes stay off it: they are not a feature, and the
  site says "not a security boundary".
- **The section stays after Parallel boxes** (Diogo asked about moving it first, 2026-10-09: it would
  put release notes before the problem they solve and split the hero from its side-by-side). The hero
  instead opens with one line, "New in 0.5.0 · several monitors in one box →", which jumps to `#new`
  on that release's tab and follows each release with it. From 1080 px up it sits at the top right,
  on the big wordmark's row, right-aligned with the nav (Diogo, 2026-10-09); narrower, the Menu
  button has that corner, so it stays above the hero's tag.
- **"What it fixes" is now "The problem"**, its heading "Without omabox, an agent testing a desktop app
  tests it on your desktop.": read alone, the old heading seemed to say omabox did that. The id stays
  `#fixes` and the hero's button still says "What it fixes".

## Decisions (2026-10-01): the 0.4.3 update, and pages

omabox went from 0.2.0 to 0.4.3 in three days (three releases on 2026-10-01 alone), and the page's
reference parts went stale with it (the checklist: `UPDATE-0.4.3.md`). Agreed with Diogo:

- **Story by hand, reference generated.** What barely changes between releases (the promise, the
  problem, parallel boxes, ai-jail, compare, install) is written by hand. What changes every release
  (every command, `up`'s options, the changelog, the version) is generated by `build.mjs` from the
  omabox repo at its latest release tag, so it can't go stale.
- **Four pages:**
  - `/`: the story, a little shorter. Commands keeps the typed terminal and the six commands agents
    use most, then "All commands →"; "And the rest" and `up`'s options move out. Agents gets a
    **Saves** card ("sign in once, every box starts signed in"). Look inside gets keys-to-box and
    `clip`. A line points developers to `/develop`.
  - `/commands`: every command and option, generated from `omabox help` at the latest tag, with
    hand-written examples for the most used ones (`log`, `events`, `lua` live here).
  - `/develop`: for plugin, theme and app developers and Hyprland/Omarchy contributors, by hand:
    `up --plugin` diagnostics and `restart-shell`, `ls --json`, saves, `--omarchy`, `--hyprland`.
  - `/changelog`: generated from the omabox `CHANGELOG.md`.
- **The version is fetched at build time** (the latest release), with the source's as the fallback,
  like the contributors. In the hero it will link to `/changelog`.
- **No "new in" on the home page** (the rule stays); what's new lives on `/changelog`. (Replaced on
  2026-10-09: the home page has a "New in" section.)
- **omarchy-pkgs (omacom/omarchy-pkgs#754): say nothing until it merges.** "Coming" would promise a
  maintainer's decision. Have the package install block ready for the day it does.
- **Order:** first fix what was wrong on the single page and ship it (done 2026-10-01: version,
  ai-jail broker, install, skill, widget keys, keys-to-box, `clip`); then the pages (done
  2026-10-01); then re-check the claims in `UPDATE-0.4.3.md` section 3.
- **How the pages came out** (2026-10-01): `/commands` lists all 31 commands of 0.4.3 in six groups,
  each with a line, examples and its exact synopsis. 0.4.3 had no help per command, so the rest of
  `omabox help` showed once, as "The details"; since 0.4.4 (`@` lines in the usage heredoc) each
  command shows its own `omabox help CMD` text (29 of 31), and "The details" is gone. `/changelog` renders `CHANGELOG.md` at the release. `/develop` is plugins,
  themes and apps (the stock bar, plugin diagnostics, `ls --json`, saves, `run -d --replace`,
  `--systemd`, the skill), then Hyprland and Omarchy themselves, and what a box can't test.

## Decisions (2026-09-27)

- **Release:** 0.2.0 (not "v2"). The site ships with it.
- **Separate project** (this folder), not a `site/` dir in the omabox repo.
- **Contributors:** code contributors only (GitHub contributors API, bots filtered out), identical
  tiles, alphabetical, no counts, Diogo included, no "maintainer" badge.
- **No GitHub organisation for now**; only if the project really grows.
- **Edit and test as an online artifact** until launch; then omabox.app on Cloudflare Pages
  (decided 2026-09-28). This repo went public on 2026-09-28, before launch, so Actions could deploy.
- **Don't copy btso.dev** (Tyler's site; he is our only other contributor): no headshot hero, no
  daily ship grid, no ASCII bar charts, no ship log.
- **Lightweight is a feature.** cua.ai nearly froze this machine (two always-on WebGL scenes on the
  iGPU starve Hyprland). No WebGL/canvas scenes, no scroll-jacking; animations are transform/opacity
  only, pause when out of view (IntersectionObserver), and respect `prefers-reduced-motion`.

## Decisions (2026-09-28)

- **Domain: omabox.app, hosted on Cloudflare Pages.** omabox.com is taken.
- **Contributors are fetched at build time** from the omabox repo: people only. Bots and AI agent
  accounts (Claude, Codex, Copilot...) are dropped; human first names (devin, jules, cody) are not
  treated as agents.
- **No marketing video made for the site.** It uses what exists (since 2026-10-01 the omabox repo's 43 s
  clip, `clip-0.2.0.mp4`, in place of the 0.1.0 55 s demo, which was out of date; screenshots,
  CSS scenes). A problem-then-fix video may come in a later version, or only for x.com.
- **Show the problem before the promise** (the side-by-side scene), and cover all of 0.2.0.
- **Praise ai-jail and show the two together**, with only what was tested.
- **More motion, still light:** sections fade in once, a glint runs along each section's top edge,
  the header shows scroll progress and the current section, the promise labels get crossed out.
  All transform/opacity, once or paused off screen. Measured: about 2% Chromium GPU at 1080p with
  the hero's loops on screen, near 0 elsewhere.

### Rejected, and why

| Draft | What it tried | Diogo's verdict |
|---|---|---|
| 1 `reference/1-pixel-zoom` | Pixel font (Silkscreen), the logo's lid opening, long sticky scroll zooms from box to box | "Feels old in a bad way", animations take too much scroll, pixel font is bad |
| 2 (artifact v1, see `reference/2-peek-frame`) | IBM Plex, the hero's peek window grows into a frame around the page | First zoom was bad: an empty frame grew, the content didn't grow with it |
| 3 `reference/3-nested-zoom` | Real camera zoom through 7 nested boxes (content inside each box scales with it), Lenis smooth scroll, depth pill | Better, kept as reference, but slow; too much time spent zooming; scroll-locked; nesting depth is not the main idea |
| 4 `site/omabox.html` | Parallel boxes, the promise on top, links out, cut frames, logo highlighted | **The one we iterate on** |

Liked along the way: entering a box (as a feeling, not a long zoom), the typed terminal (herdr.dev
style), the playable widget, the demo playing inside a box, the compare section and linking ai-jail,
aijail.io's plain narrative and compare page as a reference.

## Visual system (draft 4)

- **Dark, neon, "modern cyberpunk", Tokyo Night only** (the theme the mark is drawn in). Dark only,
  by choice. The theme switcher is gone (2026-09-28): four swatches looked cheap, and a nicer menu
  (the mark in each theme's colours) was still more than the page needs.
- **Type:** Chakra Petch for headings (600, moderate sizes: h1 clamp(34px, 4.3vw, 58px), h2
  clamp(26px, 3vw, 40px); Diogo found big bold headings too much), Instrument Sans for text,
  JetBrains Mono (Omarchy's own font) for code, labels and UI chrome. Labels: mono, uppercase,
  wide tracking, a small glowing dash before them.
- **The logo is the star:** one mark only. At the top of the page the big pixel mark (with its glow
  and "0.4.3 · for Omarchy", the version from the build) sits in a see-through header; the first 120 px of scroll shrink it into
  the bar's corner, as if into a box, while the bar's background fades in (2026-09-28). It lights up
  pixel by pixel. Clicked, at any size, it breaks and the page goes back to the very top (2026-09-29): its pixels burst, fall into a heap under it (a different heap each time), blink like loot in a game, vanish, and it powers on again. The wordmark sits 10 px further right at full size so the heap never reaches it (WAAPI transform/opacity on the 75 rects, only while it plays; no measurable GPU cost). Mark geometry (15x15): outer frame with gaps at the top right and bottom left, inner
  square with a 2-row bar. SVG path is in the page (`<symbol id="m">`) and in the omabox repo's
  `assets/`.
- **Cut frames:** cards, buttons, the install bar, box tiles and avatars have their top-right and
  bottom-left corners cut, echoing the mark's gaps (`.cut` + `.in`, `--cut` size).
- **Box = green frame.** Anything that is a box (tiles, peek windows, pop-ups) is framed in the
  brand green with a green-tinted title bar; your own desktop is neutral.
- Neon glow only on key words and the brand. The background is an aurora of the theme's colours,
  drawn once (2026-09-29): green by the mark, blue top right, violet and cyan lower down. It replaced
  a faint square HUD grid Diogo didn't like; also tried: plain, dots, scanlines, scattered pixels,
  grain.
- No horizontal scroll on phones, down to 320 px: grids use `minmax(0, 1fr)` columns so long code
  scrolls in its block, and inline code wraps under 480 px. `overflow-x: clip` on the body hides
  overflow on desktop but not on phones, so it is no fix.

## Interactions (draft 4)

- Hero live view: your desktop (nvim typing, your cursor still, counters stuck at 0) beside three
  busy box tiles (clicking through an app, checking the launcher, running 42 tests). CSS loops,
  paused off screen.
- A box opens in place: clicking a tile grows it (~0.4 s) into a real screenshot of a box; the clip
  video opens the same way, inside a box, not a new window.
- Parallel lanes: worktree → agent → box; "+ Start another agent" boots one, "down" ends one; an
  `omabox ls` panel in the real column format updates.
- Typed terminal (once, when scrolled to; replay button) with a peek that follows it.
- Playable widget: the real panel's rows, actions, keys (↑↓ p s d n r), settings face.

## Facts to keep right

- Every screenshot on the page was taken by omabox in a box (see `site/media/README.md`).
- Command output shown must match the CLI at the latest release tag (`v1.0.0` on 2026-10-27,
  <https://github.com/diogochaves/omabox/tree/v1.0.0>; the 1.0 site, branch `site-1.0`, reviewed
  against it on 2026-10-27, `reviewed-release`).
  The install steps and README links on the page follow main. `omabox ls` columns: `NAME MODE SIZE STATE SHELL NET IDLE PLUGINS` (STATE 7 wide since 0.4.7, SHELL 14 since 0.5.0; NET is `connected` or `isolated`; SIZE is `N monitors` for a box with more than one). Default idle is 2h
  (`0m/2h`), and a session's box goes down when its agent exits.
- The Drive terminal's output was captured from a real 0.2.0 box on 2026-09-28 (to re-capture
  from 0.4.3, or confirm unchanged: `UPDATE-0.4.3.md` section 3) (window titles
  shortened to `"~"` so no user or host name shows). In a box, `pkexec` prints `pkexec must be
  setuid root` and exits 127: no prompt reaches you.
- Claims about other projects were re-checked against their own sites and READMEs on 2026-10-01:
  Cua is mainly cloud fleets for training and evals, now with local sandboxes too, and its Driver
  works beside you on your desktop (experimental on Hyprland and Omarchy, LibreOffice Calc and
  Inkscape; its README now leads with Driver sessions on an Omarchy desktop); ai-jail runs on Linux,
  macOS and Windows through WSL2 (2.6.2 is current; the app recipe passes with 2.6.2 and omabox
  0.4.3, and with 2.2.1 and omabox 0.5.2 on 2026-10-09: a jailed foot opened in the box); omarchy-in-omarchy installs itself in about 30 minutes once, then boots in about 18 s,
  8 GB of RAM by default (its README doesn't mention audio or suspend).
- The ai-jail broker (`omabox broker on`) broke with ai-jail 2.6.2, which passes bwrap's options
  through a memfd (`--args FD`, ai-jail #147) instead of its command line, where the broker read the
  jail's limits. omabox 0.4.4 (2026-10-01) reads them from that memfd; checked with ai-jail 2.2.1
  and 2.6.2 (a jailed agent ran up, run -d, windows, shot, lua, ls, down; host, peek, interactive
  boxes, guard and clip refused).
- A box (default `up`) measured on 2026-10-09 with omabox 0.5.2, three starts each: on an AMD iGPU
  up in 4.9–5.2 s and 409 MB (PSS, every process carrying `OMABOX_BOX`), on an NVIDIA RTX dGPU up in
  3.1–3.2 s and 704 MB. The site says "400 to 700 MB, up in 3 to 5 s". (0.4.3 on 2026-10-01: 4.2 s,
  400–500 MB.) Both /compare recipes re-run on 2026-10-09 with ai-jail 2.8.1 and omabox 0.5.2 (the
  broker on for the run, then off): a jailed `claude -p` drove its own box (up, ls `isolated`, run -d,
  windows, shot -o into its project, down; host refused) with only ai-jail 2.8's default egress to
  its API, and foot in a jail drew in a box and saw no `~/.ssh`. Both captions said 2.8.1 and 0.5.2.
- **For 1.0.0** (omabox#390, measured 2026-10-27 on the candidate f4f13bb; the tag changed no code
  after it): entering a box (`run -- true`) about 3 ms, median of 40; default `up` on the AMD iGPU
  5.0 s and 492 MB, on the RTX 3.1–3.2 s and 605 MB: the site says "up in 3 to 5 s, about 400 to
  600 MB". Both /compare recipes pass with ai-jail 2.10.0 (boxes also ran inside 2.12.0); captions:
  "Tested with ai-jail 2.10.0 and 2.12.0 and omabox 1.0 on Linux, and before that with ai-jail
  2.2.1, 2.6.2 and 2.8.1." Omarchy's stock bar in a 1920x1080 box is 26 px. The home page's GPU cost
  at 1080p on the RTX (2026-10-27, Look H): 0–0.5% Chromium at rest on any section, the hero's scene
  included; 9% while paging through the whole page non-stop.
- **For 1.5.3** (measured 2026-11-25 for the 1.5 site, three starts each, PSS of every process carrying
  `OMABOX_BOX`, 5 s after `up`): an Omarchy box on the AMD iGPU 5.3–7.2 s (the first start cold) and
  501–522 MB, on the RTX 3.3–3.6 s and 618–621 MB; a plain box (`--desktop plain`) 2.8–3.0 s and
  164 MB on the iGPU, 1.0 s and 243 MB on the RTX. The site says "3 to 6 s, about 500 to 600 MB; a
  plain box 1 to 3 s, under 250 MB". Both ai-jail recipes pass with ai-jail 3.3.0 and omabox 1.5.3
  (a jailed foot drew in a box and saw no `~/.ssh`; through the broker, its maps given by `--map`, a
  jailed session ran up, ls `isolated`, run -d, windows, shot -o into its project, down; host, peek
  and `up --interactive` refused). A bare jail: project rw, `/usr` ro, a fresh home, the env cut, the
  web refused; `ai-jail --dry-run claude` allows api.anthropic.com and the package registries.
  `look page` on a page served from the host's 127.0.0.1 and `look plugin DIR --open` both work.
  Wrong and fixed then: `up --desktop desk --autoreload` did not reload when the copy was edited
  (`omabox reload` does), so `/uses` shows reload and `snapshot`/`diff`; `diff --seed` on a desk box
  lists every copied plugin; Omarchy 4.5 has no shell-restart bind; Omarchy's `./test/shell` (the
  2026-10-07 checkout) fails 16 to 19 of 321 files in a box, a different set each run, so no page
  says its tests pass there.
- omabox is not a security boundary: always say so where safety comes up.
- **For 1.6.1** (reviewed 2026-11-26, nothing measured again): the site gained `scene` and `frames` on
  /commands, a 1.6 tab in "New in" on /changelog, and /uses' desk example went back to
  `up --desktop desk --autoreload` (omabox#482 fixed; the `reload` line was its workaround). The
  `snapshot`/`diff before` examples stay: `diff --seed` on a desk box still lists what the desk's own
  plugins write once its shell runs. The new examples' arguments were checked against 1.6.1 in a box;
  /safety's "Tested with ai-jail 3.3.0 and omabox 1.5.3" captions stay, the recipes were not run again.
- **For 1.8.0** (reviewed 2026-12-04, with 1.7.0; nothing measured again): Omarchy 4.0 runs no Omarchy box
  since 1.8.0 (plain ones only), so /install, /desktops, the home page's install band and `/install.md`
  say "Omarchy 4.5 or later", with 4.6's release candidate tested (1.7.0). "New in 1.8" on the home page
  and /changelog: what shared the GPU (`gpu`, `frames`), `frames -- ACTION`'s marks and steady pace, the
  not-responding dialog said by `wait`/`shot`/`look`, and `scene`'s `show`/`focus`. 1.7.0 is fixes for
  Omarchy 4.6 and gets no tab. New contributor: OmarGonD (omabox#503). `up --scene -` with an empty
  scene and `gpu`'s shared line checked against 1.8.0 in a box.
- **For 1.14.0** (reviewed 2026-12-11, with 1.9.0 to 1.13.0; nothing measured again): "New in 1.14" on the home
  page (`up --pkg`, the caches pacman's hooks build, `aur build`, a known shell in a plain box); /changelog gained
  tabs for 1.14, 1.13 (Noctalia v5, Caelestia, Waybar and Dux 2.x checked in a desk box; a stock box names nobody),
  1.10 (`--home-ram`, `log missing`) and 1.9 (subagents told apart). 1.10.1, 1.11 and 1.12 are fixes and get none.
  `tree`'s figure follows the README's one measurement, about 60 tokens against about 1.2k for a whole screen at
  `--fit 1280` (it was 17 against 1.5k). Hyprland 0.57.2 is the version tested (/install). /safety's refused list
  follows 1.10.1's (every browser channel, editors, Telegram, KDE's wallet, shell histories, stores moved by an
  env var), the seeded look is checked for keys, and the guard refuses `notify-send`. A clean or stock box is
  `user@omabox` in git too (/uses). `up --desktop plain --net isolated --pkg waybar --shell waybar` run against
  1.14.0 in a box: Waybar drew, 11 packages the host lacks laid in, the line the changelog tab quotes is its own.
  Omarchy's `test/shell` fails 3 of 300 files in a box since 1.9.0 (root-owned folders); still no page says it passes.
- **For 1.19.0** (reviewed 2026-12-29, with 1.14.1 to 1.18.0): the home page says "New since 1.14: press a button by
  its name", four highlights from 1.15 to 1.19 rather than one release's (Diogo's call: 1.19 alone is mostly fixes);
  /changelog has a tab each for 1.19, 1.17, 1.16 and 1.15 (1.18 is fixes). Install leads with the ready package on
  Arch and Omarchy, on the home page, the band, /install and `/install.md` (its download and sum check run as written
  on 2026-12-29; the `pacman -U` line is the user's). passt 2026_12_23 stops every omabox before 1.19.0: said on
  /install. /safety has SECURITY.md's 13 rules, each linked to its own section (the anchor is made from the rule's
  title: check them when a title changes), and `omabox ask` as the one thing that reaches the screen unasked. Vulkan
  apps on NVIDIA fail only with a screen connected to the card (1.14.1). Both ai-jail recipes run again with ai-jail
  3.10.1 and omabox 1.19.0: a jailed foot drew in a box and saw no `~/.ssh`; through the broker, its maps given by
  `--map`, a jailed shell ran up, ls `isolated`, run -d, windows, shot -o into its project, down; host, peek, ask and
  `up --interactive` refused. The mise workaround is gone: ai-jail 3.3.1 fixed it (its release notes; `claude
  --version` starts in a bare jail here, where `claude` is Arch's package, not a mise wrapper). The `controls` and
  `press` output shown is from a small GTK 4 window in a plain box.
- **For 1.20.0** (reviewed 2026-12-30): mostly fixes, so the home page keeps its "New since 1.14" and its four highlights,
  with the range moved to 1.15 to 1.20; /changelog has a 1.20 tab. WebKitGTK (Tauri, Wails) joins what `tree` and `press`
  read (/develop), end-4's dots join the desk box's shells (/desktops, /install), and /desktops says a short password typed
  into a Quickshell config's own source does go into a desk box (SECURITY.md, S3). Run against 1.20.0 in a box: `controls`
  and `press` on a small WebKitGTK 6.0 page, and `run -d --wait -- libreoffice --writer`, which ended with the document open
  in an Omarchy box and a plain one. Not run here: a file dragged between apps, end-4's dots (omabox's own tests and
  changelog), the ai-jail recipes (their captions stay at 1.19.0).
- **For 1.21.0** (reviewed 2026-12-30): fixes to answers that were wrong, so the home page keeps its "New since 1.14" and its
  four highlights, with the range moved to 1.15 to 1.21; /changelog has a 1.21 tab. `tree --absent` has a card on /develop,
  `sheet` is on /commands and in /uses' themes example, and is refused from a jail (/safety, SECURITY.md S9). /desktops links
  omabox's guide to trying a shell. Run against 1.21.0 in a plain box: `tree --absent` on a small GTK 4 window (the text
  there: 1; hidden: 0, the line the pages quote; the app stopped: 2), `wait tree --gone --window-stays`, `press`, `sheet`,
  `gdb --pid --watch` on an app that crashes. Not run here: the guide's `--pkg` commands (omabox's docs ran them the same day), an
  app that falls back to the CPU on NVIDIA, the ai-jail recipes (their captions stay at 1.19.0). Fixed in the build: /commands
  had the page's own source pasted into it twice (a `$'` in the help text, live since 1.20.0 at the latest), and the
  changelog's links to the repo's files led to the home page. /install says to start boxes again after a source update.
- **For 1.22.0** (reviewed 2026-12-31): right answers, speed and the guard, so the home page keeps its "New since 1.14" and its
  four highlights, with the range moved to 1.15 to 1.22; /changelog has a 1.22 tab. /safety says how an outdated guard shows
  itself and that omabox never changes an agent's settings by itself; /install says why only `doctor --smoke` is sure. The
  speed line is omabox's own speed run against 1.21.0 (the same day: `windows` -43 %, `tree` -46 %, `controls` -52 %, `press` -17 %).
  The guard's message was seen in live Claude Code and Codex sessions. Not run here: two windows of one title (omabox's own
  tests), the ai-jail recipes (their captions stay at 1.19.0).
- **How long a command takes** (Diogo, 2026-12-31): a section on /how-it-works, not the home page, with omabox's own times only: no
  other tool, no older version. The times are medians of `test/bench/speed.sh` on 1.22.0, rounded so a quiet run and a busy one both
  back them; run it again when a release moves one. Why a press waits: 75 actions recorded five times each (omabox's
  `.local/speed-2026-12-30/waits/`). Halving the 300 ms saves 0.17 s an action and misses 32 late changes of 220, not 28. The
  miss rate stays off the page (the actions were picked for late changes), and so does any "in X sessions": the past
  sessions were read for tokens, not for waits.

## Open

- The 0.4.3 update: `UPDATE-0.4.3.md` section 3 is done (2026-10-01); what is left there is the
  package install block, waiting for omacom/omarchy-pkgs#754.
- The pop-ups (a box tile's peek, the clip) checked on omabox.app on 2026-10-01: in Diogo's Chrome
  (they open, fit, close with Esc, no console errors) and in a box's Chromium (the clip plays). Not
  yet checked: moving between pages inside the artifact viewer.
- Launched at omabox.app on 2026-09-29 (AGENTS.md, "Hosting"). SEO: the build writes a description,
  canonical, Open Graph and Twitter cards, JSON-LD, `robots.txt` and, for omabox.app only,
  `sitemap.xml` (every page). The omabox repo's website field and README link the site. Google Search
  Console: the `https://omabox.app/` property is verified (the meta tag the build writes) and
  `/sitemap.xml` was submitted on 2026-09-29 (processed 2026-09-30, one page then); Google rereads it
  by itself and finds the new pages.
- Light theme? (Dark only was a choice in drafts 3-5; revisit if asked.)
