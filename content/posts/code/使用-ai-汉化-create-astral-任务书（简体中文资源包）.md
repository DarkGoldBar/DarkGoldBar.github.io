---
title: '使用 AI 汉化 Create: Astral 任务书（简体中文资源包）'
date: 2026-12-29T23:30:00+08:00
draft: false
description: 使用 GPT-6.2 Sol 和 ChatGPT CLI 汉化机械动力：星界 FTB Quests 任务书，提供独立简体中文资源包下载。
featuredImage: https://github.com/DarkGoldBar/DarkGoldBar.github.io/blob/main/content/posts/code/static/images/code/qr-code-20261229-233146.png?raw=true
tags:
  - Minecraft
  - AI
categories:
  - 代码笔记
author: Darkgoldbar
authorLink: mailto:github-issues@example.invalid
---

这次用 GPT-6.2 Sol 和 ChatGPT CLI 对 Create: Astral（机械动力：星界）的 FTB Quests 任务书进行了简体中文汉化，制作成独立资源包，不需要修改整合包原有的 SNBT 任务文件。

## 汉化过程

- 模型：GPT-6.2 Sol
- 工具：ChatGPT CLI
- 对象：Create: Astral v2.1.5b（Minecraft 1.18.2）
- 翻译数量：2,661 条

提示词的核心要求（整理版）：

> 仅翻译英文语言文件中已经存在翻译键的任务文本，保留原有键名。结合 Minecraft、机械动力及整合包的游戏语境，使用自然、准确的简体中文；保留颜色格式代码、链接和其他有意义的标记。跳过缺少英文原文的键，不修改 SNBT，也不调用外部翻译 API。

通过 CLI 读取英文语言文件，利用模型生成对应的 `zh_cn.json`，检查翻译键与格式后，打包成 Minecraft 资源包。其中 1 个缺少英文原文的键被跳过，直接写在 SNBT 中的英文仍保留。压缩包结构已校验，尚未进行完整的游戏内实测。

## 下载及使用

**[下载 Create-Astral-Quests-zh_CN.zip](https://heigo.cc/images/Create-Astral-Quests-zh_CN.zip)**（约 85 KB）

1. 将 ZIP 文件直接放入 Create: Astral 游戏实例的 `resourcepacks` 文件夹，无需解压。
2. 在 Minecraft 的「选项 → 资源包」中启用该资源包。
3. 游戏语言选择简体中文，打开任务书即可查看翻译。

这是一个非官方的 AI 辅助汉化包，部分术语或未覆盖的任务文本可能仍需后续修订。

## 问题反馈

如果发现漏译、术语错误或其他问题，请通过 [GitHub Issues](https://github.com/DarkGoldBar/DarkGoldBar.github.io/issues) 提交反馈，注明整合包版本、任务名称及相关截图。作者邮箱仅为后台必填占位，不接收邮件。
