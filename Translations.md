# Translations

The whole help desk – agent panel, portal, emails, setup and error pages – can run in one language other than English. Choose it under **Admin → Settings → General → Language**, on the first setup screen, or with `--lang=` for `bin/install.php`.

Right-to-left languages (Arabic, Hebrew, Persian…) are supported: the layout mirrors when the pack says `"dir": "rtl"`.

English is built in. Other languages are **language packs**: one JSON file per language, which anyone can write. `lang/template.json` lists every string to translate.

## Where packs go

| Folder | Use it for |
|---|---|
| `lang/<code>.json` | Packs shipped with a release. |
| `custom/lang/<code>.json` | Your own pack or tweaks. Never touched by updates, and wins over the others. |
| `addons/<add-on>/lang/<code>.json` | An add-on's own text. |

`<code>` is a language code such as `fr`, `de`, `pt-BR` or `ar`. Files with the same code are merged, so `custom/lang/fr.json` can hold just the few strings you'd word differently. You can even reword the English with `custom/lang/en.json`.

## Starting a pack

1. Copy `lang/template.json` to `custom/lang/<code>.json`.
2. Fill in `_meta`.
3. Translate each value. A value left as `""` shows the English, so a partial pack works.
4. Choose the language under **Admin → Settings → General**.

Save as UTF-8. Invalid JSON is ignored (and logged); `php bin/i18n.php check` finds the problem.

### `_meta`

| Key | Example | Meaning |
|---|---|---|
| `name` | `"French"` | Name in English |
| `native` | `"Français"` | Its own name, shown in the language list |
| `dir` | `"ltr"` / `"rtl"` | Text direction |
| `html_lang` | `"fr"` | BCP 47 `lang` attribute for pages and emails |
| `plural` | `"n > 1"` | Plural rule (below) |
| `plural_count` | `2` | Number of plural forms |
| `decimal` | `","` | Decimal separator |
| `thousands` | `" "` | Thousands separator |
| `authors`, `version` | | For your records |

## How strings work

Keys are the English text, values are the translation:

```json
"Save settings": "Enregistrer les paramètres",
```

- **Placeholders** in braces are filled in by the help desk. Keep them, spelt exactly the same, but move them as your grammar needs:
  `"Ticket #{number} deleted.": "Ticket n° {number} supprimé."`
- **Links**: `{link}…{/link}` marks the linked words. Simple tags (`<strong>`, `<em>`, `<b>`, `<i>`, `<code>`, `<kbd>`, `<small>`, `<sup>`, `<sub>`, `<br>`) may be used; other HTML is shown as text.
- **Merge tags** like `%{ticket.number}` in email text must stay as they are.
- **Context**: some keys start with a hint and `::`, e.g. `"short month::May"`. Translate only the part after `::`.
- **Arrows**: in right-to-left languages, write `"→ …"` where English has `"← …"`.

### Plurals

Plural strings are lists, one entry per form, chosen by `_meta.plural` (a C-style expression in `n`, like gettext's `Plural-Forms`):

```json
"_meta": { "plural": "n > 1", "plural_count": 2 },
"{n} ticket": ["{n} ticket", "{n} tickets"]
```

| Language | `plural` | `plural_count` |
|---|---|---|
| English, German, Spanish… | `n != 1` | 2 |
| French, Portuguese (Brazil) | `n > 1` | 2 |
| Japanese, Chinese, Korean | `0` | 1 |
| Russian, Ukrainian | `n%10==1 && n%100!=11 ? 0 : n%10>=2 && n%10<=4 && (n%100<10 \|\| n%100>=20) ? 1 : 2` | 3 |
| Polish | `n==1 ? 0 : n%10>=2 && n%10<=4 && (n%100<10 \|\| n%100>=20) ? 1 : 2` | 3 |
| Arabic | `n==0 ? 0 : n==1 ? 1 : n==2 ? 2 : n%100>=3 && n%100<=10 ? 3 : n%100>=11 ? 4 : 5` | 6 |

## Tools

```
php bin/i18n.php extract                       # rebuild lang/template.json from the code
php bin/i18n.php update custom/lang/fr.json    # add strings that are new since the pack was made
php bin/i18n.php check custom/lang/fr.json     # coverage and mistakes; exit 1 on problems (CI-friendly)
php bin/i18n.php pseudo xx [--rtl]             # a fake language for testing
php bin/i18n.php extract --addon=my-addon      # an add-on's strings
```

`pseudo xx` writes `custom/lang/xx.json` with every string wrapped like `⟦Šéŧŧíñĝš⟧`. Pick it in settings and browse: any plain English left on screen isn't translatable yet. Delete it afterwards.

## What isn't translated

- **Your own content** – department, status and priority names, help topics, KB articles, canned responses. Starter content is created in the install language; after that it's yours to rename.
- **Saved email templates** – after changing language, use **Restore default** on each template under **Admin → Email templates**. The same goes for saved portal page text.
- **Technical text** – the system log, REST API errors, command-line tools and low-level mail errors stay in English so they can be searched.

## For developers

| Helper | Returns |
|---|---|
| `__('Text {x}', ['x' => $v])` | Plain text – escape with `e()` in HTML |
| `t('Text {x}', ['x' => $v])` | HTML-safe |
| `_n('{n} file', '{n} files', $n)` | Plain text plural |
| `tn('{n} file', '{n} files', $n)` | HTML-safe plural |
| `raw($html)` | A value for `t()`/`tn()` that isn't escaped |
| `tag('<a href="…">')` | A `{name}…{/name}` pair for `t()`/`tn()` |
| `t_html('…')` | Like `t()`, for HTML that's stored and edited later |
| `fmt_num()`, `fmt_date()`, `fmt_dt()`, `time_ago()` | Localised numbers and dates |

Write whole sentences, never glue translated pieces together, and pass literals so `extract` can find them. Labels kept in constants are listed in `src/Core/Translatable.php`. In `app.js`, `__()` and `_n()` work the same way.

The full translator guide is also in `lang/README.md` in the repository.
