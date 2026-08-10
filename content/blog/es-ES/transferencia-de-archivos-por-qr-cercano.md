---
contentId: qr-transfer
locale: es-ES
status: machine-draft
title: Cómo usar Transferencia de archivos por QR cercano en Batch Photo
description: Conecta dos teléfonos Android cercanos mediante un código QR temporal
  y transfiere archivos. Conoce el problema, las opciones, los pasos verificados y
  las limitaciones conocidas.
slug: transferencia-de-archivos-por-qr-cercano
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Cómo usar Transferencia de archivos por QR cercano en Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Cómo usar Transferencia de archivos por QR cercano en Batch Photo

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## Qué puedes hacer con esta función

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## Cómo encaja en el flujo

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## Qué revisar antes de exportar

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## Aspectos importantes

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

