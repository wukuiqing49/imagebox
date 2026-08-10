---
contentId: qr-transfer
locale: de-DE
status: machine-draft
title: How to use QR-Dateiübertragung in der Nähe in Batch Photo
description: Zwei nahe Android-Telefone mit einem kurz gültigen QR-Code verbinden
  und Dateien übertragen. Learn the exact problem, options, verified steps, and known
  limitations.
slug: qr-dateiübertragung-in-der-nähe
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: How to use QR-Dateiübertragung in der Nähe in Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# How to use QR-Dateiübertragung in der Nähe in Batch Photo

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## What this feature helps you do

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## Where it fits in the workflow

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## What to check before export

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## What to keep in mind

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

