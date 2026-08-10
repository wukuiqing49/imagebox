---
contentId: qr-transfer
locale: ja-JP
status: machine-draft
title: Batch Photo で近距離 QR ファイル転送を使う方法
description: 短時間有効な QR コードで近くの Android 端末間にファイルを転送します。 解決する問題、設定項目、確認済みの手順、既知の制限を紹介します。
slug: 近距離-qr-ファイル転送
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Batch Photo で近距離 QR ファイル転送を使う方法
relatedPages:
- /
- /support.html
template: tutorial
---

# Batch Photo で近距離 QR ファイル転送を使う方法

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## この機能で解決できること

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## ワークフローへの組み込み方

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## 書き出し前の確認事項

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## 注意点

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

