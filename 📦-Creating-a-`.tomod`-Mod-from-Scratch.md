> This tutorial will teach you how to create a `.tomod` mod file for the Pomodoro Clock. You don't need to know programming, just a text editor (like Notepad) and a little patience.

---

## 🔰 What is a `.tomod` file?

`.tomod` is short for **Tomato Mod**. It is essentially a **ZIP archive** containing:

- `mod.json` — The core configuration file (required)
- `pages/` — HTML files for custom tabs (optional)
- `assets/` — Resource files like images and styles (optional)

You can think of it as a "mod pack for the Pomodoro Clock", where a single file can bundle:
- Items
- Tasks
- Custom Tabs
- Images, styles, and scripts

---

## 🛠️ What do you need?

| Tool | Description |
|------|------|
| Text Editor | Notepad, Notepad++, VS Code, etc. |
| ZIP Compression Software | Windows built-in, WinRAR, 7-Zip |
| Pomodoro Clock | For testing the mod (`https://FI0m9ySans.github.io/`) |

---

## 🧱 Step 1: Create the Simplest Mod

### 1. Create the `mod.json` file

Create a new text file on your desktop, name it `mod.json`, open it with Notepad, and paste the following content:

```json
{
  "name": "My First Mod",
  "author": "Your Name",
  "version": "1.0",
  "description": "This is the first mod I made for the Pomodoro Clock!",
  "type": "zid",
  "userItems": [
    {
      "id": "my_first_item",
      "name": "🍅 Tomato Hero",
      "price": 1,
      "icon": "fas fa-apple-alt",
      "effect": "tomato",
      "desc": "Get 10 Tomato Coins!",
      "dependencies": []
    }
  ],
  "tasks": [],
  "customTabs": []
}
```
*(Note: The outer `"version": "1.0"` was removed from the original Chinese text as it was duplicated and invalid in standard JSON structure).*

### 2. Package it as `.tomod`

- Compress `mod.json` into a ZIP file.
- Rename `my_first_mod.zip` to `my_first_mod.tomod`.

### 3. Test it in the Pomodoro Clock

- Open Pomodoro Clock → Store → Import Mod (`.zid / .zod / .tomod`).
- Select `my_first_mod.tomod`.
- After a successful import, you will see "🍅 Tomato Hero" in the store!

---

## 📚 Step 2: Understand the `mod.json` Fields

| Field | Type | Description |
|------|------|------|
| `name` | String | Mod name (displayed in Mod Manager) |
| `author` | String | Author name |
| `version` | String | Version number (e.g., "1.0") |
| `description` | String | Mod description |
| `type` | String | Fixed as `"zid"` |
| `userItems` | Array | List of items |
| `tasks` | Array | List of tasks |
| `customTabs` | Array | List of custom tabs |

### Fields for each item in `userItems`

| Field | Description | Example |
|------|------|------|
| `id` | Unique identifier (must be unique) | `"my_first_item"` |
| `name` | Item name (can contain emojis) | `"🍅 Tomato Hero"` |
| `price` | Price (Tomato Coins) | `1` |
| `icon` | FontAwesome icon class name | `"fas fa-apple-alt"` |
| `effect` | Effect type | `"tomato"` / `"focus"` / `"rest"` / `"exp"` / `"lootbox"` |
| `desc` | Item description | `"Get 10 Tomato Coins!"` |
| `dependencies` | List of dependent item IDs | `[]` |

### Effect Type Description

| Effect | Icon | Description |
|------|------|------|
| `tomato` | 🍅 Tomato Coins | Grants Tomato Coins when used |
| `exp` | ⭐ EXP | Grants EXP when used |
| `focus` | 🎯 Focus Boost | Increases focus time when used |
| `rest` | 🛌 Rest Boost | Increases rest time when used |
| `lootbox` | 🎁 Lootbox | Grants a random reward when used |

---

## 🎯 Step 3: Add a Custom Tab (Advanced)

If you want to add a custom page to your mod (e.g., "About this mod" or "Instructions"), you can do this:

### 3.1 Create `pages/about.html`

Create a `pages/` folder in the same directory as `mod.json`, and create a new `about.html` file inside it with the following content:

```html
<style>
    .mod-about { max-width: 100%; }
    .mod-about h3 { color: var(--primary); }
    .mod-about .info { background: #f8fafc; padding: 16px; border-radius: 12px; }
</style>

<div class="mod-about">
    <h3>📦 My First Mod</h3>
    <div class="info">
        <p><strong>Author:</strong> Your Name</p>
        <p><strong>Version:</strong> 1.0</p>
        <p><strong>Description:</strong> This is the first mod I made for the Pomodoro Clock!</p>
        <p><strong>Contents:</strong></p>
        <ul>
            <li>🍅 Tomato Hero — Get 10 Tomato Coins</li>
        </ul>
    </div>
</div>
```

### 3.2 Add the reference in `mod.json`

```json
"customTabs": [
  {
    "id": "about_mod",
    "name": "📖 About",
    "icon": "fas fa-info-circle",
    "source": "pages/about.html"
  }
]
```

### 3.3 Repackage

Compress `mod.json` and the `pages/` folder together into a ZIP file, rename it to `.tomod`, and import it.

---

## 🧩 Step 4: Load External Scripts (New in v4.2)

> Starting from Pomodoro Clock v4.2, mods can load external JavaScript files using the `scripts` field in `mod.json`.

### 4.1 Add `scripts` to `mod.json`

```json
{
  "name": "My Mod",
  "version": "1.0",
  "scripts": ["lib/utils.js", "https://cdn.example.com/api.js"],
  "userItems": [...]
}
```

- **Relative paths** (e.g., `lib/utils.js`) are loaded from the `.tomod` archive.
- **Absolute URLs** (e.g., `https://...`) are loaded from the web via `<script>` tags.

### 4.2 File Structure

```
my_mod.tomod
├── mod.json
├── lib/
│   └── utils.js        ← Loaded as script
├── pages/
│   └── about.html
└── api.js              ← Also can be loaded
```

### 4.3 Example `utils.js`

```javascript
console.log('✅ My mod utilities loaded!');

// Expose a global API
window.MyMod = {
    version: '1.0',
    sayHello: function() { alert('Hello from MyMod!'); }
};
```

### 4.4 Script Execution Order

Scripts are loaded in the order they appear in the `scripts` array. If you need to wait for all scripts, you can listen to the `modScriptsLoaded` event:

```javascript
window.addEventListener('modScriptsLoaded', function(e) {
    console.log('Mod scripts loaded:', e.detail.modName);
});
```

### 4.5 Use Cases

- **API Mods**: Provide public functions for other mods (like `neotomator` does).
- **Logic Mods**: Modify core behavior (e.g., add extra rewards).
- **UI Enhancements**: Add custom interactions.

## 🧩 Step 5: Add Multiple Items

You just need to add multiple objects to the `userItems` array:

```json
"userItems": [
  {
    "id": "item_1",
    "name": "🍅 Tomato Hero",
    "price": 1,
    "icon": "fas fa-apple-alt",
    "effect": "tomato",
    "desc": "Get 10 Tomato Coins!",
    "dependencies": []
  },
  {
    "id": "item_2",
    "name": "🎯 Focus Potion",
    "price": 2,
    "icon": "fas fa-brain",
    "effect": "focus",
    "desc": "Focus time +10 minutes",
    "dependencies": []
  },
  {
    "id": "item_3",
    "name": "🎁 Mystery Chest",
    "price": 5,
    "icon": "fas fa-box",
    "effect": "lootbox",
    "desc": "Get a random reward!",
    "dependencies": []
  }
]
```

---

## 💡 Step 6: FAQ

### Q: Why can't I see the items in the store after importing?
A: Check if the JSON format of `mod.json` is correct (you can use [JSONLint](https://jsonlint.com) to verify), and ensure that each item in the `userItems` array has required fields like `id`, `name`, `price`, etc.

### Q: How do I find FontAwesome icons?
A: Visit the [FontAwesome official website](https://fontawesome.com/icons), search for the icon you want, and copy its class name (e.g., `fa-gamepad`). When using it in the mod, you need to add the `fas fa-` prefix, for example, `"fas fa-gamepad"`.

### Q: Can a mod depend on items from other mods?
A: Yes. Fill in the target item's ID in the `dependencies` field. When using the item, the system will check if the dependent item is in your backpack.

### Q: How do I update a mod?
A: Modify the `version` number in `mod.json`, repackage, and import. The new version will overwrite the old version's data (but user progress will not be lost).

---

## 🎓 Advanced: Use AI to Assist Development

If you are not familiar with JSON syntax, you can ask AI to help you like this:

> "Help me generate a Pomodoro Clock mod containing an item called 'Energy Drink', priced at 3 Tomato Coins, with the effect of adding 10 minutes of focus time, using the `fa-bolt` icon."

The AI will automatically generate standard JSON code, and you just need to copy and paste it.

---

## 📦 Complete Example Mod

You can download a complete example mod from here as a reference:

| File | Description |
|------|------|
| [example.tomod](https://github.com/FI0m9ySans/fi0m9ysans.github.io/blob/main/example_mods/example_en.tomod) | An example mod containing 3 items + 1 custom tab |

---

## 🔗 Related Links

- [Pomodoro Clock](https://FI0m9ySans.github.io/)
- [GitHub Repository](https://github.com/FI0m9ySans/fi0m9ysans.github.io)
- [Submit a Mod](https://github.com/FI0m9ySans/fi0m9ysans.github.io/issues/new/choose)
- [FontAwesome Icon Library](https://fontawesome.com/icons)

---

**🎉 You have learned how to create a `.tomod` mod! Go ahead and create your first mod!**