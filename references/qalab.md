# Qalab Reference — Variables, Tags, Filters

Qalab is Qumra's Nunjucks-based template engine. This file is the canonical reference for everything callable from a `.njk` file.

---

## 1. Global variables

### `store` — store data

```njk
{{ store._id }}            {# store ID #}
{{ store.name }}           {# store name #}
{{ store.subdomain }}      {# subdomain #}
{{ store.description }}
{{ store.url }}            {# full storefront URL #}
{{ store.mode }}           {# development | production #}
{{ store.active }}         {# boolean #}
{{ store.logo.fileUrl }}   {# logo CDN URL #}
{{ store.logo.file }}
```

### `cart` — current cart

> Prices in **minor units** (fils/cents). `244500` → `2,445.00`.

```njk
{{ cart.totalQuantity }}
{{ cart.totalPrice | money }}
{{ cart.totalCompareAtPrice | money }}
{{ cart.totalSavings | money }}
{{ cart.couponApplied }}            {# boolean #}
{{ cart.couponDiscount }}
{{ cart.items | length }}

{% for item in cart.items %}
  {{ item._id }}                     {# cart item ID — use for update/remove #}
  {{ item.productId }}                {# product ID — use for /products/<handle> AJAX #}
  {{ item.variantId }}                {# may be null #}
  {{ item.quantity }}
  {{ item.price | money }}
  {{ item.totalPrice | money }}
  {{ item.compareAtPrice | money }}
  {{ item.totalCompareAtPrice | money }}
  {{ item.totalSavings | money }}
  {{ item.productData.title }}
  {{ item.productData.handle }}
  {{ item.productData.image.fileUrl }}
{% endfor %}
```

### `wishlist`

```njk
{{ wishlist.success }}
{{ wishlist.count }}
{% for product in wishlist.products %}
  {{ product._id }}
  {{ product.title }}
  {{ product.description | safe }}
  {{ product.quantity }}
  {{ product.averageRating }}
  {{ product.reviewsCount }}
  {{ product.pricing.price | money }}
  {{ product.pricing.compareAtPrice | money }}
  {% for image in product.images %}{{ image.fileUrl }}{% endfor %}
{% endfor %}
```

### `localization`

```njk
{{ localization.language }}                  {# ar | en | fr #}
{{ localization.availableLanguages }}        {# array #}

{{ localization.currency._id }}
{{ localization.currency.title }}
{{ localization.currency.currencyCode }}     {# SAR, USD, ... #}
{{ localization.currency.currencySymbol }}   {# ر.س, $, ... #}

{{ localization.market.exchangeRate }}
{{ localization.market.targetCurrencyCode }}
{{ localization.market.isDefault }}
{{ localization.market.fxMode }}             {# manual | auto #}
{{ localization.market.enableRounding }}
```

### `widget.data` — settings of the current widget

Whatever is defined in the widget's `schema.json` is available here, populated by the page JSON or schema defaults.

```njk
{{ widget.data.title }}
{{ widget.data.show_button }}
{{ widget.data.background_color }}
{% for item in widget.data.menu %}{{ item.title }} → {{ item.url }}{% endfor %}
```

### `widget.blocks` — repeatable blocks

Always default to `[]`:

```njk
{% set blocks = widget.blocks | default([]) %}
{% for block in blocks %}
  {{ block.settings.title }}
  {{ block.settings.image.fileUrl }}
  {{ block.settings.link }}
{% endfor %}
```

### `settings` — global theme settings

From `settings/settings-schema.json`:

```njk
{{ settings.primaryColor | default('#000') }}
{{ settings.fontArabic   | default('Tajawal') }}
{{ settings.productsPerRow | default(4) }}
```

### `page` — current page metadata

```njk
{{ page.title }}
{{ page.type }}
{{ page.url }}
```

### `product` — only on `pages/product.json`

```njk
{{ product._id }}
{{ product.title }}
{{ product.handle }}                {# canonical — falls back to product.slug on legacy themes #}
{{ product.slug }}                  {# legacy alias — prefer .handle on new themes #}
{{ product.description | safe }}
{{ product.quantity }}
{{ product.sku }}
{{ product.pricing.price | money }}
{{ product.pricing.compareAtPrice | money }}

{% for image in product.images %}{{ image.fileUrl }}{% endfor %}

{% for option in product.options %}
  {{ option.name }}
  {% for value in option.values %}{{ value.label }}{% endfor %}
{% endfor %}

{% for variant in product.variants %}
  {{ variant._id }} | {{ variant.sku }} | {{ variant.price | money }} | {{ variant.quantity }}
{% endfor %}
```

### `collection` — only on `pages/collection.json`

```njk
{{ collection._id }}
{{ collection.title }}
{{ collection.handle }}
{{ collection.description | safe }}
{{ collection.image.fileUrl }}
{% for product in collection.products %}{{ product.title }}{% endfor %}
```

---

## 2. Custom Qalab tags

### `{% seo %}`

Auto-injects SEO meta tags. Place inside `<head>`.

### `{% qumra_head %}`

Injects Qumra runtime CSS into `<head>`. **Does NOT include**:
- Tailwind CSS
- Google Fonts
- Swiper.js CSS
- GLightbox CSS

These must be added manually in `layouts/layout.njk`.

### `{% qumra_scripts %}`

Injects Qumra runtime JS. **Does NOT include**:
- Alpine.js
- Swiper.js
- GLightbox

Load these manually in `layout.njk` **before** `{% qumra_scripts %}`.

### `{% template "name" %}`

Renders a template from `templates/<name>.json` (e.g. header, footer).

```njk
{% template "header" %}
{% template "footer" %}
```

### `{% content %}`

Renders the widgets defined in the current page's JSON. Used inside `<main>` in `layout.njk`.

### `{% ui "file.njk" %}`

Includes a partial from the `ui/` folder. Pass locals as named args:

```njk
{% ui "sidebar.njk" %}
{% ui "product-card.njk", product=item, show_rating=true, image_ratio='square' %}
```

### `{{t('key.path')}}` — translations

**Always double braces.** `{% t(...) %}` does NOT work.

```njk
{{t('common.home')}}
{{t('product.add_to_cart')}}
{{t('cart.empty')}}
{{t('cart.items_count', { count: cart.totalQuantity })}}   {# placeholders #}
```

Locale files (`locales/ar.json`, `en.json`, ...) must contain matching keys; otherwise the raw key is rendered.

---

## 3. Filters

### Qumra-specific

| Filter | Effect |
|---|---|
| `\| money` | Formats minor-unit price with the active currency. **Always use for prices.** |
| `\| assets` | Prepends asset CDN base. `'main.js' \| assets` → full URL. Use for `<link>`, `<script>`, `<img>` from `assets/`. |

### Generic Nunjucks

```njk
{{ value | default('—') }}
{{ array | length }}
{{ array | first }}    {{ array | last }}
{{ array | join(', ') }}
{{ string | truncate(100) }}
{{ string | upper }}   {{ string | lower }}
{{ html | safe }}      {# render HTML — required for `text` schema fields #}
```

---

## 4. Control flow

```njk
{% if cart.items | length > 0 %} … {% else %} … {% endif %}

{% for item in cart.items %}
  {{ loop.index }}. {{ item.productData.title }}
{% else %}
  <p>{{t('cart.empty')}}</p>
{% endfor %}

{% set isOnSale = product.pricing.compareAtPrice > product.pricing.price %}
```

---

## 5. ID vs handle

| Use | Field |
|---|---|
| Building URLs | `handle` (or `slug`) — `<a href="/products/{{ product.handle }}">` |
| Calling AJAX / `CartManager.add(...)` | `_id` |

Don't mix them.
