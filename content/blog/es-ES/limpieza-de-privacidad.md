---
contentId: privacy-cleanup
locale: es-ES
status: machine-draft
title: Cómo usar Limpieza de privacidad en Batch Photo
description: Revisa y elimina ubicación, dispositivo, fecha, autor y metadatos EXIF
  antes de exportar. Conoce el problema, las opciones, los pasos verificados y las
  limitaciones conocidas.
slug: limpieza-de-privacidad
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchPrivacyFragment.kt
- feature/feature_app/src/main/res/values/batch_privacy_strings.xml
primaryKeyword: Cómo usar Limpieza de privacidad en Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Cómo usar Limpieza de privacidad en Batch Photo

Shared photos can contain location, device, time, author, and copyright metadata that the sender did not intend to disclose.

## Qué puedes hacer con esta función

- Inspect selected photos for metadata privacy risks.
- Remove GPS coordinates, city, street, and geofence tags.
- Remove camera model, aperture, shutter, focal length, and detailed EXIF parameters.
- Remove capture time, modified time, author, photographer, copyright, and IPTC copyright data.

## Cómo encaja en el flujo

- Select the photos to inspect.
- Review detected location, device, time, and author risks.
- Enable the metadata categories that should be removed.
- Keep an original copy when the metadata may be needed later.
- Run cleanup and review the exported copies.

## Qué revisar antes de exportar

- Location data
- Device data
- Time data
- Author and copyright data

## Aspectos importantes

- Metadata cleanup cannot be undone on the generated copy.
- A field can only be removed when it is present and readable in the source file.

