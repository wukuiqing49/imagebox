---
contentId: watermark
locale: pt-BR
status: machine-draft
title: Como usar Marca-d'água em fotos no Batch Photo
description: Adicione marcas de texto ou logotipo, ajuste a posição e confira o resultado.
  Entenda o problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: marca-d-água-em-fotos
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/tools/WatermarkEditorActivity.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Como usar Marca-d'água em fotos no Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Como usar Marca-d'água em fotos no Batch Photo

Adding the same ownership or brand mark manually to many images is repetitive and inconsistent.

## O que este recurso ajuda você a fazer

- Apply text or image-logo watermarks.
- Use a single watermark or a tiled pattern.
- Preview the watermark against the selected image before processing.
- Include watermarking as a batch processing step.

## Como ele se encaixa no fluxo

- Select the base image or batch.
- Choose a text or logo watermark.
- Adjust position, size, opacity, rotation, and tiling.
- Generate and inspect the preview.
- Process and save the result.

## O que conferir antes de exportar

- Text or logo content
- Manual position
- Size, opacity, rotation, and tile density

## Pontos de atenção

- Watermarking re-encodes the output, so EXIF preservation may be unavailable in a combined batch.

