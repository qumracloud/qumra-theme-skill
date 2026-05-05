# qumra-theme — Claude Code skill

> A Claude Code / Claude Agent skill that teaches the assistant how to build, edit, and publish **Qumra Cloud** themes (Qalab + Nunjucks + Tailwind + Alpine).
>
> سكل لـ Claude Code يعلّم المساعد كيف يبني ويعدّل وينشر ثيمات **Qumra Cloud** (Qalab + Nunjucks + Tailwind + Alpine).

---

## English

### What this is

`qumra-theme` is a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that loads automatically whenever you (or Claude) work inside a Qumra Cloud theme. It briefs the assistant on:

- The Qalab template engine (variables, custom tags, filters)
- Widget structure (`schema.json` + `widget.njk`) and the editor schema field types
- Page / template JSON shape (and the common mistakes around `name` / `block` vs `type`)
- Theme settings, layouts, locales, and RTL rules
- The Storefront AJAX API (`CartManager`, `WishlistManager`, `SearchManager`, `ProductManager`)
- The `@qumra/cli` workflow (`init` → `dev` → `publish` / `patch` / `minor` / `major`)

### Install

#### As a personal skill (your machine only)

```bash
git clone git@github.com:qumracloud/qumra-theme-skill.git ~/.claude/skills/qumra-theme
```

#### As a project skill (committed alongside the theme)

```bash
mkdir -p .claude/skills
git clone git@github.com:qumracloud/qumra-theme-skill.git .claude/skills/qumra-theme
```

Claude Code picks it up automatically — no further config needed.

#### Just the AI context file (no skill loader)

If you only want a `MEMORY.md` cheat sheet:

```bash
mkdir -p .claude/memory
curl -fsSL https://raw.githubusercontent.com/qumracloud/qumra-theme-skill/main/assets/QUMRA-AI-CONTEXT.md \
  -o .claude/memory/MEMORY.md
```

### Prerequisites

You're expected to have `@qumra/cli` installed — the skill assumes it's available:

```bash
npm i -g @qumra/cli
```

Common commands:

```bash
qumra theme init           # scaffold a new theme
qumra theme dev            # hot-reload dev server
qumra theme publish        # publish to Qumra Cloud
qumra theme patch          # bump patch + publish
qumra theme minor          # bump minor + publish
qumra theme major          # bump major + publish
qumra theme bundle         # produce a versioned .zip
qumra generate widget <n>  # scaffold a widget
```

Docs: https://docs.qumra.cloud/docs/theme

### Layout

```
qumra-theme-skill/
├── SKILL.md                          # main skill file (auto-loaded)
├── README.md                         # this file
├── LICENSE
├── references/                       # loaded on demand by the skill
│   ├── qalab.md                      # variables, tags, filters
│   ├── widgets.md                    # schema + widget patterns
│   ├── pages.md                      # page/template JSON
│   ├── settings.md                   # global settings, layout, RTL, locales
│   ├── store-ajax.md                 # Cart/Wishlist/Search/Product managers
│   ├── cli.md                        # @qumra/cli commands
│   ├── ui-partials.md                # ui/*.njk partials (locals contracts)
│   └── debugging.md                  # troubleshooting playbook
├── examples/
│   ├── widget-banner/                # minimal correct widget
│   ├── widget-faq-accordion/         # widget with repeatable blocks
│   ├── page-index.json               # minimal homepage
│   └── layout.njk                    # minimal layouts/layout.njk
└── assets/
    └── QUMRA-AI-CONTEXT.md           # drop-in MEMORY.md cheat sheet
```

### Contributing

- Edit `SKILL.md` for the always-loaded instructions.
- Add or edit files in `references/` for deeper, on-demand topics.
- Keep examples runnable as-is — they're cited by the skill.

### License

MIT — see `LICENSE`.

---

## العربية

### الفكرة

`qumra-theme` سكل لـ [Claude Code](https://docs.claude.com/en/docs/claude-code/skills) يتحمّل تلقائياً وقت ما تشتغل أنت (أو Claude) جوّا ثيم **Qumra Cloud**. السكل بيشرح للمساعد:

- محرّك القوالب **Qalab** (المتغيّرات، الوسوم، الفلاتر)
- بنية الـ widget (`schema.json` + `widget.njk`) وأنواع حقول لوحة التحكم
- شكل ملفات الـ pages / templates (والأخطاء الشائعة في `name` و `block` بدل `type`)
- إعدادات الثيم، الـ layout، الترجمات، وقواعد الـ RTL
- واجهة الـ Storefront AJAX (`CartManager`, `WishlistManager`, `SearchManager`, `ProductManager`)
- خطوات `@qumra/cli` الكاملة (`init` → `dev` → `publish` / `patch` / `minor` / `major`)

### التثبيت

#### كسكل شخصي (على جهازك فقط)

```bash
git clone git@github.com:qumracloud/qumra-theme-skill.git ~/.claude/skills/qumra-theme
```

#### كسكل خاص بالمشروع (يُلتزم مع الثيم)

```bash
mkdir -p .claude/skills
git clone git@github.com:qumracloud/qumra-theme-skill.git .claude/skills/qumra-theme
```

Claude Code هيلتقطه تلقائياً.

#### بس ملف الـ AI context (بدون سكل)

```bash
mkdir -p .claude/memory
curl -fsSL https://raw.githubusercontent.com/qumracloud/qumra-theme-skill/main/assets/QUMRA-AI-CONTEXT.md \
  -o .claude/memory/MEMORY.md
```

### المتطلبات

لازم يكون `@qumra/cli` متثبّت عندك:

```bash
npm i -g @qumra/cli
```

أوامر شائعة:

```bash
qumra theme init           # إنشاء ثيم جديد
qumra theme dev            # سيرفر تطوير hot reload
qumra theme publish        # نشر على Qumra Cloud
qumra theme patch          # رفع نسخة patch + نشر
qumra theme minor          # رفع نسخة minor + نشر
qumra theme major          # رفع نسخة major + نشر
qumra theme bundle         # إنتاج zip للنسخة
qumra generate widget <n>  # سكافولد widget جديد
```

التوثيق الرسمي: https://docs.qumra.cloud/docs/theme

### المساهمة

- عدّل `SKILL.md` للتعليمات اللي بتتحمل دايماً.
- ضيف أو عدّل ملفات `references/` للمواضيع التفصيلية اللي بتتحمل عند الحاجة.
- خلّي الأمثلة شغّالة زي ما هي — السكل بيستشهد بيها.

### الترخيص

MIT — راجع `LICENSE`.
