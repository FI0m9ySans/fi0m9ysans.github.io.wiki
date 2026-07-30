## Detailed File Structure

### `.shom` / `.shem` (Item Files)

```json
{
  "userItems": [
    {
      "id": "Unique identifier",
      "name": "Display name",
      "price": 1,
      "icon": "FontAwesome icon class name",
      "effect": "Effect type",
      "desc": "Item description",
      "dependencies": ["Dependent item ID"]
    }
  ],
  "backpack": {},
  "version": "1.0"
}
```
### Effect Type Description
```html
<html>
<body>
<!--StartFragment-->
Effect | Description | Example
-- | -- | --
rest | Increases rest time | Rest +5 minutes
focus | Increases focus time | Focus +10 minutes
tomato | Rewards Tomato Coins | Get 2 Tomato Coins
exp | Rewards EXP | Get 25 EXP
lootbox | Random lootbox reward | Get a random reward

<!--EndFragment-->
</body>
</html>
```
---
### Getting Icons
- Visit the [FontAwesome official website](https://fontawesome.com/icons), search for the icon you want, and copy its class name (e.g., `fa-gamepad`).
---
### :open_file_folder:Complete Mod Example
```json
{
  "userItems": [
    {
      "id": "u_energy_drink",
      "name": "Energy Drink",
      "price": 3,
      "icon": "fa-bolt",
      "effect": "focus",
      "desc": "Focus time +10 minutes, helps you power through!",
      "dependencies": []
    }
  ],
  "backpack": {},
  "tasks": [],
  "customTabs": [],
  "version": "1.0"
}
```