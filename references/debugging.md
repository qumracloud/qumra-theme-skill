# Debugging Qumra themes

When something doesn't render the way you expect, work through these in order. Most issues are one of: a typo in `pages/*.json`, a missing default in `widget.njk`, or a CDN library that wasn't loaded in `layout.njk`.

---

## 1. The widget doesn't appear in Theme Editor's add-widget menu

**Cause:** `schema.json` has no `presets`, or the `presets` entry is malformed.

```json
"presets": [
  { "category": "عام", "name": "البانر الترحيبي" }
]
```

Both `category` and `name` are required. Without `presets`, the widget exists but is invisible in the UI.

---

## 2. The widget renders blank / nothing on the page

Walk through these:

1. **Is the widget in the page JSON?** Check `pages/<page>.json` → `widgets[]`. The `widget` key must match the folder name in `widgets/` exactly (lowercase, dashes).
2. **Does `widget.njk` exist** at `widgets/<name>/widget.njk`? Typo in the filename → silent skip.
3. **Did you wrap blocks?** `{% set blocks = widget.blocks | default([]) %}`. Without the default, the loop crashes on first render and the widget renders empty.
4. **Did you default every setting?** `widget.data.title | default('')`. Schema defaults aren't always populated when page JSON omits the key.
5. **Run `qumra theme dev`** — the terminal prints render errors. Tail the output while you reload the page.

---

## 3. Settings I edited don't show up in Theme Editor

- **`schema.json` is invalid JSON** — the editor falls back to "no settings" silently. Run `cat widgets/<name>/schema.json | python -m json.tool` to validate.
- **You edited `settings/settings-data.json` instead of `settings/settings-schema.json`** — `-data` is the merchant's saved values, `-schema` is the field definitions.
- **You're looking at a cached editor.** Hard-refresh the editor (Cmd/Ctrl+Shift+R).

---

## 4. Translations render as the raw key (e.g. `product.add_to_cart`)

- The key is missing from `locales/<lang>.json` for the active language. Add it to **every** locale file.
- You used `{% t('key') %}` instead of `{{t('key')}}`. The `{% %}` form silently does nothing.
- The key path is wrong — `t('product.add_to_cart')` looks for `product.add_to_cart` (nested), not a flat key called `"product.add_to_cart"`.

---

## 5. Prices render as `244500` instead of `2,445.00 ر.س`

You forgot `| money`. Always:

```njk
{{ product.pricing.price | money }}
{{ cart.totalPrice | money }}
{{ item.totalPrice | money }}
```

Never divide by 100 yourself — `| money` handles the currency, locale, and decimals.

---

## 6. Layout breaks in RTL (Arabic)

- Used `margin-left/right` instead of `margin-inline-start/end` (or `ms-*`/`me-*` in Tailwind).
- Used `text-left` instead of `text-start`.
- Used `left-0` / `right-0` instead of `start-0` / `end-0`.
- Forgot `rtl:rotate-180` on a directional arrow.

Check `<html dir>` is correct in `layouts/layout.njk` — should flip on `localization.language`.

---

## 7. Alpine / Swiper / GLightbox doesn't work

`{% qumra_scripts %}` does NOT include them. Confirm `layouts/layout.njk` loads them manually **before** `{% qumra_scripts %}`:

```njk
<script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/glightbox@3/dist/js/glightbox.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/@alpinejs/collapse@3.x.x/dist/cdn.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

{% qumra_scripts %}
```

Same for CSS in `<head>` (Tailwind, Swiper CSS, GLightbox CSS, Google Fonts).

---

## 8. `CartManager.add(...)` does nothing / errors

- You passed `product.handle` instead of `product._id`. AJAX uses `_id`.
- `assets/main.js` isn't loaded — check `<script src="{{ 'main.js' | assets }}">` is in `layout.njk`.
- The product is out of stock or the variant ID is wrong. Open Network tab → look at the `/ajax/cart/add` response.

---

## 9. Page JSON is rejected on publish

- A widget block uses `"type"` instead of `"block"`. Only `"block"` is correct inside `blocks: [...]`.
- A widget instance is missing `"name"`. Required, must be unique within the page.
- A `"block"` value references a block type that doesn't exist in the widget's `schema.json → blocks`.
- Invalid JSON (trailing comma, unquoted key). Run a JSON formatter.

---

## 10. `qumra theme publish` fails

- You hand-edited `.qumra/qumra.config.json` or `.qumra/file-hashes.json`. Restore from git or run `qumra theme init` again on a fresh clone.
- `themeVersionId` in the config doesn't match what Qumra Cloud has. Pull the latest theme version or run `qumra theme major` to start a new version line.
- Network/auth — re-login through the CLI.

---

## Useful checks during dev

```bash
# Validate every widget schema is valid JSON
for f in widgets/*/schema.json; do echo "$f"; python -m json.tool "$f" > /dev/null || echo "  ❌ INVALID"; done

# Find pages referencing widgets that don't exist
for f in pages/*.json templates/*.json; do
  python -c "
import json, os
data = json.load(open('$f'))
for w in data.get('widgets', []):
  if not os.path.isdir(f\"widgets/{w.get('widget','')}\"):
    print(f\"$f → missing widget: {w.get('widget')}\")
"
done

# Find translation keys used in templates but missing from locales
grep -rohE "\{\{t\('[^']+'\)" widgets/ ui/ layouts/ templates/ \
  | sed -E "s/.*'(.*)'.*/\1/" | sort -u
```

---

## When to read the project's `docs/`

Most production Qumra themes ship a `docs/` folder mirroring the spec at the version they target. If something here disagrees with `docs/<topic>.md` in the theme, **the project docs win** — they reflect the exact runtime that built the theme.
