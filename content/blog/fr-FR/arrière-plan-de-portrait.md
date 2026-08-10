---
contentId: portrait-background
locale: fr-FR
status: machine-draft
title: 'Arrière-plan de portrait: what it does in Batch Photo'
description: Détectez la personne sur l'appareil et remplacez l'arrière-plan qui l'entoure.
  Learn the exact problem, options, verified steps, and known limitations.
slug: arrière-plan-de-portrait
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/aibackground/AiBackgroundFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: 'Arrière-plan de portrait: what it does in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Arrière-plan de portrait: what it does in Batch Photo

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

