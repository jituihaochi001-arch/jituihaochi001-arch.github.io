---
title: 寻烽客
published: 2026-12-07
description: 单机塔防 × 东方山海魔幻 × 明代海防。唤醒永强滨海食材化作水土灵塔，操控古水闸，守住永昌堡的水陆防线。
aiPolished: false
image: /assets/images/jitui/xunfengke-cover.webp
imageColor: "#e7a63e"
tags: ["Godot", "GDScript", "塔防", "国风", "关卡设计"]
category: 游戏
comment: false
---

## 游戏简介

《寻烽客》是一款单机塔防 × 东方山海魔幻 × 明代海防题材的短篇 demo。玩家扮演来自近未来的「时空观测者」，在数字化扫描温州永昌堡时被卷入历史记忆夹层。主角没有攻击能力，只能唤醒永强滨海食材化作水土灵塔、切换灵塔的科技形态，并操控古水闸，守住古堡的水陆防线。

这是 2026 开源游戏开发大赛的参赛版本，包含 4 关可完整游玩的塔防流程。

## 核心玩法

- **四种食材灵塔**：茭白箭塔负责远程单体输出，青蟹壁垒塔近身钳击并阻挡敌人，蛏子水刃只伏在水路造成高额伤害，杨梅爆弹塔用火球处理成片敌群。
- **手环扫描**：消耗 20 能量，在「国风食材」与「未来科技」两种形态间切换，改变攻击方式与数值。
- **水闸控河**：走到水闸旁按 E 关闸困敌，攒一波舟寇后再开闸泄洪冲散船队。
- **水陆双线**：第 2～4 关同时有陆路步兵与河道舟寇，第 3、4 关加入水陆首领波次。
- **四关流程**：环海门、南水门一、北水门一、水道石塔，通关进度保存在本地。

## 关卡与画面

四关分别围绕纯陆路教学、水闸水路、水陆夹击和紧凑 HUD 下的综合防守展开。界面使用 Noto Sans SC / Noto Serif SC，配合手绘纸张对话框、永小堡表情解说和逐字剧情演出。

![第一关「环海门」实机画面](/assets/images/jitui/xunfengke-level-01.webp)

![第二关「南水门一」实机画面](/assets/images/jitui/xunfengke-level-02.webp)

![第三关「北水门一」实机画面](/assets/images/jitui/xunfengke-level-03.webp)

![第四关「水道石塔」实机画面](/assets/images/jitui/xunfengke-level-04.webp)

## 技术实现

- **工程**：Godot 4.7.2 + GDScript，GL Compatibility 渲染器，1280 × 720 设计分辨率，`canvas_items` 拉伸适配桌面和横屏触控。
- **战斗**：网格塔位、陆路与水路寻路、波次与首领、四种灵塔的独立攻击逻辑（远程、近战、水路双击、范围爆弹），以及灵塔升级和铲除。
- **水闸**：靠近闸门开关，关闸截流困敌、开闸泄洪，和舟寇波次联动。
- **叙事与 UI**：逐字对话、表情切换、纸张对话框、永小堡提示气泡，以及手机安全区域适配。
- **导出修复**：Windows 导出模板里 `AUTOWRAP_WORD` 对中文不换行，改用 `AUTOWRAP_WORD_SMART` + `BREAK_GRAPHEME_BOUND` 测量，解决导出版文本溢出对话框的问题。
- **验证**：`verify_wave_balance.tscn` 可在无头模式下重复跑 16,000+ 项数值与流程检查，并用自动截图脚本输出四关实机画面。

## 项目分工

《寻烽客》由仓库创建者与 ToT-lol 共同完成。我负责整体整合、构建导出与参赛材料整理，并参与程序与关卡调整。

## 关于 AI

美术使用 OpenAI GPT Image、DeepSeek-V3 + Kimi、Seedream 5.5 生成后人工修整；音效由 AI 音频工具生成后剪辑。完整工具、素材来源与许可见仓库 README 的 AIGC 声明与第三方素材表。

## 相关链接

- [AtomGit 源码](https://atomgit.com/cx25410/XunFengKe)
- [Windows 运行包 v1.0.0](https://atomgit.com/cx25410/XunFengKe/releases/tag/v1.0.0)
- [2026 开源游戏开发大赛](https://2026gamejam.osgame.org/)