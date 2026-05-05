# Theme settings, layouts, locales, RTL

How to manage theme-wide settings, the root layout, and translations.

---

## `settings/settings-schema.json`

Defines the **global** theme settings shown to merchants in Theme Editor. Same field types as widget schemas (`string`, `number`, `boolean`, `color`, `select`, `range`, `media`, `css`, `javascript`, ...).

Top-level structure: an array of **sections**, each with a bilingual section label and grouped settings.

```json
[
  {
    "label": { "ar": "الألوان", "en": "Colors" },
    "settings": {
      "primaryColor":   { "type": "color", "label": "اللون الأساسي", "default": "#001F3F" },
      "accentColor":    { "type": "color", "label": "لون التمييز",  "default": "#FF4136" },
      "backgroundColor":{ "type": "color", "label": "لون الخلفية",  "default": "#FFFFFF" }
    }
  },
  {
    "label": { "ar": "الخطوط", "en": "Fonts" },
    "settings": {
      "fontArabic":  {
        "type": "select", "label": "الخط العربي", "default": "Tajawal",
        "options": [
          { "value": "Tajawal", "label": "Tajawal" },
          { "value": "Cairo",   "label": "Cairo" }
        ]
      },
      "fontEnglish": {
        "type": "select", "label": "الخط الإنجليزي", "default": "Poppins",
        "options": [
          { "value": "Poppins", "label": "Poppins" },
          { "value": "Inter",   "label": "Inter" }
        ]
      }
    }
  },
  {
    "label": { "ar": "كود مخصص", "en": "Custom Code" },
    "settings": {
      "customCSS": { "type": "css",        "label": "CSS مخصص",        "default": "" },
      "customJS":  { "type": "javascript", "label": "JavaScript مخصص", "default": "" }
    }
  }
]
```

Read these from any template via `{{ settings.<key> }}`:

```njk
:root {
  --color-primary: {{ settings.primaryColor | default('#000') }};
}
```

> Use `camelCase` for global settings keys to match existing themes (`primaryColor`, `fontArabic`). Widget setting keys typically use `snake_case` (`show_button`, `card_image_ratio`). Stay consistent with whatever the current theme uses.

---

## `settings/settings-data.json`

Contains the **current values** of the settings (the merchant's saved configuration). Don't edit by hand unless you're seeding initial values for a new theme — the editor and CLI manage it.

---

## `settings/templates-settings.json`

Per-template settings overrides. Rarely edited by hand.

---

## `layouts/layout.njk`

The single root HTML document for the theme. Most themes ship one layout (`layout.njk`); checkout or other special pages can specify a different layout (e.g. `checkout.njk`) via `pages/<page>.json → "layout"`.

### Required structure

```njk
<!DOCTYPE html>
<html lang="{{ localization.language | default('ar') }}"
      dir="{% if localization.language == 'en' %}ltr{% else %}rtl{% endif %}">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>

  {% seo %}
  {% qumra_head %}

  {# ===== Manual library imports (qumra_head DOES NOT include these) ===== #}

  {# Tailwind CSS #}
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary:   'var(--color-primary)',
            accent:    'var(--color-accent)',
            secondary: 'var(--color-secondary)',
            surface:   'var(--color-surface)',
          }
        }
      }
    }
  </script>

  {# Google Fonts — driven by settings #}
  {% set fontAr = settings.fontArabic  | default('Tajawal') %}
  {% set fontEn = settings.fontEnglish | default('Poppins') %}
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family={{ fontAr | replace(' ', '+') }}:wght@300;400;500;700&family={{ fontEn | replace(' ', '+') }}:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  {# Swiper.js CSS #}
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css">

  {# GLightbox CSS #}
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/glightbox@3/dist/css/glightbox.min.css">

  {# CSS variables driven by settings #}
  <style>
    :root {
      --color-primary:    {{ settings.primaryColor    | default('#001F3F') }};
      --color-accent:     {{ settings.accentColor     | default('#FF4136') }};
      --color-background: {{ settings.backgroundColor | default('#FFFFFF') }};
      --color-surface:    {{ settings.surfaceColor    | default('#F8F9FA') }};
    }
    html, body { background-color: var(--color-background); }
    [x-cloak] { display: none !important; }
  </style>

  <link rel="stylesheet" href="{{ 'style.css' | assets }}"/>

  {% if settings.customCSS %}<style>{{ settings.customCSS | safe }}</style>{% endif %}
</head>
<body class="min-h-screen flex flex-col">

  <div class="sticky top-0 z-40">
    {% template "header" %}
  </div>

  <main class="flex-1">
    {% content %}
  </main>

  {% template "footer" %}

  {# ===== Scripts: load Alpine/Swiper/GLightbox MANUALLY before qumra_scripts ===== #}
  <script src="https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/glightbox@3/dist/js/glightbox.min.js"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/@alpinejs/collapse@3.x.x/dist/cdn.min.js"></script>
  <script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

  {% qumra_scripts %}

  <script>
    window.__QUMRA_CONFIG__ = {
      currency:       '{{ localization.currency.currencyCode | default("SAR") }}',
      currencySymbol: '{{ localization.currency.currencySymbol | default("ر.س") }}',
      language:       '{{ localization.language | default("ar") }}',
      exchangeRate:   {{ localization.market.exchangeRate | default(1) }}
    };
  </script>

  <script src="{{ 'main.js' | assets }}"></script>

  {% if settings.customJS %}<script>{{ settings.customJS | safe }}</script>{% endif %}
</body>
</html>
```

### What `{% qumra_head %}` and `{% qumra_scripts %}` DO NOT include

- Tailwind CSS
- Google Fonts
- Swiper.js (CSS + JS)
- GLightbox (CSS + JS)
- Alpine.js (and its plugins)

Add them manually — see template above.

---

## RTL & LTR

```njk
<html dir="{% if localization.language == 'en' %}ltr{% else %}rtl{% endif %}">
```

### CSS

Use **logical properties**, not directional ones:

| ❌ Don't | ✅ Do |
|---|---|
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `text-align: left` | `text-align: start` |
| `border-left` | `border-inline-start` |

Tailwind logical-property utilities:

| ❌ | ✅ |
|---|---|
| `ml-4`, `mr-4` | `ms-4`, `me-4` |
| `pl-4`, `pr-4` | `ps-4`, `pe-4` |
| `text-left` | `text-start` |
| `left-4`, `right-4` | `start-4`, `end-4` |
| `rounded-l-md` | `rounded-s-md` |

For arrows that flip direction:

```njk
<svg class="w-4 h-4 rtl:rotate-180" ...>
```

---

## Locales (`locales/*.json`)

Nested JSON, accessed by dot-path via `{{t('...')}}`:

```json
{
  "common": {
    "home": "الرئيسية",
    "search": "بحث",
    "view_all": "عرض الكل"
  },
  "product": {
    "add_to_cart": "أضف للسلة",
    "out_of_stock": "غير متوفر"
  }
}
```

```njk
{{t('common.home')}}
{{t('product.add_to_cart')}}

{# with placeholders — locale value should be e.g. "{{ count }} منتج" #}
{{t('cart.items_count', { count: cart.totalQuantity })}}
```

### Rules

- **Add new keys to every locale file**, not just `ar.json`. Missing keys silently render as the literal key string.
- Use **dot-paths** to namespace: `cart.empty`, `product.add_to_cart`, `common.error`.
- `{% t %}` does NOT work — only `{{t(...)}}`.

---

## `.qumra/qumra.config.json`

CLI-managed. **Do not edit.** Looks like:

```json
{
  "themeId":        "69878e467f7c480468326fe6",
  "themeVersionId": "69878e467f7c480468326fe8",
  "version":        "1.0.2",
  "themeName":      "Athar"
}
```

`themeId` is created by `qumra theme init`. `themeVersionId` and `version` are bumped by `qumra theme publish` / `patch` / `minor` / `major`.
