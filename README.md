# 기억 정원 · Memory Garden

A free, offline brain-game app for an iPhone Home Screen. It has no ads, accounts or tracking, and progress stays on the phone.

## Put it online (free, about 5 minutes)

1. On GitHub, create a **public** repo, for example `memory-garden`.
2. Upload every file in this folder to the top of the repo: `index.html`, `sw.js`, `manifest.webmanifest` and the three `icon-*.png` files.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then select `main` and `/ (root)`, and click Save.
4. After about a minute the app is live at `https://<your-username>.github.io/memory-garden/`.

## Install on Mom's iPhone

1. Open the link in **Safari**. This step must be in Safari.
2. Tap the **Share** button (the square with an arrow), then tap **Add to Home Screen**, then tap **Add**.
3. A green flower icon called **기억 정원** appears. From then on it opens full-screen like a normal app and works without internet.

Progress belongs to that Home Screen icon. If you delete the icon, the progress is deleted too.

## Updating

Edit `index.html`, then change `memgarden-v1` to `memgarden-v2` in `sw.js` and push both files. Her phone picks up the new version the next time she opens the app while it's online. Saved progress is kept.

## What's inside

| Game | Trains | How difficulty adapts |
|---|---|---|
| 🔍 Find the Picture | visual search and speed | grid grows from 3×3 to 6×7, and the pictures get more alike |
| 🖼️ Spot the Difference | attention to detail | more pictures and differences, then subtler changes (rotation, size) |
| 🧮 Two-Digit Math | working memory and calculation | from no carrying, to carrying and borrowing, to ×, to missing numbers |
| 🔢 Remember the Order | short-term sequence memory | sequence length goes up after a correct answer and down after a mistake |
| 🃏 Matching Pairs | visual-spatial memory | 3 to 12 pairs; the brief preview goes away at level 4 |
| ⚡ Quick Look | processing speed and divided attention | flash time drops from 900 ms to 110 ms, and distractors are added |
| 🧩 What Comes Next? | reasoning | from AB patterns and +1 to Fibonacci and squares |
| 📝 Remember (daily only) | delayed recall | 3 to 6 words learned at the start and recalled at the end |

The **daily session** is about 10 minutes. It always opens with the words to remember, then plays 3 games chosen by the date, so each day differs and at least one speed game is always included. It ends with the recall step. Difficulty adapts so she gets about 60–85% right: hard enough to stretch her, but rarely frustrating.
