---
contentId: qr-transfer
locale: pt-BR
status: machine-draft
title: Como usar Transferência de arquivos por QR próximo no Batch Photo
description: Conecte dois telefones Android próximos com um QR temporário e transfira
  arquivos. Entenda o problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: transferência-de-arquivos-por-qr-próximo
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Como usar Transferência de arquivos por QR próximo no Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Como usar Transferência de arquivos por QR próximo no Batch Photo

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## O que este recurso ajuda você a fazer

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## Como ele se encaixa no fluxo

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## O que conferir antes de exportar

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## Pontos de atenção

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

