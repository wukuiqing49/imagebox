---
contentId: file-utilities
locale: zh-CN
status: machine-draft
title: 批量重命名、ZIP 与 PDF：在 Batch Photo 中能做什么
description: 批量整理文件名，把图片打包为 ZIP，或按选择顺序合成为 PDF。 了解它解决的问题、具体选项、真实操作步骤和已知限制。
slug: 批量重命名-zip-与-pdf
intent: feature education
audience: app users
canonical: ''
evidence:
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/batch/BatchRenameFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/zip/ZipExportFragment.kt
- feature/feature_app/src/main/java/com/wkq/photo/feature/app/pdf/PdfExportFragment.kt
- feature/feature_app/src/main/res/values/batch_file_strings.xml
primaryKeyword: 批量重命名、ZIP 与 PDF：在 Batch Photo 中能做什么
relatedPages:
- /
- /support.html
template: standard-article
---

# 批量重命名、ZIP 与 PDF：在 Batch Photo 中能做什么

整理和交付大量图片时，通常需要统一文件名，或生成一个归档或文档。

## 这项功能解决什么问题

- 用序号、拍摄日期、原文件名或自定义文本批量重命名。
- 重命名前预览替换与大小写规则。
- 使用可选压缩级别和密码创建 ZIP。
- 按选择顺序把图片合成为一个 PDF。

## 如何融入处理流程

- 选择文件。
- 选择重命名、ZIP 或 PDF。
- 配置操作，并在可用时预览顺序或文件名。
- 运行任务。
- 打开或分享生成文件。

## 导出前需要检查什么

- 命名模式、起始序号、大小写和字符替换
- ZIP 名称、压缩级别和密码
- PDF 图片顺序

## 注意事项

- ZIP 密码必须满足当前长度规则。
- PDF 页面按选中的图片顺序排列。

