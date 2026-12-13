# CleanSight — Data Cleaning & Visualization

CleanSight is an original, standalone browser application for exploring and cleaning tabular CSV datasets. The app is implemented in plain HTML, CSS, and JavaScript. It does not import another application or require a third-party charting or CSV library.

## Features

- Import CSV files by file picker or drag and drop.
- Load a built-in sample dataset with missing values and duplicate rows.
- Preview and search rows; sort columns by clicking their headers.
- Report missing cells, exact duplicate rows, empty columns, whitespace issues, and potentially non-numeric values.
- Handle missing values using mean, median, zero, most-common value, a custom replacement, or row removal.
- Remove duplicates, trim whitespace, normalize text case, and convert selected columns to numbers.
- Undo recent transformations or restore the originally imported dataset.
- Inspect column type, completeness, and distinct-value count.
- Create bar, line, pie, scatter, and histogram charts using a custom canvas renderer.
- Review count, mean, median, minimum, maximum, and standard deviation.
- Flag potential numeric outliers using the 1.5 × IQR rule.
- Export the cleaned data to CSV.
- Responsive dashboard for desktop and mobile.

## Run locally

Open `index.html` in any modern browser. No build step, package installation, API key, or external JavaScript dependency is required.

## Publish with GitHub Pages

1. Open **Settings → Pages** for this repository.
2. Select **GitHub Actions** as the build and deployment source.
3. Open **Actions** and confirm the deployment workflow succeeds.
4. Use the published URL shown by GitHub Pages.

## Methodology

1. **Inspect:** measure dataset dimensions and assess types, missing data, duplicates, and whitespace.
2. **Clean:** apply explicitly selected transformations, then inspect the refreshed quality report.
3. **Explore:** visualize values and use descriptive statistics to summarize numeric columns.
4. **Export:** download a separate CSV containing the cleaned result.

## Privacy and limitations

The browser reads and processes the CSV locally; the application does not send dataset contents to an application backend. Numeric type detection uses a simple heuristic, and potential outliers are flagged rather than automatically removed. Validate cleaning decisions against the dataset's context.

## Technology

- HTML
- CSS
- JavaScript
- Native Canvas API for charts
- Native browser File, Blob, and URL APIs for CSV import/export

## Repository layout

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy-pages.yml
```
