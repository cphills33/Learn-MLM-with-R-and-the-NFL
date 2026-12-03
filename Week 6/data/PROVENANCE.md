# Week 6 data provenance

- **Input:** Unchanged copy of the 2025 regular-season CSV used in Week 5. Earlier course records document retrieval with `nflreadr::load_schedules(2025)` on 2026-09-28.
- **Source:** https://github.com/nflverse/nfldata/blob/master/data/games.csv
- **Unit and coverage:** One row per game; 272 unique games, 32 teams, one tie, and no missing scores in the supplied input. Columns identify season, week, game ID, teams, and final scores.
- **Selection:** Retain season 2025 and games with both scores present; report exclusions. Zero scores are valid.
- **Analysis:** Fit an intercept-only home-score model and then regress home score on away score, keeping one row per game. Calculate fitted values, residuals, and sums of squared residuals. Center away score using its mean in the same included sample and compare fitted values before and after centering.
- **Invented illustration:** The six x/y observations inside the worksheet are created for teaching. They are not NFL data. Their line coefficients are chosen explicitly and can be edited; they do not represent fitted effects from the real sample.
- **Interpretation:** Retrospective association using contemporaneous totals, not a pregame forecast or causal effect. Both teams recur across games; residual independence has not been established. Team totals include all scoring phases. The source's home designation is retained, including neutral-site games.
- **Distribution context:** Same instructional input as earlier lessons; no additional licensing claim is made. See SOURCES.md for the separate teaching-material attribution and terms.
