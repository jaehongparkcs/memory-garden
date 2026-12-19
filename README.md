# 기억 정원 · Memory Garden

A free, offline brain-game app for an iPhone Home Screen. It has no ads, accounts or tracking, and progress stays on the phone.

## Put it online (free, about 5 minutes)

1. On GitHub, create a **public** repo, for example `memory-garden`.
2. Upload every file in this folder to the top of the repo: `index.html`, `sw.js`, `manifest.webmanifest`, the three `icon-*.png` files, `words-ko.json`, `words-en.json` and `WORD-LICENSES.txt`.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then select `main` and `/ (root)`, and click Save.
4. After about a minute the app is live at `https://<your-username>.github.io/memory-garden/`.

## Install on Mom's iPhone

1. Open the link in **Safari**. This step must be in Safari.
2. Tap the **Share** button (the square with an arrow), then tap **Add to Home Screen**, then tap **Add**.
3. A green flower icon called **기억 정원** appears. From then on it opens full-screen like a normal app and works without internet.

Progress belongs to that Home Screen icon. If you delete the icon, the progress is deleted too.

## Updating

Edit the files, change the version in `sw.js` (`memgarden-v11` to `memgarden-v12`, and so on), and push. The app checks for a new version every time it opens or comes back to the foreground while online. If she's on the home screen, it switches to the new version within a few seconds. If she's in the middle of a game or walk, it switches the next time she returns to the home screen. Saved progress and memory cards are kept.

## What's inside

| Game | Trains | How difficulty adapts |
|---|---|---|
| 🖼️ Spot the Difference | attention to detail | more pictures and differences, then subtler changes (rotation, size) |
| 🧮 Two-Digit Math | working memory and calculation | from no carrying, to carrying and borrowing, to ×, to missing numbers |
| 🔢 Remember the Order | short-term sequence memory | sequence length goes up after a correct answer and down after a mistake |
| 🃏 Matching Pairs | visual-spatial memory | 3 to 12 pairs; the brief preview goes away at level 4 |
| ⚡ Quick Look | processing speed and divided attention | flash time drops from 900 ms to 110 ms, and distractors are added |
| 🧩 What Comes Next? | reasoning | from AB patterns and +1 to Fibonacci and squares |
| 🔁 N-Back | working-memory updating | 1-back to 5-back, and the pace speeds up |
| 🏠 Memory Palace | method of loci, a memory strategy | 3 to 10 objects placed along the same route through a home |
| 🔀 Switch It | task switching and mental flexibility | the response deadline tightens and the rule changes more often |
| 🔗 Word Chain (끝말잇기) | verbal fluency and word retrieval | you type words against the app (두음법칙 allowed in Korean); higher levels add longer chains, a timer, and recall of the app's words |
| 💬 Name Them All (이름 대기) | category fluency, a standard verbal memory task | 9 categories such as fruits, animals and jobs; time drops from 90 s to 60 s and the goal rises from 4 to 14 words |
| 👤 Faces and Names (얼굴과 이름) | face–name association, the most common everyday memory complaint | 3–8 drawn people with names and roles; from level 4 the faces look more alike; from level 5 she also recalls each person's role; a short star-counting task comes between learning and testing |
| 🗺️ Remember the Route (길 기억하기) | spatial navigation | a walker shows a path on a 4×4 to 7×7 town map; she retraces it from 3 up to 10 steps, and from level 5 alternate rounds go in reverse |
| 📖 Remember the Story (이야기 기억하기) | connected, everyday information | generated stories of a shopping trip; who, when, where and what at first; from level 4 prices, from level 5 paying and working out the change (거스름돈); a short math break before the questions |
| 📝 Remember (each walk) | delayed recall | 3 to 6 words learned at the start and recalled at the end |

**Yesterday's words.** The first walk of each day starts by asking for the words learned on the last day played (up to 14 days back), a long-delay spaced recall test.

**My memory cards (나의 기억 카드).** Cards hold real-life facts, like a grandchild's name or a new phone number. They come back on a spaced schedule (1, 2, 4, 8, 16… days) based on how well she remembered them: "Forgot" brings a card back the same day, "Unsure" shortens the gap, and "Got it" lengthens it. Due cards are reviewed in the first walk that has some, or anytime from the home screen. To prepare cards remotely, text her lines like `큰아들 생일은? | 3월 14일`. She can paste them into **여러 장 한 번에 넣기** (Add many at once). Cards stay on her phone and survive "Reset progress".

**Walks.** Each walk opens with words to remember, then plays the games, then ends with recall. A slider sets 1–10 games per walk (about 5–29 minutes), and the default is 3. The first walk of the day is chosen by the date. After it, **Keep walking** starts another walk that avoids the games just played, and walks can go on indefinitely. Quick Look, the speed game, is included in any walk of 3 or more games unless the previous walk already had it. Difficulty adapts so she gets about 60–85% right: hard enough to stretch her, but rarely frustrating.

## Word Chain data

`words-ko.json` (about 193,000 Korean nouns, 2.3 MB, about 630 KB when downloaded compressed) and `words-en.json` (about 77,000 English words, 1 MB) are downloaded and stored the first time the app is opened online. After that the game works offline. Sources and licenses are in `WORD-LICENSES.txt`.
