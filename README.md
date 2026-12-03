# PPIS Quest

An MCQ study game for the PPIS (ITS67204) midterm, covering 8 chapters and 324 questions. About 65% of the questions are Intellectual Property, and battles can be weighted to 70% IP like the exam. It has 8-bit music for each situation, XP and ranks, badges, and live rooms for playing with friends.

**Play:** https://hongbutnoty.github.io/ppis-quest/

## Modes

**Study (mastery):** pick one or more chapters. Questions keep coming until every one is mastered (2 correct in a row). Wrong answers come back a couple of questions later. Mastery is saved in your browser, so the map shows how much of each chapter you've mastered. Play solo, or open a study room so friends study the same chapters and see each other's mastery live. Room sessions start everyone at 0.

**Battle:** choose any chapters (one, several or all) and any number of questions. Everyone gets the same questions in the same order. Scoring: 500 for a correct answer, plus up to 500 for speed, plus a streak bonus (+100 per answer in a row, up to +400). The leaderboard updates live, with a podium at the end.

**Marathon:** endless questions from your chosen chapters with 1, 3 or 5 lives. A wrong answer or running out of time costs a life. The highest score wins once everyone is out.

## Settings (every mode)

- **Difficulty:** Easy (easier questions, 3 options, 0.8× points) · Normal (all questions) · Hard (tougher scenario questions, 1.25× points).
- **Timer:** Off, 10–60 s presets, or a custom 5–120 s per question.
- **Power-ups** (battle and marathon): 50/50, 2× points, Time freeze, Shield (a wrong answer costs no life and keeps your streak), and Second chance (try again after a wrong pick, for half points). You start with one and earn another every 3 answers in a row, holding up to 3.
- **Exam weighting:** when both IP and other chapters are selected, about 70% of questions are IP.

## Playing with friends (up to 30)

1. The host picks a mode and settings, then taps **Create room for friends**. A 5-letter code and a join link appear.
2. Friends enter the code on the home screen (or open the link) and tap **Join**.
3. The host taps **Start**. After a game, the host can **Play again** or **Change settings** without closing the room.

Players connect directly to the host's browser (WebRTC), using the free PeerJS service only to find each other. Keep the host's page open, or the room ends. If a network blocks connections, use a **Challenge code** from the battle setup instead: everyone plays the same questions and compares scores.

## Music

Each situation has its own 8-bit track: home map, study, lobby, battle, marathon, and a tense one on your last marathon life. Battle music builds as the game goes on: it starts with drums and bass, then adds the melody, arpeggios and double-time drums, speeds up, and shifts key for the last 3 questions. Marathon music steps up every 5 questions. There are victory and game-over jingles too. Music starts after your first tap; use the **Music** and **Sound FX** buttons to turn them on or off.

## Updating

Upload a new `index.html` to this repo, and GitHub Pages redeploys in about a minute.

Questions are written from the PPIS tutorials and lecture slides. Check against your lecturer's slides if anything differs.
