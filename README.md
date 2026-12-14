# Did the NFL Fix the Kickoff?

**CS-215 Final Project · Henry Kaufman & Cooper Wyngarden**

**Read the project article:** [henrykaufman2007.github.io/NFL-Dynamic-Kickoff-Data](https://henrykaufman2007.github.io/NFL-Dynamic-Kickoff-Data/)

In 2024 the NFL replaced its traditional kickoff with the "dynamic kickoff," aiming to make the play safer while bringing back kickoff returns. The league changed the rule again in 2025 (touchbacks moved to the 35-yard line) and 2026 (a new setup-zone alignment and onside kicks allowed at any time). This project uses NFL play-by-play data from 2023–2026 to measure what each version of the rule actually changed.

## Questions we explored

**Henry: the kicking team**
1. How did the mix of kickoff outcomes (returns, touchbacks, kick errors, onside kicks) change from 2023 to 2026?
2. Where are kickers aiming, and do they fall into distinct kicking styles? (k-means clustering)
3. How do weather and roof type affect touchbacks, and did that change as the rules changed? (logistic regression)

**Cooper: the receiving team**

4. How did starting field position after kickoffs change?
5. How does each kickoff outcome affect whether the next drive scores? *(Sankey diagram)*
6. How did big returns change across all four seasons, and are the changes bigger than random variation? *(bootstrap and permutation tests)*

**Extra question (both)**

7. Did onside kick attempts and recovery rates change under the 2026 rule allowing onside kicks at any time, and did any team try a surprise onside kick while tied or ahead?

## Key findings (Weeks 1–13 of each season)

- **The 2025 touchback change did most of the work.** The kickoff return rate more than doubled, while the 2026 tweak added only a small increase.
- **Kickers changed strategy almost all at once.** Most kickers booted touchbacks in 2024 but switched to landing the ball in play once touchbacks moved to the 35.
- **Big plays became much more common.** 40+ yard returns rose from 0.9 to 3.5 per 100 kickoffs between 2023 and 2026, and drives starting at the receiving team's own 40 or better rose from 1.4 to 8.8 per 100.
- **The 2026 changes did not produce a statistically significant increase** in big returns compared with 2025.
- **Onside kicks stayed rare and hard to recover.** Recovery rates ranged from 4% to 10% across the four seasons (26–42 attempts each), and no team used the new 2026 rule to try an onside kick while tied or ahead. With so few attempts, these differences are too small to draw firm conclusions from.

## What's in this repository

| File / folder | Contents |
| --- | --- |
| `nfl_kickoff_analysis.ipynb` | The full analysis notebook: data loading, cleaning, all seven questions and charts |
| `data/kickoffs_clean.csv` | The cleaned kickoff data (one row per kickoff, 2023–2026) |
| `assets/` | Chart images and the interactive Sankey diagram used on the project page |
| `index.md` | The project article shown on the website |


The notebook always compares the same completed weeks of every season, so its results update as the 2026 season goes on.

## Data sources

- Play-by-play and schedule data from [nflverse](https://github.com/nflverse), loaded with [nflreadpy](https://github.com/nflverse/nflreadpy) 
- Rule background from NFL Football Operations and news coverage (linked in the notebook)

