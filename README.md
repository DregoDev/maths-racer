# Maths Racer v1

A mobile-first HTML5 maths racing game for children aged 7-11, aligned with the South African CAPS curriculum (Grades 1-5). Race a cartoon car, answer checkpoint questions, and earn stars.

**Play on GitHub Pages:** https://dregodev.github.io/maths-racer/

Works offline once loaded. No accounts and no cookies. Nicknames, profiles, scores, and answers stay in the browser on this device. When online, the game uses [Cloudflare Web Analytics](https://www.cloudflare.com/web-analytics/) for cookieless, anonymous visit statistics (page visits, country, and browser/device type) — never names, profiles, scores, or answers. Built for POPIA-friendly family use.

## How to play

1. Create or select a racer nickname on the welcome screen (you will see a short POPIA privacy notice the first time).
2. Optionally unlock car paint colours with stars.
3. Choose a world. Worlds unlock with stars (see below).
4. Pick a level (1-3). Turn on **Auto-drive** if you want the car to stay on the road while you focus on the maths.
5. Tap **Start Race**. Steer with the big LEFT / RIGHT buttons (or swipe / arrow keys / A D on desktop). Collect stars across different lanes and steer around friendly cones, puddles, and rocks (hits only slow you briefly).
6. Drive through **5 checkpoint gates**, with about **15 seconds** from race start to the first gate and between questions (including the launch after each gate). Each gate pauses the race for one question with four big answers. Wrong answers show a gentle teaching explanation, then you try again. There is no game over for maths mistakes.
7. After the race, see your 1-3 star rating, accuracy, streak, and total stars. Retry, go to the next level, or return to Worlds.

### Speech, sound, and haptics

- **Speech** uses the Web Speech API (prefers en-ZA, then en-GB, then en). Tap **Listen** to hear a question again. Mute speech from Settings.
- **Sound FX** are generated in the browser (no audio files). Toggle separately from speech. Sound unlocks on the first tap.
- **Haptics** use `navigator.vibrate` where supported.

### Quality

The Quality toggle cycles **Auto / High / Low** (default Auto).

- **Auto** remembers the last settled tier for the browser tab (session) and resumes there on the next race. It watches real painted-frame intervals against the detected display/paced refresh: steps down when paints fall clearly behind, and steps back up only when that cadence is sustained — with probation plus escalating backoff (and at most one probe attempt per race-start/quiz-resume window) so failed upgrades do not flicker. Medium is preferred for weak devices; Low is the last resort.
- **High** keeps full draw distance, particles, and detail. On large tablets it may soft-cap around ~2.8 Mpx so fill rate stays sane while staying near native sharpness.
- **Medium / Low** use tighter pixel caps, shorter draw distance, and drop HUD blur. Lane markings and ground speed stripes stay visible in every tier. Low also drops distant hills/props.

Saves still write the legacy `highQuality` flag (`false` only when Quality is Low) so older backups keep working.

## Worlds and unlocks (CAPS Grades 1-5)

| World | Focus | Stars to unlock |
| --- | --- | --- |
| Sunny Speedway | Addition within 10, 15, then 20 | 0 |
| Jungle Raceway | Subtraction within 10 and 20, then mixed | 12 |
| Desert Dash | Add and subtract within 50, then 100 | 28 |
| City Circuit | Equal groups; 2, 5 and 10 tables | 48 |
| Space Track | 3-4 tables, then 6-9, then up to 10x10 | 72 |
| Volcano Canyon | Division tables; 2-digit x 1-digit | 98 |
| Glacier Peak | Up to 1,000; fractions; Grade 5 mix | 128 |

Each world has 3 levels (21 levels total). Skills move from **New** to **Learning** to **Mastered** (about 80% correct over the last 10 attempts). Missed facts come up more often.

## Files

- `index.html` - the entire game (inline CSS and JS, no external dependencies)
- `README.md` - this file
- `.nojekyll` - tells GitHub Pages not to process the site with Jekyll

## Host on GitHub Pages

1. Push these files to the `main` branch of `DregoDev/maths-racer`.
2. On GitHub: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Branch: `main`, folder: `/ (root)`, then Save.
5. After a minute or two, open: https://dregodev.github.io/maths-racer/

You can also open `index.html` locally. Serving over `http://localhost` is more reliable than `file://` for `localStorage`.

## Back up and restore profiles

Profiles are stored in this device's `localStorage` under the key `maths_racer_v1`.

### Export

1. On the welcome screen, tap **Export Backup**.
2. A dated file such as `maths-racer-backup-2026-03-26.json` downloads.
3. Keep that file somewhere safe.

### Import

1. Tap **Import Backup** and choose a `.json` backup.
2. Choose **Merge** (add or update players) or **Replace All** (wipe local players and use the backup).
3. Confirm when asked.

If storage is full or blocked, a red warning banner appears. Export a backup before clearing browser data.

### Example backup shape (`"John"`)

```json
{
  "version": 1,
  "activeIndex": 0,
  "settings": {
    "speechMuted": false,
    "sfxEnabled": true,
    "hapticsEnabled": true,
    "highQuality": true
  },
  "profiles": [
    {
      "player": {
        "name": "John",
        "currentLevel": 2,
        "currentWorld": "Jungle Raceway",
        "stars": 24,
        "completedTables": [2, 5],
        "learningProgress": {
          "addition": "mastered",
          "subtraction": "learning",
          "multiplication": "new",
          "division": "new"
        },
        "lastPlayed": "2026-03-26",
        "selectedColor": "turbo_red",
        "unlockedColors": ["sunny_yellow", "turbo_red"],
        "skillStats": {
          "addition": [1, 1, 1, 0, 1],
          "subtraction": [1, 0, 1],
          "multiplication": [],
          "division": []
        },
        "missedFacts": [
          { "key": "9-4", "weight": 3 }
        ]
      }
    }
  ]
}
```

## Privacy

No third-party scripts, fonts, images, trackers, or backends. Progress stays on the device unless you export a backup yourself. Prefer a fun nickname, not a child's real full name.

## Licence

Use freely for learning and family play. Maths Racer v1 for DregoDev.
