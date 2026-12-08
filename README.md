# Great Indian Exam – PYQ Download Page

A responsive React + CSS frontend prototype for the GreatIndianExam.com previous-year-question-paper download page. It intentionally excludes the website header and footer so it can be integrated into the existing site layout.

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

- Responsive, search-first PYQ page matching the supplied Great Indian Exam visual references.
- Exam category browsing and popular exam shortcuts.
- Search by exam, paper title, year, category and shift.
- Year and language filters, clear-filter and empty-result states.
- Sample paper records for SSC, Railways, UPSC, Banking, TNPSC and Teaching exams.
- Client-side generated demo PDF downloads (no backend required).

## Before production

The paper records in `App.jsx` are illustrative demo data. Replace them with the management-approved exam list and actual paper metadata. Replace `makeDemoPdf()` with a download link or signed URL for the approved, branded PDF files. The page is currently fully frontend-only and does not collect user information or require sign-in.