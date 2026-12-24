# Audit notes (sample data is fictional)

| Finding | Handling and rationale |
|---|---|
| S1081 appears twice, `29/10/2019` and `2019-10-29` | Slash date read as DD/MM/YYYY; identical record counted once. |
| S1171 revises S1166 (FY 2021-22): revenue 402.9 → 412.9 L, profit 31.5 → 29.8 L | Later filing is active; S1166 stays visible, struck through. |
| S1190 repayment (2019-06-30) predates S1102 loan (2020-01-20) | Unresolved. No date changed, loan not marked closed. |
| S1239 says lakhs: 8.91 / 0.77 | Likely crores (891 / 77 L). Shown as filed by default; adjustment is a labelled toggle. |
| FY 2020-21 accounts absent | Shown as a gap; nothing interpolated. |
| Annual returns absent for FY 2018-19 to 2021-22, 2023-24, 2024-25 | Shareholder change from 2 to 5 cannot be dated precisely. |
| FY 2019-20 accounts filed 2021-01-12 | Informational; check COVID-era extensions. |
| S1130, S1131, S1190 dates run against ID order | Informational; assumes IDs are sequential, which is unverified. |

## Check these before submitting
- "Later filing wins" for revisions, and DD/MM for slash dates.
- The unit heuristic (lakhs record over 20× below neighbours, and ×100 fits) is a judgement call.
- "Profit" is not stated as pre-tax or post-tax. Share money raised is not added to the ₹1,00,000 incorporation capital.
- FY 2016-17 is a part year (incorporated July 2016), so don't quote growth from it as annual growth.
- Financial years are assumed April to March.

## Trade-offs
- One static HTML file with plain JavaScript instead of Vite/React: no build step.
- Charts are HTML bars, so they reflow in the 390px preview.
- Fonts load from Google Fonts, with system fallbacks offline.
- Single-company page: the paste/upload tester was removed, so malformed or very long input cannot be tried from the screen.

## Deploy
Upload `index.html` to GitHub Pages, Netlify or Vercel. No configuration needed.

## Not yet tested
Only a JavaScript syntax check was run. Test in a browser: unit toggles, mobile preview, each tab.
