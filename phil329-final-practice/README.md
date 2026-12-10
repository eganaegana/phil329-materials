# Phil 329 Final Exam practice page

Same setup as the Exam 1 and Exam 2 pages: `index.html` (self-contained, with an embedded fallback copy of the pool) + `bank.json` (the pool the page fetches on load).

- `bank.json` = 416 items across three parts: Unit 1A (Exam 1 material), Exam 2 material, and material since Exam 2 (how LLMs work; Chalmers, Shanahan, Schwitzgebel, Dennett).
- Students set how many questions come from each part (default 8/8/8), with quick mixes: Even thirds, Mostly new, New only, Old only. Topic weights within each part are in `PARTS` near the top of the script.
- Item types: true/false, multiple choice, fill-in, and missing premise; argument sets use `type: "group"` entries as on the Exam 2 page.
- Published from the Claude artifact "Phil 329 Final Exam Practice" (version 1796918820-29b6).
