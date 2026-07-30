# 🛠️ Mod Development Guide

## Detailed File Structure

### `.shom` / `.shem` (Item Files)

```json
{
  "userItems": [
    {
      "id": "unique identifier",
      "name": "display name",
      "price": 1,
      "icon": "FontAwesome icon class name",
      "effect": "effect type",
      "desc": "item description",
      "dependencies": ["IDs of dependent items"]
    }
  ],
  "backpack": {},
  "version": "1.0"
}