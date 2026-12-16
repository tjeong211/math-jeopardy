# Rules for this repo

- Teacher-only review games. Answers are in the files, so never link this site from the student Class Hub.
- Each unit has three levels: Beginner (id `uNb`), Intermediate (id `uN`) and Expert (id `uNh`). A level with no game yet shows "Coming soon". Categories = the unit's lessons (from the unit One Pager); fill a missing category with "Word Problems".
- 6 categories x 7 questions (100-700) + a Final. Question = [question, answer, how-to steps]. Beginner uses small numbers and one step; Intermediate uses the One Pager strategy in 1-2 steps; Expert adds multi-step, work-backward and "explain why" questions.
- Pictures: `data/pictures.js` (`PICS[game id]["category.question"]`, counted from 0, or `"F"`) holds shapes, 3D solids, nets, area models, emoji counts, tape diagrams, ratio tables, double number lines, hundred grids, fraction bars and comparison bars; the page draws them. A picture must not give the answer away; check shape areas with code.
- Check every answer with code before committing. No student names or grades.
- To add a unit: add a `UNITS` card and `GAMES` entries (one per level) in `data/games.js`, each with a new unique `key`.
- Look = the Class Hub's. `index.html` loads the Class Hub's live `themes/themes.js` and stickers from https://tjeong211.github.io/class-hub/, so theme changes there show here automatically. `themes/`, `doodles/` and `fonts/` here are backup copies used only when the Class Hub site can't be reached; refresh them from tjeong211/class-hub `site/` now and then. Fredoka headings, Lexend body, cream paper, monthly pastel colours.
