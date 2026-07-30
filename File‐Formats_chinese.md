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
```
### 效果类型说明
```html
<html>
<body>
<!--StartFragment-->
效果 | 说明 | 示例
-- | -- | --
rest | 增加休息时间 | 休息5分钟
focus | 增加专注时间 | 专注+10分钟
tomato | 奖励番茄币 | 获得2个番茄币
exp | 奖励经验值 | 获得25经验
lootbox | 开箱随机奖励 | 获得随机奖励

<!--EndFragment-->
</body>
</html>
```
---
### 图标获取
- 访问 [FontAwesome 官网](https://fontawesome.com/icons)，搜索你想要的图标，复制类名（例如 fa-gamepad）。
---
### :open_file_folder: 完整模组示例
```json
{
  "userItems": [
    {
      "id": "u_energy_drink",
      "name": "能量饮料",
      "price": 3,
      "icon": "fa-bolt",
      "effect": "focus",
      "desc": "专注时间+10分钟，助你冲刺！",
      "dependencies": []
    }
  ],
  "backpack": {},
  "tasks": [],
  "customTabs": [],
  "version": "1.0"
}