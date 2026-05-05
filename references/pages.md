# Pages — `pages/*.json`

Each route is a JSON file in `pages/`. The file lists which widgets render and with what settings/blocks. The merchant can reorder/add/remove widgets in Theme Editor as long as the page allows it.

---

## File names → routes

| File | Route / context | Auto-available variables |
|---|---|---|
| `index.json` | `/` (homepage) | — |
| `product.json` | `/products/<handle>` | `product` |
| `collection.json` | `/collections/<handle>` | `collection` |
| `collections.json` | `/collections` (all categories) | — |
| `cart.json` | `/cart` | `cart` (always available) |
| `wishlist.json` | `/wishlist` | `wishlist` (always available) |
| `search.json` | `/search` | `search` (results) |
| `blog.json` | single blog | — |
| `blogs.json` | all blogs | — |
| `article.json` | single article | `article` |
| `page.json` | static pages | `page` |
| `404.json` | not found | — |
| `shop.json` | shop / products listing | — |

---

## Page JSON shape

```json
{
  "layout": "layout",
  "title": "Optional SEO title",
  "allowAdd": true,
  "allowRemove": true,
  "allowReorder": true,
  "widgets": [ /* ordered list of widget instances */ ]
}
```

| Key | Required | Notes |
|---|---|---|
| `layout` | yes | Name of file in `layouts/` (without `.njk`). Usually `"layout"`. |
| `title` | no | SEO title fallback |
| `allowAdd` / `allowRemove` / `allowReorder` | no | Default `true`. Set to `false` to lock the structure for merchants. |
| `widgets` | yes | Ordered array of widget instances (see below) |

---

## Widget instance shape

```json
{
  "name":     "اسم يظهر في Theme Editor",
  "widget":   "<folder name from widgets/>",
  "settings": { /* values for fields defined in schema.json */ },
  "blocks":   [ /* if widget supports blocks */ ]
}
```

| Key | Required | Notes |
|---|---|---|
| `name` | **yes** | Editor label — must be **unique within this page**. The merchant sees this in Theme Editor. Omitting it breaks the editor. |
| `widget` | **yes** | Folder name in `widgets/`, e.g. `"hero-slider"` |
| `settings` | no | Overrides for schema defaults |
| `blocks` | no | Repeatable instances, see below |

---

## Block shape (inside `blocks: [...]`)

```json
{
  "name":     "اسم يظهر في Theme Editor",
  "block":    "<block type from schema.json>",
  "settings": { /* values for the block's settings */ }
}
```

> ⚠️ Common mistakes:
> - Using `"type"` instead of `"block"` — **only `"block"` is correct**.
> - Forgetting `"name"` on a block — required.
> - Using a `"block"` value that doesn't match a key in the widget's `schema.json → blocks`.

The merchant sees a tree like:

```
📄 Home page
└── 🔲 سلايدر الصفحة الرئيسية      ← widget.name
    ├── 📌 شريحة العروض            ← block.name
    └── 📌 شريحة المجموعة الجديدة   ← block.name
```

---

## Full example: `index.json`

```json
{
  "layout": "layout",
  "allowAdd": true,
  "allowRemove": true,
  "allowReorder": true,
  "widgets": [
    {
      "name": "شريط الإعلانات",
      "widget": "announcement-bar",
      "settings": {
        "bg_color": "#001F3F",
        "text_color": "#FFFFFF",
        "dismissible": true
      },
      "blocks": [
        {
          "name": "إعلان 1",
          "block": "message",
          "settings": { "text": "شحن مجاني للطلبات فوق 500 ريال", "link": "" }
        }
      ]
    },
    {
      "name": "القسم الرئيسي",
      "widget": "hero-section",
      "settings": {
        "title": "حلول أعمال متكاملة",
        "subtitle": "منتجات وخدمات احترافية",
        "button_text": "تصفح المنتجات",
        "button_url": "/products"
      }
    },
    {
      "name": "المنتجات المميزة",
      "widget": "featured-products",
      "settings": {
        "title": "منتجات مميزة",
        "layout": "grid",
        "columns_desktop": "4",
        "columns_mobile": "2"
      }
    },
    {
      "name": "الأسئلة الشائعة",
      "widget": "faq-accordion",
      "settings": { "title": "الأسئلة الشائعة" },
      "blocks": [
        {
          "name": "طرق الدفع",
          "block": "question",
          "settings": {
            "question": "ما هي طرق الدفع؟",
            "answer": "نقبل الدفع عند الاستلام وبطاقات الائتمان."
          }
        },
        {
          "name": "وقت التوصيل",
          "block": "question",
          "settings": { "question": "كم يستغرق التوصيل؟", "answer": "2-5 أيام عمل." }
        }
      ]
    }
  ]
}
```

---

## Templates (`templates/header.json`, `templates/footer.json`)

Same shape as a page (`widgets: [...]`), but rendered via `{% template "header" %}` / `{% template "footer" %}` from the layout, not via `{% content %}`. The same widget can be used in both pages and templates.

```json
{
  "title": "Header Group",
  "allowAdd": true,
  "allowRemove": true,
  "allowReorder": true,
  "widgets": [
    {
      "name": "شريط الإعلانات",
      "widget": "announcement-bar",
      "settings": { "text": "شحن مجاني" }
    },
    {
      "name": "الهيدر الرئيسي",
      "widget": "header",
      "settings": { "show_search": true, "show_cart": true, "sticky": true }
    }
  ]
}
```
