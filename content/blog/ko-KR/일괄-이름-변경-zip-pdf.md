---
contentId: file-utilities
locale: ko-KR
status: machine-draft
title: '일괄 이름 변경·ZIP·PDF: what it does in Batch Photo'
description: 여러 파일의 이름을 바꾸고 ZIP으로 묶거나 이미지에서 PDF를 만듭니다. Learn the exact problem, options,
  verified steps, and known limitations.
slug: 일괄-이름-변경-zip-pdf
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: '일괄 이름 변경·ZIP·PDF: what it does in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# 일괄 이름 변경·ZIP·PDF: what it does in Batch Photo

Organizing and delivering many image files often requires consistent names or a single archive or document.

## What this feature helps you do

- Rename files with sequence, capture date, original name, or custom text tokens.
- Preview replacement and case-conversion rules before batch rename.
- Create ZIP archives with selectable compression and optional password protection.
- Combine selected images into one PDF in selection order.

## Where it fits in the workflow

- Select the files.
- Choose rename, ZIP, or PDF output.
- Configure the operation and preview ordering or names where available.
- Run the task.
- Open or share the generated file.

## What to check before export

- Rename pattern, start index, case conversion, and character replacement
- ZIP archive name, compression level, and password
- PDF image order

## What to keep in mind

- ZIP passwords must meet the configured length rules.
- PDF pages follow the selected image order.

