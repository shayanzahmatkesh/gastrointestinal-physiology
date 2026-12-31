# Gastrointestinal Physiology

An interactive, bilingual (Persian/English) study portal for gastrointestinal physiology, built around the lectures of **Dr. Hossein Miladi Gorji** at Semnan University of Medical Sciences (SEMUMS), School of Medicine.

**Live site:** https://shayanzahmatkesh.github.io/gastrointestinal-physiology/

## What's inside

Six modules follow the course from regulation to absorption:

1. Regulation and electrophysiology of the GI tract
2. Chewing, swallowing, esophagus, and saliva
3. Stomach
4. Small intestine and colon
5. Pancreas, liver, and bile
6. Digestion and absorption

| | |
| --- | --- |
| Figures | 216, each with a bilingual title and caption |
| Questions | 289 multiple-choice questions with worked answers (66 faculty questions, 223 basic-science questions) |
| Flashcards | 305 cards with SM-2 spaced repetition, built into the site and on `flashcards.html` |
| Videos | 12 curated YouTube lectures (Ninja Nerd), mapped to the six modules (`videos.html`, and inside each module) |
| Mindmap | Every module and section on one page (`mindmap.html`) |
| Games room | Chess, backgammon, Ludo, and snakes & ladders (`games.html`), playable offline |
| Print editions | Complete guide (173 pp.), handout without questions (121 pp.), question bank (61 pp.), plus a separate PDF for each module (`exports/chapters/`, 44/24/33/27/32/22 pp.) — all typeset with the SEMUMS design studio (cover, session covers, header/footer, clickable contents, bookmarks) |

Every module has the same rhythm: lesson text in Persian and English, captioned figures, comparison tables, an exam-eve summary, and a quiz whose answers explain why each wrong option is wrong — not just which one is right.

## Running it locally

The site is plain HTML, CSS, and JavaScript. There is no build step and no backend.

```bash
git clone https://github.com/shayanzahmatkesh/gastrointestinal-physiology.git
cd gastrointestinal-physiology
python -m http.server 8000
```

Then open `http://localhost:8000`. Opening `index.html` directly also works for most of the site, but a local server avoids browser restrictions on module loading.

## Offline copy (ZIP)

Grab the offline ZIP from the repository's [Releases](../../releases) page, unzip it anywhere, and open `index.html`. The lessons, figures, flashcards, games room, and PDFs all work without internet; only the YouTube videos need a connection.

## Repository layout

```
index.html        portal shell
flashcards.html   standalone flashcard studio (SM-2)
videos.html       YouTube lectures by module
mindmap.html      module/section mindmap
css/              styles (warm copper theme, light/dark)
js/               app logic, flashcards, font scaling, module data (mod01–mod06)
games.html, games/  games room (chess, backgammon, Ludo, snakes & ladders)
figures/          captioned figures, grouped by module
exports/          print-ready PDFs, including exports/chapters/
assets/           fonts (self-hosted Vazirmatn) and icons
```

## Credits

- **Instructor:** Dr. Hossein Miladi Gorji
- **Authors:** Shayan Zahmatkesh, Ali Shenayan, Taha Shahcheragh, Delaram Nazemian, Mahsa Amini, Rozhin Kouzehsaz
- **Course notes channel:** [@semums_med59jozve](https://t.me/semums_med59jozve)

Made for students. If you reuse material from here, please credit the authors and the instructor.
