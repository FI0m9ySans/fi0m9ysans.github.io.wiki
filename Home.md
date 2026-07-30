# 🍅 Tomato Timer · Mod Development Documentation

Welcome to the Tomato Timer Mod Development Center! Here you’ll find complete guides for mod development and API documentation.

---

## 📌 Quick Navigation

- **[Mod Development Guide](#)** — How to create your own mod
- **[File Format Explanation](#)** — Detailed explanation of `.shom` / `.zid` / `.taem` / `.saop`
- **[Submit a Mod](#)** — How to submit your mod to the global repository
- **[FAQ](#)** — Common questions from developers
- **[Changelog](#)** — Version update history

---

## 🚀 Getting Started

### What is a Mod?

A mod is a JSON file that can add the following to Tomato Timer:
- 🛒 New items (props, equipment)
- 📋 New tasks (challenges, achievements)
- 📑 Custom tabs (notes, stats, links, etc.)

### The Simplest Mod Example

```json
{
  "userItems": [
    {
      "id": "my_first_item",
      "name": "我的第一个道具",
      "price": 10,
      "icon": "fas fa-star",
      "effect": "focus",
      "desc": "这是一个示例道具",
      "dependencies": []
    }
  ],
  "backpack": {},
  "tasks": [],
  "customTabs": [],
  "version": "1.0"
}
------
# 🍅 番茄闹钟 · 模组开发文档

欢迎来到番茄闹钟的模组开发中心！这里提供完整的模组开发指南和 API 文档。

---

## 📌 快速导航

- **[模组开发指南](#)** — 如何创建自己的模组
- **[文件格式说明](#)** — `.shom` / `.zid` / `.taem` / `.saop` 详解
- **[提交模组](#)** — 如何提交模组到全球仓库
- **[常见问题](#)** — 开发者常见问题解答
- **[更新日志](#)** — 版本更新记录

---

## 🚀 快速开始

### 什么是模组？

模组是一个 JSON 文件，可以为番茄闹钟添加：
- 🛒 新商品（道具、装备）
- 📋 新任务（挑战、成就）
- 📑 自定义标签页（笔记、统计、链接等）

### 最简单的模组示例

```json
{
  "userItems": [
    {
      "id": "my_first_item",
      "name": "我的第一个道具",
      "price": 10,
      "icon": "fas fa-star",
      "effect": "focus",
      "desc": "这是一个示例道具",
      "dependencies": []
    }
  ],
  "backpack": {},
  "tasks": [],
  "customTabs": [],
  "version": "1.0"
}