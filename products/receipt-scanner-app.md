---
description: "Reads Korean and English receipts on the device, asks you to confirm merchant, date, amount and currency, keeps monthly totals separate by currency, and exports confirmed records as CSV."
---

# Receipt Scanning You Confirm Yourself

[![Google Play QR + Dotori Receipt Scanner](https://droidactor.github.io/assets/banner/en/receipt-qr-gitbook.png)](https://play.google.com/store/apps/details?id=com.droidactor.receipt&referrer=utm_source%3Dgitbook)

[https://play.google.com/store/apps/details?id=com.droidactor.receipt](https://play.google.com/store/apps/details?id=com.droidactor.receipt&referrer=utm_source%3Dgitbook)

Most receipt apps read a photo and drop whatever they recognised straight into your totals. When the OCR misreads a 7 as a 1, you find out at the end of the month, if at all.

[Dotori Receipt Scanner](https://play.google.com/store/apps/details?id=com.droidactor.receipt&hl=en&referrer=utm_source%3Dgitbook) treats recognition as a suggestion. It reads Korean and English receipts on your phone. Then it waits for you to confirm the details before anything counts.

## Scan first, confirm second

Tap **Scan** and the phone's document scanner crops one receipt and flattens it. If the photo is already in your gallery, use **Choose photo** instead. One image holds one receipt.

[![The review screen, with merchant, date, amount, currency and tax fields under the receipt image](https://droidactor.github.io/assets/shots/receipt/en-US/02-review.webp)](https://play.google.com/store/apps/details?id=com.droidactor.receipt&hl=en&referrer=utm_source%3Dgitbook)

The review screen puts the receipt image on top and the suggested values below it:

- merchant and date
- amount and currency
- transaction type — purchase or refund
- optional tax, payment method and a memo

Values that need a second look carry a mark. Tap one to confirm it, or edit it and it counts as confirmed. Not ready to check? **Save draft** keeps the record for later.

## Totals stay in their own currency

The app does not convert exchange rates. A month with both won and dollar receipts shows a KRW total and a USD total on separate lines. Nothing gets blended into a number that depends on which rate you picked.

[![The home screen, with September totals shown separately for KRW and USD above the receipt list](https://droidactor.github.io/assets/shots/receipt/en-US/01-home.webp)](https://play.google.com/store/apps/details?id=com.droidactor.receipt&hl=en&referrer=utm_source%3Dgitbook)

Currency is also confirmed per record. A `$` or `¥` symbol alone is not enough to decide it, since several currencies share those signs.

The monthly total follows a simple rule. Confirmed purchases are added and confirmed refunds are subtracted. Drafts, and records whose type is unconfirmed, are left out. Every number in the total is one you have already looked at.

## Confirmed records leave as CSV

**Export CSV** on the home screen writes your confirmed records to a file. It hands the file to an app you choose: a spreadsheet, an email, a cloud drive. The file holds summary fields such as merchant, date and amount. Individual items on the receipt are not included. It is an export, not a backup; the app cannot restore records from it.

[![Settings, including date order, the receipt image switch, theme and language](https://droidactor.github.io/assets/shots/receipt/en-US/04-settings.webp)](https://play.google.com/store/apps/details?id=com.droidactor.receipt&hl=en&referrer=utm_source%3Dgitbook)

Settings cover the details that trip people up. Date order can be month-first or day-first, which settles whether 09/10 means September or October. Receipt images are kept by default so you can check a record against the original later. Turn that off and receipts scanned afterwards are saved without an image.

Recognition runs on the device. There is no account, and receipt images and recognised text are not uploaded for processing. Card numbers are limited to the last four digits. Receipt data is excluded from cloud backup. There is a light theme too, and the language can follow the system or be set to English or Korean.

A few things are deliberately out of scope. There is no item-by-item extraction, no accounting or tax math, and no currency conversion. Setting up the scanner the first time may need a download through Google Play services.

## Wrap-up

The app reads receipts, but you decide what counts. Totals stay per currency, and confirmed records export as CSV.

Scan the receipts in your wallet this week and see how few fields you actually need to fix.

## Install and see a receipt scan

See how to compare the scanned fields with a receipt and confirm them. [Watch the English receipt-scanning demo](https://www.youtube.com/watch?v=L3czGQVND5M).
