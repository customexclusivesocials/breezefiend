# Breeze Fiend: website and Artist HQ
## Publish on GitHub Pages
1. Create a public GitHub repository, for example `breeze-fiend`.
2. Choose **Add file > Upload files** and upload everything in this folder. Commit.
3. Open **Settings > Pages**. Source: **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After a minute or two the site is at `https://YOURNAME.github.io/breeze-fiend/`. The HQ is at `/hq.html`.

## Before sharing
- Booking email: set `EMAIL` in `script.js` (it will be publicly visible).
- Photo: the hero loads his Bandcamp photo. Better: add `assets/hero.jpg` and change the `src` in `index.html`.
- Confirm with him: the Instagram handle (@anythingbuteli, from Linktree), the bio, and the LiE2U release year.
- No TikTok link was found. Blessings and Drip Or Drown were not on the Apple Music artist page; add them once confirmed.

## Privacy
The HQ is a local prototype with no login. Anyone can open the page and read the built-in plan, but your entries stay in your own browser.
Clearing browser data erases them. Use **Back up** weekly. Backups do not include uploaded audio files.

## Positioning (recommendation, not fact)
Buffalo independent with a playful, collaborative catalog. Lead with personality and features rather than copying the city's grittier street-rap lane. Confirm by listening with him.
Likely audience to test: underground hip-hop listeners in Buffalo and western New York, ages 18 to 30. No audience data has been checked.

## Adding Supabase later
All data is read and written through `list()`, `save()` and `idb()` in `script.js`. Replace these with Supabase Auth, tables with row-level security, and a private Storage bucket.
