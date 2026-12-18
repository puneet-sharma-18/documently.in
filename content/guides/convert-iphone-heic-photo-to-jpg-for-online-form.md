---
title: "iPhone Photo HEIC to JPG for Online Forms"
description: "Exam and job portals want JPG, but iPhones save HEIC by default. Convert the photo in your browser, then fix its KB size, or switch the camera to JPEG."
date: 2026-12-01
updated: 2026-12-01
primaryKeyword: "iphone photo heic to jpg for online form"
tool: convert-image
related: [compress-image, resize-image, exam-photo-signature]
sources:
  - label: "Apple Support: Using HEIF or HEVC media on Apple devices"
    url: "https://support.apple.com/en-us/116944"
  - label: "IBPS CRP PO/MT-XVI notification (30 June 2026), Annexure III: Guidelines for Scanning and Upload of Documents"
    url: "https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf"
faqs:
  - q: "iPhone photo upload nahi ho rahi, form bol raha hai invalid format. Kya karu?"
    a: "Photo shayad HEIC format me hai. Use Convert Image me JPG me badlo, phir KB size check karo. Agar size bhi limit se zyada hai to Compress Image se kam kar lo."
  - q: "Is HEIC the same as a HEIF photo?"
    a: "They are closely related. HEIF is the image format family Apple names in its support page, and iPhone photo files in that format usually end in .heic. A portal that asks for JPG will not accept either."
  - q: "Will converting HEIC to JPG make my photo meet the KB limit?"
    a: "Not by itself. Converting changes the format, not the pixel size, so a big photo stays big. After converting, run Compress Image or Resize Image to reach the size your form lists."
  - q: "Does changing the file name to .jpg work?"
    a: "No. The extension is only a label; the file inside is still HEIC, and a portal that checks the real format can still reject it. Convert the photo instead of renaming it."
---

Most iPhones save photos as HEIF (usually a `.heic` file) by default, while many Indian exam and job portals ask only for JPG. Open [Convert Image](/convert-image/), select the photo, keep JPG as the output and tap Convert, then fix the KB size if the form also has a limit.

If your file ends in `.webp` instead, see the [WebP to JPG guide](/guides/webp-to-jpg-why-forms-reject-webp/).

## Why does my iPhone photo get rejected?

Apple's iPhone camera has two capture settings. The High Efficiency setting uses the HEIF format for photos, which Apple says offers better compression than JPEG. The Most Compatible setting uses JPEG instead.

A portal that checks the file type sees a HEIC file and refuses it. Exam bodies write the rule in plain words. The IBPS PO 2026 notice, for example, lists the file type as "jpg / jpeg" and says the image file should be in JPG or JPEG format. Which formats are accepted can differ between exams and years, so check the notice for your form.

Photos you see in your gallery can look completely normal. The problem is only in the file format.

## How do I convert the HEIC photo to JPG on my phone?

1. Open [Convert Image](/convert-image/) in Safari or Chrome.
2. Tap the upload box and pick your photo from the Photos app or Files. You can pick up to 30 at once.
3. Keep **JPG** selected as the format.
4. Tap **Convert**. The first HEIC photo can take a few extra seconds, because browsers other than Safari load a small decoder the first time.
5. Tap download. For several photos, download the single ZIP.

The photo is converted inside your browser and is not uploaded anywhere, which matters for Aadhaar, marksheet or passport-style photos.

On a PC or Android phone the steps are the same. Converting turns transparent areas white and drops embedded details such as camera model and location from the new file.

## Is the converted file small enough for the form?

Usually not yet. Converting changes the format; it does not shrink the photo. A fresh iPhone photo is many megabytes, while forms commonly want it in the tens of KB.

Check your form's limits, then pick the next step:

| Your form asks for | Do this next |
|---|---|
| Only a maximum KB (for example, under 50 KB) | [Compress Image](/compress-image/) |
| An exact size in pixels | [Resize Image](/resize-image/) |
| Photo plus signature, with both pixel size and KB range | [Exam Photo & Signature](/exam-photo-signature/) |

Do the conversion first. Compress Image does not accept iPhone HEIC files yet, so a HEIC photo has to become JPG before you compress it.

Also check the minimum. A portal that lists a range such as 20–50 KB will reject a file that is too small as well.

## How do I stop the iPhone saving HEIC in future?

Change the camera setting once, and new photos will be JPEG:

1. Open **Settings** and tap **Camera**.
2. Tap **Formats**.
3. Choose **Most Compatible**.

Apple's page states that after this, all new photos and videos use JPEG or H.264. The setting appears only on iPhone and iPad models that can capture HEIF or HEVC. Photos you already took stay HEIC, so convert those as above.

The trade-off is storage: Apple describes High Efficiency as the space-saving choice, so Most Compatible photos take more room on the phone. Switch back after your form deadline if you prefer.

## What if the photo still fails after converting?

Work through the usual suspects:

- **Wrong pixel size.** The format is right, but the size is not. Use [Resize Image](/resize-image/) with the exact pixels in your notice.
- **Too big or too small in KB.** Re-check the minimum and maximum, then use [Compress Image](/compress-image/).
- **Sideways picture.** The converter turns phone photos upright using the orientation stored in the file, so this should not happen after converting. If a portal still shows it sideways, take the photo again held upright.
- **Photo content rules.** Background, face area and signature rules are checked separately. Our guide on [why an online form photo gets rejected](/guides/why-online-form-photo-gets-rejected/) covers those.

Do not rely on renaming `photo.heic` to `photo.jpg`. The content stays HEIC, and a portal that inspects the file can still refuse it.

## Quick checklist before you upload

- File is a real JPG, converted and not renamed.
- Size is inside the KB range in your notice.
- Pixel size matches the notice, if one is given.
- You have the current notification open, because limits change between exams and years.
