# Hypothesis test explainer

A small web page that runs a one-sample t-test on a sample and shows what the result means.

## What the page does

The page draws 20 values from a normal distribution with a true mean of 5 and a standard deviation of 2. The random generator is seeded, so you get the same 20 values every time you load the page.

It then runs a two-sided t-test on that sample twice, with a different null hypothesis each time:

| Null hypothesis | What happens | Why |
|---|---|---|
| mean = 5 | Fail to reject (p ≈ 0.42) | 5 is the true mean, so the data fits it |
| mean = 8 | Reject (p < 0.0001) | 8 is far from where the data actually sits |

For each test, the page shows two things:

- the result table from the library's `.print()` method
- a plain-language verdict above the table, assembled from `rejected`, `pValue`, `statistic` and `ci`

The 95% confidence interval is the same in both tests, [4.42, 6.31]. It depends only on the sample, not on the hypothesis you test. Because the interval contains 5 and leaves out 8, it agrees with both decisions.

## Why I built it

I built this as a showcase for my Google Summer of Code application. It uses two packages from [stdlib](https://github.com/stdlib-js/stdlib), loaded in the browser as ES modules:

- [`@stdlib/stats-ttest`](https://github.com/stdlib-js/stats-ttest) v0.2.3 runs the test
- [`@stdlib/random-base-normal`](https://github.com/stdlib-js/random-base-normal) v0.2.2 generates the seeded sample

The point is to show that I can read the docs, use the library in a plain browser setup with no build step, and explain the statistics as well as compute them. Both packages publish ES module builds, and the page imports them straight from jsDelivr, so there is no bundler and no `node_modules`.

The imports are pinned to the `v0.2.3-esm` and `v0.2.2-esm` tags on purpose. The unpinned `@esm` URL follows the latest build, and any change to the generator or the test would quietly change the sample and make the numbers above wrong. To upgrade, bump both tags, reload, and update this README if the results move.

## How to run it

You need Python 3 and an internet connection, because the stdlib modules load from a CDN.

```sh
python3 -m http.server 8000
```

Run that in this folder, then open http://localhost:8000.

Double-clicking `index.html` won't work: a page opened from disk has no origin, so the browser refuses to load its module imports. Any static server fixes that; `http.server` is just the one that comes with Python.

To see the raw objects, open the browser's developer console. The page logs the sample array and the full result object for each test.

## Files

- `index.html`: the whole page (markup, styles and script)
