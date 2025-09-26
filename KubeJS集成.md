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
```
### 创建技能物品

使用 `event.create()` 方法创建技能物品，第一个参数为技能ID，第二个参数固定为 `'skill'`。

### 可用配置方法

方法名 | 参数 | 描述 | 默认值
-------|------|------|-------
.combo() | 数字序列 (0-3) | 设置技能触发组合键 | 1, 2, 3
.grade() | 字符串 ('S','A','B','C','D') | 设置技能等级 | 'D'
.cooldown() | 数字 (tick数) | 设置冷却时间 | 300

### 组合键编码
* `0` = 上 (Up)

* `1` = 下 (Down)

* `2` = 左 (Left)

* `3` = 右 (Right)