# Translating NodeMT4 docs

## Current translation coverage

The documentation home page and `All_Guides/SDK_Ecosystem` have translations in Spanish (`es`),
Japanese (`ja`) and Brazilian Portuguese (`pt-BR`). The copier guide covers session IDs,
volume steps and demo checks. The integration listing is linked in English.
Other pages currently use the clearly labelled English fallback. Do not describe
the whole SDK reference as translated. The Portuguese website uses `lang=pt`;
the documentation locale is `pt-BR`.

Review the three translations whenever the corresponding English page changes. Preserve SDK identifiers, authentication details and preview
limitations. Full builds must retain reciprocal language links and individual
canonicals for these translations, while untranslated references keep the
English canonical.

> The docs are internationalised with **[mkdocs-static-i18n](https://github.com/ultrabug/mkdocs-static-i18n)** (suffix structure). English is the source; **27 target languages** are configured. This page is the skeleton for translators.

---

## How it works (the mechanism)

* **Language switcher** — the globe menu lists the translations available for the current page; configuration alone does not create a translation.
* **Fallback** — a page with no translation falls back to **English**, so every language already works end-to-end. You translate pages one at a time; nothing breaks in the meantime.
* **URLs** — English is at the root (`/NodeMT4/…`), locale URLs remain available (`/NodeMT4/zh/…`, `/NodeMT4/ja/…`, …), with an English notice and canonical when untranslated.

> You **don't** pre-create blank files for every page — that would hide the English fallback behind empty pages. Create a translation file only when you actually translate that page.

---

## How to translate a page

Suffix structure: put the translation **next to** the English file, with the locale before `.md`.

```
docs/All_Guides/GETTING_STARTED.md        # English (source)
docs/All_Guides/GETTING_STARTED.zh.md     # 简体中文
docs/All_Guides/GETTING_STARTED.ja.md     # 日本語
docs/index.md                             # English home
docs/index.ja.md                          # 日本語 home
```

Steps:

1. Copy the English `page.md` to `page.<locale>.md`.
2. Translate the prose. **Keep unchanged:** code blocks, API names, enum constants, file paths, links, and front-matter keys (`hide:`, `description:`).
3. Build (`python -m mkdocs build`) or serve (`python -m mkdocs serve`) and check the page under `/<locale>/`.

**Translate in this order** (highest value first): `index` → `All_Guides/GETTING_STARTED` → `MT4_For_Beginners` → `Your_First_Project` → `GLOSSARY` → `RETURN_CODES_REFERENCE`, then the rest. The deep API/method pages are read mostly in English and can come last.

---

## Right-to-left languages

`ar`, `fa`, `ur`, `he` are configured with `direction: rtl` — the theme flips layout automatically for those locales. Keep code/paths LTR (Markdown handles this).

---

## Language roadmap (27 + English)

| Phase | Locale | Language | Notes |
| ----- | ------ | -------- | ----- |
| — | `en` | English | source (default) |
| 1 | `zh` | 简体中文 | Simplified Chinese |
| 1 | `ja` | 日本語 | |
| 1 | `ko` | 한국어 | |
| 1 | `vi` | Tiếng Việt | |
| 1 | `th` | ไทย | |
| 1 | `id` | Bahasa Indonesia | |
| 2 | `zh-TW` | 繁體中文 | Traditional Chinese |
| 2 | `hi` | हिन्दी | |
| 2 | `ar` | العربية | **RTL** |
| 2 | `ms` | Bahasa Melayu | |
| 2 | `tl` | Filipino | |
| 2 | `tr` | Türkçe | |
| 2 | `fa` | فارسی | **RTL** |
| 2 | `ur` | اردو | **RTL** |
| 2 | `bn` | বাংলা | |
| 2 | `ta` | தமிழ் | |
| 2 | `my` | မြန်မာ | |
| 2 | `km` | ខ្មែរ | |
| 2 | `lo` | ລາວ | |
| 2 | `he` | עברית | **RTL** |
| 3 | `es` | Español | |
| 3 | `pt-BR` | Português (Brasil) | |
| 3 | `ru` | Русский | |
| 3 | `fr` | Français | |
| 3 | `de` | Deutsch | |
| 3 | `it` | Italiano | |
| 3 | `pl` | Polski | |

To add or remove a language, edit the `plugins → i18n → languages` list in `mkdocs.yml`. The switcher and per-locale build update automatically.

---

## Build requirements

```bash
pip install -r requirements-docs.txt   # mkdocs-material + mkdocs-static-i18n
python -m mkdocs serve                 # live preview with the language switcher
```


## Search indexing and English fallback

Configured locales are translation targets, not a claim that the documentation
has already been translated. An English fallback page remains available at its
existing locale URL, with an English notice and a canonical link to its English
original. The article declares the language of its source content, independently
of the navigation language. The language switcher and HTML/sitemap alternate
links list only translations that exist for that page. Fallback duplicates are
omitted from the sitemap; no documentation URL is deleted or blocked in robots.txt.

Adding a real `page.<locale>.md` translation automatically gives that page its own
canonical URL and includes it in the reciprocal language links and sitemap. Do
not add empty or English-copy files just to enable a language entry. Translate
and review the content first.

`hooks/docs_locales.py` and the sitemap template use the source locale exposed by
mkdocs-static-i18n 1.3.1. Run `python scripts/test_docs_locales.py` and
`python -m mkdocs build` when changing the plugin or templates. The fixture checks
real Spanish/Arabic translations, English fallback, article direction, reciprocal
absolute alternate links and the plain/gzipped sitemap. CI builds a preview
artifact without deploying GitHub Pages from this branch.
