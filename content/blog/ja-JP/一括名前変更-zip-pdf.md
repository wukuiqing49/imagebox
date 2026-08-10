---
contentId: file-utilities
locale: ja-JP
status: machine-draft
title: 一括名前変更・ZIP・PDF：Batch Photo でできること
description: 複数ファイルの名前変更、ZIP 化、画像から PDF への結合を行います。 解決する問題、設定項目、確認済みの手順、既知の制限を紹介します。
slug: 一括名前変更-zip-pdf
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: 一括名前変更・ZIP・PDF：Batch Photo でできること
relatedPages:
- /
- /support.html
template: standard-article
---

# 一括名前変更・ZIP・PDF：Batch Photo でできること

Organizing and delivering many image files often requires consistent names or a single archive or document.

## この機能で解決できること

- Rename files with sequence, capture date, original name, or custom text tokens.
- Preview replacement and case-conversion rules before batch rename.
- Create ZIP archives with selectable compression and optional password protection.
- Combine selected images into one PDF in selection order.

## ワークフローへの組み込み方

- Select the files.
- Choose rename, ZIP, or PDF output.
- Configure the operation and preview ordering or names where available.
- Run the task.
- Open or share the generated file.

## 書き出し前の確認事項

- Rename pattern, start index, case conversion, and character replacement
- ZIP archive name, compression level, and password
- PDF image order

## 注意点

- ZIP passwords must meet the configured length rules.
- PDF pages follow the selected image order.

