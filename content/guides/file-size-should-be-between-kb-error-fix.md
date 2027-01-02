---
title: "File Size Should Be Between 20KB and 50KB: Fix"
description: "Got the 'file size should be between 20kb and 50kb' error? Too big or too small, here is how to bring your photo or signature inside the range."
date: 2026-12-06
updated: 2026-12-06
primaryKeyword: "file size should be between 20kb and 50kb"
tool: compress-image
related: [resize-image, exam-photo-signature/ibps-po, compress-image/to-50kb, compress-image/to-20kb]
sources:
  - label: "IBPS: Detailed Notification CRP PO/MT-XVI (30 Jun 2026), photograph and signature upload instructions"
    url: "https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf"
  - label: "NTA: NEET (UG) 2026 Information Bulletin, photograph and signature specifications"
    url: "https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf"
faqs:
  - q: "File size should be between 20kb and 50kb, meri file 2 MB hai, kya karun?"
    a: "Compress it to under 50 KB with Compress Image, then check the result is still at least 20 KB. A very small photo can fall below the minimum, so look at the size before you upload."
  - q: "Why does the portal say my file is too small?"
    a: "The range has a floor as well as a ceiling. A plain photo at low resolution can compress below 20 KB, so you need a tool that sets a minimum size too, such as Resize Image or the exam tool."
  - q: "Is 1 KB 1000 or 1024 bytes on the portal?"
    a: "The notifications we read give only the KB range and do not say. Stay a little inside both ends of the range so either way of counting passes."
  - q: "Will compressing make my face unclear?"
    a: "At 20 to 50 KB a passport-style photo of a few hundred pixels stays clear. It blurs when a full 12-megapixel phone photo is forced into 50 KB, so crop to head and shoulders first."
---

This error means your file is outside the allowed range, and it can be either too big or too small. Check the size, then use [Compress Image](/compress-image/) to bring a big file under the limit, or [Resize Image](/resize-image/) to lift a tiny file above the minimum.

## What does "between 20 KB and 50 KB" mean?

It is a two-sided rule. The file must be at least 20 KB and at most 50 KB. A 2 MB phone photo fails the top end, and a 12 KB photo fails the bottom end.

Forms word this differently, and the wording matters. The IBPS CRP PO/MT-XVI notification (30 June 2026) says the photo should be "between 20kb–50 kb" at 200 × 230 pixels, and the signature "between 10kb – 20kb" at 140 × 60 pixels. NTA's NEET (UG) 2026 bulletin gives different ranges: photo 10 kb to 200 kb, signature 10 kb to 100 kb. Always use the numbers in your own form's current notification, not the ones from this page.

## How do I check my file size first?

On Android, open the photo in Files or Gallery and look under Details. On iPhone, open it in Photos, swipe up, or use the Files app and choose Get Info. On a computer, right-click the file and pick Properties. If it shows "1.2 MB", that is about 1,200 KB, so it needs to shrink a lot.

## How do I fix a file that is too big?

1. Crop the photo to head and shoulders, or crop the signature tightly. Less empty background means less data.
2. Open [Compress Image](/compress-image/) and select the file.
3. Pick the upper limit from your form, such as [Under 50 KB](/compress-image/to-50kb/) or [Under 20 KB](/compress-image/to-20kb/).
4. Tap Compress, then check the size on the result card.
5. Download the JPG and upload it.

The tool keeps the highest JPEG quality that fits under the limit and shrinks the dimensions only if quality alone cannot get there. In our tests, two phone photos totalling 10.4 MB came out at 48 KB and 47 KB. The file is processed in your browser and is not uploaded. If the big file is a scan, see the [scanner DPI settings for a photo under 50 KB](/guides/scanner-dpi-settings-to-get-photo-under-50kb/).

## How do I fix a file that is too small?

Compression only guarantees the upper limit, so a simple picture can end up below the minimum. If your portal says the file is under 20 KB, use the tool that also sets a floor:

- [Resize Image](/resize-image/) lets you set a minimum and maximum KB together with pixels and DPI.
- For listed exams, the [exam photo and signature tool](/exam-photo-signature/) pads a small file up to the official minimum without changing the picture. The [IBPS PO preset](/exam-photo-signature/ibps-po/) is one example.

## Is 1 KB 1000 or 1024 bytes?

Computers often count 1 KB as 1,024 bytes, and some portals count 1,000. The two notifications we read do not say which one they use. So don't aim for exactly 50 KB or exactly 20 KB.

Aim for the middle of the range. For 20 to 50 KB, a file around 30 to 40 KB passes whichever way the portal counts. The Compress Image presets also save under 50,000 bytes, which is below the limit in both systems.

## Why was my file rejected even at the right size?

Size is only one rule. The same notifications also ask for pixel size, format and a clear image. IBPS asks for a signature that is not in capital letters and says the uploaded image must be of appropriate size and clearly visible. Check:

- **Format.** JPG or JPEG, not PNG or HEIC. If you shoot on an iPhone, see [how to convert a HEIC photo to JPG](/guides/convert-iphone-heic-photo-to-jpg-for-online-form/).
- **Pixels.** If the form lists them, match them. See [why online form photos get rejected](/guides/why-online-form-photo-gets-rejected/) for the other common causes.
- **Readability.** Zoom in on the result before uploading. A signature squeezed too hard can turn to mush.

A short checklist before you click upload: right format, inside the KB range with some margin, the pixel size on the form, and a sharp preview.
