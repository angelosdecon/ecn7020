# ECN7020 interactive problem sets

Browser-based problem sets for ECN7020 Statistical Methods and Machine Learning (SOAS Economics). Students answer written questions and run real R code in the page, with nothing to install (R runs through WebR).

Live site: https://angelosdecon.github.io/ecn7020/

## Layout

```
index.html           landing page: one card per problem set
assets/seminar.css   shared design (matches the lecture slides)
assets/seminar.js    shared engine: builds the page, runs R, hints, progress
assets/quickguide.js the text of the "R quick guide" side panel shown on every page
ps1/index.html       Problem Set 1: the questions, hints, solutions and data
ps2/index.html       Problem Set 2: step-by-step solutions
ps3/index.html       Problem Set 3: step-by-step solutions and the R questions
ps4/index.html       Problem Set 4: step-by-step solutions and the R question
ps5/index.html       Problem Set 5: step-by-step solutions and the R questions
ps6/index.html       Problem Set 6: step-by-step solutions and the R questions
ps7/index.html       Problem Set 7: R-based solutions (World Bank data, also in ps7/wdi_health_2019.csv)
ps8/index.html       Problem Set 8: R-based solutions (Mroz labour force data, also in ps8/psid1976.csv)
ps9/index.html       Problem Set 9: R-based solutions (credit customers, also in ps9/credit_data.csv)
cluster/index.html   Week 10 cluster explorer: k-means and principal components on World Bank data
                     (also in cluster/wdi_cluster.csv); runs in plain JavaScript, no R needed
r-guide/index.html   a short guide to R for students, with runnable examples
```

Each problem set is one folder with one `index.html`, so its address is `.../ecn7020/ps1/`, `.../ecn7020/ps2/` and so on. The design and the R engine are shared, so a fix in `assets/` applies to every problem set.

## Adding a problem set

1. Copy the `ps1` folder and rename the copy `ps2`.
2. In `ps2/index.html`, edit the `window.SEMINAR` block:
   - `id` must be unique (`"ps2"`): it keeps each problem set's saved answers separate.
   - `eyebrow`, `title`, `lead`, `footer`: the headings.
   - `setup`: R code that creates the datasets, run once when the page loads.
   - `packages`: extra R packages to install, for example `["lmtest", "car"]`. Leave it empty if base R is enough; the page then loads faster.
   - `items`: the sections and steps, in order.
3. In the top-level `index.html`, copy a card, point it at `ps2/` and remove the class `soon`.

### Step types

- `{ type: "section", eyebrow, title, text }`: a heading between groups of steps. `text` can hold a data table.
- `{ type: "write", title, desc, h1, h2, h3 }`: a written question. `h1` is the hint, `h2` the pointers and `h3` the model answer (all HTML).
- `{ type: "r", title, desc, h1, h2, h3, h3note, code }`: an R question. `h3` is the solution code (plain text), `h3note` an optional line explaining the result, and `code` the starting text in the editor. Add `plot: { width: 900, height: 380 }` for a wider plot.

- `{ type: "text", title, html }`: a reading card with no code (used in the R guide).
- Add `hints: false` to an `r` step to make it a runnable example with no hints, and `progress: false` in the `window.SEMINAR` block to hide the progress bar (both used in the R guide).

The second hint unlocks 10 seconds after the first is opened, and the solution 10 seconds after the second is opened. Change this with `hintDelays: [10, 10]` in the `window.SEMINAR` block; `[0, 0]` unlocks everything at once.

## The cluster explorer (cluster/)

A stand-alone page for Week 10. It uses `assets/seminar.css` only (not `seminar.js` or WebR), so it loads at once. Students choose 2 to 6 indicators and k, and the page runs k-means (25 random starts, fixed seed, lowest W kept), principal components, the elbow (k = 1 to 8) and a leave-one-variable-out stability check, all in JavaScript, and writes the matching R code. The data are embedded in the page and also in `cluster/wdi_cluster.csv`: World Bank WDI, 217 economies, 26 indicators, each economy's most recent value in 2019-2023 with its year (`<name>_year` columns), with region and income group. To update the data, replace the CSV and the `WDI_CSV` string at the bottom of `cluster/index.html`. The indicators, their units and the default log scales are in the `VARS` list in the same file.

## The R quick guide panel

Every page has an "R quick guide" button at the bottom right. It opens a side panel that explains what R and RStudio are, how an R instruction is built and the basic commands, so students can read it while they work. Its text is in `assets/quickguide.js`: edit it there and it changes on every page. Add `quickGuide: false` to a page's `window.SEMINAR` block to leave it out.

## After changing a file in assets/

Browsers keep a saved copy of these files for a while. Each page loads them as `seminar.css?v=3` and `seminar.js?v=3`. When you change a file in `assets/`, raise that number in the pages (and in the `quickguide.js?v=3` line inside `seminar.js`) so everyone gets the new version straight away.
