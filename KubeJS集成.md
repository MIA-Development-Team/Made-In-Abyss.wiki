# KubeJS 集成指南

## 概述

Made-In-Abyss Mod 提供了与 KubeJS 的深度集成功能，允许玩家通过 JavaScript 脚本自定义技能系统。本指南将详细介绍如何使用 KubeJS 创建和管理自定义技能。

## 快速开始

### 文件位置
在您的 KubeJS 实例中，将脚本文件放置在以下目录：`kubejs/startup_scripts/`

### 文件格式
使用 `.js` 扩展名的 JavaScript 文件。

## 技能创建指南

### 基本结构

每个技能都需要通过 `StartupEvents.registry()` 函数进行注册：

```javascript
StartupEvents.registry('item', event => {
    // 技能注册代码将在此处编写
});