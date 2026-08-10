---
contentId: qr-tools
locale: fr-FR
status: machine-draft
title: 'Outils QR : son rôle dans Batch Photo'
description: Créez, scannez, personnalisez et exportez des QR codes et des affiches.
  Découvrez le problème, les options, les étapes vérifiées et les limites connues.
slug: outils-qr
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrcode/QrCodeFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrcodeposter/QrPosterFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: 'Outils QR : son rôle dans Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Outils QR : son rôle dans Batch Photo

Users need one place to create, style, scan, recognize, and export QR codes without switching between unrelated tools.

## Ce que cette fonction vous permet de faire

- Create QR codes and customize their visual style.
- Build QR poster layouts and export them.
- Recognize QR, Code 128, EAN-13, and UPC-A from a camera capture or gallery image.
- Copy, open, or share recognized content.

## Sa place dans le flux

- Choose whether to create, design, or recognize a code.
- Enter content or capture/select an image.
- Customize and preview generated codes, or inspect the recognized format and value.
- Export, copy, open, or share the result.

## À vérifier avant l’export

- QR colors and visual elements
- Poster layout
- Camera or gallery recognition

## Points à retenir

- Recognition depends on image clarity, code size, focus, and supported barcode formats.
- A recognized link can only open when another installed app can handle it.

