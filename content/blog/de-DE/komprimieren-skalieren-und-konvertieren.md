---
contentId: compress-resize-convert
locale: de-DE
status: machine-draft
title: Komprimieren, skalieren und konvertieren in Batch Photo verwenden
description: Dateigröße, Maße, Seitenverhältnis und JPG-, PNG- oder WebP-Ausgabe konfigurieren.
  Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte und bekannte Einschränkungen.
slug: komprimieren-skalieren-und-konvertieren
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/compression/CompressionFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/formatconvert/FormatConvertFragment.kt
- feature/feature_app/src/main/res/values/batch_resize_strings.xml
primaryKeyword: Komprimieren, skalieren und konvertieren in Batch Photo verwenden
relatedPages:
- /
- /support.html
template: tutorial
---

# Komprimieren, skalieren und konvertieren in Batch Photo verwenden

Large or inconsistently sized images are harder to share, upload, print, and store.

## Was diese Funktion ermöglicht

- Compress multiple images with use-case presets or a target file size.
- Resize by percentage, exact width and height, or long edge.
- Convert selected images to JPG, PNG, or WebP.
- Choose whether compatible conversions retain EXIF data or remove location information.

## Einordnung in den Workflow

- Select one or more source images.
- Choose compression, resize, or format conversion.
- Configure size, dimensions, output format, quality, and metadata settings.
- Run processing and review the output.
- Save the verified result.

## Vor dem Export prüfen

- Compression presets for messaging, social sharing, email, or high quality
- Target size from 100 KB to 2 MB in the current compression interface
- Resize values from 1 to 16384 pixels
- Keep original dimensions and choose image quality
- Keep color profile where supported

## Wichtige Hinweise

- JPG does not preserve transparent pixels; transparent input is flattened during JPG conversion.
- Available decoding support can vary by Android device and source format.

