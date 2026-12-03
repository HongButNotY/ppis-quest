# PPIS Quest

An MCQ study game for the PPIS (ITS67204) midterm: 8 worlds plus a final boss, with about 70% of questions on Intellectual Property. It has lives, combo streaks, XP and ranks, stars, badges, a revenge round for your mistakes, and a live multiplayer battle room with a real-time leaderboard (like Quizizz).

The whole game is one file: `index.html`.

## Put it on GitHub Pages (about 3 minutes, no coding)

1. Go to **github.com/new**.
   - Repository name: `ppis-quest` (any name works)
   - Visibility: **Public** (free GitHub Pages needs a public repo)
   - Click **Create repository**.
2. On the new repo's page, click **uploading an existing file**, drag in `index.html` (and this `README.md` if you like), then click **Commit changes**.
3. Go to **Settings → Pages**.
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
4. Wait about a minute and refresh the Pages screen. Your game is live at:
   **https://hongbutnoty.github.io/ppis-quest/**
   (GitHub shows the exact link at the top of the Pages screen.)

To update the game later, upload a new `index.html` to the same repo; Pages redeploys on its own.

## Playing a battle room (2–30 players)

1. Everyone opens the GitHub Pages link (phone or laptop).
2. The host taps **Battle room** → types a name → picks 10, 15 or 20 questions → **Create room**. A 5-letter room code and a join link appear.
3. Friends tap **Battle room** → type a name → enter the code → **Join** (or just open the join link).
4. When everyone is in the lobby, the host presses **Start**.
5. Everyone gets the same questions in the same order, with 20 seconds each. The leaderboard updates live as people answer.
6. At the end there's a podium and the final standings. The host can press **Play again with this room**.

**Scoring:** a correct answer gets 500 points, plus up to 500 for speed (the faster you answer, the more you get), plus a streak bonus of +100 for each answer in a row (up to +400). A wrong answer or running out of time scores 0 and resets your streak.

The host's browser runs the room: players connect directly to it (WebRTC), using the free PeerJS service only to find each other. If the host closes the page, the room ends.

**If joining fails** (some campus networks block direct connections), open **Duel by code** at the bottom of the Battle room screen. Everyone plays the same seeded question set, then you compare scores.

## Notes

- Progress (XP, stars, badges, missed questions) is saved in each browser separately.
- Battle rooms don't work inside the claude.ai preview, which blocks outside connections. Use the GitHub Pages link for battles; solo play and duel-by-code work everywhere.
- Questions are written from the PPIS tutorials and lecture slides. Check against your lecturer's slides if anything differs.
