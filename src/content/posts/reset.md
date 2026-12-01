---
title: 副本管理员的日常 · RESET
published: 2026-12-01
description: 一款网页叙事解谜游戏。在《再见之前》中，玩家走访医院、公寓与实验室，通过搜证和海龟汤式问询复核一起生命维持终止事件。
aiPolished: false
image: /assets/images/jitui/reset-hospital.webp
imageColor: "#59647d"
video: /assets/videos/reset-demo.mp4
tags: ["TypeScript", "叙事解谜", "AI 问询"]
category: 游戏
comment: false
---

<a href="https://reset-v13.rth1.xyz/" target="_blank" rel="noopener noreferrer" data-no-swup>在线试玩《再见之前》 ↗</a>

## 游戏简介

《副本管理员的日常》是一款设定在人类与 AI 共存世界中的叙事解谜游戏。玩家以管理员身份进入异常副本，搜集证据、还原事件并完成复核。

首个副本《再见之前》从一段医院监控开始。一名男子亲手关闭了妻子的生命维持设备。玩家受命调查这起事件，在医院、公寓和实验室找出录影之外的证据，判断设备关闭是否合规。

![RESET 的研究所主界面与《再见之前》入口](/assets/images/jitui/reset-menu.webp)

## 核心玩法

- **场景搜证**：调查病房档案、生活物证与实验记录，把证据收进线索背包。
- **海龟汤问询**：选择问题或自由提问。NPC 从各自的经历和掌握的信息出发，用符合人设的台词表达「是」「不是」或「无关」。
- **提交汤底**：用推理板核对证词与物证，再写下对事件的完整解释。通关后还可以回答一个开放问题，为故事留下自己的理解。

## 实现与体验

项目使用 TypeScript、Vite 和 Canvas 实现分层场景、角色移动与点击寻路。问询会结合角色的知情范围和玩家已经取得的证据，程序负责校验回复涉及的剧情事实，并判定调查进度和通关结果。AI 可辅助理解玩家的自由提问，留空模型配置也可以游玩。

电脑浏览器可直接打开试玩链接。手机请横屏，支持触控移动和双指缩放。
