---
title: "Password Protect a PDF Before Emailing It (Phone Guide)"
description: "Lock a PDF with an open password before you email it, pick a strong password and send it on a separate channel. Free, in your browser, no upload."
date: 2026-12-11
updated: 2026-12-11
primaryKeyword: "password protect pdf before email"
tool: protect-pdf
related: [unlock-pdf, compress-pdf, merge-pdf]
sources:
  - label: "CERT-In Advisory CIAD-2022-0026: Password Management and Security (issued 18 Oct 2022)"
    url: "https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2022-0026"
    checked: 2026-12-11
faqs:
  - q: "PDF ka password bhool gaye to kya hoga?"
    a: "Documently Protect PDF has no recovery option, so a forgotten password cannot be reset. Keep the original unlocked PDF until the receiver confirms they could open the locked copy."
  - q: "Should I send the password in the same email as the PDF?"
    a: "No. Anyone who reads that email gets both the file and the key. Send the password by a different channel, such as a phone call or a message app."
  - q: "How long should the PDF password be?"
    a: "CERT-In's password advisory says a strong password has at least 8 characters, with upper and lower case letters, a number and a special character. Protect PDF accepts 4 to 32 characters."
  - q: "Will the receiver need special software to open it?"
    a: "No. The open password is read by common PDF viewers, including phone viewers and browsers, which ask for the password before showing any page."
---

To lock a PDF before emailing it, open [Protect PDF](/protect-pdf/), choose the file, type a password twice and tap **Add password**. Then send the PDF by email and give the password to the receiver separately, never in the same message.

## When should I lock a PDF before sending it?

Lock a PDF whenever it carries details you would not want a stranger to read if the email reached the wrong inbox. Common examples for Indian users:

- Salary slips, Form 16 and bank statements sent to a loan agent or a new employer.
- Marksheets, ID copies and address proofs emailed to a college, agency or landlord.
- A scanned Aadhaar or PAN copy that must travel by email rather than through a portal.

You do not need a password for a file you are posting on a public notice board, or for an exam form upload that asks for an open PDF. Some portals cannot read a locked PDF at all, so check the form's instructions first. If you already hold a locked file that a portal rejects, see [how to remove the password from an e-Aadhaar PDF](/guides/remove-password-from-e-aadhaar-pdf/).

## How do I add a password to a PDF on my phone?

1. Open [Protect PDF](/protect-pdf/) in your phone or computer browser.
2. Select the PDF from your files or downloads.
3. Type the password, then type it again to confirm.
4. Tap **Add password** and download the new file.
5. Open the new file once. It should ask for the password before it shows any page.

The tool encrypts the PDF with 128-bit encryption, and the work happens inside your browser, so neither the PDF nor the password is uploaded. Passwords can use English letters, numbers, symbols and spaces, from 4 to 32 characters. Printing and copying stay allowed for anyone who knows the password.

## What makes a good PDF password?

CERT-In, India's national cyber security agency, publishes a password advisory (CIAD-2022-0026, issued 18 October 2022). It says a strong password:

- has at least 8 characters,
- mixes upper and lower case letters,
- includes at least one number,
- includes at least one special character.

The same advisory recommends passphrases for encryption and says password managers can generate long and unique passwords. For a PDF you will send once, a short random phrase of unrelated words with a number and a symbol is easy to type on a phone and hard to guess.

Avoid anything a stranger could work out from your documents. A date of birth, a mobile number, or the last digits of a PAN or account number can be read from the very papers you are protecting.

## How should I share the password with the receiver?

Send the password through a different route from the PDF. If the email is read by someone else, they then hold the file but not the key.

1. Email the locked PDF.
2. Call the receiver, or message them on WhatsApp or SMS, and give the password.
3. Ask them to confirm that the file opens.

CERT-In's advisory says shared passwords should be passed to authorised people through secure provisions, so avoid posting a password in a group chat or writing it in the email subject line.

## What should I check before and after locking?

Do the checks in this order, because a locked PDF is harder to fix.

1. Put the pages in the right order with [Merge PDF](/merge-pdf/) if you have several files.
2. Check the size. Many mailboxes and portals have limits, so bring a large scan down with [Compress PDF](/compress-pdf/) first.
3. Add the password last.
4. Keep the original, unlocked PDF in a safe place on your own device.

Documently Protect PDF has no recovery option, and a forgotten password cannot be reset. If the receiver loses the password, you can simply lock the original again with a new one.

## Can I remove the password later?

Yes, if you still know it. Open [Unlock PDF](/unlock-pdf/), type the password once and save an unlocked copy. The tool removes a password you already know; it cannot guess a lost one.

If the PDF is going to a bank or other receiver for KYC, you can also [mark the copy with its purpose using a watermark](/guides/watermark-documents-for-kyc-self-attested/) before you lock it.

Rules on how a particular bank, employer or exam body wants documents sent differ, so follow the instructions on the form or the receiver's request.
