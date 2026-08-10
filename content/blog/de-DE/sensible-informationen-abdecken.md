---
contentId: privacy-redaction
locale: de-DE
status: machine-draft
title: 'Sensible Informationen abdecken: Funktion in Batch Photo'
description: Gesichter, Text, QR-Codes und Barcodes in Bildern erkennen und abdecken.
  Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte und bekannte Einschränkungen.
slug: sensible-informationen-abdecken
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/PrivacyFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyDetectionManager.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyVipsRedactionExporter.kt
primaryKeyword: 'Sensible Informationen abdecken: Funktion in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Sensible Informationen abdecken: Funktion in Batch Photo

A photo may expose faces, text, QR codes, barcodes, or other regions that should be hidden before sharing.

## Was diese Funktion ermöglicht

- Detect supported sensitive regions including faces, text, QR codes, and barcodes.
- Add or adjust redaction regions manually.
- Render blur, pixelation, or solid-color covers.
- Strip metadata from the redacted JPEG output.

## Einordnung in den Workflow

- Choose a photo.
- Run detection or add regions manually.
- Review every marked region and adjust its bounds.
- Choose the redaction effect.
- Export and inspect the final copy before sharing.

## Vor dem Export prüfen

- Automatic detection and manual region editing
- Blur
- Pixelation
- Solid cover

## Wichtige Hinweise

- Automatic detection can miss or incorrectly mark content, so every region requires visual review.
- The exported redacted copy uses JPEG output.

