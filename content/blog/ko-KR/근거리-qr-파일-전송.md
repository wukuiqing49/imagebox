---
contentId: qr-transfer
locale: ko-KR
status: machine-draft
title: Batch Photo에서 근거리 QR 파일 전송 사용하는 방법
description: 짧은 시간 동안 유효한 QR 코드로 가까운 Android 기기 사이에서 파일을 전송합니다. 해결하는 문제, 옵션, 검증된 단계와
  알려진 제한 사항을 확인하세요.
slug: 근거리-qr-파일-전송
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferActivity.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/qrtransfer/QrTransferService.kt
- feature/feature_app/src/main/res/values/feature_page_strings.xml
primaryKeyword: Batch Photo에서 근거리 QR 파일 전송 사용하는 방법
relatedPages:
- /
- /support.html
template: tutorial
---

# Batch Photo에서 근거리 QR 파일 전송 사용하는 방법

Moving files between nearby phones should not require first uploading them to a developer-operated server.

## 이 기능으로 해결하는 문제

- Create a short-lived QR pairing code on the receiving phone.
- Select images or files to send from the other phone.
- Connect nearby devices through Bluetooth and Wi-Fi.
- Verify the one-time session and file integrity before saving.

## 작업 흐름에 활용하는 방법

- Create a receive code on the destination phone.
- Select files on the sending phone and scan the code.
- Confirm matching digits when automatic verification asks for confirmation.
- Keep the phones nearby while transfer and integrity verification complete.
- Open the selected destination and review the received files.

## 내보내기 전 확인할 점

- Image or file selection
- Custom receive folder
- Manual matching-digit confirmation when required

## 주의할 점

- The feature requires compatible Google Play services and nearby-device permissions.
- Bluetooth and Wi-Fi must be available, and the QR code expires after 60 seconds.

