---
contentId: privacy-cleanup
locale: fr-FR
status: machine-draft
title: How to use Nettoyage de la confidentialité in Batch Photo
description: Vérifiez et supprimez la localisation, l'appareil, la date, l'auteur
  et les métadonnées EXIF. Learn the exact problem, options, verified steps, and known
  limitations.
slug: nettoyage-de-la-confidentialité
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchPrivacyFragment.kt
- feature/feature_app/src/main/res/values/batch_privacy_strings.xml
primaryKeyword: How to use Nettoyage de la confidentialité in Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# How to use Nettoyage de la confidentialité in Batch Photo

Shared photos can contain location, device, time, author, and copyright metadata that the sender did not intend to disclose.

## What this feature helps you do

- Inspect selected photos for metadata privacy risks.
- Remove GPS coordinates, city, street, and geofence tags.
- Remove camera model, aperture, shutter, focal length, and detailed EXIF parameters.
- Remove capture time, modified time, author, photographer, copyright, and IPTC copyright data.

## Where it fits in the workflow

- Select the photos to inspect.
- Review detected location, device, time, and author risks.
- Enable the metadata categories that should be removed.
- Keep an original copy when the metadata may be needed later.
- Run cleanup and review the exported copies.

## What to check before export

- Location data
- Device data
- Time data
- Author and copyright data

## What to keep in mind

- Metadata cleanup cannot be undone on the generated copy.
- A field can only be removed when it is present and readable in the source file.

