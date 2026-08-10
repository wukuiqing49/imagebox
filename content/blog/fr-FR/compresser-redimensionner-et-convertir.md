---
contentId: compress-resize-convert
locale: fr-FR
status: machine-draft
title: How to use Compresser, redimensionner et convertir in Batch Photo
description: Configurez la taille, les dimensions, les proportions et les sorties
  JPG, PNG ou WebP. Learn the exact problem, options, verified steps, and known limitations.
slug: compresser-redimensionner-et-convertir
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/compression/CompressionFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/formatconvert/FormatConvertFragment.kt
- feature/feature_app/src/main/res/values/batch_resize_strings.xml
primaryKeyword: How to use Compresser, redimensionner et convertir in Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# How to use Compresser, redimensionner et convertir in Batch Photo

Large or inconsistently sized images are harder to share, upload, print, and store.

## What this feature helps you do

- Compress multiple images with use-case presets or a target file size.
- Resize by percentage, exact width and height, or long edge.
- Convert selected images to JPG, PNG, or WebP.
- Choose whether compatible conversions retain EXIF data or remove location information.

## Where it fits in the workflow

- Select one or more source images.
- Choose compression, resize, or format conversion.
- Configure size, dimensions, output format, quality, and metadata settings.
- Run processing and review the output.
- Save the verified result.

## What to check before export

- Compression presets for messaging, social sharing, email, or high quality
- Target size from 100 KB to 2 MB in the current compression interface
- Resize values from 1 to 16384 pixels
- Keep original dimensions and choose image quality
- Keep color profile where supported

## What to keep in mind

- JPG does not preserve transparent pixels; transparent input is flattened during JPG conversion.
- Available decoding support can vary by Android device and source format.

