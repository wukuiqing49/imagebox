---
contentId: portrait-background
locale: pt-BR
status: machine-draft
title: 'Troca de fundo de retrato: o que faz no Batch Photo'
description: Detecte a pessoa no dispositivo e substitua o fundo ao redor dela. Entenda
  o problema, as opções, as etapas verificadas e as limitações conhecidas.
slug: troca-de-fundo-de-retrato
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/aibackground/AiBackgroundFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: 'Troca de fundo de retrato: o que faz no Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Troca de fundo de retrato: o que faz no Batch Photo

A portrait may need a cleaner or differently colored background while keeping the person visible.

## O que este recurso ajuda você a fazer

- Run on-device portrait subject detection.
- Refine the detected portrait mask.
- Replace the surrounding area with a selected background color.
- Preview the composition before saving.

## Como ele se encaixa no fluxo

- Choose a portrait with a clearly visible subject.
- Let the on-device model detect the person.
- Inspect the subject edge and composition.
- Choose the replacement background.
- Generate and review the output.

## O que conferir antes de exportar

- Background color
- Portrait composition and preview

## Pontos de atenção

- Edge quality depends on the source image, lighting, pose, and model result.
- The first use can require downloading the portrait model.

