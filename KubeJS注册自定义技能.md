# 概述

Made-In-Abyss Mod 提供了与 KubeJS 的深度集成功能，允许玩家通过 JavaScript 脚本自定义技能系统，本指南将详细介绍如何使用 KubeJS 创建和管理自定义技能。

# 指南

### 文件格式
使用 `.js` 扩展名的 JavaScript 文件。

在您的 KubeJS 实例中，将注册类的脚本文件放置在以下目录：`kubejs/startup_scripts/`

每个技能都需要通过 `StartupEvents.registry()` 进行注册。

使用 `event.create()` 方法创建技能物品，第一个参数为物品ID，第二个参数必须为 `'skill'`。

```javascript
StartupEvents.registry('item', event => {
    // 在此处注册所有自定义技能
    event.create('your_mod_id:skill_id', 'skill')
        // 在此处链式调用配置方法
        .displayName('技能名称'); // 设置显示名称
        // 默认组合键: ↓←→
        // 默认等级: D
        // 默认冷却: 300 ticks（15秒）
});
```

### 可用配置方法

方法名 | 参数 | 必须 | 描述 | 默认值
-------|------|------|------|-------
.combo() | 回调函数 `.up().down().left().right()..number()` | ❌ | 设置技能触发组合键 `和.comboInt()冲突` | .down().left().right()
.comboInt() | 数字序列 `0-3, 0=Up, 1=Down, 2=Left, 3=Right` | ❌ | 设置技能触发组合键 `和.combo()冲突` | 1, 2, 3
.grade() | 字符串 `'S','A','B','C','D'` | ❌ | 设置技能等级 `类似原版的稀有度` | 'D'
.cooldown() | 数字 `tick` | ❌ | 设置冷却时间 `20tick=1秒` | 300

## 代码示例

示例 1: 基础自定义技能
```javascript
StartupEvents.registry('item', event => {
    event.create('custom_skill', 'skill')
        .comboInt(0, 3, 1, 1, 1)         // ↑→↓↓↓
        .grade('A')                      // A等级
        .cooldown(500)                   // 500 ticks （25秒）
        .displayName('Custom Skill')
        .tooltip('这是一个自定义技能');
});
```

示例 2: combo的用法 

`与.comboInt()冲突`
```javascript
StartupEvents.registry('item', event => {
    event.create('mia:advanced_skill', 'skill')
        .combo((c) => {
            c.up().down().left().right();
        })
        .displayName('Advanced Skill')
});
```

示例 3: combo的number用法

 `和comboInt类似`
```javascript
StartupEvents.registry('item', event => {
    event.create('mia:ultimate_skill', 'skill')
        .combo((c) => {
            c.number(0,3,1,1,1);
        })
        .displayName('Ultimate Skill')
});
```

## 添加Tag
这是关键一步！ 要使技能能够被玩家装备和使用，必须将其添加到 `curios:artifact` 标签中。

1. 在 KubeJS 文件夹中，找到并进入 `kubejs/server_scripts/` 目录。

2. 创建一个新的 `.js` 文件，例如 `add_item_tags.js`。

3. 使用以下代码为你的技能添加标签：

```javascript
ServerEvents.tags('item', event => {
  event.add('curios:artifact', 'mia:default_skill')
  event.add('curios:artifact', 'mia:custom_skill')
  event.add('curios:artifact', 'mia:advanced_skill')
  event.add('curios:artifact', 'mia:ultimate_skill')
})
```