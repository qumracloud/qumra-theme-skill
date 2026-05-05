# Qumra Cloud Theme — AI Context

> Drop this file into your theme as `.claude/memory/MEMORY.md` (or import the `qumra-theme` skill). It gives any AI assistant a complete picture of the Qumra theming system.

---

## What you're working in

A **Qumra Cloud** e-commerce theme rendered by **Qalab** — a Nunjucks-based templating engine. Themes are developed locally with `@qumra/cli` and published to Qumra Cloud.

| Tech | Use |
|---|---|
| Nunjucks (`.njk`) | Templates |
| Tailwind CSS (CDN) | Utility CSS |
| Alpine.js | Lightweight reactivity |
| Swiper.js | Carousels |
| GLightbox | Lightbox / galleries |
| Tajawal / Poppins | Default Arabic / English fonts |

---

## Project layout

```
.qumra/              # CLI-managed config — don't edit by hand
assets/              # style.css, main.js, shop.js, images
docs/                # full per-theme documentation (read it!)
layouts/layout.njk   # root HTML
locales/             # ar.json / en.json / fr.json
pages/               # one JSON per route (index, product, cart, ...)
settings/            # theme settings schema + data
templates/           # header.json, footer.json
ui/                  # shared .njk partials
widgets/<name>/
  ├── schema.json    # editor settings (label, type, default, blocks, presets)
  └── widget.njk     # template
```

---

## Qalab essentials

### Globals

```njk
{{ store }}            {# name, logo, url, ... #}
{{ cart }}             {# items[], totalPrice, totalQuantity (minor units) #}
{{ wishlist }}         {# count, products[] #}
{{ localization }}     {# language, currency.{Code,Symbol}, market.exchangeRate #}
{{ settings }}         {# global theme settings #}
{{ widget.data }}      {# this widget's settings #}
{{ widget.blocks }}    {# this widget's blocks (always default to []) #}
{{ product }}          {# only on product.json #}
{{ collection }}       {# only on collection.json #}
{{ page }}             {# title, type, url #}
```

### Tags

```njk
{% seo %}                    {# auto SEO meta #}
{% qumra_head %}             {# Qumra runtime CSS — does NOT include Tailwind/Swiper/GLightbox/Fonts #}
{% qumra_scripts %}          {# Qumra runtime JS — does NOT include Alpine/Swiper/GLightbox #}
{% template "header" %}      {# render templates/header.json #}
{% content %}                {# render the current page's widgets #}
{% ui "card.njk", product=p %}
{{t('product.add_to_cart')}}      {# DOUBLE braces — never {% t %} #}
{{t('cart.items_count', { count: cart.totalQuantity })}}
```

### Filters

```njk
{{ price | money }}            {# 244500 → "2,445.00 ر.س" — ALWAYS for prices #}
{{ 'main.js' | assets }}       {# CDN URL #}
{{ html | safe }}              {# render unescaped — use with `text` schema fields #}
{{ value | default('—') }}
```

---

## Hard rules

1. **Prices are minor units.** `244500` = 2,445.00. Use `| money`. Never divide by 100.
2. **Translations** are `{{t('key.path')}}` only. Add new keys to **all** locale files.
3. **RTL is the default.** `<html dir>` flips on `localization.language`. Use logical CSS (`ms-*`, `me-*`, `ps-*`, `pe-*`, `text-start`, `text-end`, `start-*`, `end-*`, `rtl:rotate-180`).
4. **`{% qumra_head %}` and `{% qumra_scripts %}` exclude** Tailwind, Google Fonts, Swiper, GLightbox, Alpine — load them manually in `layout.njk`.
5. **`text` schema fields → render with `| safe`.**
6. **Page JSON blocks**: `{ "name": "…", "block": "<type>", "settings": {…} }`. **Never `"type"`**. `"name"` is required.
7. **Widget instances** in page JSON also need `"name"`.
8. **Don't edit `.qumra/qumra.config.json`** — CLI manages it.
9. Use `_id` for AJAX, `handle`/`slug` for URLs.
10. Default every `widget.data.X | default(...)` and `widget.blocks | default([])`.

---

## Schema field types

| Type | Notes |
|---|---|
| `string` | Single line |
| `text` | Multi-line — render with `\| safe` |
| `number` | `min`, `max`, `step` |
| `boolean` | Toggle |
| `color` | Color picker |
| `select` | `options: [{value,label}]` |
| `range` | `min`, `max`, `step`, `unit` |
| `media` | Image — value has `.fileUrl` |
| `menu` | Default `'header-menu'` or `'footer-menu'` |
| `products` | Array of products |
| `collections` | Array of collections |
| `css` / `javascript` | Code editor |

---

## CartManager / WishlistManager / SearchManager / ProductManager

Loaded by `assets/main.js` / `assets/shop.js`:

```js
CartManager.add('productId', qty, variantId)
CartManager.increment('itemId', currentQty)
CartManager.decrement('itemId', currentQty)
CartManager.update('itemId', newQty)
CartManager.remove('itemId')
CartManager.clear()

WishlistManager.add(id) | .remove(id) | .toggle(id) | .clear()

SearchManager.search(q, { page, limit })
SearchManager.suggest(q, callback, debounceMs)

ProductManager.get(id)
ProductManager.getVariant(id, selectedOptions)
```

Events:
```js
window.addEventListener('cart:updated',     e => /* e.detail */);
window.addEventListener('wishlist:updated', e => /* e.detail */);
```

---

## CLI

| Command | Action |
|---|---|
| `qumra theme init` | Scaffold a new theme |
| `qumra theme dev` | Hot-reload dev server |
| `qumra theme bundle` | Produce `Theme-vX.Y.Z.zip` |
| `qumra theme publish` | Publish current version |
| `qumra theme patch` / `minor` / `major` | Bump version + publish |
| `qumra generate widget <name>` | Scaffold a widget |

Docs: https://docs.qumra.cloud/docs/theme

---

## Common patterns

### Product card

```njk
{% for product in widget.data.products %}
  <a href="/products/{{ product.slug | default(product.handle) }}" class="block">
    {% if product.images | length %}
      <img src="{{ product.images[0].fileUrl }}" alt="{{ product.title }}" loading="lazy">
    {% endif %}
    <h3>{{ product.title }}</h3>
    <p>{{ product.pricing.price | money }}</p>
    {% if product.pricing.compareAtPrice and product.pricing.compareAtPrice > product.pricing.price %}
      <del>{{ product.pricing.compareAtPrice | money }}</del>
    {% endif %}
    <button onclick="event.preventDefault(); CartManager.add('{{ product._id }}', 1)">
      {{t('product.add_to_cart')}}
    </button>
  </a>
{% endfor %}
```

### Stock check

```njk
{% if product.quantity > 0 %}
  <button>{{t('product.add_to_cart')}}</button>
{% else %}
  <span class="text-red-500">{{t('product.out_of_stock')}}</span>
{% endif %}
```

### Sale badge

```njk
{% if product.pricing.compareAtPrice and product.pricing.compareAtPrice > product.pricing.price %}
  <span class="badge bg-accent text-white">{{t('common.on_sale')}}</span>
{% endif %}
```

---

## Before changing anything

1. Read the project's `docs/` if present (it's authoritative for that theme).
2. Mirror conventions of existing widgets (naming, Tailwind, translations).
3. Maintain RTL/LTR support — logical CSS only.
4. Use `{{t(...)}}` for every user-visible string.
5. Format prices with `| money`.
6. Test in both languages.
