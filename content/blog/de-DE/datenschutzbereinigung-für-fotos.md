---
contentId: privacy-cleanup
locale: de-DE
status: machine-draft
title: Datenschutzbereinigung für Fotos in Batch Photo verwenden
description: Standort, Gerät, Zeit, Autor und EXIF-Metadaten vor dem Export prüfen
  und entfernen. Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte und bekannte
  Einschränkungen.
slug: datenschutzbereinigung-für-fotos
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchPrivacyFragment.kt
- feature/feature_app/src/main/res/values/batch_privacy_strings.xml
primaryKeyword: Datenschutzbereinigung für Fotos in Batch Photo verwenden
relatedPages:
- /
- /support.html
template: tutorial
---

# Datenschutzbereinigung für Fotos in Batch Photo verwenden

Shared photos can contain location, device, time, author, and copyright metadata that the sender did not intend to disclose.

## Was diese Funktion ermöglicht

- Inspect selected photos for metadata privacy risks.
- Remove GPS coordinates, city, street, and geofence tags.
- Remove camera model, aperture, shutter, focal length, and detailed EXIF parameters.
- Remove capture time, modified time, author, photographer, copyright, and IPTC copyright data.

## Einordnung in den Workflow

- Select the photos to inspect.
- Review detected location, device, time, and author risks.
- Enable the metadata categories that should be removed.
- Keep an original copy when the metadata may be needed later.
- Run cleanup and review the exported copies.

## Vor dem Export prüfen

- Location data
- Device data
- Time data
- Author and copyright data

## Wichtige Hinweise

- Metadata cleanup cannot be undone on the generated copy.
- A field can only be removed when it is present and readable in the source file.

