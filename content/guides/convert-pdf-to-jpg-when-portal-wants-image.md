---
title: "Convert PDF to JPG for Upload When a Form Wants JPG"
description: "Turn a PDF page into a JPG that a form accepts: convert at 150 DPI, crop to the part you need, then compress to the KB range. Free, in your browser."
date: 2026-12-17
updated: 2026-12-17
primaryKeyword: "convert pdf to jpg for upload"
tool: pdf-to-jpg
related: [crop-image, compress-image, jpg-to-pdf, compress-image/to-100kb]
sources:
  - label: "CEE Kerala, Admission to LL.M Course 2025: Guidelines for Upload Images & Certificates"
    url: "https://cee.kerala.gov.in/llmonline2025/pdf/uploadimages_guidelines.pdf"
    checked: 2026-12-17
faqs:
  - q: "PDF ko JPG mein kaise convert karein phone par?"
    a: "PDF to JPG kholiye, PDF chuniye, 150 DPI rakhiye aur Convert dabaiye. Har page ek alag JPG ban jaata hai. Sirf jo page chahiye wahi download kijiye, phir zaroorat ho to Compress Image se KB kam kijiye."
  - q: "Will my JPG be too big after converting a PDF page?"
    a: "It can be. An A4 page at 150 DPI is about 1240 × 1754 pixels, which is often several hundred KB. Run the JPG through Compress Image and set the KB range your form lists."
  - q: "Can I upload the PDF directly if the form says JPG?"
    a: "No. A portal that asks for JPG checks the file type, so a PDF is usually rejected even if the page looks right. Convert the page to JPG first, then check the size limit."
  - q: "Does converting a PDF to JPG upload my document anywhere?"
    a: "No. The PDF is drawn and saved as JPG inside your browser, so an Aadhaar, marksheet or signature page stays on your phone."
---

To convert a PDF to JPG for upload, open [PDF to JPG](/pdf-to-jpg/), select the PDF, choose 150 DPI and tap **Convert**. Download only the page the form asks for, then compress that JPG to the KB range printed on the form.

## Why does a form want JPG when my file is a PDF?

Many portals check the file type, not just the picture. A photo or signature field often accepts only a JPG, while a certificate field often accepts only a PDF. The two rules can sit on the same page.

The CEE Kerala guidelines for LL.M admission 2025 show this. They say the photograph and signature must be scanned image files "in jpg format", and that certificates must be "in PDF format". The same notice sets 15 KB to 100 KB for the photograph, 4 KB to 100 KB for the signature and 10 KB to 500 KB for certificates.

That is one portal in one year. Formats and limits differ by exam, so read the current notification for your own form before you convert anything.

## When does a PDF page become a JPG upload?

The usual case is a file that was saved as a PDF but has to go into an image field. Typical examples:

- A scanner app saved your signature or photo as a one-page PDF.
- A certificate or ID came as a PDF, and the form wants an image of it.
- A bank or college sent a photo-and-signature sheet as a PDF.

If the form wants the opposite, a PDF made from photos, use [JPG to PDF](/jpg-to-pdf/) instead.

## How do I convert one PDF page to JPG on my phone?

1. Open [PDF to JPG](/pdf-to-jpg/) in your phone browser and select the PDF. It is converted inside your browser and is not uploaded.
2. Choose **150 DPI**. It is clear enough for upload, and the file stays much smaller than at 300 DPI.
3. Tap **Convert**. Every page becomes its own JPG.
4. Download only the page you need, not the whole ZIP.
5. Open the JPG and zoom in to check that the text or signature is sharp.

If the PDF asks for a password first, unlock it before converting. The guide on [removing the password from an e-Aadhaar PDF](/guides/remove-password-from-e-aadhaar-pdf/) shows how.

## Which DPI should I pick for a form?

DPI decides how many pixels each page gets. An A4 page is 8.27 × 11.69 inches, so at 150 DPI it is about 1240 × 1754 pixels, and at 300 DPI about 2480 × 3508 pixels. In our tests, a 6-page PDF became six JPGs of 1240 × 1753 px at 150 DPI in 0.8 seconds.

| DPI | Approx. pixels for an A4 page | Use it for |
|---|---|---|
| 100 | 827 × 1169 | Quick sharing, very small limits |
| 150 | 1240 × 1754 | Most form uploads |
| 300 | 2480 × 3508 | Printing, or fine print you must zoom into |

A 300 DPI page has four times the pixels of a 150 DPI page, because both width and height double. A form with a KB limit usually does not need it. If your form lists a specific DPI, the guide on [DPI for exam photos](/guides/what-is-dpi-for-exam-photo/) explains how DPI, pixels and KB differ.

## How do I crop out only the signature or photo?

A full A4 page converted to JPG contains a lot of blank paper. If the field expects only a photo or a signature, crop first.

1. Open [Crop Image](/crop-image/) and select the converted JPG.
2. For a signature, choose the **Signature 3:1** shape. For a photo, choose **Passport 3.5:4.5**. Or choose **Free** for anything else.
3. Drag the box tightly around what you need. Do not cut any stroke of the signature.
4. Tap **Crop** and download the result.

Cropping first also helps the file size, because a smaller area has fewer pixels to store. Signature rules are covered in the [signature upload guide](/guides/signature-for-online-form-black-ink-white-paper/).

## How do I get the JPG inside the KB range?

A converted page is often bigger than the limit. Use [Compress Image](/compress-image/) and set the target the form allows, for example [100 KB](/compress-image/to-100kb/).

Check both ends of the range. A form that asks for 15 KB to 100 KB can reject a file that is too small as well as one that is too big. If you get a "file size should be between" error, the [KB error guide](/guides/file-size-should-be-between-kb-error-fix/) explains why and how to fix it.

In our tests, Compress Image took two photos totalling 10.4 MB down to 48 KB and 47 KB for a 50 KB target. Your result depends on the picture, so always check the final size before uploading.

## Quick checklist before you upload

- The file is a JPG, not a PDF renamed to JPG.
- You downloaded only the page the form needs.
- The text or signature is sharp when you zoom in.
- The size is inside the KB range on your own form.
- You compared everything with the current notification, because rules change each year.
