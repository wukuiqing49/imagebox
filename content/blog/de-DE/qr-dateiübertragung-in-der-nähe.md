---
contentId: qr-transfer
locale: de-DE
status: machine-draft
title: QR-Dateiübertragung in der Nähe in Batch Photo verwenden
description: Zwei nahe Android-Telefone mit einem kurz gültigen QR-Code verbinden
  und Dateien übertragen. Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte
  und bekannte Einschränkungen.
slug: qr-dateiübertragung-in-der-nähe
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: QR-Dateiübertragung in der Nähe in Batch Photo verwenden
relatedPages:
- /
- /support.html
template: tutorial
---

# QR-Dateiübertragung in der Nähe in Batch Photo verwenden

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## Was diese Funktion ermöglicht

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## Einordnung in den Workflow

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## Vor dem Export prüfen

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## Wichtige Hinweise

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

