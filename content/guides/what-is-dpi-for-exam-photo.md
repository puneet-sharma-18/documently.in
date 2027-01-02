---
title: "200 DPI Photo for Exam Form: What It Means"
description: "A form asks for a 200 DPI photo? DPI is a number saved in the file, while pixels and KB are what you must match. Here is how to set all three."
date: 2026-12-07
updated: 2026-12-07
primaryKeyword: "200 dpi photo for exam form"
tool: resize-image
related: [exam-photo-signature/ibps-po, compress-image]
sources:
  - label: "IBPS: Detailed Notification CRP PO/MT-XVI (30 Jun 2026), photograph, signature, left thumb and declaration upload specifications, and 'Scanning the documents'"
    url: "https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf"
faqs:
  - q: "200 DPI ka matlab kya hota hai photo me?"
    a: "DPI means dots per inch, the number of pixels per inch when the picture is printed. In a form upload, match the pixel size and KB range first, and set 200 DPI in the file if the form names it."
  - q: "Does changing DPI change the file size?"
    a: "Not by itself. Changing only the DPI value in a JPG adds or removes no pixels, so the size in KB stays almost the same. Pixels and compression decide the KB."
  - q: "My photo is 72 DPI. Will the form reject it?"
    a: "Only if the form states a DPI rule and checks it. Many forms list only pixels and KB. If yours names 200 DPI, set it with Resize Image and check the pixel size too."
  - q: "How do I check the DPI of a photo?"
    a: "On Windows, right-click the file, choose Properties, then Details, and look for Horizontal resolution. On a phone, most gallery apps do not show it, so set it when you resize."
---

DPI is a number saved inside the image file that says how many pixels fit in one inch when it is printed. For an upload form, match the pixel size and the KB range first, then set the DPI if the form names one. [Resize Image](/resize-image/) sets all three in one step.

## What is DPI, in plain words?

DPI means dots per inch. A photo is a grid of pixels, and DPI tells a printer how tightly to pack them. The same 276 × 354 pixel photo prints large at 72 DPI and small at 300 DPI.

The pixels do not change. Only the printed size does. That is why two files can look identical on screen and still show different DPI.

## How do DPI, pixels, cm and KB fit together?

They are four separate numbers, and a form can ask for any of them:

| Number | What it is | Who checks it |
|---|---|---|
| Pixels | Width × height of the picture | The upload portal |
| cm | Printed size | Only meaningful with DPI |
| DPI | Pixels per inch, saved in the file | Some portals, if the form names it |
| KB | File size | The upload portal |

The link between pixels and cm is simple arithmetic: pixels = cm ÷ 2.54 × DPI, because 1 inch is 2.54 cm. A 3.5 × 4.5 cm photo is 276 × 354 pixels at 200 DPI and 413 × 531 pixels at 300 DPI.

Changing the DPI value alone does not add pixels or change the KB. A small, blurry photo stays small and blurry whatever DPI you set.

## When does a form's DPI rule really matter?

Read your own form's notification. The IBPS CRP PO/MT-XVI notification (30 June 2026) is a good example because it mixes both styles:

- **Photograph:** 200 × 230 pixels (preferred), 20 to 50 KB. No DPI is stated.
- **Signature:** 140 × 60 pixels (preferred), 10 to 20 KB. No DPI is stated.
- **Left thumb impression:** 240 × 240 pixels "in 200 DPI (Preferred for required quality)", that is 3 cm × 3 cm, 20 to 50 KB.
- **Handwritten declaration:** 800 × 400 pixels "in 200 DPI (Preferred for required quality)", that is 10 cm × 5 cm, 50 to 100 KB.

You can check the notification's own maths. 240 pixels ÷ 200 DPI = 1.2 inch, which is about 3 cm. 800 ÷ 200 = 4 inch, about 10 cm, and 400 ÷ 200 = 2 inch, about 5 cm. So 200 DPI is how those cm sizes were worked out.

The same notification's scanning section says to set the scanner resolution to a minimum of 200 dpi. That is advice for scanning a paper document, not a rule about the DPI tag in your final JPG. If a scanned photo is over the 50 KB limit, see [scanner DPI settings for a photo under 50 KB](/guides/scanner-dpi-settings-to-get-photo-under-50kb/).

One more thing to notice: the photograph is listed as 4.5 cm × 3.5 cm, but the pixel size is 200 × 230. At 200 DPI, 200 × 230 pixels prints at about 2.5 × 2.9 cm. When cm and pixels disagree, match the pixels, since that is the figure the form lists as the preferred size.

Forms differ and change every year, so use the numbers in your current notification, not the ones on this page.

## How do I set 200 DPI and the right size?

1. Open [Resize Image](/resize-image/) and select your photo.
2. Enter the width and height in pixels, or in cm if the form gives cm.
3. Tap the 200 DPI chip.
4. Enter the minimum and maximum KB from your form.
5. Tap Resize, check the pixel size and KB on the result card, and download the JPG.

The DPI is written into the JPG header. In our tests, a 5.6 MB phone photo run through the IBPS PO preset came out at 200 × 230 pixels, 20.3 KB, at 200 DPI, inside the official range. The photo is processed in your browser and is not uploaded.

If you are applying to IBPS PO, the [IBPS PO preset](/exam-photo-signature/ibps-po/) already holds the photo, signature, thumb and declaration sizes from the notification. To sign and photograph the signature itself, follow the [signature upload guide](/guides/signature-for-online-form-black-ink-white-paper/).

## What if the file is too big or too small after resizing?

DPI does not control KB, so a size problem is a compression problem. Too big: use [Compress Image](/compress-image/) with the upper limit from your form. Too small: Resize Image pads a file up to the minimum KB without changing the picture. The full fix is in [file size should be between 20 KB and 50 KB](/guides/file-size-should-be-between-kb-error-fix/).

## Quick checklist before you upload

- Pixel size matches the form.
- File size is inside the KB range, with a little margin.
- DPI is set to the figure on the form, if it names one.
- Format is JPG or JPEG.
- You zoomed in and the face or signature is sharp.
