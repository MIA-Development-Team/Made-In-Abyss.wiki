# 概述

Made-In-Abyss Mod 提供了与 KubeJS 的深度集成功能，允许玩家通过 JavaScript 脚本自定义技能系统。本指南将详细介绍如何使用 KubeJS 创建和管理自定义技能。

# 指南

### 文件格式
使用 `.js` 扩展名的 JavaScript 文件。

在您的 KubeJS 实例中，将服务端类的脚本文件放置在以下目录：`kubejs/server_scripts/`

技能需要通过 `MiaSkillEvents.triggered` 进行触发：

```javascript
MiaSkillEvents.triggered(event => {
    // 技能能力将在此处编写 
});
```

## 代码示例
```javascript
MiaSkillEvents.triggered(event => {
  if (event.itemId === 'mia:default_skill') {
    event.player.tell(`${event.getPlayer()}`)
    event.player.tell(`${event.getItemId()}`)
  }

  if (event.itemId === 'mia:custom_skill') {
    event.player.tell('技能触发了!')
  }

  if (event.itemId === 'mia:advanced_skill') {
    event.player.tell('高级技能触发了!')
  }

  if (event.itemId === 'mia:ultimate_skill') {
    event.player.tell('终极技能触发了!')
  }
})
```