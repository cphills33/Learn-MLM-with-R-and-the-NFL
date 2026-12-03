# Week 6: A mean, a line, and a residual

## Set up

1. Unzip `Week_6_Materials.zip` and put `Week 6` beside the previous weeks in your RStudio Project.
2. Open the project and `Week_6_Worksheet.qmd`. Run the examples in order and click through the inline tables.
3. Complete the hand calculations and change the chosen line in the invented example. Rerun the calculation and graph chunks after each change.
4. Create and display your annotated real-game figure as `my_plot`.
5. Restart R and render. Enable the save chunk after creating your figure if you want a PNG.

If individual chunks cannot find the helper or data, use **Session → Set Working Directory → To Source File Location**. Rendering uses the worksheet folder by default.

## What you will practice

- Identify a response, predictor, observation, and measurement units.
- Fit a mean with `lm(y ~ 1)`, then add a predictor with `lm(y ~ x)`.
- Connect the intercept and slope to a line on a graph.
- Distinguish the observed-value equation from the fitted-value equation.
- Calculate a fitted value and an observed-minus-fitted residual.
- Explain what changes and what stays the same when x is centered.

## Required visual product

An annotated real-game scatterplot containing the fitted line, one fitted point, its observed point, and the vertical residual segment. Explain the intercept, slope, fitted value, and residual in your own words. Explain how centering changes the meaning of the intercept.

The residual diagnostic plot is optional. The short closing discussion introduces grouped observations; the MLM lesson comes later. Coefficient significance tests are outside this week's task.

## Two kinds of example

The real NFL data use one row per game and have a nearly flat fitted relationship. Report that result honestly. The separate six-point illustration is invented and uses a line chosen by the student, not a fitted NFL relationship. It makes changes in intercept and slope easier to see.

## Student files

- `Week_6_Worksheet.qmd`
- `helper-functions.R`
- `data/games_2025.csv`
- `data/PROVENANCE.md`
- `SOURCES.md`
- This README

The CSV and plotting helper are unchanged from earlier weeks. Only the tidyverse is required. The student ZIP excludes instructor archives, answer sheets, rendered previews, and the superseded Elo files.

## Teaching sources

This lesson adapts Elizabeth Page-Gould's visual GLM approach and Curtis Phills's earlier remix. Source credits, adaptation details, and reuse terms are in [SOURCES.md](SOURCES.md).
