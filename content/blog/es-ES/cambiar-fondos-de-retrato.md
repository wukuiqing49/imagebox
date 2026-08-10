---
contentId: portrait-background
locale: es-ES
status: machine-draft
title: 'Cambiar fondos de retrato: what it does in Batch Photo'
description: Detecta a la persona en el dispositivo y reemplaza el fondo que la rodea.
  Learn the exact problem, options, verified steps, and known limitations.
slug: cambiar-fondos-de-retrato
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/aibackground/AiBackgroundFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: 'Cambiar fondos de retrato: what it does in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Cambiar fondos de retrato: what it does in Batch Photo

A portrait may need a cleaner or differently colored background while keeping the person visible.

## What this feature helps you do

- Run on-device portrait subject detection.
- Refine the detected portrait mask.
- Replace the surrounding area with a selected background color.
- Preview the composition before saving.

## Where it fits in the workflow

- Choose a portrait with a clearly visible subject.
- Let the on-device model detect the person.
- Inspect the subject edge and composition.
- Choose the replacement background.
- Generate and review the output.

## What to check before export

- Background color
- Portrait composition and preview

## What to keep in mind

- Edge quality depends on the source image, lighting, pose, and model result.
- The first use can require downloading the portrait model.

