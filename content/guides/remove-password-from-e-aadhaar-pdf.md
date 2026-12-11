---
title: "Remove Password from e-Aadhaar PDF (Unlock Copy)"
description: "The e-Aadhaar PDF password is the first four letters of your name in capitals plus your birth year. Open it, then save an unlocked copy for uploads."
date: 2026-12-02
updated: 2026-12-02
primaryKeyword: "e-aadhaar pdf password remove"
tool: unlock-pdf
related: [compress-pdf, merge-pdf, jpg-to-pdf]
sources:
  - label: "UIDAI: Aadhaar Online Services (e-Aadhaar password format and download)"
    url: "https://uidai.gov.in/en/aadhaar-online-services"
faqs:
  - q: "e-Aadhaar PDF ka password kya hota hai?"
    a: "UIDAI ke hisaab se password aapke naam ke pehle 4 letters (CAPITAL) aur janm ka saal (YYYY) hota hai. Jaise SURESH KUMAR, 1990 ka password SURE1990."
  - q: "Can I type the password in small letters?"
    a: "UIDAI says the first four letters of the name are in CAPITAL, so type them in capitals, followed by the four-digit year. If it fails, check that the name letters are capitals."
  - q: "Is the password my full date of birth?"
    a: "No. UIDAI describes it as the name letters plus the year of birth in YYYY format only, not the day or month."
  - q: "Can I unlock an e-Aadhaar if I do not know the password?"
    a: "No. An unlock tool removes a password you already know; it cannot recover one. Re-download the e-Aadhaar from UIDAI's myAadhaar portal and use the format above."
  - q: "Does unlocking change my Aadhaar details?"
    a: "No. The unlocked copy has the same pages, text and images; only the password is gone. Keep it private, because anyone who has the file can read it."
---

The password of an e-Aadhaar PDF is the first four letters of your name in capitals followed by your year of birth, for example SURE1990. To upload it where a portal rejects locked files, open it with that password, then use [Unlock PDF](/unlock-pdf/) to save a copy that no longer asks for one.

## What is the e-Aadhaar PDF password?

UIDAI states that the password of an e-Aadhaar is a combination of the first four letters of the name in CAPITAL and the year of birth (YYYY). Its own example: a holder named SURESH KUMAR, born in 1990, uses `SURE1990`.

Some points that cause most "wrong password" errors:

- Type the name letters in **capitals**, with no space between name and year.
- Use only the **four-digit year**, not the full date of birth.
- Use the name as it is printed on the Aadhaar, not as it appears on other documents.
- Watch for lowercase: phone keyboards often start in small letters, so switch to capitals before typing the name part.

If a particular name still fails, check UIDAI's current page linked in the sources below, since UIDAI may update its guidance.

## Why remove the password at all?

Opening the file with the password is fine for reading. The trouble starts when you want to use the PDF somewhere else:

- Some upload portals cannot read a password-protected PDF and show an error or "corrupted file".
- [Merge PDF](/merge-pdf/) and [Compress PDF](/compress-pdf/) cannot work on a file they cannot open.
- A KYC or form upload is simpler when you do not have to share a password separately.

An unlocked copy fixes all three. The trade-off is that anyone who gets the unlocked file can read your Aadhaar details, so keep it only as long as you need it and share it only where required.

## How do I save an unlocked copy of my e-Aadhaar?

1. Download the e-Aadhaar. UIDAI says the Aadhaar holder can download it from its myAadhaar portal, and the page also points to the Aadhaar mobile app.
2. Open [Unlock PDF](/unlock-pdf/) in your phone or computer browser.
3. Select the e-Aadhaar PDF.
4. Type the password in the format above, for example `SURE1990`.
5. Tap **Remove password** and download the new file.
6. Open the new copy once. It should open without asking for a password.

The file is processed inside your browser and is not uploaded, so neither your Aadhaar PDF nor its password leaves your device. A wrong password is reported as wrong rather than producing an empty file.

## What if the unlocked PDF is too big for the portal?

An e-Aadhaar is usually small, but forms differ in their limits, and the limit is printed on the form. If your copy is over it, run it through [Compress PDF](/compress-pdf/) and pick a target under the limit. Compress, then check that your name and number are still readable before uploading.

If the portal wants an image instead of a PDF, or you need a front and back as one file, see [JPG to PDF](/jpg-to-pdf/) for combining photos into a single PDF.

## What should I do after uploading?

1. Delete the unlocked copy from your downloads, especially on a shared or family phone.
2. Keep the original locked file, since it is the one you can safely re-share when asked.
3. If a form only needs to confirm identity, ask whether a masked copy is accepted before sending the full number.

## Does this work for other locked PDFs?

The same steps work for any PDF you can already open with a password, such as a bank statement or salary slip. The tool removes a password you know. It cannot guess or recover a forgotten one, so if you lost the password for another document, request a fresh copy from the sender.

Only unlock documents that belong to you or that you are allowed to handle.

If you are sending the unlocked copy to a bank or other receiver, you can [mark it with the purpose using a watermark](/guides/watermark-documents-for-kyc-self-attested/) first.
If you plan to send a PDF by email, you can also [lock it with a password first](/guides/password-protect-pdf-before-sending/).
