---
contentId: privacy-cleanup
locale: pt-BR
status: machine-draft
title: Como usar Limpeza de privacidade no Batch Photo
description: Confira e remova localização, dispositivo, horário, autor e metadados
  EXIF antes de exportar. Entenda o problema, as opções, as etapas verificadas e as
  limitações conhecidas.
slug: limpeza-de-privacidade
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchPrivacyFragment.kt
- feature/feature_app/src/main/res/values/batch_privacy_strings.xml
primaryKeyword: Como usar Limpeza de privacidade no Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Como usar Limpeza de privacidade no Batch Photo

Shared photos can contain location, device, time, author, and copyright metadata that the sender did not intend to disclose.

## O que este recurso ajuda você a fazer

- Inspect selected photos for metadata privacy risks.
- Remove GPS coordinates, city, street, and geofence tags.
- Remove camera model, aperture, shutter, focal length, and detailed EXIF parameters.
- Remove capture time, modified time, author, photographer, copyright, and IPTC copyright data.

## Como ele se encaixa no fluxo

- Select the photos to inspect.
- Review detected location, device, time, and author risks.
- Enable the metadata categories that should be removed.
- Keep an original copy when the metadata may be needed later.
- Run cleanup and review the exported copies.

## O que conferir antes de exportar

- Location data
- Device data
- Time data
- Author and copyright data

## Pontos de atenção

- Metadata cleanup cannot be undone on the generated copy.
- A field can only be removed when it is present and readable in the source file.

