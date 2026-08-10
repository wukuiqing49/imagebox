---
contentId: compress-resize-convert
locale: fr-FR
status: machine-draft
title: Comment utiliser Compresser, redimensionner et convertir dans Batch Photo
description: Configurez la taille, les dimensions, les proportions et les sorties
  JPG, PNG ou WebP. Découvrez le problème, les options, les étapes vérifiées et les
  limites connues.
slug: compresser-redimensionner-et-convertir
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/compression/CompressionFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/formatconvert/FormatConvertFragment.kt
- feature/feature_app/src/main/res/values/batch_resize_strings.xml
primaryKeyword: Comment utiliser Compresser, redimensionner et convertir dans Batch
  Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Comment utiliser Compresser, redimensionner et convertir dans Batch Photo

Large or inconsistently sized images are harder to share, upload, print, and store.

## Ce que cette fonction vous permet de faire

- Compress multiple images with use-case presets or a target file size.
- Resize by percentage, exact width and height, or long edge.
- Convert selected images to JPG, PNG, or WebP.
- Choose whether compatible conversions retain EXIF data or remove location information.

## Sa place dans le flux

- Select one or more source images.
- Choose compression, resize, or format conversion.
- Configure size, dimensions, output format, quality, and metadata settings.
- Run processing and review the output.
- Save the verified result.

## À vérifier avant l’export

- Compression presets for messaging, social sharing, email, or high quality
- Target size from 100 KB to 2 MB in the current compression interface
- Resize values from 1 to 16384 pixels
- Keep original dimensions and choose image quality
- Keep color profile where supported

## Points à retenir

- JPG does not preserve transparent pixels; transparent input is flattened during JPG conversion.
- Available decoding support can vary by Android device and source format.

