# 拾音听说 · 广东高考英语听说考试全平台套件（CELST V2）

> 覆盖 **网页端**、**手机端（拾声 VoxReel v3.0 · Android）**、**电脑端（拾音听说 Shiyin CELST v2.0 · Windows / Linux）** 与 **CELST V2 真题/模拟题音视频媒体库**。
>
> 在线网页端：<https://cai-ji.tk/celst/>  
> 最新版本发布页：[Release `app-v2.0.0`](https://github.com/caijizy2/celst/releases/tag/app-v2.0.0)

---

## 客户端下载（v2.0 · 适配 CELST Web V2）

| 平台 | 文件 | GitHub 直链 | 国内加速镜像 | 说明 |
| --- | --- | --- | --- | --- |
| **Android 手机端（推荐）** | `VoxReel_v3.0.0_CELST_V2_Android_arm64.apk` | [下载 (21 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/VoxReel_v3.0.0_CELST_V2_Android_arm64.apk) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/VoxReel_v3.0.0_CELST_V2_Android_arm64.apk) | 主流 64 位安卓手机专用（`arm64-v8a`） |
| **Android 32 位老机型** | `VoxReel_v3.0.0_CELST_V2_Android_armeabi-v7a.apk` | [下载 (20 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/VoxReel_v3.0.0_CELST_V2_Android_armeabi-v7a.apk) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/VoxReel_v3.0.0_CELST_V2_Android_armeabi-v7a.apk) | 32 位 ARM 安卓设备（`armeabi-v7a`） |
| **Windows 电脑端（推荐）** | `ShiyinCELST_2.0.0_x64-setup.exe` | [下载 (2.3 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/ShiyinCELST_2.0.0_x64-setup.exe) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/ShiyinCELST_2.0.0_x64-setup.exe) | Windows 10/11 x64 中文安装程序（当前用户安装，无需管理员权限） |
| **Windows 绿色免安装版** | `ShiyinCELST_2.0.0_x64_portable.exe` | [下载 (5.1 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/ShiyinCELST_2.0.0_x64_portable.exe) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/ShiyinCELST_2.0.0_x64_portable.exe) | 单文件直开；同目录新建空文件 `portable.flag` 启用 U 盘便携模式 |
| **Linux 电脑端** | `ShiyinCELST_2.0.0_amd64.deb` | [下载 (2.9 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/ShiyinCELST_2.0.0_amd64.deb) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/ShiyinCELST_2.0.0_amd64.deb) | Ubuntu / Debian x64 安装包（依赖 `libwebkit2gtk-4.1-0`、`libgtk-3-0`） |
| **手机端源码包** | `voxreel_v3_celst_v2_miuix.zip` | [下载 (0.85 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/voxreel_v3_celst_v2_miuix.zip) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/voxreel_v3_celst_v2_miuix.zip) | Flutter 完整工程源码 |
| **电脑端源码包** | `shiyin-celst-desktop_v2_miuix.zip` | [下载 (1.07 MB)](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/shiyin-celst-desktop_v2_miuix.zip) | [国内镜像](https://edgeone.gh-proxy.com/https://raw.githubusercontent.com/caijizy2/celst/app-releases/app-v2.0.0/shiyin-celst-desktop_v2_miuix.zip) | Tauri 2 + React + Rust 完整工程源码 |

> 文件完整性校验：[`SHA256SUMS.txt`](https://github.com/caijizy2/celst/raw/app-releases/app-v2.0.0/SHA256SUMS.txt)

---

## 核心特性

### 统一适配 CELST V2 题库与评测标准
- **127 套 V2 题库（含 96 套完整音视频）**：涵盖 2011–2025 年广东高考英语听说历年真题与原创模拟卷（自动同步线上 `papers.php`，内置完整离线种子）。
- **V2 精细分段播放与全真模考**：
  - **Part A 模仿朗读**：支持原视频观看、按 `hasEmbeddedSubtitles` 智能显示文本、静音同步录音与逐词音素诊断。
  - **Part B 角色扮演**：支持分段对话音频、三问回答音频自动连播两遍、五答提问分段触发、全自动 11 槽模考流程及 `2 / 1.5 / 1 / 0.5 / 0` 手动复核调分。
  - **Part C 故事复述**：支持按 `gapBetweenPlaysSec` 自动两遍播放、速记草稿台、关键词高亮与点击采分点实时重算分数。
- **对齐 Web V2 评分引擎**：采用讯飞 ISE / IAT 实时流式评测（零密钥设计，实时通过签名接口鉴权），内置广东高考「严格 / 标准」分段线性校准曲线。
- **12 槽位离线缓存 & 国内多线路加速**：支持 5 条国内 CDN 镜像测速优选、断点续传与全套媒体本地零延迟播放。

### 手机端 · 拾声（VoxReel v3.0）
- **MIUIX / HyperOS 视觉体系**：原生 `flutter_miuix` 液态玻璃底栏、浅色 / OLED 深色自适应。
- **四大模块**：题库练习与全真模考、口袋精听（随身精听）、错词闪卡巩固、个人档案与战绩海报导出。

### 电脑端 · 拾音听说（Shiyin CELST v2.0）
- **MIUIX / HyperOS 全新重做 UI**：精简文字密度，提供浅色（`#F7F7F7` / `#3482FF`）与 OLED 深色（`#000000` / `#277AF7`）双套主题。
- **考场级音频子系统**：`16kHz Mono PCM` 连续分数相位重采样、独立输入/输出设备选择、实时波形试音舱与 4 秒真声回环测试。
- **全真机考沉浸模式（Kiosk）**：支持全屏检录、防误退二次确认、交卷前异步评测汇聚屏障及 `60 → 20` 折算诊断报告。
- **跨端档案互通**：兼容三端 `caijizy-celst` JSON 备份幂等合并，内置 **局域网 Wi-Fi 扫码免登录互传** 与 **1080×1520 高清战绩海报**。

---

## 自行从源码构建

### 手机端（Flutter）
```bash
unzip voxreel_v3_celst_v2_miuix.zip && cd voxreel
flutter pub get
flutter test
flutter build apk --release --split-per-abi
```

### 电脑端（Tauri 2 + React + Rust）
```bash
unzip shiyin-celst-desktop_v2_miuix.zip && cd shiyin-celst-desktop
npm install
npm run dev          # 前端预览 (http://127.0.0.1:1420)
npm run tauri:build  # 构建当前平台桌面安装包
```

---

## 仓库目录结构（媒体资源库）

本仓库同时作为 CELST 媒体资源托管仓库使用，为网页端、手机端和电脑端提供音频与视频加速源：

- `audio/`：2016–2025 年真题与原创模拟卷的 V2 精细切分 11 槽 `.m4a` 音频文件
- `data/`：题库索引与辅助元数据
- `听说/`：真题视频与原始媒体目录
- **媒体 Releases**：历年真题视频包（`v2016` – `v2025`）及原创模拟卷媒体包（`mock-original`、`mock-solo`）
- **`app-releases` 分支**：独立托管客户端安装包与源码压缩包（孤立分支，不影响 `main` 分支体积）
