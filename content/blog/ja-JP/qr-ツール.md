---
contentId: qr-tools
locale: ja-JP
status: machine-draft
title: QR ツール：Batch Photo でできること
description: QR コードとポスターを作成、読み取り、編集、書き出しします。 解決する問題、設定項目、確認済みの手順、既知の制限を紹介します。
slug: qr-ツール
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrcode/QrCodeFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrcodeposter/QrPosterFragment.kt
- feature/feature_app/src/main/res/values/home_strings.xml
primaryKeyword: QR ツール：Batch Photo でできること
relatedPages:
- /
- /support.html
template: standard-article
---

# QR ツール：Batch Photo でできること

Users need one place to create, style, scan, recognize, and export QR codes without switching between unrelated tools.

## この機能で解決できること

- Create QR codes and customize their visual style.
- Build QR poster layouts and export them.
- Recognize QR, Code 128, EAN-13, and UPC-A from a camera capture or gallery image.
- Copy, open, or share recognized content.

## ワークフローへの組み込み方

- Choose whether to create, design, or recognize a code.
- Enter content or capture/select an image.
- Customize and preview generated codes, or inspect the recognized format and value.
- Export, copy, open, or share the result.

## 書き出し前の確認事項

- QR colors and visual elements
- Poster layout
- Camera or gallery recognition

## 注意点

- Recognition depends on image clarity, code size, focus, and supported barcode formats.
- A recognized link can only open when another installed app can handle it.

