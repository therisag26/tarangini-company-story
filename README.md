# Tarangini Packaging — Company Story

A single-page web application built for the FileSure take-home project that turns raw Indian company filings (`filings.json`) into a clear, 1-minute story for business owners, CAs, and lawyers.

**Repository:** https://github.com/therisag26/tarangini-company-story  
**Live Demo:** https://therisag26.github.io/tarangini-company-story/

> **Note:** As stated in the source data, *Tarangini Packaging Private Limited* and every figure in the dataset are made up.

---

## Features

- **1-Minute Summary:** Plain-English company story with 4 KPI cards (Latest revenue, Latest profit, Years of accounts, and Items to verify).
- **Financial Performance Charts:** Separate SVG charts for Revenue and Profit/Loss so smaller profits and losses stay readable, with a **Lakh / Crore** toggle and an optional **"Preview FY24 if filed in crore"** estimate toggle (without altering KPIs or the core story).
- **Chronological Filing Timeline:** Sorted by normalized filing date (not raw ID order), with clear badges (`Revised`, `Received twice`, `Conflict`, `Unit unverified`) and pagination.
- **Data Quality & Limitations Panel:** Groups findings into **Needs verification**, **Cleaned automatically**, and **What this data can't tell you**.
- **Edge-Case JSON Loader:** Built-in drawer to paste or upload any JSON file, with quick test buttons for `Empty`, `Malformed`, `Wrong structure`, `Missing fields`, `600 records`, and `Reset`.
- **Responsive Design:** Works cleanly on both phones and laptops.

---

## Data Issues Detected & How They Are Handled

| Issue | Filing ID(s) | How the App Handles It |
|---|---|---|
| **Suspected unit error (FY24)** | `S1239` | Revenue (`8.91 lakh`) is unusually small compared with neighboring years. Excluded from KPIs and growth; marked **Unit unverified** while keeping filed figures visible. |
| **Missing financial year (FY21)** | — | Shown as an explicit **Missing** slot instead of silently bridging the gap. |
| **Loan date conflict** | `S1190`, `S1102` | Repayment (`30/06/2019`) is dated before registration (`20/01/2020`) for Sample Bank. Flagged as a **Conflict**; loan is not treated as closed. |
| **Revised accounts (FY22)** | `S1166`, `S1171` | Displays the revised filing (`15/12/2022`) while retaining the original (`27/10/2022`). |
| **Missing annual returns** | — | Explicitly notes FY19, FY20, FY21, FY22, FY24, and FY25 as "Not in this data" (without assuming they were not filed). |
| **Duplicate filing** | `S1081` | Merged identical copies (with different date formats: `29/10/2019` and `2019-10-29`) and tagged **Received twice**. |
| **Mixed currency units** | Various | Normalized `rupees`, `lakhs`, and `crores` to whole rupees internally for accurate comparison. |
| **Out-of-order records** | Various | Sorted strictly by normalized filing date, then filing ID. |

---

## AI Chat History

Unedited Markdown exports (`.md`) of the AI conversations used to audit the data, plan the architecture, and build the app are saved in the `ai-chats/` folder of this repository.

## Run Locally

Open `index.html` using a local static server (such as VS Code Live Server or `python3 -m http.server 5500`) and visit `http://127.0.0.1:5500/index.html`.
