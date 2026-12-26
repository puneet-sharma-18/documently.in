---
title: "Photo Stretched After Resize for a Form? Fix It"
description: "A form photo looks stretched when width and height are resized separately. Crop to the right shape first, then resize. Free, on your phone."
date: 2026-12-26
updated: 2026-12-26
primaryKeyword: "photo stretched after resize for form"
tool: exam-photo-signature
related: [crop-image, resize-image, exam-photo-signature/ibps-po, compress-image]
sources:
  - label: "IBPS: Detailed Notification CRP PO/MT-XVI (30 Jun 2026), Annexure III photograph specification"
    url: "https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf"
    checked: 2026-12-26
faqs:
  - q: "Photo resize karne par lamba ya chauda kyun dikhta hai?"
    a: "Because width and height were forced to the form's numbers separately. A phone photo is wider than a passport photo, so squeezing it to the form size without cropping first stretches the face."
  - q: "Can I just type 200 and 230 into a resize tool?"
    a: "Not safely. If the original is not already the same shape as 200 × 230, the picture will be distorted. Crop to the right shape first, then resize."
  - q: "Does a stretched photo get rejected?"
    a: "The upload check tests size and format, but IBPS says the photo must be of appropriate size and clearly visible. A distorted face is a risk, so fix it before you upload."
  - q: "Should I keep the aspect ratio locked while resizing?"
    a: "Yes, for any photo of a face. Locking the ratio scales width and height together, so the face keeps its natural shape."
---

A form photo looks stretched when its width and height were resized by different amounts. To fix it, crop the photo to the shape the form wants first, then resize it. The [Exam Photo & Signature tool](/exam-photo-signature/) keeps the crop box locked to that shape, so the face cannot be pulled out of proportion.

## Why does my photo look stretched or squeezed after resizing?

A stretched photo happens when the original and the target have different shapes. A phone photo is usually 4:3, which is wider than a passport photo.

Take a 4000 × 3000 pixel phone photo and force it to the IBPS PO size of 200 × 230 pixels without cropping:

- The width shrinks by 200 ÷ 4000 = 0.05.
- The height shrinks by 230 ÷ 3000 = about 0.077.
- Height shrinks less than width, so every face ends up about 0.077 ÷ 0.05 = 1.5 times taller than it should be.

That is a face stretched about 50% taller. No compression setting fixes it, because the shape is already wrong.

## How do I resize a form photo without stretching it?

Crop first, then resize. Cropping removes the extra sides and head-room, and resizing then shrinks the cropped picture evenly.

1. Take or pick a fresh photo of your face. Use the original camera file, not a copy forwarded on WhatsApp.
2. Open [Exam Photo & Signature](/exam-photo-signature/) and choose the upload type, such as Passport photo. For IBPS PO, open the [IBPS PO preset](/exam-photo-signature/ibps-po/).
3. Select your photo.
4. Drag the crop box over your face and shoulders. The box stays locked to the required shape, so you can move and resize it but not distort it.
5. Check the KB range shown, and edit it if your form's limits are different.
6. Tap Create and download the JPG.

The crop step is the one that protects the face. The tool does the evening-out resize for you afterwards.

## What exact shape does the form ask for?

Read your own notification, because shape and size change by exam and year. The IBPS CRP PO/MT-XVI notification (30 Jun 2026) lists these photograph rules in Annexure III:

| Item | IBPS PO 2026 figure |
|---|---|
| Photograph size | 4.5 cm × 3.5 cm |
| Dimensions | 200 × 230 pixels (preferred) |
| File size | 20 KB to 50 KB |
| Colour | Colour picture, light-coloured, preferably white, background |

IBPS gives two shapes here. 3.5 ÷ 4.5 is about 0.78, while 200 ÷ 230 is about 0.87. The pixel size is the one marked "preferred" for the upload, so match it, and check the current notice for the final word.

Other notices set only a KB range and no pixel size. In that case, the safest shape is the printed passport shape, 3.5 × 4.5 cm. The [Crop Image](/crop-image/) tool has a Passport 3.5:4.5 box for this.

## What if I only have a stretched file already?

Do not resize the stretched file again. A distorted picture stays distorted at every size.

Go back to the original photo and redo the crop. If the original is gone, take a fresh photo with the camera at eye level and your face centred, then crop it.

If the file is still too large after cropping, [compress the photo to the KB range](/compress-image/). Compress after cropping, not before, because the compressor should work on only the pixels you will keep. For more reasons a portal says no, see [why an online form photo gets rejected](/guides/why-online-form-photo-gets-rejected/).

## How do I check the photo before I upload it?

1. Look at the preview next to a normal photo of yourself. Eyes should look round, not tall ovals.
2. Zoom in on the file and confirm the face fills most of the frame, with both ears visible if the form asks for it.
3. Confirm the size on your phone: the file should show the KB range the form lists.

Everything runs in your browser, and your photo is never uploaded.
