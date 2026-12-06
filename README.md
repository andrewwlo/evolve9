# Evolution in Nine Letters

Type any nine letters and watch evolution spell CAPMLIVES.

**Open the page:** https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/

An interactive illustration with the cover art of *Adaptive Markets*, by Andrew W. Lo. It runs one kind of evolution on its own, or races up to three side by side from the same nine letters, with exact theory beside every simulation.

## The experiment

In every race the survivor has 10 children, every letter of every child has a 1% chance of mutating, and the child closest to the target survives. The three kinds of evolution differ in what the survivor does before it breeds.

| Kind of evolution | Before it breeds, the adult | Average wait for CAPMLIVES |
| --- | --- | --- |
| Darwinian | does nothing | 754 generations |
| Lamarckian | changes each wrong letter, with a 10% chance, to another letter picked at random | 365 generations |
| Agent-directed | puts each wrong letter right, with a 10% chance | 26.4 generations |

The averages are exact, for the letters and settings the page opens with (TJIXOMSFZ to CAPMLIVES). Drawing nine letters at random would take about 5.4 trillion tries.

The Darwinian race follows the "weasel" program in Richard Dawkins's *The Blind Watchmaker*. The fixed target is kept because it puts the three kinds of evolution on one scale; natural selection has no target.

## What the page offers

- **The race.** Each lineage is shown generation by generation, at three speeds or straight to the end. One kind on its own is printed across the window; two or three run in columns.
- **Assumptions.** The chance that a letter mutates, the number of children, who survives (the fittest child or a random one), the chances of the Lamarckian and agent-directed changes, the target word and the generation limit can all be changed.
- **Theory beside every simulation.** Every theoretical figure comes from the exact model, a Markov chain on the number of matching letters, not from a fit or a simulation.
- **Many races.** Run 100, 1,000 or 10,000 more, and each average settles where the arithmetic says it should.
- **Results to keep.** An Excel file records the assumptions, what theory predicts, every race with its seed, and the full lineage of each race watched. A typed seed makes a race repeat exactly.
- **The arithmetic** and **Notes for researchers** set out the formulas, the model, the simulation and their limits.

## This repository

The whole site is one file, `index.html`. It holds the page's code, images, typefaces and Excel library, and it asks no other site for anything. There is no build step and no server-side code: downloaded and opened in a browser, the file works offline. The version of the page is shown at its foot.

## Feedback

Please report any error in the mathematics or the code, any explanation that is unclear, and anything that is hard to use with a keyboard or a screen reader. Accounts of how the page is used in teaching are welcome too.

Write to evolve9@mit.edu. The Feedback section of the page starts the email with the settings and the seed of the race on screen, which make it possible to run the same race again.

## Copyright and use

© 2026 by Andrew W. Lo, All Rights Reserved

You are welcome to use this page in teaching and to link to it. For any other use, please write to evolve9@mit.edu.

The repository is public so that the page can be served and read. It carries no open-source license: beyond what GitHub's terms provide for every public repository, no license is granted to copy, modify or redistribute the page.

## Work by others

The page carries work by others, which stays under its own terms:

- The cover illustration is from *Adaptive Markets* (Princeton University Press). Cover design by Alex Robbins.
- The typefaces are Barlow Condensed, EB Garamond and IBM Plex Mono, under the SIL Open Font License 1.1.
- The Excel files are written by ExcelJS 4.4.0, under the MIT License. The ExcelJS file contains 72 other open-source libraries, under the MIT, ISC, BSD 3-Clause, zlib and Apache 2.0 licenses.

Every copyright notice and every license text is in the page itself, at its foot, under "Licenses for the typefaces, ExcelJS and the libraries it contains".

## How it was made

The website's code was written with the assistance of Claude Fable 5.2 Max (Anthropic), and ChatGPT 6 Pro (OpenAI) provided feedback on drafts. The author reviewed the results and takes responsibility for the content.

## Privacy and disclaimer

The simulation runs in your browser. Nothing you type or simulate leaves the page, which sets no cookies, uses no analytics and loads nothing from other sites. It keeps one setting in your browser: whether the bell is on. The website is hosted on GitHub Pages, and GitHub states that it logs visitors' IP addresses for security.

The page is an educational illustration. It is not investment advice, and it is provided as is, without warranty of any kind. The views are the author's own and not those of MIT.

## Reading

- Richard Dawkins, *The Blind Watchmaker* (1986), chapter 3.
- A. W. Lo and C. Zhao, "Adapting the Process of Adaptation: Darwinian, Lamarckian, and Agent-Directed Evolution in AI," https://arxiv.org/abs/2611.07048. The paper treats the three mechanisms formally, as general models of adaptation. The nine-letter rules on the page are a simplified illustration, not that paper's models.
- Andrew W. Lo, *Adaptive Markets: Financial Evolution at the Speed of Thought*. Princeton University Press. Paperback, 2019, with a new afterword by the author. ISBN 978-0-691-19136-2. https://press.princeton.edu/books/paperback/9780691191362/adaptive-markets
