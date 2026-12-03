# PPIS Quest

An MCQ study game for the PPIS (ITS67204) midterm, covering 8 chapters and 324 questions. About 65% of the questions are Intellectual Property, and battles can be weighted to 70% IP like the exam. It has 8-bit music for each situation, XP and ranks, badges, and live rooms for playing with friends.

**Play:** https://hongbutnoty.github.io/ppis-quest/

## Modes

**Study (mastery):** pick one or more chapters. Questions keep coming until every one is mastered (2 correct in a row). Wrong answers come back a couple of questions later. Mastery is saved in your browser, so the map shows how much of each chapter you've mastered. Play solo, or open a study room so friends study the same chapters and see each other's mastery live. Room sessions start everyone at 0.

**Battle:** choose any chapters (one, several or all) and any number of questions. Everyone gets the same questions in the same order. Scoring: 500 for a correct answer, plus up to 500 for speed, plus a streak bonus (+100 per answer in a row, up to +400). The leaderboard updates live, with a podium at the end.

**Marathon:** endless questions from your chosen chapters with 1, 3 or 5 lives. A wrong answer or running out of time costs a life. The highest score wins once everyone is out.

## Settings (every mode)

- **Difficulty:** Easy (easier questions, 3 options, 0.8× points) · Normal (all questions) · Hard (tougher scenario questions, 1.25× points).
- **Timer:** ∞ Infinite (no clock), 10–60 s presets, or a custom 5–120 s per question.
- **Marathon lives:** 1, 3, 5, or ∞ endless (press "Finish run" whenever you like).
- **Power-ups** (battle and marathon): 50/50, 2× points, Time freeze, Shield (a wrong answer costs no life and keeps your streak), and Second chance (try again after a wrong pick, for half points). You start with one and earn another every 3 answers in a row, holding up to 3.
- **Exam weighting:** when both IP and other chapters are selected, about 70% of questions are IP.

## Battlefield (rooms)

A live, last-one-standing mode. Everyone gets the same question at the same moment and has **one try**. A wrong answer is crossed out for everyone (with your name on it), which makes it easier for the rest. The **first correct answer throws a bomb**: every other player loses a heart. If nobody gets it before the timer runs out, the answer is shown and the next question drops. Pick chapters, difficulty, hearts (3, 5 or 7) and the timer like any other mode.

The arena is 3D: you stand at the front, everyone else faces you around the arena floor (two players face off, three make a triangle, four a diamond), and the question sits in the middle.

**Special rounds** (announced with a banner and a coloured arena):

| Round | What happens |
|---|---|
| Golden question | First right answer heals 1 heart |
| Showdown | Everyone answers, nobody can steal it; answers stay hidden until all are in. Wrong or no answer loses a heart |
| Mega bomb | First right answer hits everyone else for 2 hearts |
| Shield round | First right answer bombs everyone and gets a shield that blocks the next hit |
| Heart steal | First right answer takes a heart from whoever has the most |
| Revive round | First right answer earns a **revive token** (only appears once someone is out) |

**Revive token:** when anyone is knocked out, a token holder can choose to bring them back with 1 heart, or themselves if they were knocked out. It's optional: you're asked "Yes, revive / No, keep it", and **Not now** hides the prompt. If only one player is left standing while someone still holds a token, there's a 7-second last chance before the battle ends.

## Hot Seat (rooms)

Players take turns in the hot seat, standing around the same 3D arena (the player in the seat glows). Everyone sees the question, but only the player in the seat can answer. Wrong or out of time: **−1 heart**. Last one standing wins. Everyone starts with 2 skills and earns another for every right answer (up to 3).

| Skill | When | What it does |
|---|---|---|
| 50/50 | Your turn | Removes two wrong answers |
| Time freeze | Your turn | Stops your timer |
| Shield | Your turn | A wrong answer this turn costs no heart |
| Second chance | Your turn | Pick again after a wrong answer |
| Pass | Your turn | Throws the question to the next player; they must answer it |
| Time squeeze, Fog, Stun, Shuffle, Mirror | Someone else's turn | Attack whoever is in the hot seat |
| Reflect | Works by itself | Bounces the next attack back: it hits the attacker on their next turn |

## Switching modes without leaving the room

After each game the host sees **Next game**: tap Study, Battle, Battlefield, Hot Seat or Marathon to start it straight away with everyone still in the room. The room lobby also has quick mode and chapter buttons (All, IP only, Other, or single chapters), and **More settings** for everything else.

## Battle skills (rooms)

In battle and marathon rooms with power-ups on, half of the power-ups you earn are attacks you fire at a friend. Tap one, pick who to hit, and it lands on their current question (or their next one if they've already answered). Each has its own icon and effect.

| Skill | What it does to your friend |
|---|---|
| Time squeeze | Halves their remaining time. With no timer, they get 8 seconds |
| Fog | Blurs their answers for 4 seconds |
| Mirror | Shows their question and answers back-to-front |
| Stun | Locks their answers for 3 seconds |
| Shuffle | Their answers keep swapping places |
| Point drain | Steals half the points from their next correct answer |

**Reflect** is the defence: hold it and it bounces the next attack straight back to the sender. Every attack shows up in the **Battle log** under the leaderboard.

## Study tools

- **Missed questions:** every question you get wrong, in any mode, is saved on your device. Open "Missed questions" on the map to drill them: a correct answer clears one, and mastering it in study clears it too. "See all" lists them with answers.
- **Previous / next question:** during any game, "← Previous question" opens the questions you've already answered, showing your pick, the right answer and the explanation. Page with the buttons or ← / → keys; "Back to current question" (or Esc) returns you. The timer keeps running while you look.
- **Volume:** the Volume button has separate Music and Sound FX sliders, saved between visits.

## Playing with friends (up to 30)

1. The host picks a mode and settings, then taps **Create room for friends**. A 5-letter code and a join link appear.
2. Friends enter the code on the home screen (or open the link) and tap **Join**.
3. The host taps **Start**. After a game, the host can **Play again** or **Change settings** without closing the room.

Players first try to connect directly to the host's browser (WebRTC, found through the free PeerJS service). If a friend's network blocks direct links (common on campus Wi-Fi and mobile data), the game switches to a relay after a few seconds by itself: messages go through free public MQTT servers instead (shiftr.io, EMQX, HiveMQ, Mosquitto). The lobby tells each player which path they're on, and a room can mix both. Keep the host's page open, or the room ends. The relay servers are public, so use a nickname rather than anything personal. If nothing connects at all, use a **Challenge code** from the battle setup instead: everyone plays the same questions and compares scores.

**Spectate:** once you finish, the waiting screen shows a Spectate panel. Pick a friend to see their current question and whether their pick was right, live.

## Finale

When a battle or marathon room ends, everyone gets a full-screen finale, randomised every time. The winner gets a mix of confetti, fireworks, sunbursts, coin rain, a starfield or a crown, plus an IP-pun title and a random fanfare. Losers' names get thrown into a dustbin or stamped FAILED, REJECTED, DENIED or VOID, while their screen goes grey under rain clouds, cracks or falling L's, with a roast and a sad trombone. Second place gets a "so close" version, and study rooms end with a team celebration. **Replay finale** on the results screen plays it again with new random choices.

## Music

There are 18 chiptune tracks: 2–3 for each situation (home, study, lobby, battle, marathon, last life, results). A new one is picked each time, and the Volume panel shows the song name with a **Next song** button.


Each situation has its own 8-bit track: home map, study, lobby, battle, marathon, and a tense one on your last marathon life. Battle music builds as the game goes on: it starts with drums and bass, then adds the melody, arpeggios and double-time drums, speeds up, and shifts key for the last 3 questions. Marathon music steps up every 5 questions. There are victory and game-over jingles too. Music starts after your first tap; use the **Music** and **Sound FX** buttons to turn them on or off.

## Updating

Upload a new `index.html` to this repo, and GitHub Pages redeploys in about a minute.

Questions are written from the PPIS tutorials and lecture slides. Check against your lecturer's slides if anything differs.

---
Made by Weng Hong (Chua Weng Hong).
