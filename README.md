# Hypothesis test explainer

A small web page that runs one-sample t- and z-tests on a sample and shows what the results mean, including where the test statistic lands on its null distribution.

## What the page does

The page draws 20 values from a normal distribution with a true mean of 5 and a standard deviation of 2. The random generator is seeded, so you get the same 20 values every time you load the page.

It then runs a two-sided t-test on that sample twice, with a different null hypothesis each time:

| Null hypothesis | What happens | Why |
|---|---|---|
| mean = 5 | Fail to reject (p ≈ 0.42) | 5 is the true mean, so the data fits it |
| mean = 8 | Reject (p < 0.0001) | 8 is far from where the data actually sits |

For each test, the page shows two things:

- the result table from the library's `.print()` method. It rounds p to 4 decimals, so the mean = 8 table prints `pValue: 0` for a p of about 0.0000127. A note under that table, and under the one in the plot section, says so.
- a plain-language verdict above the table, assembled from `rejected`, `pValue`, `alpha`, `statistic` and `ci`. It writes out the comparison that decides the test, such as `p = 0.42 > α = 0.05`. p gets two significant digits, or as many more as it needs to stay on the correct side of alpha, so a p of 0.05004 prints in full instead of rounding to 0.050 next to "Fail to reject".

The 95% confidence interval is the same in both tests, [4.42, 6.31]. It depends only on the sample, not on the hypothesis you test. Because the interval contains 5 and leaves out 8, it agrees with both decisions.

### z-test against t-test

Next, the page runs a z-test and a t-test on the same sample, both with mean = 5 as the null. The z-test is given the true sigma (2). The t-test has only the sample, so it estimates sigma from it. The two `.print()` tables sit one above the other, with a small table below them:

| | z-test | t-test |
|---|---|---|
| Null distribution | standard normal | t, df = 19 |
| Critical value | 1.960 | 2.093 |
| Standard error | 2 / √20 = 0.447 | 2.016 / √20 = 0.451 |
| 95% CI | [4.49, 6.24] | [4.42, 6.31] |
| CI width | 1.753 | 1.887 |

Both intervals are the sample mean ± critical value × standard error. The z interval is narrower mostly because of the critical value. A t-test that estimates sigma from 20 points has to allow for that estimate being off, and its heavier tails push the cutoff from 1.96 out to 2.09, about 7% wider. Here the sample's s (2.016) also happens to sit slightly above the true sigma, which widens the t interval a little more. On another sample s could fall below sigma, but the t critical value is always the larger of the two.

### The null curve

The last section draws the picture behind the decision. If the null hypothesis is true, the z statistic follows a standard normal and the t statistic follows a t distribution with n − 1 = 19 degrees of freedom. The page plots that density from −4 to 4 as an SVG, shades the two tails beyond ±critical value in red (together they hold alpha of the area), and draws a blue line at the statistic this sample produced. The other test's curve appears as a dashed grey line, so you can see the t distribution's heavier tails.

You can change three things, and the plot is redrawn each time:

- **z or t.** The critical values move from ±1.96 to ±2.09.
- **The null mean.** At 5 the statistic sits near the middle (t ≈ 0.82). At 8 it lands at t ≈ −5.84, past the edge of the plot, so the marker is pinned to the edge and its label shows an arrow. The null mean is limited to ±1,000,000. stdlib computes the interval as mu + (statistic ± critical value) × standard error, and for a huge mu the subtraction inside the statistic loses the sample mean's precision: at mu = 1e16 the t interval comes out as [4.00, 8.00] instead of [4.42, 6.31].
- **alpha.** A smaller alpha pushes the critical values outward. At alpha = 0.0001 the z cutoffs are ±3.89, just inside the plot, so a thin sliver of each tail is shaded. The t cutoffs are ±4.90, past the edge, so nothing is shaded. When a cutoff is that close to the edge, its label moves to the inner side of its line so it stays on the plot.

alpha is limited to 0.0001–0.5. That range covers the alphas real tests use (0.1, 0.05, 0.01, 0.001) and stays clear of the two places where the page breaks down. Near 0, at about 1e-16, 1 − alpha/2 rounds to exactly 1 and the critical value becomes infinite. Past 0.5, the cutoffs crowd the peak of the curve and the "rejection region" covers most of it.

The confidence level in the labels is `100 × (1 − alpha)` to ten significant digits. Rounding it to a whole number would have printed 98% for alpha = 0.025, when the interval is really 97.5%, and two decimals would have printed 99.98% for alpha = 0.00015 instead of 99.985%.

## Why I built it

I built this as a showcase for my Google Summer of Code application. It uses these packages from [stdlib](https://github.com/stdlib-js/stdlib), loaded in the browser as ES modules:

- [`@stdlib/stats-ttest`](https://github.com/stdlib-js/stats-ttest) v0.2.3 and [`@stdlib/stats-ztest`](https://github.com/stdlib-js/stats-ztest) v0.2.3 run the tests
- [`@stdlib/random-base-normal`](https://github.com/stdlib-js/random-base-normal) v0.2.2 generates the seeded sample
- [`@stdlib/stats-base-dists-normal-pdf`](https://github.com/stdlib-js/stats-base-dists-normal-pdf) v0.2.2, [`-normal-quantile`](https://github.com/stdlib-js/stats-base-dists-normal-quantile) v0.2.2, [`@stdlib/stats-base-dists-t-pdf`](https://github.com/stdlib-js/stats-base-dists-t-pdf) v0.2.2 and [`-t-quantile`](https://github.com/stdlib-js/stats-base-dists-t-quantile) v0.2.3 give the null curves and critical values
- [`@stdlib/array-linspace`](https://github.com/stdlib-js/array-linspace) v0.2.2 builds the x grid for the plot

The point is to show that I can read the docs, use the library in a plain browser setup with no build step, and explain the statistics as well as compute them. Both packages publish ES module builds, and the page imports them straight from jsDelivr, so there is no bundler and no `node_modules`.

The imports are pinned to `v0.2.3-esm` or `v0.2.2-esm` tags on purpose. Not every package has a v0.2.3 ESM build, so some stay on v0.2.2. The unpinned `@esm` URL follows the latest build, and any change to the generator or the tests would quietly change the sample and make the numbers above wrong. To upgrade, bump the tags, reload, and update this README if the results move.

## How to run it

You need Python 3 and an internet connection, because the stdlib modules load from a CDN.

```sh
python3 -m http.server 8000
```

Run that in this folder, then open http://localhost:8000.

Double-clicking `index.html` won't work: a page opened from disk has no origin, so the browser refuses to load its module imports. Any static server fixes that; `http.server` is just the one that comes with Python.

To see the raw objects, open the browser's developer console. The page logs the sample array and the full result object for each test in the first two sections.

## Files

- `index.html`: the whole page (markup, styles and script)
