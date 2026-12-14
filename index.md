---
title: Did the NFL Fix the Kickoff?
---

*By Henry Kaufman and Cooper Wyngarden*

For years, the kickoff was the NFL's most dangerous and least exciting play. Players sprinted 40+ yards and collided at full speed, and most kicks sailed through the end zone for a touchback anyway. By 2023, only about one kickoff in five was returned.

In 2024 the league tried to fix both problems at once with the **dynamic kickoff**: both teams line up just a few yards apart, so players can't build up the same speed before contact. The league then adjusted the rule twice more. We used NFL play-by-play data to see what each version actually changed.

| Season | Rule | What changed |
| --- | --- | --- |
| 2023 | Old kickoff | Touchback to the 25-yard line |
| 2024 | Dynamic kickoff | New alignment; touchback to the 30 |
| 2025 | Dynamic kickoff, version 2 | Touchback moved to the 35 |
| 2026 | Dynamic kickoff, version 3 | New "setup zone" for the receiving team; onside kicks allowed at any time |

To compare seasons fairly while the 2026 season is still in progress, we only use **Weeks 1–13 of every season**, about 1,900–2,000 kickoffs per year.

## How kickoffs changed

![Kickoff outcomes by season](assets/kickoff_outcomes.png)

The first version of the dynamic kickoff helped a little: the share of kickoffs returned rose from 20% in 2023 to 32% in 2024. But two-thirds of kicks were still touchbacks.

The real change came in 2025, when the league moved the touchback to the 35-yard line. Kicking the ball through the end zone suddenly gave the other team great field position, so kickers stopped doing it. Returns jumped to 78% of kickoffs and touchbacks fell to 18%, an almost perfect swap. The 2026 adjustment barely moved the numbers further (79% returned). Returns and touchbacks mirror each other: nearly every kick that stopped being a touchback became a return.

## Where kickers aim

![Where returned kickoffs were fielded](assets/fielded_return.png)

When a touchback was harmless, kickers simply kicked as far as possible. Once a touchback became costly, they started aiming shorter so the ball would land in play and *have* to be returned. Since 2025, returned kicks are caught about 4 yards in front of the goal line on average, compared with about 2 yards before.

![Kicker styles found by k-means](assets/kicker_styles.png)

To see whether kickers changed their *strategy*, we grouped every kicker's season by how they kick, using a technique called **k-means clustering**. It sorts kickers into groups based on their touchback rate, how often they make kicking errors, and how long and how consistent their kicks are. It found three styles:

- **Deep kickers:** kick it through the end zone almost every time.
- **Landing-zone placers:** keep the ball in play with very few mistakes.
- **Erratic kickers:** shorter, less consistent kicks and more penalties.

The shift is striking. In 2024, **84%** of kickers were deep kickers. In 2025 that fell to **3%**, and in 2026 to **zero**. About 60% of kickers are now landing-zone placers, and the rest fall into the erratic group. A whole position changed its approach in one offseason.

## Weather and touchbacks

![Touchback probability, indoor vs. outdoor](assets/touchback_prob.png)

Can a kicker boot a touchback whenever he wants? We used **logistic regression**, a model that estimates the probability of a yes/no outcome, to see how weather and stadium type affect the odds of a touchback.

In 2024, indoor kickers had a clear edge: about a 72% chance of a touchback, compared with 64% outdoors, since there's no wind or cold to fight. Warmer temperatures also helped the ball carry; wind made no clear difference in our data. Once the touchback moved to the 35, the chance dropped to under 20% in every setting, and the indoor advantage mostly disappeared. The reason is simple: kickers aren't *trying* for touchbacks anymore, so it no longer matters how easy the conditions make it.

## Field position

![Where drives start after a kickoff](assets/field_position.png)

You might expect returns to give offenses much better field position. On average, they don't: the typical drive after a kickoff has started around the 30-yard line since 2024, and that hasn't changed.

What did change is the **spread**. Under the new rules, drives start in a much wider range of places. The share of drives starting inside the 25 doubled, from about 11% to 21%, while the share starting at the 35 or better jumped from 6% to about 30%. Kickoffs went from a predictable formality to a real gamble, with big wins and big losses for both teams.

## Does the kickoff affect scoring?

![Scoring-drive rate by kickoff outcome](assets/scoring_rate.png)

Does it matter *how* a drive starts? Each cell shows the percentage of drives that ended in a touchdown or field goal. Drives after a return now score about 40% of the time, compared with about 34% in 2023. Drives after a touchback score at a similar rate, so returning the ball isn't automatically better than taking the touchback.

The clear outlier is **kicking errors**. When a kick lands short of the landing zone or goes out of bounds, the receiving team gets the ball at its own 40, and those drives score much more often (42–48% in 2025–2026). As kickers aim shorter, these errors have become more common: 50 in 2026, compared with just 8 in 2023.

<iframe src="assets/sankey_2026.html" width="100%" height="470" frameborder="0"></iframe>

This **Sankey diagram** shows every 2026 kickoff flowing into how the drive ended. The width of each band is the number of kickoffs that followed that path; hover over a band to see the count. Returns dominate the left side, and they flow into touchdowns, field goals, punts and turnovers in roughly the same proportions as touchbacks do.

## Big plays

![Big plays on kickoffs by season](assets/big_plays.png)

Have big returns come back? Each dot is a season's rate per 100 kickoffs, and the line through it shows the range the true rate likely falls in. We built those ranges by **bootstrapping**: re-simulating each season thousands of times from its own kickoffs. We then used a **permutation test** to check whether each change between seasons is bigger than random luck would produce.

- **40+ yard returns** quadrupled, from 0.9 per 100 kickoffs in 2023 to 3.5 in 2026. Both the 2024 rule and the 2025 touchback change produced real, statistically significant increases.
- **Drives starting at the receiving team's own 40 or better** rose from 1.4 to 8.8 per 100 kickoffs. These ranges are narrow, so this is a real change, not luck.
- **Return touchdowns** are still rare, about 2 per 1,000 kickoffs, and the differences between seasons are too small to tell apart from chance.
- **The 2026 setup-zone tweak** did not produce a significant increase in big returns compared with 2025. That makes sense: it was a much smaller change than moving the touchback.

## Onside kicks

![Onside kicks: attempts and recoveries](assets/onside_kicks.png)

In 2026, the NFL let teams try an onside kick at any time, not just when trailing, as long as they announce it. So far, no team has tried a surprise onside kick while tied or ahead. Recovery rates have stayed low in every season, between 4% and 10%, and with only 26–42 attempts per year, a single lucky bounce changes the rate by several points. There isn't enough data yet to say whether any rule change made onside kicks easier or harder.

## What we found

The dynamic kickoff did what the NFL wanted it to do, but mostly because of one change. The new alignment in 2024 helped only a little. Moving the touchback to the 35 in 2025 is what turned kickoffs back into real plays: the return rate jumped from about a third of kickoffs to nearly 80%, kickers abandoned the deep kick almost overnight, and big returns became far more common. The 2026 tweaks haven't added much on top of that.

## What this analysis can't tell us

- **Safety.** Player safety was a major reason for the rule change, but play-by-play injury and concussion data isn't public, so we couldn't measure it.
- **Cause vs. correlation.** Rosters, coaches and strategies also change between seasons, so we can show what changed alongside each rule, but not prove the rule caused it.
- **The 2026 season isn't over.** Late-season games are colder and windier, so full-season numbers may look different.
- **No player tracking.** We estimate where the ball was caught from the kick distance, and can't see player speed, blocking or collisions.

---

**Read the full analysis:** [Analysis notebook](NFL_KICKOFFS_FINAL_PROJECT.ipynb) · [Download the data](data/kickoffs_clean.csv)

*Data from [nflverse](https://github.com/nflverse) via [nflreadpy](https://github.com/nflverse/nflreadpy). We used Claude (Anthropic) to help plan the project, draft code and draft this page, and the TA Hanri helped us troubleshoot code.*
