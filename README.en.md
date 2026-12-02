# dsh-gd

<p align="left">
  <a href="./README.md"><b>中文</b></a>
  &nbsp;|&nbsp;
  <a href="https://github.com/hanqi007?tab=followers">Follow us</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/hanqi007/dsh-gd"><img src="https://img.shields.io/github/stars/hanqi007/dsh-gd?style=flat-square&logo=github&label=GitHub" height="18" alt="GitHub"></a>
</p>

<details>
<summary>🌐 Languages</summary>

- [简体中文](./README.md)
- [English](./README.en.md)  ← current

</details>

---

A DSH boot animation (**Star Valley**): a small island floating in a sea of stars — grass, tree shadows, a
little house with its lights on, four slowly drifting planets. The title fades in, then the curtain rises.
Everything is drawn with original inline SVG + CSS. No screenshots, videos, or external assets.

Ships with a settings panel (Settings → "Star Valley") to adjust playback timing, speed, dwell time, copy,
and interaction switches. Works on both the web profile and DeepSeek Harness Desktop.

## Scene

| Element | Implementation |
|---|---|
| Starfield | Deep blue → dark green gradient + 110 random star particles (each twinkles) |
| Main island | Grass ellipse + layered rock base, floating slowly up and down |
| Trees | Round canopies with three stacked color layers, rounded-rectangle trunks |
| House | Triangular roof + walls + warm light inside an archway + round window (breathing) |
| Mini planets | Four spheres in different colors, each drifting with its own period and delay |
| Text | Title + subtitle, fading in with a delay |
| Loading | A thin progress bar filling up |

## Configuration

Stored in `~/.dsh/dsh-gd.json`. Can also be edited in the settings panel (writes to disk immediately,
takes effect on next refresh).

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `true` | When off, go straight to the main UI |
| `mode` | enum | `session` | `session` / `always` / `once` / `daily` |
| `speed` | number | `1` | 0.35 – 3, scales text, loading bar, floating animation, and dwell time |
| `duration` | number | `6200` | How long to dwell before auto-reveal (ms, 1200 – 20000) |
| `title` | string | `星布谷地` | Main title |
| `sub` | string | `LOOMIX · GUDI` | Subtitle |
| `allowSkip` | boolean | `true` | Click / keypress to skip |
| `showLoading` | boolean | `true` | Loading bar at the bottom |

Bad data never corrupts the config: an invalid `mode` falls back to `session`, numbers are clamped to their
range, and a blank title reverts to the default.

## Behavior

- Click anywhere / press any key → reveal immediately (ignored when `allowSkip` is off)
- No interaction → auto-reveal after `duration` ms
- Reveal fades out, removes the root node, and releases the scroll lock
- When a mode already played (e.g. `session`), the splash is **removed outright and never rendered**, so there
  is no black flash
- A fallback timer guarantees that no exception can leave the user stuck on a black screen

## Structure

```
dsh-gd/
├─ build.mjs          src → lib (concatenate runtime, inject defaults, generate demo)
├─ src/
│  ├─ scene.js        Scene SVG (pure functions: buildScene / buildLayer)
│  ├─ boot.js         Runtime: config, modes, timing, skip, reveal
│  ├─ boot.css        Styles (all durations written as calc(base / var(--gd-speed)))
│  └─ client.js       Settings panel + desktop self-boot
├─ lib/               Build output (index.js is hand-written, the rest is generated)
├─ test/              Three smoke suites: host / splash / panel
└─ demo.html          Double-click to view
```

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/dsh-gd/config` | Current config + defaults + version |
| POST | `/dsh-gd/config` | Save config (returns the normalized result) |
| GET | `/dsh-gd/splash.css` | Styles |
| GET | `/dsh-gd/splash.js` | Runtime |
| GET | `/dsh-gd/replay` | Standalone preview page (used by the "Preview now" button) |

## Desktop

The desktop does not use the Host's `tapIndex` injection; instead `selfBoot()` in `lib/client.js` handles it:
read config → check mode → mount the root node, pull the CSS and runtime itself. Desktop and web therefore
behave identically.

## Build and test

```bash
node build.mjs
node test/smoke-host.mjs    # 37 checks
node test/smoke-splash.mjs  # 35 checks (runs the runtime for real in a fake DOM)
node test/smoke-panel.mjs   # 26 checks
```

All green: 98 checks.

## Installation

**Direct download**: [`dsh-gd-2.7.1.tgz`](https://github.com/hanqi007/dsh-gd/releases/download/v2.7.1/dsh-gd-2.7.1.tgz) (latest stable)

Or pick a version from the [Releases page](https://github.com/hanqi007/dsh-gd/releases).

Install with the command shipped with DSH. **Fully quit DSH** before installing, then restart it afterwards.

```powershell
# Official desktop app (profile is always "desktop")
D:\DSH\resources\runtime\cli\bin\dsh.cmd plugin --profile desktop add "C:\Downloads\dsh-gd-2.7.1.tgz"

# Browser WebUI (profile is "web")
npx -y @deepseek-ai/dsh plugin --profile web add "C:\Downloads\dsh-gd-2.7.1.tgz"
```

After installing, the config entry appears under **Settings → Star Valley**.

> `dsh.cmd` lives in the DSH installation directory. If yours is elsewhere, replace the path with
> `<DSH install dir>\resources\runtime\cli\bin\dsh.cmd`.

## License

MIT

## Licensing

This project uses a **custom license** based on Apache License 2.0 with additional restrictions. See
[LICENSE-CUSTOM.md](./LICENSE-CUSTOM.md) for details.

In short:

- ✅ Free to use, modify, and distribute
- ✅ Charge for services around this software (support, customization, hosting, training)
- ❌ Do not make this software itself the subject of paid sale (selling installers, download links, or
  charging for it separately)
- ❌ Do not charge distribution fees unless you are the seller of the service

The full Apache 2.0 text is in [LICENSE](./LICENSE).
