---
contentId: compress-resize-convert
locale: pt-BR
status: machine-draft
title: Como usar Comprimir, redimensionar e converter no Batch Photo
description: Configure tamanho, dimensões, proporções e saída JPG, PNG ou WebP. Entenda
  o problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: comprimir-redimensionar-e-converter
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/compression/CompressionFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/formatconvert/FormatConvertFragment.kt
- feature/feature_app/src/main/res/values/batch_resize_strings.xml
primaryKeyword: Como usar Comprimir, redimensionar e converter no Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Como usar Comprimir, redimensionar e converter no Batch Photo

Large or inconsistently sized images are harder to share, upload, print, and store.

## O que este recurso ajuda você a fazer

- Compress multiple images with use-case presets or a target file size.
- Resize by percentage, exact width and height, or long edge.
- Convert selected images to JPG, PNG, or WebP.
- Choose whether compatible conversions retain EXIF data or remove location information.

## Como ele se encaixa no fluxo

- Select one or more source images.
- Choose compression, resize, or format conversion.
- Configure size, dimensions, output format, quality, and metadata settings.
- Run processing and review the output.
- Save the verified result.

## O que conferir antes de exportar

- Compression presets for messaging, social sharing, email, or high quality
- Target size from 100 KB to 2 MB in the current compression interface
- Resize values from 1 to 16384 pixels
- Keep original dimensions and choose image quality
- Keep color profile where supported

## Pontos de atenção

- JPG does not preserve transparent pixels; transparent input is flattened during JPG conversion.
- Available decoding support can vary by Android device and source format.

