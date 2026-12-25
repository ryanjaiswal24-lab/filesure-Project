filings (1)
3.2 kB

You are helping me build the FileSure ("A company's story") take-home project for Saturday, Dec 26, 2026 (11:59 PM IST). Build a clean, responsive web app (Vite + React/TypeScript or single-file-friendly static build that deploys easily to GitHub Pages, Vercel, or Netlify with zero login) that turns filings.json into a clear, executive story for CAs, lawyers, and Indian business owners.

Core requirements:

Normalize all monetary figures to a single base unit (INR) with a clean toggle between ₹ Lakhs, ₹ Crores, and Raw/Exact display, while preserving original filing units and showing audit badges where units look suspicious.

Detect, surface, and explain every data anomaly in filings.json with a dedicated "Data Quality & Audit Log" plus inline callouts on the timeline:

Duplicate record S1081 (FY 2018-19) with conflicting date formats (29/10/2019 vs 2019-10-29).
Revised accounts (S1171 superseding S1166 for FY 2021-22) — clearly show which figures are active vs superseded.
Timeline paradox: S1190 loan repayment (2019-06-30) dated before S1102 loan registration (2020-01-20).
Suspected unit mismatch: S1239 (FY 2023-24) labeled lakhs (8.91 rev, 0.77 profit) sitting between 6.38 crores (FY 2022-23) and 1124.6 lakhs (FY 2024-25) — explain the assumption and allow toggling "raw vs. suspected crores" with clear warnings rather than silently faking ground truth.
Missing FY 2020-21 accounts in the annual progression.

Tell the company's story year by year (incorporation, directors/shareholders changes, share allotment, loan events, revenue & profit trajectory) with interactive charts, filters, and a 60-second executive summary at the top.

Design & UX: Editorial fintech aesthetic suitable for filesure.in, mobile-first and desktop-ready, zero instructions needed on first load, and explicit, polished states for empty, invalid/malformed, and very long inputs (including a JSON paste/upload tester so reviewers can test edge cases).

Code & AI-review hygiene: Keep logic modular and well-commented, add a brief AUDIT_NOTES.md documenting every anomaly and your handling rationale, and flag any assumptions or trade-offs where I should double-check your output before committing.

Add a subtle "Desktop / Mobile view" preview toggle button in the top navigation bar (visible only on screens >= 768px / hidden on actual mobile devices) so reviewers on a laptop can easily preview the mobile layout in one click:

When "Mobile view" is toggled on, wrap the main app content in a centered 390px-wide container (like a clean phone frame with a subtle border, rounded corners, and soft shadow) against a neutral background so it clearly shows how the layout, charts, tables, and toggles behave at mobile width.
Make sure responsive styles apply cleanly inside the preview frame (use container queries or explicit preview-mode compact classes, not just viewport media queries, otherwise CSS @media rules won't shrink inside a 390px box on a desktop screen).
Add a clean "Exit mobile preview" button or toggle back to "Desktop view" at the top.
Hide this toggle completely when the user is actually on a mobile screen.

Here is filings.json:

I'll build this as a single static HTML file with no build step, plus the audit notes.

I built the app as a single index.html you can upload to GitHub Pages, Netlify or Vercel, along with AUDIT_NOTES.md. It has the money toggles, audit log, year-by-year story and filters, the paste/upload tester and the mobile preview. I only ran a JavaScript syntax check, so please try it in a browser before you submit on Saturday.

Please check these judgement calls:

S1239: it shows as filed (₹8.91 L) by default, with a toggle to assume crores. This makes the chart show a sharp dip until the toggle is switched.
Revisions and dates: the later filing (S1171) is treated as active, and 29/10/2019 is read as DD/MM/YYYY.
Loan paradox: S1190 is left unresolved, so the app does not call the S1102 loan repaid.
Extra findings: beyond your five, it flags missing annual returns, the January 2021 accounts filing and filing IDs that run against date order. The ID point assumes IDs are issued sequentially.

I used plain JavaScript rather than Vite and React, so there is no build step. If the brief or your reviewers expect TypeScript modules, that is the main thing to change.

Index
Code
·HTML
AUDIT NOTES
Document
·MD

its too long to scroll down make it look like we have to put this on our official site and it look to clean and detailed as well as easy to understand

I'll reorganise it into short tabs with a cleaner, official-site layout, so there's much less scrolling.

I've reorganised index.html so it no longer reads as one long scroll, with a cleaner white header and four tabs:

Overview: the headline, key figures, a note on high-priority data issues, and the revenue and profit chart.
Timeline: filings grouped into collapsible years, with the latest year open. Selecting a year in the chart brings you here.
Data quality: one line per finding, which opens to show the explanation.
Test a file: the paste and upload tester.

The figures and audit checks are unchanged. I only re-ran the syntax check, so please click through each tab on a laptop and a phone before publishing.

Before this goes on an official site, note that the bundled company and figures are made up. Either label it clearly as a sample or replace it with verified filings.

Index
Code
·HTML

remove the test file button as we have to focus on a single company

I'll remove the test tab and its upload controls so the page covers just this company.

I've removed the "Test a file" tab and its paste and upload controls. The page now covers only Tarangini Packaging, with three tabs: Overview, Timeline and Data quality. I've updated AUDIT_NOTES.md to match, and only re-ran the syntax check.

Your original requirements asked for this tester so reviewers could try empty, malformed and very long inputs. If the take-home still grades that, consider submitting the earlier version with the tester and keeping this one for the official site.

Index
Code
·HTML
AUDIT NOTES
Document
·MD

now we have to deploy this on github and be sure that we can make changes in future too about this project

I'll add a short README and make the filing data inside index.html easier to edit.

I can't push to your GitHub from here, but these steps will put it online with GitHub Pages. Download index.html, README.md and AUDIT_NOTES.md first.

On github.com, choose New repository, name it something like company-story, set it to Public (needed for Pages on a free account) and create it.
Use uploading an existing file, drag in all three files and commit to main.
Go to Settings → Pages. Under "Build and deployment", choose Deploy from a branch, then main and / (root), and save.
After a few minutes your site should be at https://YOUR-USERNAME.github.io/company-story/. Open it in a private window and on your phone to check it.

To make changes later, open index.html in the repository, click the pencil icon, edit and commit. The site updates by itself, and the commit history lets you go back to an earlier version. README.md shows where to find the data, colours and audit checks.

For bigger changes, work on a copy on your computer:

git clone https://github.com/YOUR-USERNAME/company-story.git
cd company-story
# edit, then open index.html to check
git add .
git commit -m "Describe the change"
git push

A public repository lets anyone see the code and data. That's fine for this made-up sample, but don't add real client filings without permission.

Index
Code
·HTML
README
Document
·MD
AUDIT NOTES
Document
·MD

you have added a button to switch on mobile phone in the interface and its working right as 360pc and lesser screen size

Checking the mobile view toggle on small screens.

I'll check this in a headless browser at 360px, 320px and on a laptop width with the preview switched on.

Yes, the layout fits at 360px, and at 320px too. In a headless Chromium browser, the Overview, Timeline and Data quality tabs had no sideways scrolling and no script errors. I visually checked the 360px Overview screen, and it looked clean.

The Mobile view button doesn't appear on those small screens. That's intentional, as you asked for it to be hidden on actual phones; it shows from 768px wide.

On a laptop (tested at 1280px), switching it on puts the page in a 390px phone frame with no overflow on any of the three tabs. The frame is slightly wider than a 360px phone because it follows your 390px requirement. To preview exactly 360px, use your browser's developer tools (F12, then the device toolbar).

This was an emulated test, so still open the live site on a real phone once. No files changed.

i want a link which will open the static page for the same which directly opens a static page

I'll publish the page so you get a link that opens it directly.

Tarangini Packaging: a company’s story
Artifact
·Only you

I've created the page as a hosted artifact, and this link opens it directly: https://claude.ai/artifact/7AqxC5Cn76TkDbVUFPXJ6V

It is private to you for now. To let others open it, use the Share option on the page, then test the link in a private window to see whether it asks them to sign in.

For your submission or official site, I'd use GitHub Pages, since your brief asks for access with no login. After the upload and Pages settings I described earlier, your direct link will be:

https://YOUR-USERNAME.github.io/company-story/

Replace YOUR-USERNAME with your GitHub username. That address only works once you've completed those steps.

ineed a github link after its deployes

I can't deploy to your GitHub account from here, so the link will exist only after you upload the files and turn on Pages. Once it's deployed, you'll find it under Settings → Pages, next to "Your site is live at".

If you name the repository company-story, you'll have two links:

Live site: https://YOUR-USERNAME.github.io/company-story/
Code: https://github.com/YOUR-USERNAME/company-story

Send me your GitHub username and I'll write out both links exactly. If Pages shows a 404, wait a few minutes, then check that the file is named index.html and sits in the top level of the main branch.


