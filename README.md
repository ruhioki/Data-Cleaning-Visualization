# CleanSight — Data Cleaning & Visualization Studio

A browser-based data cleaning and exploratory analysis tool for the **Data Cleaning & Visualization Project**.

## Features

- Upload CSV files or load an interactive sample dataset.
- Preview rows and inspect dataset dimensions.
- Detect missing values, duplicate rows, empty columns, and surrounding whitespace.
- Handle missing values by dropping rows or filling with mean, median, zero, mode, or a custom value.
- Remove duplicate rows, trim whitespace, normalize text case, and convert columns to numbers.
- Profile column types, completeness, and distinct-value counts.
- Create interactive bar, line, pie, scatter, and histogram charts.
- Explore descriptive statistics including count, mean, median, minimum, maximum, and range.
- Export the cleaned dataset to CSV and restore the original in-memory dataset.
- Responsive interface for desktop and mobile.

## Run locally

Open `index.html` in a modern browser. Papa Parse and Chart.js are loaded from public CDNs, so an internet connection is needed for those libraries.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Select **GitHub Actions** as the build and deployment source.
3. Open the **Actions** tab and wait for the “Deploy CleanSight to GitHub Pages” workflow to finish.
4. Use the deployed URL shown in the workflow run.

## Project methodology

1. **Inspect:** review dataset dimensions, inferred types, completeness, duplicates, and whitespace.
2. **Clean:** apply explicit transformations and review the updated preview and quality scan.
3. **Explore:** visualize column relationships and inspect descriptive statistics.
4. **Export:** download the cleaned dataset as a new CSV file.

## Data privacy and limitations

CSV parsing and cleaning run locally in the browser; dataset contents are not sent to an application backend. The external JavaScript libraries are loaded from CDNs. Type detection is heuristic, and automated cleaning does not replace domain-specific validation.

## Technology

- HTML, CSS, and JavaScript
- [Papa Parse](https://www.papaparse.com/) for CSV parsing and export
- [Chart.js](https://www.chartjs.org/) for interactive visualizations
- GitHub Pages and GitHub Actions for hosting
