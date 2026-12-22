# Ask Mithu (मिट्ठू)

A hand-drawn, interactive parrot fortune teller, inspired by the parrot astrologers of Indian streets. Tap the gate, and Mithu hops out, picks a card and reveals your fortune for the day.

Plain HTML, CSS and JavaScript. No build step and no dependencies apart from two Google Fonts (Kalam and Yatra One).

## Put it online with GitHub Pages

1. Upload all the files in this folder to the top level of a repository, so `index.html` is not inside a subfolder.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Run it on your computer

The music needs a local server, so opening `index.html` by double-clicking plays without it. From this folder:

    python3 -m http.server

Then open http://localhost:8000

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: styles, drawing, animation and sound effects |
| `box0.webp`, `box1.webp`, `box2.webp` | The box, in three slightly different wobbles |
| `gate.webp` | The sliding gate |
| `title.webp` | The hand-lettered title |
| `grain.jpg` | Paper grain used on every painted shape |
| `music.mp3` | Background music, trimmed to loop |

## Change things

- **Fortunes and card names:** search `index.html` for `const DECK`. Each card has `hi` (Hindi name), `en` (English name) and `f` (fortune).
- **Most cards Mithu can toss:** `MAX_TOSSES`. It works up to 3, the number of landing spots in `SPOTS`.
- **Music volume:** in `function level()`, `.36` is the normal level and `.62` is during the magic.
