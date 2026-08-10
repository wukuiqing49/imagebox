---
contentId: batch-workflows
locale: fr-FR
status: machine-draft
title: 'Flux par lots : son rôle dans Batch Photo'
description: Organisez les opérations sur plusieurs photos et suivez la progression
  des tâches. Découvrez le problème, les options, les étapes vérifiées et les limites
  connues.
slug: flux-par-lots
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchFragment.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: 'Flux par lots : son rôle dans Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Flux par lots : son rôle dans Batch Photo

Applying the same edits one photo at a time is slow and makes output settings inconsistent.

## Ce que cette fonction vous permet de faire

- Select multiple images for one processing task.
- Combine compression, resizing, watermarking, color enhancement, and format conversion steps.
- Review successful and failed results before saving.
- Reuse processing templates and inspect recent task history.

## Sa place dans le flux

- Select the images for the batch.
- Add and configure the required processing steps.
- Choose export format and filename settings.
- Run the task and monitor progress.
- Review results, then save the completed images.

## À vérifier avant l’export

- Processing step order
- Output format and quality
- Filename prefix
- EXIF retention when the selected operations permit it

## Points à retenir

- Operations that re-encode an image can prevent EXIF preservation.
- Processing time and storage use depend on the number, size, and format of the selected images.

