# UI Partials — `ui/*.njk`

Reusable Nunjucks fragments included from any widget or layout via `{% ui "filename.njk" %}`. Use them for any markup that appears in 2+ widgets — product cards, breadcrumbs, pagination, ratings, badges, empty states, icons.

> Folder names: lowercase + dashes. File names: lowercase + dashes + `.njk` (`product-card.njk`, `breadcrumbs.njk`).

---

## Including a partial

### No locals

```njk
{% ui "breadcrumbs.njk" %}
```

### Passing locals

```njk
{% ui "product-card.njk", product=item, show_rating=true, image_ratio='square' %}
```

Locals are accessible inside the partial as plain variables — `{{ product.title }}`, `{{ show_rating }}`, etc. The widget's own `widget.data` and `widget.blocks` are NOT visible inside the partial unless explicitly passed.

---

## Writing a partial

### Pattern: defaults at the top

```njk
{# ui/product-card.njk
   Locals:
     product       (required) — product object
     show_rating   (optional, default false)
     image_ratio   (optional, 'square' | 'portrait' | 'landscape', default 'square')
     show_button   (optional, default true)
#}

{% set show_rating = show_rating | default(false) %}
{% set image_ratio = image_ratio | default('square') %}
{% set show_button = show_button if show_button is defined else true %}

<a href="/products/{{ product.handle | default(product.slug) }}"
   class="block group">
  <div class="relative overflow-hidden rounded-lg
              {% if image_ratio == 'portrait' %}aspect-[3/4]{% elif image_ratio == 'landscape' %}aspect-[4/3]{% else %}aspect-square{% endif %}">
    {% if product.images | length %}
      <img src="{{ product.images[0].fileUrl }}"
           alt="{{ product.title }}"
           loading="lazy"
           class="w-full h-full object-cover group-hover:scale-105 transition-transform">
    {% endif %}
  </div>

  <h3 class="mt-2 font-medium">{{ product.title }}</h3>

  <div class="flex items-center gap-2">
    <span>{{ product.pricing.price | money }}</span>
    {% if product.pricing.compareAtPrice and product.pricing.compareAtPrice > product.pricing.price %}
      <del class="text-gray-400 text-sm">{{ product.pricing.compareAtPrice | money }}</del>
    {% endif %}
  </div>

  {% if show_rating and product.averageRating %}
    <div class="flex items-center gap-1 text-sm" aria-label="{{t('product.rating')}}">
      <span aria-hidden="true">★</span>
      <span>{{ product.averageRating }}</span>
      <span class="text-gray-500">({{ product.reviewsCount | default(0) }})</span>
    </div>
  {% endif %}

  {% if show_button %}
    <button onclick="event.preventDefault(); CartManager.add('{{ product._id }}', 1)"
            aria-label="{{t('product.add_to_cart')}}: {{ product.title }}"
            class="mt-2 w-full bg-primary text-white py-2 rounded-btn hover:bg-primary-dark">
      {{t('product.add_to_cart')}}
    </button>
  {% endif %}
</a>
```

### Rules

1. **Document locals at the top** as a `{# … #}` comment listing each local, whether it's required, and its default. This is what other developers (and Claude) read first.
2. **Default every optional local** — locals from the caller may be missing.
3. **Use the same translation keys** as the rest of the theme — partials never hardcode strings.
4. **Use logical CSS** (`ms-*`, `text-start`, `start-*`) — partials must work in both LTR and RTL.
5. **Don't read `widget.data` or `widget.blocks`** — partials are widget-agnostic.
6. **Don't fetch data inside a partial** — receive everything as locals.

---

## Common partials in real themes

| File | Locals | Used by |
|---|---|---|
| `product-card.njk` | `product`, `show_rating`, `image_ratio`, `show_button` | featured-products, collection grid, related-products |
| `breadcrumbs.njk` | `items: [{ title, url }]` | product, collection, page |
| `pagination.njk` | `currentPage`, `totalPages`, `baseUrl` | collection, search, blog |
| `rating-stars.njk` | `rating`, `count`, `size` | product card, product page |
| `price-display.njk` | `price`, `compareAtPrice`, `size` | product card, cart, checkout |
| `empty-state.njk` | `icon`, `title`, `message`, `cta_text`, `cta_url` | empty cart, empty wishlist, no search results |
| `icon.njk` | `name`, `size`, `class` | everywhere |
| `quantity-selector.njk` | `itemId`, `quantity`, `min`, `max` | cart, product page |

---

## When to extract a partial

✅ Extract to `ui/`:
- Markup repeated in 2+ widgets
- Markup that has its own design contract (product card, rating, badge)
- Anything that should look identical across pages

❌ Keep inline in the widget:
- One-off markup
- Markup tightly coupled to widget settings
- Sections of a widget that don't make sense outside it

---

## Performance note

Each `{% ui %}` call is a template include — fine for tens per page, expensive for hundreds. If you're rendering a partial 500+ times in a single page (e.g. inside a deeply nested loop), inline the markup instead.
