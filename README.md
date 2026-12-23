<div align="center">

<img src="./assets/logo.svg" width="84" height="84" alt="Ink Relief 墨岚浮山 印章" />

# Ink Relief · 墨岚浮山（Google Antigravity）

**极致黑白 3D 中国水墨画 × 24 帧手绘水墨远鹤动画 × 宋式幽兰寒梅花笺**

简体中文 | [English](./README.en.md) · **姐妹仓库**：[`ink-relief-studio`](https://github.com/SpongeBaby-124/ink-relief-studio)（AGY 液态玻璃增强版） · [`ink-relief-dsh`](https://github.com/SpongeBaby-124/ink-relief-dsh)（DeepSeek Harness 液态玻璃版）

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-B22E28.svg)](./LICENSE)
[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-Theme%20Plugin-14171A.svg)](https://antigravity.google/docs/themes)
[![WCAG AA](https://img.shields.io/badge/Contrast-WCAG%20AA%20Passed-1F6347.svg)](#)

</div>

---

## 实机效果预览

### 首页（Home View）
3D 焦墨群峰、右上角手绘朱砂旭日与三只高低错落的 24 帧水墨远鹤掠过留白晴空：

<div align="center">
  <img src="https://github.com/SpongeBaby-124/ink-relief-agy/releases/download/media/agy-home-preview.jpg" alt="Ink Relief Antigravity 首页实拍" width="100%" />
</div>

### 对话页（Chat View）
左翼焦墨绝壁静态斗笠行者、右翼退让阅读列的苍劲古松、右上朱砂红日与右下朱砂方印；四只远鹤流畅飞越画心，底部 `60%` 宣玉输入框衬以手绘宋式水墨幽兰远山寒梅花笺：

<div align="center">
  <img src="https://github.com/SpongeBaby-124/ink-relief-agy/releases/download/media/agy-chat-preview.jpg" alt="Ink Relief Antigravity 对话页实拍" width="100%" />
</div>

### 24 帧手绘水墨飞鹤动画细节
由 12 帧纯黑白灰水墨手绘原画经头喙配准 + OpenCV DIS 双向光流二倍插帧合成 **24 帧透明 WebP 精灵条**，原生内嵌于安全 SVG 壁纸中以纯 CSS 驱动（零脚本、自动支持 `prefers-reduced-motion`）：

<div align="center">
  <img src="https://github.com/SpongeBaby-124/ink-relief-agy/releases/download/media/ink-cranes-24fps.gif" alt="24 帧水墨远鹤流畅动画" width="84%" />
</div>

---

## 设计亮点

- **极致黑白反差与 3D 雕塑山墨**：高纯净冷白宣纸（`#FBFCF7`）与浓黑焦墨斧劈崖壁构成强视觉张力，正文与主控件采用深徽墨（`#101214` / `#14171A`），核心文本对比度达 `18.21:1`（远超 WCAG AA）。
- **三层壁纸协同构图**：`home`、`chat` 与 `chatColumn` 分层设计——无论侧边栏和右侧面板如何展开收缩，阅读正文始终稳居留白画心，不被黑崖或古松遮挡。
- **24 帧手绘远鹤纯 CSS 动画**：`ink-relief-home.svg`（首页 3 鹤）与 `ink-mist-drift.svg`（对话页 4 鹤 + 底部宋式花笺）全部严控在 `512 KiB` 以内，通过严格 XML 与安全加载模式校验。
- **传统国画矿彩代码高亮**：全 18 类 Prism 语法配色取自石青、花青、石绿、赭石、朱砂等传统矿彩，全部通过 WCAG AA 可读性校验。

---

## 快速安装

> 需要 **Google Antigravity App `v2.42.0+`**。

### 方式一：Antigravity CLI 一行直装（推荐）

```bash
agy plugin install https://github.com/SpongeBaby-124/ink-relief-agy
```

### 方式二：手动安装

将本仓库（或从 [Releases](https://github.com/SpongeBaby-124/ink-relief-agy/releases) 下载解压后的目录）复制到全局插件目录：

- **Windows**：`%USERPROFILE%\.gemini\config\plugins\ink-relief\`
- **macOS / Linux**：`~/.gemini/config/plugins/ink-relief/`

### 启用与最佳体验建议

1. 打开 Google Antigravity → **Plugins > Installed** → 找到 **Ink Relief · 墨岚浮山** → 在 **Themes** 卡片上点击 **Apply**（也可随时在 **Settings > Appearance > Preset** 中切换或恢复 `Default`）。
2. 建议在 **Settings > Appearance** 中关闭 **Seasonal touches**（季节雪花特效），享受纯净黑白水墨与 24 帧远鹤动画。

---

## 姐妹版本（DeepSeek Harness）

如果你同时使用 **DeepSeek Harness (DSH)**，欢迎体验带**真·高斯毛玻璃弹窗/侧边栏、沉浸式自动隐藏顶栏与右下角朱砂「墨」印调参面板**的专属版本：

- 仓库地址：[`SpongeBaby-124/ink-relief-dsh`](https://github.com/SpongeBaby-124/ink-relief-dsh)
- 一行安装：`dsh plugin --profile web add ink-relief-dsh`

---

## 开源许可与美术说明

- 主题配置与代码采用 [MITNC-1.0](./LICENSE)（`MIT + NO CLAUDE License`，自定义 SPDX：`LicenseRef-MITNC-1.0`）。
- 3D 水墨山水、飞鹤关键帧与宋式幽兰寒梅花笺为 AI 辅助绘制，并经构图精修、透明通道去背、头喙模板配准与 OpenCV DIS 双向光流插帧二次制作。
