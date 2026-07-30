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
      "name": "My first prop",
      "price": 10,
      "icon": "fas fa-star",
      "effect": "focus",
      "desc": "This is a sample prop",
      "dependencies": []
    }
  ],
  "backpack": {},
  "tasks": [],
  "customTabs": [],
  "version": "1.0"
}