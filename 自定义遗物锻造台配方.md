## 概述
本教程将指导你如何为 Made-In-Abyss 模组创建自定义的遗物锻造配方。

## 文件位置
在 `data/modId/recipe/artifact_smithing/` 文件夹中创建 JSON 文件：
`data/modId/recipe/artifact_smithing/你的配方ID.json`

_注意：本文不会教你如何创建数据包，创建数据包可以参考[这里](https://zh.minecraft.wiki/w/数据包)_



## 配方格式

### 基本结构
```json
{
  "type": "mia:artifact_smithing",
  "amount": 0.5,
  "artifact": {
    "tag": "mia:enhanceable_artifact"
  },
  "attribute": "minecraft:generic.attack_damage",
  "material": {
    "count": 1,
    "id": "minecraft:diamond"
  },
  "operation": "add_multiplied_base"
}
```
## 参数说明
### 必需参数
`type` (字符串)：必须为 `"mia:artifact_smithing"`

`amount` (数字)：增强的数值大小

`attribute` (字符串)：要增强的属性ID

`operation` (字符串)：属性操作类型

`material` (对象)：锻造材料

`artifact` (对象)：目标遗物

### material
```json
"material": {
  "count": 1,
  "id": "minecraft:diamond"
}
```
### artifact
```json
"artifact": {
  "tag": "mia:enhanceable_artifact"
}
```