---
contentId: watermark
locale: fr-FR
status: machine-draft
title: Comment utiliser Filigranes photo dans Batch Photo
description: Ajoutez un filigrane texte ou logo, réglez sa position et vérifiez le
  résultat. Découvrez le problème, les options, les étapes vérifiées et les limites
  connues.
slug: filigranes-photo
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/tools/WatermarkEditorActivity.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Comment utiliser Filigranes photo dans Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Comment utiliser Filigranes photo dans Batch Photo

Adding the same ownership or brand mark manually to many images is repetitive and inconsistent.

## Ce que cette fonction vous permet de faire

- Apply text or image-logo watermarks.
- Use a single watermark or a tiled pattern.
- Preview the watermark against the selected image before processing.
- Include watermarking as a batch processing step.

## Sa place dans le flux

- Select the base image or batch.
- Choose a text or logo watermark.
- Adjust position, size, opacity, rotation, and tiling.
- Generate and inspect the preview.
- Process and save the result.

## À vérifier avant l’export

- Text or logo content
- Manual position
- Size, opacity, rotation, and tile density

## Points à retenir

- Watermarking re-encodes the output, so EXIF preservation may be unavailable in a combined batch.

