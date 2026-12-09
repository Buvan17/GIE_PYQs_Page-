# Great Indian Exam – PYQ Download Page

A responsive React + CSS prototype for the GreatIndianExam.com previous-year-question-paper page. Use the layout selector at the top to compare five page concepts before choosing one for the website. The prototype intentionally excludes the website header and footer so it can be integrated into the existing site layout.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build for production

```bash
npm run build
npm run preview
```

## What's included

- Five responsive page concepts: the original, search-first, category browsing, paper archive and guided finder.
- Exam category browsing and direct exam shortcuts.
- Search by exam, paper title, year, category, shift and language.
- Year and language filters, clear-filter and empty-result states.
- Sample paper records for SSC, Railways, UPSC, Banking, TNPSC and Teaching exams.
- Client-side generated demo PDF downloads (no backend required).

## Before production

The paper records in `App.jsx` are illustrative demo data, and the page displays a notice to that effect. Replace them with the approved exam list and verified paper metadata before launch. Replace `makeDemoPdf()` with the approved PDF download links or signed URLs. After choosing a layout, remove the layout selector and preview notice from the deployed page. The page is currently frontend-only and does not collect user information or require sign-in.