---
title: "Watermark Aadhaar Copy for KYC: Add a Purpose Mark"
description: "Stamp 'For KYC only' and the receiver's name across your Aadhaar PDF in your browser, and know what UIDAI's rules do and don't require."
date: 2026-12-10
updated: 2026-12-10
primaryKeyword: "watermark aadhaar copy for kyc"
tool: watermark-pdf
related: [protect-pdf, unlock-pdf, compress-pdf]
sources:
  - label: "UIDAI: Aadhaar Online Services (Masked Aadhaar, e-Aadhaar)"
    url: "https://uidai.gov.in/en/aadhaar-online-services"
    checked: 2026-12-10
  - label: "UIDAI: Aadhaar (Authentication and Offline Verification) Regulations, 2021 (updated 15 Dec 2025), regulation 14(1)(mb)"
    url: "https://uidai.gov.in/images/The_Aadhaar_Authentication_and_Offline_Verifications_Regulations_2021-_Clean_copy-30122025.pdf"
    checked: 2026-12-10
faqs:
  - q: "Aadhaar copy par 'For KYC only' kaise likhe?"
    a: "Apni Aadhaar PDF Watermark PDF mein kholiye, 'For KYC with (bank ka naam) only' likhiye, Repeat all over chuniye aur Add watermark dabaiye. Marked PDF download kar lijiye."
  - q: "Is a purpose watermark on Aadhaar required by UIDAI?"
    a: "No. The UIDAI documents we read do not require a watermark. It is a precaution you add yourself, so a copy that leaks is harder to reuse for another purpose."
  - q: "Can a watermark be removed from the PDF?"
    a: "A person with PDF editing software may be able to remove it. Treat the watermark as a deterrent and a record of purpose, not a lock, and add a password if the copy goes by email."
  - q: "Should I watermark the original e-Aadhaar PDF or a masked copy?"
    a: "If the receiver accepts a masked Aadhaar, watermark that copy, because it already hides the first 8 digits. If the e-Aadhaar is password protected, remove the password first."
---

To watermark an Aadhaar copy for KYC, open [Watermark PDF](/watermark-pdf/), select your PDF, type the receiver and purpose, such as "For KYC with XYZ Bank only", choose **Repeat all over** and tap **Add watermark**. The text is stamped on every page inside your browser.

## How do I add "For KYC only" to my Aadhaar PDF?

1. Get your Aadhaar as a PDF. If it is a photo, convert it first with [JPG to PDF](/jpg-to-pdf/). If your e-Aadhaar PDF asks for a password, see [how to remove the password from an e-Aadhaar PDF](/guides/remove-password-from-e-aadhaar-pdf/).
2. Open [Watermark PDF](/watermark-pdf/) and select the file. It is processed on your phone and is never uploaded.
3. Type the text, naming who the copy is for and why: "For SBI account opening only".
4. Choose **Repeat all over**, strength **Medium** and colour grey or red.
5. Tap **Add watermark**, download the PDF and zoom in to check the number and photo are still readable.

The watermark is added on top of the original pages without re-compressing them. The tool currently supports English letters, numbers and common symbols, so write the text in English.

## What should the watermark say?

Name the receiver and the purpose. "For KYC with XYZ Bank only" is more useful than a generic "COPY", because it tells anyone who finds the file where it was meant to go.

You can add a month if you like: "For rental agreement, Dec 2026". Keep it short, since long text shrinks automatically to fit the page.

Repeat all over is the safest layout for an ID, because a single line in a corner can simply be cropped out.

## Does UIDAI require a watermark?

No. In the UIDAI documents we read, we found no rule that asks you to watermark a copy. A purpose mark is a sensible precaution of your own, nothing more. A receiver may still prefer a clean copy, so follow the instructions on the form or the bank's checklist.

What UIDAI does describe is Masked Aadhaar. UIDAI's Aadhaar Online Services page says that "first 8 digits of Aadhaar number are masked and only last 4 digits of the Aadhaar number are visible", and that the facility is available only in the e-Aadhaar.

## What do UIDAI's regulations say about copies?

The Aadhaar (Authentication and Offline Verification) Regulations, 2021 (updated 15 Dec 2025) list duties for "requesting entities", the organisations that collect Aadhaar. Regulation 14(1)(mb) says Aadhaar numbers collected through physical forms or photocopies of Aadhaar letters "shall be masked by the requesting entity by redacting the first 8 digits of the Aadhaar number before storing the physical copies".

That duty sits on the organisation storing the copy, not on you. A watermark does not hide any digits, so it is not the same thing as masking. If the receiver accepts a masked Aadhaar, the masked e-Aadhaar is the better copy to share, and you can watermark that too.

## Will a watermark make my copy get rejected?

It can if it covers the number or the photo. Keep the strength at Medium or Light so the details underneath stay readable, then check the result at full zoom before sending.

Some receivers, such as a bank branch or a KYC portal, may ask for a clean copy anyway. In that case, share the clean copy only with them, over the channel they name.

## How do I keep the marked copy safer?

- Send it only to the receiver named in the watermark.
- Add a password with [Protect PDF](/protect-pdf/) when emailing it, and share the password separately.
- If the portal has a size limit, [compress the PDF](/compress-pdf/) after watermarking and check that the text is still readable.
- Delete downloaded copies from shared devices once they are submitted.

A watermark is a deterrent and a record of purpose. Someone with PDF editing software may be able to remove it, so it does not replace care about who receives the file.

If the marked copy goes out by email, [lock it with a password first](/guides/password-protect-pdf-before-sending/) and share the password separately.
