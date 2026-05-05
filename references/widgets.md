# Widgets — schema.json + widget.njk

Every widget lives in `widgets/<widget-name>/` and consists of exactly two files: `schema.json` (editor settings) and `widget.njk` (template).

> Widget folder names: lowercase + digits + dashes only. Examples: `hero-slider`, `product-card`, `faq-section`.

---

## schema.json

```json
{
  "name": "<merchant-facing label>",
  "settings": { /* per-widget editor fields */ },
  "blocks":   { /* repeatable nested settings (optional) */ },
  "presets":  [ { "category": "...", "name": "..." } ]
}
```

`presets` controls how the widget appears in the editor's add-widget menu. **At least one preset is required** for the widget to be addable from the UI.

### Setting types

| `type` | Use for | Extra keys |
|---|---|---|
| `string` | single-line text | — |
| `text` | multi-line / HTML — render with `\| safe` | — |
| `number` | numeric input | `min`, `max`, `step` |
| `boolean` | toggle | — |
| `color` | color picker | — |
| `select` | dropdown | `options: [{value, label}]` |
| `range` | slider | `min`, `max`, `step`, `unit` |
| `media` | image / file upload — value has `.fileUrl` | — |
| `menu` | site menu picker — `default` must be `'header-menu'` or `'footer-menu'` | — |
| `products` | product picker — value is array with `_id, title, slug, images[], pricing.{price,compareAtPrice}, ...` | — |
| `collections` | category picker — value is array with `_id, title, handle, image.fileUrl` | — |
| `css` | CSS code editor | — |
| `javascript` | JS code editor | — |

Every field needs `type`, `label`, and (almost always) `default`.

### Example — full schema with blocks and presets

```json
{
  "name": "الأسئلة الشائعة",
  "settings": {
    "title": {
      "type": "string",
      "label": "العنوان",
      "default": "الأسئلة الشائعة"
    },
    "background_color": {
      "type": "color",
      "label": "لون الخلفية",
      "default": "#FFFFFF"
    },
    "columns": {
      "type": "select",
      "label": "عدد الأعمدة",
      "default": "1",
      "options": [
        { "value": "1", "label": "عمود واحد" },
        { "value": "2", "label": "عمودان" }
      ]
    }
  },
  "blocks": {
    "question": {
      "name": "سؤال",
      "settings": {
        "question": { "type": "string", "label": "السؤال" },
        "answer":   { "type": "text",   "label": "الإجابة" }
      }
    }
  },
  "presets": [
    { "category": "عام", "name": "الأسئلة الشائعة" }
  ]
}
```

---

## widget.njk

```njk
{# Defaults — schema defaults aren't always populated when page JSON omits a key. #}
{% set title       = widget.data.title       | default('') %}
{% set bg          = widget.data.background_color | default('#FFFFFF') %}
{% set columns     = widget.data.columns     | default('1') %}
{% set blocks      = widget.blocks           | default([]) %}

<section class="py-12" style="background-color: {{ bg }};">
  <div class="container mx-auto px-4">
    {% if title %}<h2 class="text-2xl font-bold mb-8 text-center">{{ title }}</h2>{% endif %}

    <div class="grid {% if columns == '2' %}md:grid-cols-2{% else %}grid-cols-1{% endif %} gap-4 max-w-3xl mx-auto">
      {% for block in blocks %}
        <div class="border rounded-lg" x-data="{ open: false }">
          <button @click="open = !open"
                  class="w-full flex items-center justify-between p-4 text-start font-medium">
            <span>{{ block.settings.question }}</span>
            <svg class="w-5 h-5 transition-transform rtl:rotate-180"
                 :class="{ 'rotate-180': open }"
                 fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <div x-show="open" x-collapse class="px-4 pb-4 text-gray-600">
            {{ block.settings.answer | safe }}
          </div>
        </div>
      {% endfor %}
    </div>
  </div>
</section>
```

### Required patterns

1. **Default every setting**: `widget.data.X | default(...)`
2. **Default blocks to `[]`**: `{% set blocks = widget.blocks | default([]) %}`
3. **Use translations** for any user-visible text: `{{t('...')}}`
4. **Format prices** with `| money`
5. **`text` schema fields** → render with `| safe`
6. **RTL-safe** styling — `text-start` / `text-end`, `ms-*` / `me-*`, `rtl:rotate-180`, `flex-row-reverse rtl:flex-row` only when intentional

---

## Using `widget.data.products` and `widget.data.collections`

When schema has `"type": "products"`, the value is an array of product objects:

```js
[
  {
    _id: "697b196df00862d42edd51dd",
    title: "...",
    handle: "...",        // canonical
    slug: "...",          // legacy alias — same value
    description: "...",
    quantity: 50,
    status: "active",
    images: [{ fileUrl: "..." }],
    collections: [],
    pricing: { price: 120, compareAtPrice: 150 },
    averageRating: 0,
    reviewsCount: 0,
    options: []
  }
]
```

```njk
{% for product in widget.data.products %}
  <a href="/products/{{ product.handle | default(product.slug) }}">
    {% if product.images | length %}
      <img src="{{ product.images[0].fileUrl }}" alt="{{ product.title }}">
    {% endif %}
    <h3>{{ product.title }}</h3>
    <p>{{ product.pricing.price | money }}</p>
    {% if product.pricing.compareAtPrice and product.pricing.compareAtPrice > product.pricing.price %}
      <del>{{ product.pricing.compareAtPrice | money }}</del>
    {% endif %}
  </a>
{% endfor %}
```

For `"type": "collections"`:

```njk
{% for collection in widget.data.collections %}
  <a href="/collections/{{ collection.handle }}">
    <img src="{{ collection.image.fileUrl }}" alt="{{ collection.title }}">
    <h3>{{ collection.title }}</h3>
  </a>
{% endfor %}
```

---

## Using `widget.data.menu`

A menu picker returns a flat array of items:

```njk
{% for item in widget.data.main_menu %}
  <a href="{{ item.url | default('#') }}">{{ item.title }}</a>
{% endfor %}
```

The `default` of a `menu` field must be `'header-menu'` or `'footer-menu'`.

---

## Naming conventions in existing themes

| Style | Used for |
|---|---|
| `snake_case` | settings keys (`show_button`, `card_image_ratio`) |
| `camelCase` | global theme settings (`primaryColor`, `fontArabic`) |
| Arabic | merchant-facing `label` / `name` (most existing themes are Arabic-first) |

When adding a widget to a theme, **mirror the conventions of the existing widgets** — don't introduce a new style.

---

## Scaffolding

```bash
qumra generate widget <name>
# creates widgets/<name>/schema.json + widget.njk
```
