# ❓ FAQ

## Q: How to get the item ID?

A: After importing a mod, you can view the item ID by clicking the "Edit" button in the shop.

---

## Q: Why is my mod not showing up after import?

A: Please check:
- Whether the JSON format is correct (use a JSON validator)
- Whether the file extension is correct (`.shom` / `.zid` / `.taem`)
- Whether the required fields are included (`id`, `name`, `price`, etc.)

---

## Q: How to make a mod depend on another mod?

A: Fill in the IDs of the dependent items in the `dependencies` array:
```json
"dependencies": ["u_battery", "u_charger"]
```
---
## Q: Why aren't the scripts in the custom tabs running?
- A: Due to security restrictions, `<script>` tags inserted via `innerHTML` will not execute automatically. You need to modify the application code to manually execute the scripts in the `renderCustomTabs` function. Alternatively, you can use inline events (such as `onclick`).
---
## Q: How to update an installed mod?
- A: Currently, you need to manually uninstall the old version and then install the new one. The "Uninstall" feature in the Mod Management Panel can clear the old data.