# Android App Launch System

这是一套根据 Android 项目生成应用官网和发布内容的 Codex skill 系统。

## 项目地址与输出位置

Android 项目可以放在任意位置。你只需要把 Android 项目的绝对路径提供给 AI，系统会读取项目内容，但不会修改 Android 源码。

官网文件和全部发布资产默认统一输出到当前 `app-launch-system` 目录下的 `launch-output`：

```text
D:\work\AI\imagebox\
├── app-launch-system/
│   └── launch-output/
│       ├── app-info.yaml
│       ├── analysis-evidence.json
│       ├── launch-manifest.yaml
│       └── website/
└── 其他位置的 Android 项目/
```

## 官网图片放在哪里

官网图片统一放在 `app-launch-system/config/assets/`，不需要放进 Android 项目：

```text
app-launch-system/
├── config/
│   └── assets/
│       ├── icon/
│       │   └── icon.png
│       ├── cover/
│       │   └── cover.png
│       ├── social/
│       │   └── social-cover.png
│       └── screenshots/
│           ├── home.png
│           ├── editor.png
│           └── settings.png
└── launch-output/
```

图片用途如下：

- `icon.png`：网站 Logo 和应用图标
- `cover.png`：官网首页主视觉
- `social-cover.png`：社交分享封面，建议 1200×630
- `screenshots/`：官网功能区展示的真实应用截图

在 `config/app-info.yaml` 中配置：

```yaml
assets:
  root: "config/assets"
  icon: "icon/icon.png"
  coverImage: "cover/cover.png"
  socialImage: "social/social-cover.png"
  screenshots:
    - "screenshots/home.png"
    - "screenshots/editor.png"
```

生成官网时，AI 会优先使用这里配置的图片，并复制到 `launch-output/website/assets/`。`screenshots` 可以配置任意多个文件，AI 会按列表顺序组织官网展示。没有明确封面图时，不要让 AI 随意使用无关图片。

例如项目地址可以是：

```text
D:\projects\MyAndroidApp
```

## 生成官网

在 Codex 中打开 `app-launch-system`，然后输入：

```text
使用 $app-launch-orchestrator，分析 D:\projects\MyAndroidApp，生成应用官网。
官网文件统一输出到 app-launch-system/launch-output，不要修改 Android 项目。
```

系统会自动执行：

```text
Android 项目分析
    ↓
生成并校验 app-info.yaml
    ↓
生成 website/
    ↓
生成 SEO/GEO、ASO 和博客资产（完整发布包时）
```

## 如何把项目交给 AI

你不需要把 Android 项目代码复制到聊天框，也不需要手动整理功能列表。只要提供项目的绝对路径即可。

### 最简单的用法

```text
请分析这个 Android 项目并生成官网：
D:\projects\MyAndroidApp

官网文件统一输出到当前 app-launch-system/launch-output/，不要修改 Android 项目。
```

### 推荐的标准用法

如果你还知道产品名称、目标语言或 Google Play 地址，可以一起提供：

```text
使用 $app-launch-orchestrator。

Android 项目绝对路径：D:\projects\MyAndroidApp
产品名称：Image Box
目标语言：zh-CN、en-US
Google Play 地址：https://play.google.com/store/apps/details?id=com.example.app

请完成：
1. 分析 Android 项目
2. 生成并校验 app-info.yaml
3. 生成应用官网
4. 将所有文件输出到当前 app-launch-system/launch-output/
5. 不要修改 Android 项目，不要部署网站
```

### 只生成官网

```text
使用 $website-generator-skill。

Android 项目绝对路径：D:\projects\MyAndroidApp
读取 app-launch-system/launch-output/app-info.yaml，
生成官网到 app-launch-system/launch-output/website/。
请使用 Android 项目中的真实截图，不要虚构功能或营销数据。
```

### 只有项目地址，没有其他资料

也可以只发送这一段：

```text
Android 项目地址：D:\projects\MyAndroidApp
请根据项目内容生成官网，输出到 app-launch-system/launch-output/。
```

AI 会自动尝试提取：

- 应用名称
- 包名
- 版本信息
- 用户可见功能
- 应用图标
- 截图
- 支持的语言
- 权限和技术信息
- README 中的产品说明

无法从项目确认的信息会列入 `unknowns`，不会自动猜测。

### 重新生成或继续上次任务

如果 `launch-output` 已经存在，可以这样使用：

```text
继续处理 D:\projects\MyAndroidApp 的官网任务。
读取 app-launch-system/launch-output/launch-manifest.yaml，
只完成尚未完成的阶段，不要覆盖已经标记为 reviewed 或 published 的文件。
```

### 让 AI 修改官网

可以直接说明要改什么，并保留项目地址：

```text
修改 app-launch-system/launch-output/website/：
1. 首页突出图片批量处理功能
2. 保留真实截图
3. 不增加未经项目证实的功能
4. 修改后重新运行官网校验
```

### 生成后如何确认结果

让 AI 返回以下信息：

```text
请报告：
1. 官网生成目录
2. 生成了哪些页面
3. 使用了哪些项目证据
4. 哪些内容仍需要我确认
5. 校验是否通过
```

重点查看：

```text
app-launch-system/launch-output/website/index.html
app-launch-system/launch-output/website/privacy.html
app-launch-system/launch-output/website/support.html
app-launch-system/launch-output/app-info.yaml
app-launch-system/launch-output/launch-manifest.yaml
```

### 喂给 AI 的信息优先级

建议按以下优先级提供信息：

1. Android 项目绝对路径
2. 明确的输出目录要求
3. 产品名称和开发者名称
4. Google Play 地址
5. 支持邮箱和隐私政策地址
6. 目标语言
7. 官网风格偏好
8. 是否只生成官网，还是生成完整发布包

没有提供的信息，AI 会从项目中查找；仍然无法确认的内容会保留为空或标记为待确认。

只生成官网时可以输入：

```text
使用 $website-generator-skill，读取 app-launch-system/launch-output/app-info.yaml，
生成官网到 app-launch-system/launch-output/website，并完成校验。
```

如果还没有 `app-info.yaml`，不需要手动创建，先输入：

```text
使用 $app-analyzer-skill，分析 D:\projects\MyAndroidApp，
把 app-info.yaml 和 analysis-evidence.json 输出到 app-launch-system/launch-output。
```

## 项目需要包含的内容

项目最好包含：

- `build.gradle` 或 `build.gradle.kts`
- `AndroidManifest.xml`
- `strings.xml`
- Kotlin、Java 或 Compose 页面
- 应用图标和真实截图
- README、隐私政策或支持文档（如果有）

以下敏感文件不会作为公开产品资料使用：

```text
local.properties
.env
*.keystore
*.jks
google-services.json
secrets/
credentials/
```

## 输出内容

```text
app-launch-system/launch-output/
├── app-info.yaml
├── analysis-evidence.json
├── launch-manifest.yaml
├── website/
│   ├── index.html
│   ├── privacy.html
│   ├── support.html
│   ├── robots.txt
│   ├── sitemap.xml
│   ├── site.webmanifest
│   ├── localization-status.yaml
│   └── assets/
│       ├── styles.css
│       └── app.js
├── seo-geo/
├── aso/
└── blog/
```

官网会尽量包含：应用名称、价值主张、真实截图、已验证功能、使用流程、Google Play 入口、隐私页、支持页、SEO metadata、Open Graph、JSON-LD、robots 和 sitemap。

## 命令行校验

从 `app-launch-system` 根目录执行：

```powershell
python scripts/launch.py scan D:\projects\MyAndroidApp --output launch-output/analysis-evidence.json
python scripts/launch.py validate-app-info launch-output/app-info.yaml
python scripts/launch.py validate-output launch-output/website
```

校验器会检查必填信息、功能 evidence、证据文件、URL、locale、未替换 token 和占位文本。

## 需要人工确认的信息

如果 Android 项目中没有明确证据，系统不会猜测：

- 开发者或公司名称
- Google Play 地址
- 官网域名
- 隐私政策
- 支持邮箱
- 价格、订阅和试用
- 数据安全声明
- 用户量、评分、奖项和客户案例

没有 Google Play URL 时，官网会显示不可点击的可用性状态，不会生成空链接。非源语言页面默认标记为 `machine-draft`，发布前需要人工审核。

## 生成前检查

- 提供 Android 项目绝对路径
- 确认正确的 module 和 release variant
- 项目至少有一个用户可见功能
- 至少有一张当前版本截图
- 应用名称和包名可被确认
- 不把密钥或签名文件当作产品资料

## 发布前检查

- 没有 `{{TOKEN}}`、`TODO` 或 `example.com`
- 图片和内部链接有效
- Google Play 地址正确
- privacy/support 内容已审核
- JSON-LD 与页面可见内容一致
- 移动端没有横向滚动
- 非源语言内容已经人工审核
- 没有虚构评分、评论、价格或数据安全声明

系统只生成本地文件，不会自动部署网站、上传 Google Play 或修改外部服务。
