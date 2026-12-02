# Tip Pool Splitter

Splits a month's tip pool among workers in proportion to the hours each one worked, and exports a PDF report.

Single static page: open `index.html` in a browser, or host it on GitHub Pages.

Formula: rate per hour = total tips / total hours; each worker's tips = rate x their hours (rounded to the cent, leftover cents to the largest remainders).

Data is saved in the browser's localStorage only.
