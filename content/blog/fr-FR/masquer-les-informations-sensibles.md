---
contentId: privacy-redaction
locale: fr-FR
status: machine-draft
title: 'Masquer les informations sensibles : son rôle dans Batch Photo'
description: Détectez et masquez les visages, textes, QR codes et codes-barres dans
  les images. Découvrez le problème, les options, les étapes vérifiées et les limites
  connues.
slug: masquer-les-informations-sensibles
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/PrivacyFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyDetectionManager.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyVipsRedactionExporter.kt
primaryKeyword: 'Masquer les informations sensibles : son rôle dans Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Masquer les informations sensibles : son rôle dans Batch Photo

A photo may expose faces, text, QR codes, barcodes, or other regions that should be hidden before sharing.

## Ce que cette fonction vous permet de faire

- Detect supported sensitive regions including faces, text, QR codes, and barcodes.
- Add or adjust redaction regions manually.
- Render blur, pixelation, or solid-color covers.
- Strip metadata from the redacted JPEG output.

## Sa place dans le flux

- Choose a photo.
- Run detection or add regions manually.
- Review every marked region and adjust its bounds.
- Choose the redaction effect.
- Export and inspect the final copy before sharing.

## À vérifier avant l’export

- Automatic detection and manual region editing
- Blur
- Pixelation
- Solid cover

## Points à retenir

- Automatic detection can miss or incorrectly mark content, so every region requires visual review.
- The exported redacted copy uses JPEG output.

