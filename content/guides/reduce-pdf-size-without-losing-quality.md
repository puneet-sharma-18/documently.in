---
title: "Reduce PDF Size Without Losing Quality (Scans)"
description: "A scanned PDF is heavy because each page is a photo. Lower the image resolution, not the text, to cut size and keep it readable for portal uploads."
date: 2026-12-03
updated: 2026-12-03
primaryKeyword: "reduce pdf size without losing quality"
tool: compress-pdf
related: [split-pdf, pdf-to-jpg, compress-pdf/to-200kb, compress-pdf/to-500kb]
sources:
  - label: "NTA: Information Bulletin, JEE (Main) 2027 (PDF upload sizes, section on scanned images)"
    url: "https://cdnbbsr.s3waas.gov.in/s3f8e59f4b2fe7c5705bf878bbd494ccdf/uploads/2026/10/202610241890224107.pdf"
faqs:
  - q: "PDF ka size kam karne par quality kharab hoti hai kya?"
    a: "Typed text and lines stay sharp, because only scanned images are resampled. A scan gets slightly softer as the resolution drops, so zoom in and check before you upload."
  - q: "Why is my PDF still big after compressing?"
    a: "A PDF that is mostly typed text is already small, so there is little to remove. A big file is almost always scanned pages or photos, and those shrink much more."
  - q: "Should I compress a scan or rescan it?"
    a: "Compress first. If the file is still too big, rescan at a lower resolution or in black and white, or upload only the pages the form asks for."
  - q: "Can I choose how small the PDF gets?"
    a: "Yes. In Target size mode you pick a limit such as 200 KB, and the tool lowers image resolution only as far as needed to fit it."
---

A scanned PDF is large because every page is a photo, and you can shrink it a lot by lowering the photo resolution while typed text stays sharp. Open [Compress PDF](/compress-pdf/), choose the size limit printed on your form, and check the result before uploading.

## Why is my PDF so big?

A PDF made from typed text or a saved web page is usually small. A PDF made by scanning or photographing paper stores each page as a picture, and pictures carry far more data than letters.

That is why a two-page marksheet scan from a phone can be several MB while a 40-page typed report is tiny. When people say a PDF "won't compress", it is usually a typed-text PDF with nothing heavy left to remove.

## What does compression actually change?

For scanned pages, it lowers the image resolution (DPI, dots per inch). A page scanned at 300 DPI holds 9 times as many pixels as the same page at 100 DPI, since 3 × 3 = 9. Going from 300 to 100 DPI cuts the pixel count by about 89%.

[Compress PDF](/compress-pdf/) starts at 150 DPI and steps down to 40 DPI only if the target size demands it. Typed text and vector lines are not resampled, so they stay crisp. In our tests on a 6-page scanned PDF of 5.16 MB:

| Target | Result | Time |
|---|---|---|
| 50 KB | 44 KB | 1.4 s |
| 100 KB | 69 KB | 2.1 s |
| 200 KB | 154 KB | 2.6 s |
| 500 KB | 284 KB | 7.0 s |
| 1 MB | 877 KB | 3.7 s |

These are results for that one file. Your PDF may land differently, so read the size on the result card.

## How do I reduce PDF size on my phone?

1. Open [Compress PDF](/compress-pdf/) in your browser and select the PDF.
2. Pick **Target size** and tap the limit from your form, such as 200 KB. If you are unsure, choose **Quality level** and start with Balanced.
3. If the pages are black-and-white documents, turn on **Black & white**. Grayscale pages are much lighter than colour. Check first [when black and white is allowed](/guides/black-and-white-pdf-of-scanned-documents/).
4. Tap **Compress** and wait. The first time, the compression engine (about 11 MB) downloads once.
5. Check the new size, then download.
6. Open the compressed file and zoom in on stamps, signatures and small print before you upload it.

The file is processed inside your browser and is not uploaded anywhere.

## How do I keep the text readable?

Pick the **largest** target your form allows, not the smallest. A tight target forces a lower resolution, and small print is the first thing to blur.

Useful habits:

- Choose the closest preset above your need, such as [200 KB](/compress-pdf/to-200kb/) or [500 KB](/compress-pdf/to-500kb/), instead of squeezing to 50 KB "to be safe".
- Aim a little under the limit. Some portals count 1 KB as 1000 bytes and others as 1024, so a file sitting exactly on the line can be refused.
- If the tool cannot reach the target at 40 DPI, it gives you the smallest size possible rather than an unreadable page. In that case, do the next step.

## What if it is still too big?

Shrink the problem instead of the pixels:

1. **Send fewer pages.** Use [Split PDF](/split-pdf/) to keep only the pages the portal asks for. Here is how to [extract just one page](/guides/upload-only-one-page-of-a-pdf/).
2. **Rescan at lower resolution.** A very high-resolution scan makes a heavy file. If you scan with a phone app, choose a black-and-white or "document" mode.
3. **Convert pages to images and check them.** [PDF to JPG](/pdf-to-jpg/) lets you look at each page one by one. If a form wants a JPG instead of a PDF, see how to [convert a PDF to JPG for upload](/guides/convert-pdf-to-jpg-when-portal-wants-image/).

## What size limits do real portals use?

Limits vary by exam and year, so always read the current notification. As one example, the NTA Information Bulletin for JEE (Main) 2027 asks for the scanned Class 10 or equivalent certificate or marksheet as a PDF between 50 kB and 300 kB, and says it should be clearly legible. The same range applies to its disability certificate and passport PDFs.

Note both halves of that rule: the file must be small enough, and the text must still be legible. A 50 KB PDF that cannot be read can be rejected as readily as a 5 MB one, which is why a measured target and a zoomed check beat shrinking as far as possible.

Scholarship applicants can read how to [fit documents into a scholarship portal's limit](/guides/scholarship-form-documents-pdf-size-limit/). For a limit like that, a 200 KB or 300 KB target usually leaves room for a readable page. Compress, zoom in, and only go smaller if the portal demands it.

If a compressed PDF already looks soft, read [what to do when a PDF is blurry after compressing](/guides/pdf-shows-blurry-after-compression/).
