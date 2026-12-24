# Merge Planets 🪐

A casual physics puzzle, like the Suika (watermelon) game. Drop planets into the jar, merge matching ones, and grow them all the way into the ☀️ Sun.

## Structure
- `www/index.html`: the whole game in one file (no outside libraries, works offline)

## Run locally
```bash
cd www && python3 -m http.server 8080
```

## Features in this prototype
- 11 planets with cute faces: asteroid → moon → Mercury → Mars → Venus → Earth → Neptune → Uranus → Saturn → Jupiter → Sun
- Merging two Suns makes a supernova (+500 points)
- Custom physics: circle collisions with mass, friction and restitution, run at a fixed 120 Hz
- 8 languages (en/ja/es/pt/zh/ko/fr/de), picked automatically from the device language
- Best score saving, sharing (Web Share API), sound, vibration
- Rewarded-ad continue (one per game): `Ads.showRewarded()` is a placeholder for now

## Next steps (making it an app)
1. `npm i @capacitor/core @capacitor/cli && npx cap init "Merge Planets" com.example.mergeplanets --web-dir www`
2. `npx cap add android && npx cap add ios`
3. Install `@capacitor-community/admob` and replace the `Ads` placeholder
4. Add an interstitial ad every few game overs and a banner on the home screen (keep ads light)

## Features (v0.2)
- Combo chain: merges within 1.1s stack a bonus (pts × (combo−1) × 0.5) with a "COMBO ×n" popup
- Planet discovery: first creation of each tier shows a toast; undiscovered tiers appear as "?" on the start screen
- Daily challenge (#N): identical spawn sequence worldwide (UTC date seed), separate best score, no ad-continue
- Score image sharing: 1080×1350 PNG (board + score + best planet) via Web Share API, falls back to download + clipboard

## Tuning & Game Feel (v0.3)
- Progressive spawn pacing: first 3 drops spawn tiers 0–2, drops 4–7 spawn tiers 0–3, then full 0–4 weights (deterministic in Daily mode)
- Snappier drop cooldown (0.48s) and smart landing-point aim guide with ghost ring
- Danger-line warning effects: red top-of-jar glow, progress bar, countdown (`3..2..1`), pulsing ring on offending planets, and rising warning beep
