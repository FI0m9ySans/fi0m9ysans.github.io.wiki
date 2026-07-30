# 🛠️ 模组开发指南

## 文件结构详解

### `.shom` / `.shem`（商品文件）

```json
{
  "userItems": [
    {
      "id": "唯一标识符",
      "name": "显示名称",
      "price": 1,
      "icon": "FontAwesome 图标类名",
      "effect": "效果类型",
      "desc": "商品描述",
      "dependencies": ["依赖的物品ID"]
    }
  ],
  "backpack": {},
  "version": "1.0"
}