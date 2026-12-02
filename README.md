# Maths Racer

A mobile-first HTML5 maths racing game for children aged 7–10, aligned with the South African CAPS curriculum (Grades 1–4). Race a cartoon car, answer checkpoint questions, and earn stars.

**Play (GitHub Pages):** https://dregodev.github.io/maths-racer/

Works offline once loaded. No accounts, no analytics, no network calls after the page is fetched.

## How to play

1. Create or select a player on the welcome screen.
2. Choose a world. Worlds unlock with stars (see below).
3. Pick a level (1–3) and optionally turn on **Auto-drive** so the car stays on the road while you focus on the maths.
4. Tap **START race**. Steer with the big LEFT / RIGHT buttons (or swipe / arrow keys / WASD on desktop). Coins and stars sit in changing lane patterns — you need to steer to collect them. Friendly cones, puddles and rocks only slow you briefly if you bump them (never a game over).
5. Drive through **5 checkpoint gates**. Each one pauses the race for one question with four big answers. **Auto-drive** keeps you on the road and helps dodge obstacles, but it does not chase collectibles — steering yourself earns more stars.
6. Correct answers celebrate and give a short speed boost. Wrong answers show a gentle teaching explanation — then tap **Try again**. There is no game over for maths mistakes.
7. After the race, see stars, accuracy, and coins. Retry, go to the next level, or return Home.

### Speech & sound

Questions can be read aloud with the Web Speech API (English voices preferred: en-ZA → en-GB → en). Tap **Listen** to hear again. Use **Mute speech** on the welcome screen. If speech is unsupported, the game shows text only.

**Sound FX** (separate from speech) uses the Web Audio API for tiny generated tones — engine hum, pickups, answers, checkpoint fanfare. No audio files. Sound unlocks on the first tap. **Haptics** uses `navigator.vibrate` where the phone supports it.

### Car colours

Spend stars on the welcome screen to unlock car colours. Your choice is saved in the player profile (older backups still load; new fields are added automatically).

### Quality

**High quality** draws farther along the track and allows more particles. Turn it off on slower phones for a smoother frame rate.

## Worlds & unlocks

| World | Focus | Stars to unlock |
| --- | --- | --- |
| Sunny Speedway | Addition within 10, then 20 | 0 (always open) |
| Jungle Raceway | Subtraction within 10 & 20, then mixed | 15 |
| Desert Dash | Add & subtract within 100 | 40 |
| City Circuit | Multiplication as groups; 2, 5 & 10 tables | 70 |
| Space Track | 3–4 tables, then 6–9, up to 10×10 | 110 |

Each world has three levels that step up in difficulty. Skills move from **new** → **learning** → **mastered** (80%+ correct over the last 10 attempts). Missed facts come up more often.

## Files

- `index.html` — the entire game (inline CSS & JS, no external dependencies)
- `README.md` — this file
- `.nojekyll` — tells GitHub Pages not to process the site with Jekyll

## Host on GitHub Pages

1. Push these files to the `main` branch of `DregoDev/maths-racer`.
2. In the repo on GitHub: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Branch: `main`, folder: `/ (root)`, then Save.
5. After a minute or two, open: https://dregodev.github.io/maths-racer/

You can also open `index.html` directly in a browser for local play (some browsers restrict `localStorage` on `file://`; serving over `http://localhost` is more reliable).

## Back up and restore profiles

Profiles are stored in this device’s `localStorage` under the key `mathsRacer.v1`.

### Export

1. On the welcome screen, tap **Export backup**.
2. A dated file such as `maths-racer-backup-2026-12-02.json` downloads.
3. Keep that file somewhere safe (cloud drive, parent’s phone, etc.).

### Import

1. Tap **Import backup** and choose a `.json` backup.
2. Choose **Merge** (add/update players) or **Replace** (wipe local players and use the backup).
3. Confirm when asked.

If storage is full or blocked, a yellow warning appears — export a backup before clearing browser data.

### Per-player shape (core fields)

```json
{
  "player": {
    "name": "Riley",
    "currentLevel": 3,
    "currentWorld": "Jungle Raceway",
    "stars": 45,
    "completedTables": [2],
    "learningProgress": {
      "addition": "mastered",
      "subtraction": "learning",
      "multiplication": "in_progress"
    },
    "lastPlayed": "2026-12-02"
  }
}
```

## Privacy

No third-party scripts, fonts, images, trackers, or backends. Everything stays on the device unless you export a backup file yourself.

## Licence

Use freely for learning and family play. Created for DregoDev / Maths Racer v1.
