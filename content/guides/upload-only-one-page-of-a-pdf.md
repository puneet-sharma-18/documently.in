---
title: "Extract One Page From a PDF for an Online Form"
description: "Pull the one page a form slot needs out of a long scanned PDF by typing its page number, then check the size limit. Free, in your browser."
date: 2026-12-12
updated: 2026-12-12
primaryKeyword: "extract one page from pdf"
tool: split-pdf
related: [organize-pdf, compress-pdf, compress-pdf/to-500kb, merge-pdf]
sources:
  - label: "IBPS CRP CSA notification (July 2025): Guidelines for Scanning and Upload of Documents"
    url: "https://ibpsreg.ibps.in/crpcsaxvjl25/uploads/loadpdf.php?file=k7m5p+fQ15erzNvW1Mrd4NPSnJp9sc%2FKYaao1bWrpok%3D&t=1LHArOLA2di0yczXwNDa083LmNWypw%3D%3D"
    checked: 2026-12-12
faqs:
  - q: "PDF ka sirf ek page kaise nikale?"
    a: "Split PDF kholiye, apna PDF chuniye, Pick pages mein us page ka number likhiye (jaise 4), Split dabaiye aur naya ek-page PDF download kar lijiye."
  - q: "Why does my extracted page have a different number than the one printed on it?"
    a: "The tool counts pages by their position in the file, starting from 1. A cover or blank sheet shifts the count, so the page printed as 5 may be position 6. Check the position in a PDF viewer first."
  - q: "Will extracting a page reduce the quality of my scan?"
    a: "No. The page is copied into the new PDF without re-compression, so text and scanned images look the same. The file is smaller only because it holds fewer pages."
  - q: "Can I extract two separate pages into one PDF?"
    a: "Extract each page, then join them in the order you want with Merge PDF. Typing a range such as 2-3 in Split PDF gives you pages 2 and 3 together in one file."
---

To pull one page out of a long PDF, open [Split PDF](/split-pdf/), choose **Pick pages**, type that page's position (for example `4`) and tap **Split**. The new PDF holds only that page, at its original quality, ready to upload.

## When do I need only one page of a PDF?

Most application forms give each document its own upload slot. The IBPS CRP CSA notification (July 2025) is one real example: it asks for the SSC/10th certificate as a PDF in A4 size, not larger than 500 KB, and says documents must be uploaded "at the specified spaces only".

The same slot rule applies to age proof; see [preparing a birth certificate or 10th certificate PDF](/guides/birth-certificate-pdf-upload-for-age-proof/).

That is a problem if your scan, or a DigiLocker or college download, is one big PDF with every certificate or a dozen statement pages. You do not need to rescan. You only need the right page, in its own file.

Pulling out pages also helps in two other situations:

- The file is over the limit because it has pages the form does not ask for.
- You would rather not share unrelated pages, such as the rest of a bank statement, when only one is needed.

## How do I find the right page number?

Open the PDF in your phone's viewer and note the page's position, counting from the first page, not the number printed on the paper.

A cover sheet, a blank page or an unnumbered index shifts the count. If the page printed as 5 sits behind a cover, its position is 6, and typing 5 gives you the wrong page. Look at the thumbnail or page indicator in the viewer, then type that position.

## How do I extract the page step by step?

1. Open [Split PDF](/split-pdf/) in your phone's browser and select the PDF. The file is processed on your device and is not uploaded.
2. Choose **Pick pages**.
3. Type the position of the page you need, such as `4`.
4. Tap **Split** and download the result.
5. Open the new PDF and check it is the right page and the text is readable when you zoom in.

If you tried the wrong number, run it again; your original PDF is never changed.

## What do the page ranges mean if I need more than one page?

Each comma-separated part becomes its own PDF. The table shows how Split PDF reads a few entries on a 10-page file.

| You type | You get |
|---|---|
| `4` | One PDF with page 4 |
| `2-3` | One PDF with pages 2 and 3 together |
| `1, 5` | Two PDFs: page 1, and page 5 |
| `8-end` | One PDF with page 8 to the last page |
| Every page separately | Ten single-page PDFs, downloaded as a ZIP |

Use `end` instead of the last page number so you never miss the final page. If a form wants pages 2 and 3 in one file, write `2-3`, not `2, 3`.

## What if the one page is still over the size limit?

A single scanned page can still be heavy if it came from a phone photo. Check the size on the result, then compare it with the number in your notice. Limits differ by exam and year, so read your own notification; the IBPS example above uses 500 KB.

If the page is over, run it through [Compress PDF](/compress-pdf/) and pick the limit your form shows, such as [500 KB](/compress-pdf/to-500kb/). If the text turns soft, the guide on [reducing PDF size without losing quality](/guides/reduce-pdf-size-without-losing-quality/) explains what to change.

The same notice also asks that uploaded documents are "clear and readable". Extracting does not change a page's sharpness, so if the page was blurry in the big file, it will still be blurry here. Retake it with the steps in the [phone scanning guide](/guides/scan-documents-with-phone-for-government-forms/).

## What if the pages are in the wrong order or sideways?

Splitting copies pages as they are. A page that was upside down stays upside down. To turn only the sideways pages upright, use [Rotate PDF](/rotate-pdf/) (see the guide on [fixing a sideways scanned PDF](/guides/fix-sideways-scanned-pdf/)). To delete blank pages or reorder pages before you extract, use [Organize PDF](/organize-pdf/), which shows a preview of every page (steps in the guide on [deleting pages from a PDF on your phone](/guides/delete-pages-from-pdf-on-phone/)). To rejoin separate pages into one file later, use [Merge PDF](/merge-pdf/).

## Quick checklist before you upload

- The new PDF has only the page the slot asks for.
- You counted the page by position, not by the printed number.
- The file type, page size and size limit match your own notification.
- You checked the preview on the portal after uploading.

Requirements change with each recruitment cycle, so always check the current notice for your form.
