---
contentId: watermark
locale: es-ES
status: machine-draft
title: Cómo usar Marcas de agua en Batch Photo
description: Añade marcas de texto o logotipo, ajusta su posición y revisa el resultado.
  Conoce el problema, las opciones, los pasos verificados y las limitaciones conocidas.
slug: marcas-de-agua
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/tools/WatermarkEditorActivity.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Cómo usar Marcas de agua en Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Cómo usar Marcas de agua en Batch Photo

Adding the same ownership or brand mark manually to many images is repetitive and inconsistent.

## Qué puedes hacer con esta función

- Apply text or image-logo watermarks.
- Use a single watermark or a tiled pattern.
- Preview the watermark against the selected image before processing.
- Include watermarking as a batch processing step.

## Cómo encaja en el flujo

- Select the base image or batch.
- Choose a text or logo watermark.
- Adjust position, size, opacity, rotation, and tiling.
- Generate and inspect the preview.
- Process and save the result.

## Qué revisar antes de exportar

- Text or logo content
- Manual position
- Size, opacity, rotation, and tile density

## Aspectos importantes

- Watermarking re-encodes the output, so EXIF preservation may be unavailable in a combined batch.

