---
contentId: privacy-redaction
locale: pt-BR
status: machine-draft
title: 'Ocultar informações sensíveis: o que faz no Batch Photo'
description: Detecte e cubra rostos, textos, códigos QR e códigos de barras nas imagens.
  Entenda o problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: ocultar-informações-sensíveis
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/PrivacyFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyDetectionManager.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/privacy/detection/PrivacyVipsRedactionExporter.kt
primaryKeyword: 'Ocultar informações sensíveis: o que faz no Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Ocultar informações sensíveis: o que faz no Batch Photo

A photo may expose faces, text, QR codes, barcodes, or other regions that should be hidden before sharing.

## O que este recurso ajuda você a fazer

- Detect supported sensitive regions including faces, text, QR codes, and barcodes.
- Add or adjust redaction regions manually.
- Render blur, pixelation, or solid-color covers.
- Strip metadata from the redacted JPEG output.

## Como ele se encaixa no fluxo

- Choose a photo.
- Run detection or add regions manually.
- Review every marked region and adjust its bounds.
- Choose the redaction effect.
- Export and inspect the final copy before sharing.

## O que conferir antes de exportar

- Automatic detection and manual region editing
- Blur
- Pixelation
- Solid cover

## Pontos de atenção

- Automatic detection can miss or incorrectly mark content, so every region requires visual review.
- The exported redacted copy uses JPEG output.

