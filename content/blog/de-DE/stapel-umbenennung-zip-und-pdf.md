---
contentId: file-utilities
locale: de-DE
status: machine-draft
title: 'Stapel-Umbenennung, ZIP und PDF: Funktion in Batch Photo'
description: Dateien umbenennen, ZIP-Archive erstellen oder Bilder zu einer PDF zusammenführen.
  Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte und bekannte Einschränkungen.
slug: stapel-umbenennung-zip-und-pdf
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: 'Stapel-Umbenennung, ZIP und PDF: Funktion in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Stapel-Umbenennung, ZIP und PDF: Funktion in Batch Photo

Organizing and delivering many image files often requires consistent names or a single archive or document.

## Was diese Funktion ermöglicht

- Rename files with sequence, capture date, original name, or custom text tokens.
- Preview replacement and case-conversion rules before batch rename.
- Create ZIP archives with selectable compression and optional password protection.
- Combine selected images into one PDF in selection order.

## Einordnung in den Workflow

- Select the files.
- Choose rename, ZIP, or PDF output.
- Configure the operation and preview ordering or names where available.
- Run the task.
- Open or share the generated file.

## Vor dem Export prüfen

- Rename pattern, start index, case conversion, and character replacement
- ZIP archive name, compression level, and password
- PDF image order

## Wichtige Hinweise

- ZIP passwords must meet the configured length rules.
- PDF pages follow the selected image order.

