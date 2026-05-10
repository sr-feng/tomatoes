# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

番茄钟 (Pomodoro Timer) — 一个独立的 HTML/CSS/JS 网页应用，无需构建步骤或依赖项。

## 使用方法

直接在浏览器中打开 `pomodoro.html` 即可使用。

## 架构

`somodoro.html` 包含所有内容（结构、样式、逻辑），约 360 行。三个部分：

- **HTML** — 三个选项卡（专注 25 分钟、短休息 5 分钟、长休息 15 分钟），SVG 圆环进度条，开始/暂停主按钮，重置和跳过辅助按钮，每日番茄计数显示
- **CSS** — CSS 自定义属性（`--color-accent` 等）定义在 `:root` 中，用于统一主题配色；圆形按钮和 SVG 圆环动画
- **JS** — 原生 JavaScript，无框架依赖：
  - `MODES` 对象定义各模式时长
  - 使用 `setInterval` 实现每秒倒计时（`tick` 函数）
  - `ringProgress` SVG 圆通过 `stroke-dashoffset` 动画显示进度
  - 完成提示音使用 Web Audio API 生成 C5-E5-G5 琶音和弦
  - 专注时段完成后自动切换到短休息；休息完成后切回专注模式
