---
contentId: file-utilities
locale: pt-BR
status: machine-draft
title: 'Renomear, ZIP e PDF em lote: o que faz no Batch Photo'
description: Renomeie arquivos, crie ZIPs ou combine imagens em um PDF. Entenda o
  problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: renomear-zip-e-pdf-em-lote
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: 'Renomear, ZIP e PDF em lote: o que faz no Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Renomear, ZIP e PDF em lote: o que faz no Batch Photo

Organizing and delivering many image files often requires consistent names or a single archive or document.

## O que este recurso ajuda você a fazer

- Rename files with sequence, capture date, original name, or custom text tokens.
- Preview replacement and case-conversion rules before batch rename.
- Create ZIP archives with selectable compression and optional password protection.
- Combine selected images into one PDF in selection order.

## Como ele se encaixa no fluxo

- Select the files.
- Choose rename, ZIP, or PDF output.
- Configure the operation and preview ordering or names where available.
- Run the task.
- Open or share the generated file.

## O que conferir antes de exportar

- Rename pattern, start index, case conversion, and character replacement
- ZIP archive name, compression level, and password
- PDF image order

## Pontos de atenção

- ZIP passwords must meet the configured length rules.
- PDF pages follow the selected image order.

