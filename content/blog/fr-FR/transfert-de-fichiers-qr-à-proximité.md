---
contentId: qr-transfer
locale: fr-FR
status: machine-draft
title: Comment utiliser Transfert de fichiers QR à proximité dans Batch Photo
description: Associez deux téléphones Android proches avec un QR code temporaire et
  transférez des fichiers. Découvrez le problème, les options, les étapes vérifiées
  et les limites connues.
slug: transfert-de-fichiers-qr-à-proximité
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Comment utiliser Transfert de fichiers QR à proximité dans Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Comment utiliser Transfert de fichiers QR à proximité dans Batch Photo

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## Ce que cette fonction vous permet de faire

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## Sa place dans le flux

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## À vérifier avant l’export

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## Points à retenir

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

