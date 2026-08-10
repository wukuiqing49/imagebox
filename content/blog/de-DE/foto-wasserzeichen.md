---
contentId: watermark
locale: de-DE
status: machine-draft
title: Foto-Wasserzeichen in Batch Photo verwenden
description: Text- oder Logo-Wasserzeichen hinzufügen, positionieren und vor dem Export
  prüfen. Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte und bekannte
  Einschränkungen.
slug: foto-wasserzeichen
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/tools/WatermarkEditorActivity.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Foto-Wasserzeichen in Batch Photo verwenden
relatedPages:
- /
- /support.html
template: tutorial
---

# Foto-Wasserzeichen in Batch Photo verwenden

Adding the same ownership or brand mark manually to many images is repetitive and inconsistent.

## Was diese Funktion ermöglicht

- Apply text or image-logo watermarks.
- Use a single watermark or a tiled pattern.
- Preview the watermark against the selected image before processing.
- Include watermarking as a batch processing step.

## Einordnung in den Workflow

- Select the base image or batch.
- Choose a text or logo watermark.
- Adjust position, size, opacity, rotation, and tiling.
- Generate and inspect the preview.
- Process and save the result.

## Vor dem Export prüfen

- Text or logo content
- Manual position
- Size, opacity, rotation, and tile density

## Wichtige Hinweise

- Watermarking re-encodes the output, so EXIF preservation may be unavailable in a combined batch.

