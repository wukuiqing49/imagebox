---
contentId: privacy-redaction
locale: es-ES
status: machine-draft
title: 'Ocultar información sensible: qué hace en Batch Photo'
description: Detecta y cubre caras, texto, códigos QR y códigos de barras en las imágenes.
  Conoce el problema, las opciones, los pasos verificados y las limitaciones conocidas.
slug: ocultar-información-sensible
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/PrivacyFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyDetectionManager.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyVipsRedactionExporter.kt
primaryKeyword: 'Ocultar información sensible: qué hace en Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Ocultar información sensible: qué hace en Batch Photo

A photo may expose faces, text, QR codes, barcodes, or other regions that should be hidden before sharing.

## Qué puedes hacer con esta función

- Detect supported sensitive regions including faces, text, QR codes, and barcodes.
- Add or adjust redaction regions manually.
- Render blur, pixelation, or solid-color covers.
- Strip metadata from the redacted JPEG output.

## Cómo encaja en el flujo

- Choose a photo.
- Run detection or add regions manually.
- Review every marked region and adjust its bounds.
- Choose the redaction effect.
- Export and inspect the final copy before sharing.

## Qué revisar antes de exportar

- Automatic detection and manual region editing
- Blur
- Pixelation
- Solid cover

## Aspectos importantes

- Automatic detection can miss or incorrectly mark content, so every region requires visual review.
- The exported redacted copy uses JPEG output.

