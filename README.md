<div align="center">

# 粤谱 · Canto Score

**输入文字，即刻看见音高的走向。**  
**粤普双语，化作声韵流动的乐谱。**

[![单文件](https://img.shields.io/badge/app-single--file-c0392b?style=flat-square)](#)
[![无构建](https://img.shields.io/badge/build-none-2f6f5e?style=flat-square)](#)
[![Vanilla JS](https://img.shields.io/badge/JS-vanilla-f7df1e?style=flat-square&labelColor=333)](#)
[![自适应](https://img.shields.io/badge/layout-desktop%20%7C%20mobile-6b7c72?style=flat-square)](#)
[![麦克风试音](https://img.shields.io/badge/mic-YIN%20pitch-8a6d3b?style=flat-square)](#)

[在线体验](https://www.CantoScore.com) · [功能](#功能) · [快速开始](#快速开始) · [GitHub Pages](#github-pages) · [支持单位](#支持单位)

<img src="预览-桌面.jpg" alt="粤谱 Canto Score 桌面预览" width="100%">

</div>

---

## 简介

粤谱（Canto Score）是一个**粤普双语声调可视化**工具。输入汉字后，页面会调用 [pinyin-pro](https://github.com/zh-lx/pinyin-pro) 与 [to-jyutping](https://github.com/CanCLID/to-jyutping) 生成普通话拼音和粤语 Jyutping，再把每个音节的调值映射到五度五线谱上：

- 横轴是字，纵轴是 **1–5 度**；
- 彩色线是目标调形，短竖/短横表示入声；
- 调值标签给出调类与数值（如 `1阴平 55`）；
- 粤普对照时，上下两行分别是普通话与粤语。

它适合课堂演示、粤语/普通话声调练习、诗词吟诵与作品展示。它不是录音软件，也不做严格的声学结论；它把声调变成可看、可跟读、可打印的谱面。

> 页面采用古风宣纸、墨色与朱砂的视觉语言，桌面双栏、手机单栏；单文件即可分发。

---

## 目录

- [功能](#功能)
- [预览](#预览)
- [快速开始](#快速开始)
- [使用](#使用)
- [声调表](#声调表)
- [麦克风试音](#麦克风试音)
- [打印 / PDF](#打印--pdf)
- [诗画演示](#诗画演示)
- [技术栈](#技术栈)
- [文件结构](#文件结构)
- [GitHub Pages](#github-pages)
- [浏览器与已知限制](#浏览器与已知限制)
- [贡献](#贡献)
- [致谢与许可](#致谢与许可)
- [支持单位](#支持单位)

---

## 功能

| 能力 | 说明 |
| --- | --- |
| 粤语九声六调 | 1–6 舒声 + 7/8/9 入声；入声以短竖/短横表示 |
| 普通话四声 | 55 / 35 / 214 / 51 |
| 粤普对照 | 同一句上下两行，普通话与粤语并置 |
| 调值可选 | 1声 55/53、4声 21/11、5声 13/23 |
| 三声变调 | 普通话连续三声的前字变调提示 |
| 逐字卡片 | 手机/平板上把长句拆成单字卡 |
| 调值标签 | 每字显示调类与调值 |
| 10 字自动换行 | 输入时每 10 字自动断行，谱面同步 |
| 麦克风试音 | 本机 YIN 基频检测，墨线叠加五线谱，按调形评分 |
| 打印 / PDF | 导出稿去掉字间竖线与卡片边框 |
| 诗画演示 | 单句循环、渐显渐隐、上下浮动、中节印章 |
| 响应式 | 桌面双栏、手机单栏，页脚含支持单位 |

内置例句：`九声例字`、`粤语口语`、`陋室铭`、`四声对比`、`三声连读`、`静夜思`。其中《陋室铭》点击后默认进入粤语模式。

---

## 预览

<p align="center">
  <img src="预览-手机.jpg" alt="手机端：输入、谱面与支持单位" width="34%">
  <img src="预览-中节.jpg" alt="演示：原调、试读与中节印章" width="62%">
</p>

<p align="center">
  <img src="预览-导出.jpg" alt="打印/PDF 导出：字与字之间没有分割竖线" width="72%">
</p>

---

## 快速开始

### 直接打开

双击 `粤谱.html` 即可阅读、交互与打印。麦克风试音建议通过 `localhost` 或 HTTPS 访问。

### 本地服务器（推荐）

```bash
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/粤谱.html
```

首次打开需要联网加载 `pinyin-pro`、`to-jyutping` 与 Google Fonts；断网时会回落到系统字体，注音库不可用时演示仍可显示，但自动注音会停止。

---

## 使用

1. 在「题字」框输入或粘贴中文；每 **10 字**自动换行，也可手动换行。
2. 选择 **粤语 / 普通 / 粤普**；切换 1/4/5 声的调值。
3. 「逐字卡片」「三声变调」「调值标签」可随时开关。
4. 点「开始试音」按第一行跟读；点「打印 / 存 PDF」导出。

---

## 声调表

### 粤语九声（默认值）

| 调类 | 调值 | 例字 | 走向 |
| --- | --- | --- | --- |
| 1 阴平 | 55（可选 53） | 诗 | 高平 |
| 2 阴上 | 35 | 史 | 中升 |
| 3 阴去 | 33 | 试 | 中平 |
| 4 阳平 | 21（可选 11） | 时 | 低降 |
| 5 阳上 | 23（可选 13） | 市 | 低升 |
| 6 阳去 | 22 | 事 | 低平 |
| 7 阴入 | 5 | 色 | 短促高 |
| 8 中入 | 3 | 锡 | 短促中 |
| 9 阳入 | 2 | 食 | 短促低 |

### 普通话四声

| 调类 | 调值 | 例字 | 走向 |
| --- | --- | --- | --- |
| 1 阴平 | 55 | 妈 | 高平 |
| 2 阳平 | 35 | 麻 | 中升 |
| 3 上声 | 214 | 马 | 降升 |
| 4 去声 | 51 | 骂 | 全降 |

调值不是绝对音高，而是五度标记法中的相对高度；页面纵轴固定为 1–5 度。粤普对照时，普通话在上、粤语在下，便于比较同一句的调形差异。

---

## 麦克风试音

- **本机分析**：AudioContext + AnalyserNode，YIN 基频检测；不录音、不上传、不保存音频。
- **跟读对象**：当前第一行；速度可选慢/中/快。
- **评分**：每个字按音高轮廓与目标调形的贴合度给出「妙 / 佳 / 可 / 失」，最后汇总 S/A/B/C/D 与分数。
- **环境**：安静环境、单人朗读、麦克风靠近嘴部；手机请用 HTTPS 或 localhost。
- **限制**：清浊音、气声、环境噪声、个人音域都会影响检测；分数只用于练习反馈，不是声学评测。

---

## 打印 / PDF

点「打印 / 存 PDF」会隐藏输入区、试音台、演示与页脚，只保留谱面。导出稿：

- 去掉字与字之间的竖向界行；
- 去掉逐字卡片在打印时的边框、底色与行间虚线；
- 保留五线谱、调形、调值标签与拼音/粤拼。

屏幕编辑态仍保留字间分隔线，便于定位；被去掉的只是打印/PDF 导出稿里的竖线。

---

## 诗画演示

右上角的单句演示使用「水不在深，有龍則靈。」：

- 文字、粤拼、调形、试读线依次渐显渐隐；
- 整块演示（含边框）做上下 5px 的缓慢浮动；
- 扫描线 1.9 秒走完，墨色「试读」叠在彩色「原调」上；
- 落一枚 **「中节」** 印章（46×46，双框，盖章下压回弹）；
- 停一拍后自动循环，无重播按钮、无标题。

演示放在页面顶部右侧，移动端自动落到标语下方。墨色试读线是程序生成的模拟曲线，不是真人录音。

---

## 技术栈

| 部分 | 实现 |
| --- | --- |
| 载体 | 单文件 `粤谱.html`：内联 CSS / JavaScript，无框架、无构建 |
| 注音 | [pinyin-pro 3.29.5](https://www.npmjs.com/package/pinyin-pro)（普通话） + [to-jyutping 3.1.1](https://www.npmjs.com/package/to-jyutping)（粤语） |
| 谱面 | SVG 五线谱 + CSS 调形/动画 + 打印样式 |
| 试音 | Web Audio API、AnalyserNode、YIN 基频检测 |
| 字体 | Noto Serif SC、Ma Shan Zheng、JetBrains Mono（Google Fonts） |
| 版式 | CSS Grid / Flex、`clamp()` 响应式、`prefers-reduced-motion` |
| 资源 | 支持单位 logo 以 base64 内嵌，保持单文件分发 |

---

## 文件结构

```text
.
├── 粤谱.html          # 应用本体（单文件）
├── README.md
├── 预览-桌面.jpg
├── 预览-手机.jpg
├── 预览-中节.jpg
├── 预览-导出.jpg
└── 预览-页脚.jpg
```

---

## GitHub Pages

1. 把 `粤谱.html` 与预览图推到仓库根目录。
2. 在仓库 **Settings → Pages** 选择 `main` 分支、`/` 目录。
3. 由于入口文件名是中文，建议复制为 `index.html`，或添加一个跳转页：

```html
<!doctype html>
<html lang="zh-CN">
<meta charset="utf-8">
<title>粤谱 · Canto Score</title>
<meta http-equiv="refresh" content="0; url=./粤谱.html">
<a href="./粤谱.html">进入粤谱</a>
</html>
```

GitHub Pages 提供 HTTPS，手机上的麦克风试音可以直接使用。

---

## 浏览器与已知限制

- 推荐 Chrome / Edge / Safari / Firefox 近两年版本；移动端 iOS Safari 与 Android Chrome 均可。
- 麦克风需要 HTTPS 或 localhost；首次使用需授权。
- 页面依赖 CDN（拼音库与字体），首次打开需联网；完全离线可把依赖下载到本地。
- 拼音/粤拼由第三方库生成，多音字、文白读与个别专名需要人工复核。
- 试音分数受环境噪声、设备与个人音域影响，仅作练习反馈。
- 演示中的墨色「试读」是模拟曲线，不是实际录音。

---

## 贡献

欢迎通过 Issue / PR 反馈：

- 注音、调值或多音字问题，请附上原句与期望读音；
- 试音评分问题，请说明设备、浏览器与环境；
- 保持 `粤谱.html` 单文件可分发，不引入构建步骤；
- 改动谱面/打印样式时，请同时检查桌面、手机和打印预览。

---

## 致谢与许可

- 普通话拼音：[pinyin-pro](https://github.com/zh-lx/pinyin-pro)（MIT）
- 粤语拼音：[to-jyutping](https://github.com/CanCLID/to-jyutping)（BSD-2-Clause）
- 字体：Noto Serif SC、Ma Shan Zheng、JetBrains Mono（SIL Open Font License）
- 页面代码与视觉设计：粤谱 / Canto Score
- 支持单位 logo 版权归香港理工大学与 MICRO FUND 所有，仅用于本项目页脚署名

本项目当前未附独立开源许可证；如需转载、商用或二次分发，请先通过 Issue 联系。第三方依赖按各自许可证使用。

---

## 支持单位

<p align="center">
  <img src="预览-页脚.jpg" alt="支持单位：香港理工大学、MICRO FUND 2026-27 COHORT 1、Semi-Final Winners Category A" width="100%">
</p>

- 香港理工大学 The Hong Kong Polytechnic University
- MICRO FUND 2026-27 COHORT 1
- Semi-Final Winners Category A

感谢以上单位对本项目的支持。

---

## 联系

- 官网 / 在线体验：[www.CantoScore.com](https://www.CantoScore.com)
- 问题与建议：在本仓库提交 Issue

<div align="center">
  <sub>粤谱 · Canto Score · 让声调被看见</sub>
</div>
