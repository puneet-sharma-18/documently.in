---
title: "Add Page Numbers to a PDF Project Report (Phone Guide)"
description: "Add page numbers to a PDF project report, skip the cover page and start the count where your college wants it. Free, in your browser, on any phone."
date: 2026-12-16
updated: 2026-12-16
primaryKeyword: "add page numbers to pdf project report"
tool: add-page-numbers
related: [merge-pdf, split-pdf, compress-pdf]
sources:
  - label: "NIT Warangal, Guidelines for Preparation of B.Tech. Report (Pagination, clause 2.1.5)"
    url: "https://nitw.ac.in/api/static/files/Guidelines_for_preparation_of_Project_Report_2023-12-19-11-48-19.pdf"
    checked: 2026-12-16
  - label: "IIT Kharagpur Electrical Engineering, Draft Guidelines on the Preparation of B.Tech. Project Report (Page Numbering)"
    url: "https://ee.iitkgp.ac.in/assets/pdf/BTech_Thesis_IITKGP.pdf"
    checked: 2026-12-16
faqs:
  - q: "Project report PDF mein page number kaise dalein?"
    a: "Add Page Numbers kholiye, PDF chuniye, position (jaise bottom centre) aur format chuniye, aur cover page ke liye Skip the first page tick kijiye. Phir Add page numbers dabaiye aur nayi PDF download kijiye."
  - q: "Can I add Roman numerals (i, ii, iii) to the front pages?"
    a: "No. The tool prints Arabic numbers only (1, 2, 3). If your college wants Roman numerals for the front pages, set them in your word processor before exporting the PDF, or leave the front pages unnumbered and check with your guide."
  - q: "Will the page numbers cover my text or diagrams?"
    a: "The number is a small black label in the corner or edge you pick, so it can overlap content that runs into the margin. Check pages with full-width figures after saving, and try another position if one is crowded."
  - q: "Do I need to number a report that my department collects as a PDF?"
    a: "Follow your department's format. The two guidelines read for this guide both ask for page numbers, but a PDF submission may have its own rules, so check the notice your department gave you."
---

To add page numbers to a PDF project report, open [Add Page Numbers](/add-page-numbers/), select the file, pick a position such as bottom centre, tick **Skip the first page** so the cover stays clean, and download the numbered PDF. The numbers are stamped on each page in your browser; your original file is not changed.

## How do I add page numbers to my project report on a phone?

1. Open [Add Page Numbers](/add-page-numbers/) in Chrome or Safari and select your report PDF. The file is processed on your phone and never uploaded.
2. Choose the position. Bottom centre is the most common place for report page numbers.
3. Pick the format: **1**, **Page 1** or **Page 1 of N**, and the text size.
4. Set **Start numbering at** if the count should begin from a number other than 1.
5. Tick **Skip the first page** if the cover page should have no number.
6. Tap **Add page numbers** and download the result.

Scroll through the saved file once. Look at pages with full-width tables or figures, because a number can sit close to content that runs into the margin.

## Where do colleges want the page numbers?

Rules differ by college and department, so use your own format guide first. Two published examples show the usual pattern.

The NIT Warangal guidelines for the B.Tech report say page numbers in the text use Hindu-Arabic numerals at the centre of the footer. They also say page number "1" of the Introduction chapter's first page is not printed, so the second page bears "2". Pages before the Introduction use lower-case Roman numerals, such as "iv".

The IIT Kharagpur Electrical Engineering department's draft guidelines for the B.Tech project report say the same split: small Roman numerals for the front pages and Arabic numerals for the body, both centred at the bottom. The body count starts with the first page of Chapter 1 and continues through tables, figures and appendices.

Both documents were read on 16 Dec 2026. Neither is your college's rule, so check the format guide you were given.

## How do I leave the cover page without a number?

Tick **Skip the first page**. Page 1 stays clean, and the number you set under **Start numbering at** appears on page 2. This changes what the second page shows, so choose the start number on purpose:

| What you want | Skip first page | Start numbering at | Page 2 shows |
|---|---|---|---|
| Body counted from 1 after the cover | On | 1 | 1 |
| Cover counts as page 1, number printed from page 2 | On | 2 | 2 |
| Every page numbered from the first | Off | 1 | 2 |

The third row is the plain case: with nothing skipped and the count starting at 1, page 2 shows 2, matching its position in the file.

## How do I start the count at Chapter 1 when I have front pages?

This is the NIT Warangal style, with a cover, certificate, declaration, acknowledgements and contents before Chapter 1. The tool numbers in Arabic only, so number the body part on its own:

1. Count the front pages. Suppose the cover and front pages take 6 pages and the whole PDF has 56, so the body is pages 7 to 56, which is 50 pages (56 − 6).
2. Open [Split PDF](/split-pdf/), choose **Pick pages**, and save pages `7-56` as a new PDF, then save pages `1-6` as another. The guide on [extracting pages from a PDF](/guides/upload-only-one-page-of-a-pdf/) explains the range format.
3. Number the body PDF in Add Page Numbers with **Start numbering at** set to 1 and **Skip the first page** off. Chapter 1 gets "1" and the last page gets "50".
4. To follow the NIT Warangal rule that the first Introduction page shows no number, tick **Skip the first page** and set the start to 2 instead. The first body page stays clean and the second shows "2".
5. Join the two parts again with [Merge PDF](/merge-pdf/), front pages first.

Roman numerals for the front pages cannot be added here. If your college requires them, set them in the word processor before you export, or confirm with your guide whether unnumbered front pages are acceptable.

## What if my report is in several files?

If chapters sit in separate PDFs, merge them first and number the combined file once. Numbering each file separately restarts the count at every chapter. [Merge PDF](/merge-pdf/) joins files in the order you pick, and the numbered result is one file in the right order. Keep the Add Page Numbers setting in mind: in **Page 1 of N**, N is the last number printed, so a skipped cover is not counted in it.

## Why check the file size afterwards?

The tool writes the numbers on top of the existing pages and does not re-compress them, so quality stays as it was and the file size barely changes. A report full of scanned pages can still be large. If your portal or department sets a size limit, run the numbered PDF through [Compress PDF](/compress-pdf/) last, and read the guide on [reducing PDF size without losing quality](/guides/reduce-pdf-size-without-losing-quality/) for what changes. Compress after numbering, not before, so the numbers stay sharp.

## What should I check before I submit?

- The first body page shows the number your format guide asks for.
- Numbers sit in the same place on every page, including pages with tables.
- Chapter pages in your contents match the numbers printed in the PDF. If you add or delete pages, update the contents. [Organize PDF](/organize-pdf/) removes pages, but do that before numbering.
- Any sideways page is fixed first; see [fixing a sideways scanned PDF](/guides/fix-sideways-scanned-pdf/).
- The page count and size match what your department asked for.

Rules change between colleges and years, so read the current format guide before you print or upload.
