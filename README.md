# Educational Games Repo

A curated collection of educational game **websites** and **featured games** for PreK–6 and beyond. Content is based on the reference doc (教育游戏网站).

## Website collections

| Site | URL | Focus |
|------|-----|--------|
| **ABCya** | https://www.abcya.com | Large collection for PreK–6: math, reading, typing, logic, plus “just for fun” |
| **FunBrain** | https://www.funbrain.com/games | Free games, videos, books: math, reading, grammar, science |
| **Education.com** | https://www.education.com/resources/games/ | Skill-based games by grade (math, reading, coding); strong math games |
| **Starfall** | https://www.starfall.com/h/ | Phonics-focused; pre-K to early elementary; some free, more with membership |
| **PBS Kids** | https://pbskids.org | Character-based games (Curious George, Daniel Tiger): literacy, math, social-emotional |
| **Google Arts & Culture** | https://artsandculture.google.com/play | Art and culture experiments |
| **Chrome Music Lab** | https://musiclab.chromeexperiments.com/Experiments | Music and sound experiments |
| **Toy Theater** | https://toytheater.com/category/create/art/ | Art and creative activities |
| **Music Matters Blog** | https://musicmattersblog.com/category/on-line-resources/ | Music teaching resources |

## Featured games (from doc)

1. **ABC and 123 Magnets** — [ABCya](https://www.abcya.com/games/alphabet_number_magnets) — Decorate the fridge with magnets; system pronounces letters/numbers.
2. **States Of Play** — [FunBrain](https://www.funbrain.com/games) — Explore US states; different modes to learn state divisions.
3. **Don't Gross Out the World** — [FunBrain](https://www.funbrain.com/games/dont-gross-out-the-world) — Learn dining customs from around the world.
4. **Gem Mining: Converting Improper and Proper Fractions** — [Education.com](https://www.education.com/game/improper-proper-fraction-conversions/) — Match mixed numbers to uncover gems; halves, thirds, quarters, fifths, sixths, eighths (grades 4–5).
5. **Graphing Points to Find Treasure** — [Education.com](https://www.education.com/game/treasure-map-graphing/) — Practice (x,y) coordinates in all four quadrants; sixth-grade math.
6. **Step It Out** — PBS Kids — Animated game about daily chores; mistakes have consequences.
7. **Thank U Maker** — [PBS Kids](https://pbskids.org/games/play/thank-u-maker/1822647) — Create thank-you cards; learn about social workers.
8. **Moving Scripts: Sanskrit Devanagari Edition** — [Google Arts](https://artsandculture.google.com/experiment/moving-scripts-sanskrit-devanagari-edition/3AEafY5OGN1Tvg) — See, hear, and feel Sanskrit characters.
9. **The Journey of the Spanish Words** — [Google Arts](https://artsandculture.google.com/experiment/the-journey-of-the-spanish-words/2gGaRhYOHmIpBA) — How Spanish words vary by region.
10. **Mice In The Museum** — [Google Arts](https://artsandculture.google.com/experiment/mice-in-the-museum/cgFauCYvmS5XGQ) — AI audio; two mice explore museums and discuss art.
11. **Chrome Music Lab – Kandinsky** — [Music Lab](https://musiclab.chromeexperiments.com/Kandinsky/) — Painting + music; early education.
12. **Doodle Hokusai** — [Toy Theater](https://toytheater.com/doodle-hokusai/) — Create pictures using famous painting color schemes; color perception.
13. **Mad Minute Music 2** — [secondrunnerup.com](http://secondrunnerup.com/mmm2/) — Music practice game.

## Repo structure

- **`data/collections.json`** — Website collections (name, url, description, focus).
- **`data/games.json`** — Featured games (name, url, description, category/source).
- **`index.html`** — Simple browser UI to explore collections and games.

## How to use

- **Browse in browser:** Serve the repo with a local static server so the page can load the JSON data, then open the site:
  - `npx serve .` then open the URL shown (e.g. http://localhost:3000), or
  - `python3 -m http.server 8000` then open http://localhost:8000
- **Use the data:** Load `data/collections.json` and `data/games.json` in your own app or script.

## Reference

Content sourced from: *Copy of 教育游戏网站.docx* (Educational Games Website).

## AI usage & credits

See **[AI_AND_CREDITS.md](AI_AND_CREDITS.md)** for how AI and other tools (Perplexity, Cursor) were used to build this collection and where descriptions come from.
