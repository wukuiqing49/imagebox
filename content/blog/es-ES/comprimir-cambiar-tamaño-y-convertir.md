---
contentId: compress-resize-convert
locale: es-ES
status: machine-draft
title: Cómo usar Comprimir, cambiar tamaño y convertir en Batch Photo
description: Configura tamaño de archivo, dimensiones, proporciones y salida JPG,
  PNG o WebP. Conoce el problema, las opciones, los pasos verificados y las limitaciones
  conocidas.
slug: comprimir-cambiar-tamaño-y-convertir
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/compression/CompressionFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/formatconvert/FormatConvertFragment.kt
- feature/feature_app/src/main/res/values/batch_resize_strings.xml
primaryKeyword: Cómo usar Comprimir, cambiar tamaño y convertir en Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Cómo usar Comprimir, cambiar tamaño y convertir en Batch Photo

Large or inconsistently sized images are harder to share, upload, print, and store.

## Qué puedes hacer con esta función

- Compress multiple images with use-case presets or a target file size.
- Resize by percentage, exact width and height, or long edge.
- Convert selected images to JPG, PNG, or WebP.
- Choose whether compatible conversions retain EXIF data or remove location information.

## Cómo encaja en el flujo

- Select one or more source images.
- Choose compression, resize, or format conversion.
- Configure size, dimensions, output format, quality, and metadata settings.
- Run processing and review the output.
- Save the verified result.

## Qué revisar antes de exportar

- Compression presets for messaging, social sharing, email, or high quality
- Target size from 100 KB to 2 MB in the current compression interface
- Resize values from 1 to 16384 pixels
- Keep original dimensions and choose image quality
- Keep color profile where supported

## Aspectos importantes

- JPG does not preserve transparent pixels; transparent input is flattened during JPG conversion.
- Available decoding support can vary by Android device and source format.

