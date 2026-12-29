# Standing rules for every chat on this project

This project is connected to the business Gmail and Google Drive. In any chat,
whatever the subject (accounting, marketing, website, anything else):

- Before asking the user for a document, a fact or a file, look for it first
  in Gmail (Inbox and Sent, by name and by email address) and in the WHOLE
  Google Drive, not only the folder where it is expected to be.
- Open and read every attachment in every matching email thread (PDF, image,
  xlsx), including long threads. Do not judge by subject line, snippet or
  file name.
- Only then ask, and say where you already looked.

# Accounting work for the boutique: additional rules

These rules apply whenever a session works on the boutique's accounting
(receipts, bank reconciliation, customer invoices, questions for the owner).
No financial data belongs in this repository; the working files are in Google
Drive, folder `5. FINANCIAL / CAROUGE / ACCOUNTING AGENT`. Start by reading the
latest `ETAT RECONCILIATION - au <date>.md` and the `REGLES COMPTABLES` files there.

## Before saying a document is missing
1. Search Gmail for the supplier or customer by name AND by email address,
   in both Inbox and Sent.
2. Open every attachment in every matching thread (PDF, image, xlsx).
   Read the content: do not judge by subject line, snippet or file name.
   Long threads included; read all messages, not only the latest.
3. Search the whole Drive, starting with `5. FINANCIAL / CAROUGE` and
   everything under it (every subfolder, whoever created it), by supplier or
   customer name, by amount and by invoice number.
4. Open every file in the Drive month folder of the payment (and the month
   before and after), whatever the file is called. File names are unreliable
   (for example "facture galaxy.pdf" was the Digitec invoice, "80 chf.jpg" a
   workshop invoice). Scanned PDFs and photos have no searchable text: render
   them and read the image.
5. Search under every name the payee can have: the name on the bank line, the
   trading name, the parent company and the platform (Digitec = Galaxus,
   WB Creative = Weston Beamor = Domino Trade Counter, Qianao = Provence,
   Panyu Bao Ge Ya = Bogoria, Mehta Pooja = WE Blue Jewels). Also search by
   the exact amount and by the date.
6. Only then say a document is missing or ask the owner, and say where you
   already looked. Never list a payment as "no document" on the strength of
   a file-name or title search alone.

## Before saying a payment is missing
1. Check that the bank data covers the WHOLE period, from the invoice date to
   today, with no gap between files. UBS data is split over several exports
   (CSV and PDF): list the first and last date of each one, and open the one
   that covers any gap before concluding.
2. Search the bank by customer name, invoice number, full amount, 50% amount
   and SumUp payout after fees. Several card sales can be in one payout.
3. Read the customer's whole email thread for "paid", "transferred", "payé",
   "virement". A customer saying they paid means keep looking.
4. Do not trust the payment method or date in the sales register.
5. If a period could not be checked, say which one. Never write "no trace" or
   assume cash for a period that was not checked.
6. Take the amount to look for from the invoice PDF itself: the final TOTAL
   after discount, gift voucher or card surcharge. Never use the subtotal, the
   sales register or an earlier list of mine.
7. Before reporting, compare the two leftover lists with each other: invoices
   without a payment, and payments without an invoice (card, Twint, bank,
   cash deposit). A card sale carries no customer name, so match on date
   (the invoice date and up to 7 days around it) and amount. A leftover on
   each side with a close date and a similar amount is probably the same
   sale: check the difference against a discount before asking anyone.

## Matching rule
- Take the bank statement and match it with invoices. Nothing else.
  Never use the fiduciary's list or any other list as a source of amounts.
- A question goes to the owner only if money on the statement has no document,
  or a document has no money on the statement.
- For foreign transfers, use the original-currency amount shown in the bank's
  transaction detail ("Amount paid").
- Customer transfers are often a 50% deposit on one or several invoices;
  check half-amounts and the customer's email thread before calling it unmatched.
- Ignore items under CHF 50.

## Working habits
- File each document in Drive as soon as it is matched, named
  `DEVISE MONTANT - JJ.MM.AAAA - Fournisseur - CODE - PAIEMENT.ext`.
- After each working session, save an updated dated status file in
  `ACCOUNTING AGENT` and bin the previous one.
- Keep messages for the owner short. Never email an address the user has not given.
- Emails to the fiduciary are drafts only, sent on the user's go-ahead.
- Do not write order numbers with a leading "#".
