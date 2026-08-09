# anime-wordle
Fun games - all about Anime
AniDle 🎌

A daily anime guessing game inspired by Wordle — guess the anime in 8 tries using clues about type, release year, episode count, studio, demographic, genres, and score.

Description

AniDle challenges anime fans to identify a mystery anime title within 8 guesses. After each guess, the game compares your pick against the answer across seven attributes — type, release year, episode count, studio, demographic, genres, and MAL-style score — and gives color-coded feedback (🟩 exact match, 🟨 close/partial match, ⬛ no match) plus directional arrows (↑/↓) for numeric fields, so every guess narrows the field logically instead of relying on a random visual reveal.

Features

Daily Puzzle — the same mystery anime for everyone each day, deterministically seeded by date
Practice Mode — unlimited random rounds for casual replay
130 curated titles spanning classics (Cowboy Bebop, Dragon Ball) through modern releases (Frieren, Solo Leveling, Dandadan)
Shareable results — copy a Wordle-style emoji grid to your clipboard to post your score without spoiling the answer
Session stats — tracks games played, wins, and current streak

How it's different: most anime guessing games (Anime Wordle, Animedle, Aniwordle) reveal a blurred character portrait — fun but shallow, and it raises image-rights questions. AniDle instead compares structured metadata across multiple attributes at once, so it rewards genre/franchise knowledge and stays copyright-safe since no character artwork is used.


Installation

AniDle is a single self-contained HTML file — no build step, no server, and no dependencies.

Requirements: any modern web browser (Chrome, Firefox, Safari, Edge).

Download index.html from this project.
Double-click it, or open it in your browser via File > Open.

That's it — the game runs entirely client-side.

Local dev server (optional)

If you'd rather serve it over http:// instead of file:// (recommended if you plan to extend it with fetch calls or a service worker later):

bash
cd anidle
python3 -m http.server 8000
# then visit http://localhost:8000
Usage

Open index.html, then:

Pick a mode — 🗓️ Daily Puzzle (same for everyone today) or 🎲 Practice (unlimited random rounds).
Type an anime title into the input box (autocomplete suggests valid titles) and press Guess or hit Enter.
Read the feedback row: green means an exact match on that attribute, yellow means close, gray means no match; arrows tell you whether the answer's number is higher or lower than your guess.
Keep guessing — you have 8 tries per puzzle.
On finishing (win or lose), tap 📋 Copy Result to copy a shareable emoji-grid summary to your clipboard.

Example feedback row for a guess of Naruto against a hidden answer of One Piece:

Title    Type  Year        Eps         Studio  Demo  Genres  Score
Naruto   🟩TV  🟨2002 ↓   ⬛220 ↑     ⬛      🟩    2/3     🟨7.9 ↑
Support

This is a small side project. For questions, bugs, or ideas:

Open an issue in this project's repository (if hosted on GitHub/GitLab), or
Reach out directly to whoever shared this file with you.
Roadmap
 Expand the anime dataset beyond 130 titles (community-sourced entries)
 Add a first-letter or synopsis-snippet hint tier for harder puzzles
 Optional themed puzzle packs (Shonen Week, Movies Only, 90s Classics)
 Persist stats/streaks across sessions (currently in-memory only, resets on page reload)
 Add an "anisong opening clip" bonus round as an alternate daily mode
Contributing

Contributions are welcome, especially dataset corrections/additions and UI polish.

To contribute:

Fork or copy index.html.
Make your changes — the whole app is vanilla HTML/CSS/JS, no build tooling required.
Test locally by opening the file in a browser and playing a full round (win and lose paths).
Submit your change back with a short description of what you added or fixed.

When adding anime entries to the ANIME dataset, please keep the array format consistent: ["Title", year, "Type", episodes, "Studio", "Demographic", ["Genre1","Genre2"], score]

Authors and Acknowledgment
Built by Soundarya with Claude (Cowork).
Anime metadata is approximate, MAL-style data compiled for gameplay purposes — not sourced from or affiliated with MyAnimeList.
License

No license has been chosen yet. Until one is added, all rights are reserved by the author — please check with the author before reusing or redistributing this project.

Project Status

Actively developed as of August 2026. This is the first playable version (daily + practice modes); see the Roadmap above for what's planned next.
