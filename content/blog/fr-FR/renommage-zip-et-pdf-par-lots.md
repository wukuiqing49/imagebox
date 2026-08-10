---
contentId: file-utilities
locale: fr-FR
status: machine-draft
title: 'Renommage, ZIP et PDF par lots : son rôle dans Batch Photo'
description: Renommez des fichiers, créez des archives ZIP ou combinez des images
  en PDF. Découvrez le problème, les options, les étapes vérifiées et les limites
  connues.
slug: renommage-zip-et-pdf-par-lots
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: 'Renommage, ZIP et PDF par lots : son rôle dans Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Renommage, ZIP et PDF par lots : son rôle dans Batch Photo

Organizing and delivering many image files often requires consistent names or a single archive or document.

## Ce que cette fonction vous permet de faire

- Rename files with sequence, capture date, original name, or custom text tokens.
- Preview replacement and case-conversion rules before batch rename.
- Create ZIP archives with selectable compression and optional password protection.
- Combine selected images into one PDF in selection order.

## Sa place dans le flux

- Select the files.
- Choose rename, ZIP, or PDF output.
- Configure the operation and preview ordering or names where available.
- Run the task.
- Open or share the generated file.

## À vérifier avant l’export

- Rename pattern, start index, case conversion, and character replacement
- ZIP archive name, compression level, and password
- PDF image order

## Points à retenir

- ZIP passwords must meet the configured length rules.
- PDF pages follow the selected image order.

