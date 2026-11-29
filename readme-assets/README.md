# README artwork

Source for the banners and illustrations at the top of every Pulsar README (`.github/assets/*.png` in each repo,
`profile/assets/*.png` in the org `.github` repo). Built from the brand tokens: dark space background, electric
indigo + cyan, Space Grotesk / Hanken Grotesk / JetBrains Mono, pulse-ring logo.

| Section id | Used as |
|---|---|
| `hero-org` | `.github` → `profile/assets/hero.png` |
| `hero-desktop` | `pulsar-desktop` → `.github/assets/hero.png` |
| `hero-mobile` | `pulsar-mobile` → `.github/assets/hero.png` |
| `hero-relay` | `relay` → `.github/assets/hero.png` |
| `hero-embedded` | `pulsar-embedded` → `.github/assets/hero.png` |
| `feat-e-client`, `feat-e-host` | pulsar-embedded `.github/assets/` |
| `hero-core`, `hero-proto`, `hero-web`, `hero-design` | `.github/assets/hero.png` in that repo |
| `steps` | `steps.png` (desktop, mobile, org profile) |
| `stats` | `stats.png` (desktop, org profile) |
| `family` | `family.png` (pulsar-core, pulsar-proto) |
| `palette` | `palette.png` (design) |
| `feat-gaming`, `feat-remote`, `feat-security` | pulsar-desktop `.github/assets/` |
| `feat-m-control`, `feat-m-gaming`, `feat-m-share` | pulsar-mobile `.github/assets/` |

## Regenerate

1. Put the app screenshots the banners embed into `img/` (git-ignored):
   - from `pulsar-desktop/docs/screenshots/`: `connect-dark.png`, `gaming-light.png`
   - from `pulsar-embedded` (`cargo run -p pulsar-console-ui --example snapshots --release`): `11_home_hosts.png` → `ps5-home.png`,
     `08_split_setup.png` → `ps5-split.png`
   - from `pulsar-mobile/docs/screenshots/`: `connect.png`, `game-mode.png`, `my-device.png`, renamed with an
     `m-` prefix (`m-connect.png`, ...)
2. From a folder with Playwright installed (e.g. `website/`): `node ../design/readme-assets/render.mjs [id ...]`
3. Copy `out/<id>.png` to the paths above.

The desktop screenshots come from the browser mock of the UI (`bun run dev` in `pulsar-desktop`, 1280×800 at 2×,
English, light and dark theme).
