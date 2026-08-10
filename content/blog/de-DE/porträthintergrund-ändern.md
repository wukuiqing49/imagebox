---
contentId: portrait-background
locale: de-DE
status: machine-draft
title: 'Porträthintergrund ändern: Funktion in Batch Photo'
description: Personen auf dem Gerät erkennen und den umgebenden Hintergrund ersetzen.
  Erfahren Sie mehr über Problem, Optionen, geprüfte Schritte und bekannte Einschränkungen.
slug: porträthintergrund-ändern
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/aibackground/AiBackgroundFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: 'Porträthintergrund ändern: Funktion in Batch Photo'
relatedPages:
- /
- /support.html
template: standard-article
---

# Porträthintergrund ändern: Funktion in Batch Photo

A portrait may need a cleaner or differently colored background while keeping the person visible.

## Was diese Funktion ermöglicht

- Run on-device portrait subject detection.
- Refine the detected portrait mask.
- Replace the surrounding area with a selected background color.
- Preview the composition before saving.

## Einordnung in den Workflow

- Choose a portrait with a clearly visible subject.
- Let the on-device model detect the person.
- Inspect the subject edge and composition.
- Choose the replacement background.
- Generate and review the output.

## Vor dem Export prüfen

- Background color
- Portrait composition and preview

## Wichtige Hinweise

- Edge quality depends on the source image, lighting, pose, and model result.
- The first use can require downloading the portrait model.

