# ColorHunt

A party game for friends: you get a target colour and 45 seconds to find something real that matches it. Your phone's camera scores how close you got.

[![CI](https://github.com/UbaJaz/Color_Hunt_YC1/actions/workflows/ci.yml/badge.svg)](https://github.com/UbaJaz/Color_Hunt_YC1/actions/workflows/ci.yml)

React, TypeScript and Vite, with a separate colour-science package. Installable as a PWA. No sign-up.

## Try it

**Live: [colorhunt-game.vercel.app](https://colorhunt-game.vercel.app)** (open it on a phone: the game needs a camera). Demo video: [youtu.be/lmhUB0jouaE](https://youtu.be/lmhUB0jouaE).

| Lobby | Your turn | Result | Reveal | Online room |
|---|---|---|---|---|
| ![Lobby](docs/showcase/1-lobby.png) | ![Capture](docs/showcase/2-capture.jpg) | ![Result](docs/showcase/3-result.png) | ![Reveal](docs/showcase/4-reveal.png) | ![Online](docs/showcase/6-online.png) |

## What it does

- **Pass and play** on one phone, or **online** with a room code, each player on their own phone.
- The camera picks out the colour of the object you tap (k-means in CIELAB, glare and lighting checks) and scores it against the target with **CIEDE2000**, the colour-difference formula used in print and paint.
- An optional white-balance shot corrects for the room's lighting.
- Friends vote on each other's finds for bonus points, then a reveal shows every pick next to the target.
- Colour packs, theme prompts, memory mode, two-colour rounds, a daily challenge with a streak, challenge links, a colour-blind aid, and a shareable results image.

## How it was built

Jaswin Chinthala and Ubayd Hattas built it with **Claude Code**: the first version in July 2026, most of the game features in November. Jaswin built the colour-science package and most of the later game features; Ubayd built the first pass-and-play game loop and capture flow, and set up CI and Dependabot. Claude Code wrote the code from written plans and briefs, and separate audit passes (kept in `docs/archive/`) turned what they found into fix commits. The colour science has its own test log in [docs/VERIFICATION.md](docs/VERIFICATION.md), and CI runs the tests, lint and a production build on every push.

**Not yet checked on real phones:** the camera, white-balance lock, share sheet, PWA install and a full online round with several real players have only been tested in desktop browsers and headless Chrome.

## How to play

1. **Lobby:** add the players on one phone.
2. **Calibration:** a quick white-balance step for the room's lighting.
3. **Capture:** each round has a random target colour. On your turn, point the camera at a real object you think matches and capture it (you can retake).
4. **Results:** the game extracts the object's colour, scores the match with CIEDE2000 and assigns a rarity tier. Pass the phone on.
5. **Voting:** once everyone has played, players vote for bonus points.
6. **Reveal and leaderboard:** the target is shown next to every pick with how close it was and where the points came from. Scores add up across rounds.

### Scoring

Colour match (0-100, from CIEDE2000) + vote bonus (0-15) + **spot-on bonus** (+5 under deltaE 2, +3 under 4) + **streak bonus** (+3 / +5 / +8 for 2 / 3 / 4+ rounds in a row scoring 80 or more).

### Game options

- **Colour packs:** All, Nature, Pastel, Neon (preset rounds only).
- **Theme prompts:** each round says where to hunt ("Find it in the kitchen").
- **Two-colour rounds:** find a warm and a cool object in 60 seconds; the round scores the average.
- **Memory mode, random colours, difficulty, 3/5/7 rounds.**
- **Daily challenge:** one fixed seed per calendar day (lobby button, or "Today's daily" in an online room); your best score and daily streak are kept on the device.
- **Preferences:** colour-blind aid (colour names and "lighter / redder" hints), sound and vibration toggles.

The app is an installable PWA (manifest plus an offline-fallback service worker that always tries the network first).

## Setup and run

```bash
# Install all workspace dependencies (root + packages/color-science)
npm install

# Start dev server (also builds packages/color-science first)
npm run dev

# Run color science tests only
npm test --prefix packages/color-science

# Build for production
npm run build
```

`npm run dev` and `npm run build` both build `packages/color-science` first (via the `build:color-science` script), so a fresh clone works with no extra manual steps. If you edit anything under `packages/color-science/src`, re-run `npm run build:color-science` (or just `npm run dev`/`npm run build` again) to pick up the change — the app imports the package's compiled output, not its TypeScript source.

---

## Architecture split

### `packages/color-science/` — Jaswin's track

Isolated TypeScript sub-package. Pure functions, no React, no DOM, browser-portable (the browser entry point excludes the Node-only `sharp` dependency used in tests).

Key modules:
| File | Responsibility |
|---|---|
| `kmeans.ts` | CIELAB k-means (k=3), size-weighted scoring, hue-merge, specular penalty |
| `ciede2000.ts` | CIEDE2000 ΔE and score conversion |
| `confidence.ts` | sRGB-space lighting quality assessment with dark/light object disambiguation |
| `rarity.ts` | Lab-space rarity tier classification + unlock gate |
| `calibration.ts` | White-balance estimation and application |
| `bonusVoting.ts` | Community voting score multiplier |
| `colorConversion.ts` | sRGB ↔ CIELAB |
| `outlierRejection.ts` | 2-σ outlier removal within dominant cluster |
| `imageLoader.ts` | Node-side sharp loader (test/dev only) |
| `browser.ts` | Browser entry — re-exports all public API except `imageLoader` |
| `types.ts` | Shared `RGB`, `Lab`, `Region` types |

See `packages/color-science/HANDOFF.md` for the full public API.

### `src/` — Ubayd's track at first (UI / game flow), extended by Jaswin

```
src/
├── App.tsx                    — top-level shell, screen state machine
├── screens/
│   ├── CaptureScreen.tsx      — camera → capture → tap-to-select → confirm, owns the canvas ref
│   └── ResultsScreen.tsx      — swatch comparison, score, Delta E
├── components/
│   ├── camera/
│   │   ├── CameraView.tsx         — live feed + permission states
│   │   ├── CaptureButton.tsx      — dumb capture trigger
│   │   ├── PhotoPreview.tsx       — captured photo, tap-to-select, retake/confirm
│   │   ├── TapRegionOverlay.tsx   — crosshair + sample-region rectangle
│   │   └── TargetColorBanner.tsx  — round's target color, overlaid on the camera view
│   └── ui/
│       └── ColorSwatch.tsx    — colored square + label
├── hooks/
│   ├── useCamera.ts           — getUserMedia lifecycle + permission state machine
│   └── useTapSelection.ts     — tap → region selection (delegates sizing to @color-science)
├── state/
│   └── GameStateContext.tsx   — players, rounds, target colors (local React state)
├── data/
│   └── targetColors.ts        — placeholder 20-color target library (real palette is Day 6 scope)
├── types/                     — RGB/Region re-exported from @color-science, plus app-only types
└── utils/
    └── imageCoordinates.ts    — click-to-natural-pixel mapping for object-fit: cover
```

### How the app talks to `@color-science`

`vite.config.ts` aliases `@color-science` to `packages/color-science/dist/browser.js`. `tsconfig.app.json` mirrors that with a matching `paths` entry so type-checking resolves the same way. `CaptureScreen.tsx` calls `extractColorFromCanvas()`, `rgbToLab()`, `deltaE2000()`, and `deltaEToScore()` directly from that import — the app does not reimplement any of this math.

---

## Known limitations

### Rarity classification (chroma-only gap)
Lab chroma alone cannot separate "vivid primary" (spec: Common) from "fluorescent/metallic" (spec: Rare). A pure sRGB red has C\*≈105 and blue has C\*≈134 — both higher than Fluorescent Pink (C\*≈85) or Metallic Gold (C\*≈63). The current `chroma >= 65` rare threshold therefore tags ordinary saturated primaries as Rare rather than Common. Fixing this requires a named-hue / gamut-distance check or real capture calibration — flagged for Day 9/10 work, not guessed at here.

### Rarity thresholds unverified against player data
The Day 8 threshold pass updated 5 boundary values without a cross-test sweep against the old thresholds. The Metallic Gold reference color flips from `rare` (old) to `common` (new). These values need A/B testing against real player captures before they are locked.

### specular_highlight → valid_light_object overwrite (fixed Day 9)
Previously, a glossy specular highlight (high brightness, low chroma, high pixel variance) was correctly detected as `specular_highlight` but then silently overwritten to `valid_light_object` by an unchained `if (brightness > maxBrightness)` block. Fixed in Day 9 by guarding both brightness blocks with `diagnostic === 'good'`. Test added: `Specular highlight (overwrite guard)` in `testConfidenceDiagnostics`. Now 26/26 PASS.

### iOS Safari camera — real-device walkthrough not yet done
`getUserMedia` camera permission + capture flow has been coded defensively (see iOS Safari notes below) but has NOT been manually tested on a physical iPhone in Safari. This is the single biggest unverified risk on the platform.

### Color extraction under glare
Color extraction on glossy/reflective real-world objects can be skewed by specular highlights covering a large portion of the tapped region — confirmed via debug telemetry showing raw sampled average diverging sharply from the extracted color when the dominant k-means cluster is itself a highlight rather than the object's base color. Mitigated for now by capturing on matte surfaces / avoiding direct glare on the tapped spot. Proper fix (e.g. highlight-aware region re-sampling) is out of scope before submission.

---

## Deferred / future work

The following items were intentionally deferred and are not silently dropped:

- **Real mid-range phone perf testing** — full harness runs in 226 ms on a dev machine; the same pipeline running in-browser on a mid-range Android or iPhone has not been benchmarked. Camera frames are smaller than the 1920 × 1000 px test images, so this is expected to be fast, but unverified.
- **Cross-device / cross-lighting condition testing** — synthetic and 3-JPEG test data only. No testing across different ambient light conditions, phone cameras, or capture distances yet.
- **5+ person friend testing session** — no live player testing done. The rarity and scoring thresholds are calibrated from lab data only.
- **iOS `navigator.vibrate()`** — not supported in Safari/iOS, so vibration cues do nothing there (sound still works).
- **Host migration limits** — if the host disappears, the next player to have joined takes over after about 15 seconds, keeping scores and phase (the last snapshot is at most 5 seconds old). Any room member can claim the host role (same trust as the room code), a client that merely missed snapshots can claim the room from a live host, but the live host notices its own copy is newer and takes the room back (a client that wakes from the background waits another 15 seconds before judging the host dead). Two equal claims are settled in favour of the earlier-joined player.
- **Real-phone checks** — camera, white-balance lock, share sheet, photo-upload fallback and PWA install have not been verified on physical devices.
- **Rarity chroma-only separation** — see Known Limitations above.

---

## iOS Safari notes

- `playsInline`, `muted`, `autoPlay` are set on the `<video>` element, and `.play()` is also called explicitly in `useCamera` — iOS Safari does not reliably autoplay a live stream from attributes alone.
- Rear camera is requested via `facingMode: { ideal: "environment" }` (not a hard constraint) so devices without an exact match don't throw `OverconstrainedError`.
- `getUserMedia` requires HTTPS in production (Vercel provides this by default) or `localhost` for local dev.
- Test both Safari-in-browser and "Added to Home Screen" PWA mode — permission behavior can differ between the two. **This real-device walkthrough has not yet been completed.**

---

The full test and verification log is in [docs/VERIFICATION.md](docs/VERIFICATION.md).


## Online multiplayer

Create or join a room from the lobby ("Play online with friends"). Rooms use Supabase Realtime broadcast (no tables); the host device is authoritative and recomputes scores. Online play is optional. Create a free Supabase project (no tables or migrations needed, Realtime broadcast only), copy `.env.example` to `.env` and fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

## License

MIT, see [LICENSE](LICENSE).
