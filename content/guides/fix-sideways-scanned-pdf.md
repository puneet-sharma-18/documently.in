---
title: "Fix a Sideways Scanned PDF Before You Upload It"
description: "Turn only the sideways pages of a scanned PDF upright by typing their page numbers, with no quality loss. Free in your browser, then check the preview."
date: 2026-12-14
updated: 2026-12-14
primaryKeyword: "scanned pdf pages sideways fix"
tool: rotate-pdf
related: [organize-pdf, split-pdf, compress-pdf, merge-pdf]
sources:
  - label: "IBPS CRP CSA notification (July 2025): Guidelines for Scanning and Upload of Documents"
    url: "https://ibpsreg.ibps.in/crpcsaxvjl25/uploads/loadpdf.php?file=k7m5p+fQ15erzNvW1Mrd4NPSnJp9sc%2FKYaao1bWrpok%3D&t=1LHArOLA2di0yczXwNDa083LmNWypw%3D%3D"
    checked: 2026-12-14
faqs:
  - q: "Scanned PDF ke kuch pages sideways hain, sirf wahi kaise seedha karein?"
    a: "Rotate PDF kholiye, apna PDF chuniye, direction chuniye, Specific pages mein sirf wrong pages likhiye (jaise 2, 4-6) aur Rotate dabaiye. Baaki pages waise hi rehte hain."
  - q: "Will rotating a scanned PDF make it blurry or bigger?"
    a: "No. Rotation changes only the page's orientation setting, so the scanned pixels are untouched and the file size stays almost the same. Nothing is re-compressed."
  - q: "Can Rotate PDF straighten a slightly tilted scan?"
    a: "No. It turns pages in 90 degree steps only (90 right, 180 or 90 left). A scan that is a few degrees crooked needs a rescan, ideally with the page flat and the camera directly above it."
  - q: "Why does my PDF look upright on my phone but sideways on the portal?"
    a: "Viewers can differ in how they treat a page's rotation setting. Rotate the page in the PDF itself so the new direction is saved inside the file, then check the portal's preview after uploading."
---

To fix a sideways scanned PDF, open [Rotate PDF](/rotate-pdf/), select the file, choose 90° right, 180° or 90° left, choose **Only some pages**, type just the wrong page numbers (for example `2, 4-6`) and tap **Rotate**. The new PDF keeps the exact scan quality, with the pages upright.

## Why do scanned pages come out sideways?

Scanner apps and phone cameras often save a page in the direction the phone was held, not the direction you read it. A certificate photographed in landscape, or a page fed into a document scanner the long way, ends up turned a quarter or half turn.

It usually shows up in mixed files. A marksheet scanned upright, followed by a landscape-format certificate, gives a PDF where most pages are fine and a few are not. That is why fixing only the wrong pages matters more than turning the whole file.

## Does a sideways page matter for the form?

It can. A form portal wants a document someone can read. The IBPS CRP CSA notification (July 2025) asks for a PDF in A4 page size, not exceeding 500 KB, and says uploaded documents must be "clear and readable". The same notice says that if a document is unclear, the application may be rejected, and it tells candidates to check the preview after uploading.

The notice does not say anything about page direction, so do not assume a sideways page is allowed or banned. The safe choice is the one that obviously meets "readable": every page upright, so a reviewer does not have to tilt their head or rotate your file. Limits and wording differ by exam and year, so read the notification for your own form.

## How do I rotate only the sideways pages?

1. Open the PDF in your phone's viewer and note the position of each wrong page, counting from the first page in the file (not the number printed on the paper).
2. Open [Rotate PDF](/rotate-pdf/) and select the file. It is processed in your browser and is not uploaded.
3. Choose the direction that makes the page upright. If the top of the page points to the right, choose **90° left**. If it points to the left, choose **90° right**. If it is upside down, choose **180°**.
4. Under **Pages**, choose **Only some pages**, then type the wrong pages in **Which pages**, such as `2, 4-6`.
5. Tap **Rotate** and download the new PDF.
6. Open the result and scroll through every page to confirm each one is upright.

## Which direction should I choose?

The tool offers a clockwise turn (90° right ↻) and an anticlockwise turn (90° left ↺). Look at where the top of the text points on the sideways page, then pick the turn that brings it back to the top.

| Where the top of the page points now | Choose |
|---|---|
| To the right | 90° left |
| To the left | 90° right |
| Down (upside down) | 180° |

If you pick the wrong way, nothing is lost. Run the original file again with the other direction.

## What if pages need different directions?

Each pass uses one direction. Suppose pages 2 and 5 need 90° right and page 7 needs 180°. Rotate pages `2, 5` by 90° right first, then open the new file and rotate page `7` by 180°.

Page ranges work as they do in [Split PDF](/split-pdf/): `4-6` means pages 4, 5 and 6, and `2, 4-6` means page 2 plus pages 4 to 6. Page positions do not change when you rotate, so the numbers stay the same between passes.

## Will rotating change the quality or file size?

No. Every PDF page stores a rotation setting, and Rotate PDF changes only that setting. The scanned pixels are not re-drawn and not re-compressed, so text stays as sharp as the scan and the file size stays almost the same.

That also means rotation cannot rescue a bad scan. If a page is blurry or has a shadow across the text, it will stay blurry after rotating. Retake it using the steps in the [phone scanning guide](/guides/scan-documents-with-phone-for-government-forms/).

Rotation also works in 90° steps only. It cannot straighten a page that is a few degrees crooked. For that, rescan with the page flat and the camera directly above it.

## What if I want to rotate, delete and reorder in one go?

If you also need to remove a blank page or move a page earlier, use [Organize PDF](/organize-pdf/). It shows a preview of every page, with buttons to move, rotate and remove each one, which is easier when the problems are scattered through the file. The guide on [deleting pages from a PDF on your phone](/guides/delete-pages-from-pdf-on-phone/) covers the remove step.

If the finished file is over the portal's limit, run it through [Compress PDF](/compress-pdf/) and choose the limit printed on your form, such as [500 KB](/compress-pdf/to-500kb/). Rotate first, then compress, and check the size and page order at the end. For a long college report, [add page numbers](/guides/add-page-numbers-to-project-report-pdf/) after the pages are upright.

## Quick checklist before you upload

- Every page is upright when you scroll through the new PDF.
- You rotated the original file, not an already-compressed copy.
- The page size, format and size limit match your own notification.
- You checked the portal's preview after the upload.

Requirements change with each recruitment cycle, so always check the current notice for your form.
