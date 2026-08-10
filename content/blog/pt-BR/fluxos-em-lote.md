---
contentId: batch-workflows
locale: pt-BR
status: machine-draft
title: 'Fluxos em lote: o que faz no Batch Photo'
description: Organize operações para várias fotos e acompanhe o progresso das tarefas.
  Entenda o problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: fluxos-em-lote
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchFragment.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: 'Fluxos em lote: o que faz no Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Fluxos em lote: o que faz no Batch Photo

Applying the same edits one photo at a time is slow and makes output settings inconsistent.

## O que este recurso ajuda você a fazer

- Select multiple images for one processing task.
- Combine compression, resizing, watermarking, color enhancement, and format conversion steps.
- Review successful and failed results before saving.
- Reuse processing templates and inspect recent task history.

## Como ele se encaixa no fluxo

- Select the images for the batch.
- Add and configure the required processing steps.
- Choose export format and filename settings.
- Run the task and monitor progress.
- Review results, then save the completed images.

## O que conferir antes de exportar

- Processing step order
- Output format and quality
- Filename prefix
- EXIF retention when the selected operations permit it

## Pontos de atenção

- Operations that re-encode an image can prevent EXIF preservation.
- Processing time and storage use depend on the number, size, and format of the selected images.

