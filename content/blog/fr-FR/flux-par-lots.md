---
contentId: batch-workflows
locale: fr-FR
status: machine-draft
title: 'Flux par lots: what it does in Batch Photo'
description: Organisez les opérations sur plusieurs photos et suivez la progression
  des tâches. Learn the exact problem, options, verified steps, and known limitations.
slug: flux-par-lots
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchFragment.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: 'Flux par lots: what it does in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Flux par lots: what it does in Batch Photo

Applying the same edits one photo at a time is slow and makes output settings inconsistent.

## What this feature helps you do

- Select multiple images for one processing task.
- Combine compression, resizing, watermarking, color enhancement, and format conversion steps.
- Review successful and failed results before saving.
- Reuse processing templates and inspect recent task history.

## Where it fits in the workflow

- Select the images for the batch.
- Add and configure the required processing steps.
- Choose export format and filename settings.
- Run the task and monitor progress.
- Review results, then save the completed images.

## What to check before export

- Processing step order
- Output format and quality
- Filename prefix
- EXIF retention when the selected operations permit it

## What to keep in mind

- Operations that re-encode an image can prevent EXIF preservation.
- Processing time and storage use depend on the number, size, and format of the selected images.

