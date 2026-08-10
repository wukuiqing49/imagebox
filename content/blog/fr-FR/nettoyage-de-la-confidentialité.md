---
contentId: privacy-cleanup
locale: fr-FR
status: machine-draft
title: Comment utiliser Nettoyage de la confidentialité dans Batch Photo
description: Vérifiez et supprimez la localisation, l'appareil, la date, l'auteur
  et les métadonnées EXIF. Découvrez le problème, les options, les étapes vérifiées
  et les limites connues.
slug: nettoyage-de-la-confidentialité
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchPrivacyFragment.kt
- feature/feature_app/src/main/res/values/batch_privacy_strings.xml
primaryKeyword: Comment utiliser Nettoyage de la confidentialité dans Batch Photo
relatedPages:
- /
- /support.html
template: tutorial
---

# Comment utiliser Nettoyage de la confidentialité dans Batch Photo

Shared photos can contain location, device, time, author, and copyright metadata that the sender did not intend to disclose.

## Ce que cette fonction vous permet de faire

- Inspect selected photos for metadata privacy risks.
- Remove GPS coordinates, city, street, and geofence tags.
- Remove camera model, aperture, shutter, focal length, and detailed EXIF parameters.
- Remove capture time, modified time, author, photographer, copyright, and IPTC copyright data.

## Sa place dans le flux

- Select the photos to inspect.
- Review detected location, device, time, and author risks.
- Enable the metadata categories that should be removed.
- Keep an original copy when the metadata may be needed later.
- Run cleanup and review the exported copies.

## À vérifier avant l’export

- Location data
- Device data
- Time data
- Author and copyright data

## Points à retenir

- Metadata cleanup cannot be undone on the generated copy.
- A field can only be removed when it is present and readable in the source file.

