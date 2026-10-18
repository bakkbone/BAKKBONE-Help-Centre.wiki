# Customising

The `custom/` folder holds your own changes. Releases only ship a README there, so updates never overwrite your files.

| Put this in `custom/` | What it does |
|---|---|
| `custom.css` | Added to every page (portal and agent panel), after the built-in styles. |
| `custom.js` | Loaded on every page, after the built-in script. |
| `templates/<path>.php` | Used instead of `templates/<path>.php`, e.g. `custom/templates/client/home.php`. |
| `lang/<code>.json` | A language pack, or your own wording for some strings. See [[Translations]]. |
| Images, fonts, etc. | Served at `/custom/<file>`, e.g. `/custom/logo.svg`. |

## Branding without code

Under **Admin → Settings → General**: help desk name, company name, **brand colour**, **logo URL**, **dark mode logo URL** and footer text. The portal home page text and "ticket submitted" message are under **Portal pages**.

## Styles

The design uses CSS variables, so most changes are one line:

```css
/* Squarer corners */
:root { --md-shape-md: 4px; }
```

Dark mode values live under `:root[data-theme="dark"]` and `@media (prefers-color-scheme: dark)`; override both if you change colours.

Use logical properties (`margin-inline-start`, `padding-inline-end`) instead of left/right so right-to-left languages still mirror correctly.

## Template overrides

An override replaces the whole file:

1. Copy the original, e.g. `templates/client/home.php` → `custom/templates/client/home.php`.
2. Edit the copy.
3. After each update, compare your copy with the new original in case it gained features or fixes.

Templates in `custom/templates/` aren't served to the web; only other files in `custom/` are.

## Scripts

Inline `<script>` tags are blocked by the Content-Security-Policy, so put JavaScript in `custom.js` rather than in a template.

## Bigger changes

For new pages, reacting to ticket events, settings or database tables, write an add-on instead – see [[Add-on Development]].
