# Phase 1 – Notes from Day 1 to Day 17

## Three things I found

1. I started with a simple `Hello world` program on Day 1. As I worked through the next notebooks, I began exploring NIFTY options data with columns such as `strike_price`, `right`, `open`, `high`, `low`, `close`, `open_interest`, and `volume`.

2. The price columns (`open`, `high`, `low`, and `close`) are closely related in the datasets I analysed. In the Day 17 correlation matrix, they show a very strong positive relationship with one another. This makes sense because they describe different prices for the same options data.

3. The relationship between `open_interest` and the other columns is much weaker. In the Day 17 analysis, its correlation with `volume` was **0.1020**, while its correlations with `close` and `high` were **0.0668** and **0.0671**. These values are close to zero, so there is no strong linear relationship in that dataset. I also used histograms, boxplots, heatmaps, and scatter plots during the earlier notebooks to explore distributions and compare features.

## One data quality issue

In the data checks shown in the notebooks, the datasets I checked had no missing values and no duplicate rows. However, some records contain `0` for `open_interest` or `volume`. I did not automatically remove these values because I could not confirm that they were errors; they may be valid records and should be checked in context.

## What I built

I started with a basic Python program and gradually built notebooks to load NIFTY options CSV files, inspect their structure, calculate summary statistics, check missing values and duplicates, and create histograms, boxplots, correlation heatmaps, and scatter plots.

## What broke

The notebooks use different CSV filenames and file paths. If the correct CSV is not in the expected location, the data-loading cell will not work. I did not see a clear code error in the saved outputs I reviewed, but I need to make sure each notebook points to the right file.

## What I learned

I became more comfortable using Python, pandas, Matplotlib, and Seaborn. I learned to inspect a dataset before analysing it, check its quality, understand correlation values, and use plots to spot patterns that are not always obvious from a table.

---

*These notes summarize the work visible in the Day 1–17 notebooks. The numerical correlation values above are from Day 17 specifically; results can differ between datasets. I have not added exact histogram skewness values because those were not available as readable numerical output in every notebook.*
