---
contentId: file-utilities
locale: es-ES
status: machine-draft
title: 'Renombrar, ZIP y PDF por lotes: qué hace en Batch Photo'
description: Renombra archivos, crea archivos ZIP o combina imágenes en un PDF. Conoce
  el problema, las opciones, los pasos verificados y las limitaciones conocidas.
slug: renombrar-zip-y-pdf-por-lotes
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: 'Renombrar, ZIP y PDF por lotes: qué hace en Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Renombrar, ZIP y PDF por lotes: qué hace en Batch Photo

Organizing and delivering many image files often requires consistent names or a single archive or document.

## Qué puedes hacer con esta función

- Rename files with sequence, capture date, original name, or custom text tokens.
- Preview replacement and case-conversion rules before batch rename.
- Create ZIP archives with selectable compression and optional password protection.
- Combine selected images into one PDF in selection order.

## Cómo encaja en el flujo

- Select the files.
- Choose rename, ZIP, or PDF output.
- Configure the operation and preview ordering or names where available.
- Run the task.
- Open or share the generated file.

## Qué revisar antes de exportar

- Rename pattern, start index, case conversion, and character replacement
- ZIP archive name, compression level, and password
- PDF image order

## Aspectos importantes

- ZIP passwords must meet the configured length rules.
- PDF pages follow the selected image order.

