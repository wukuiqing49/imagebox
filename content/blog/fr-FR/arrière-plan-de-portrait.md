---
contentId: portrait-background
locale: fr-FR
status: machine-draft
title: 'Arrière-plan de portrait : son rôle dans Batch Photo'
description: Détectez la personne sur l'appareil et remplacez l'arrière-plan qui l'entoure.
  Découvrez le problème, les options, les étapes vérifiées et les limites connues.
slug: arrière-plan-de-portrait
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/aibackground/AiBackgroundFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: 'Arrière-plan de portrait : son rôle dans Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Arrière-plan de portrait : son rôle dans Batch Photo

A portrait may need a cleaner or differently colored background while keeping the person visible.

## Ce que cette fonction vous permet de faire

- Run on-device portrait subject detection.
- Refine the detected portrait mask.
- Replace the surrounding area with a selected background color.
- Preview the composition before saving.

## Sa place dans le flux

- Choose a portrait with a clearly visible subject.
- Let the on-device model detect the person.
- Inspect the subject edge and composition.
- Choose the replacement background.
- Generate and review the output.

## À vérifier avant l’export

- Background color
- Portrait composition and preview

## Points à retenir

- Edge quality depends on the source image, lighting, pose, and model result.
- The first use can require downloading the portrait model.

