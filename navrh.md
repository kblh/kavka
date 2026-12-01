# kaVka – návrh

Stav: návrh k odsouhlasení. Vychází z `instructions.md` a architektury ABDUH (`~/kblh/dev/abduh`).

## Tok dat

```
Web Clipper (Mac / iPhone) -> items/*.md (Obsidian vault, iCloud)
  -> commit + push (skript na Macu) -> GitHub Actions: build -> public/data.json -> SPA
```

## 1. Entity

| Entita | Co to je | Kde žije |
|---|---|---|
| **Záznam** (item) | Cokoli uloženého. Pole `kind`: `link`, `article`, `video`, `clip` | 1 soubor = 1 záznam v `items/` |
| **Anotace** | Zvýrazněný úryvek + volitelná poznámka | Součást záznamu (v těle souboru), ne samostatná entita |
| **Tag** | Volné štítky | Jen ve frontmatteru záznamu; popis tagu volitelně v `tags/<tag>.md` |
| **Kolekce** | Ručně sestavený výběr (jako police v ABDUH) | `collections/<slug>.md` se seznamem id záznamů; až ve 2. fázi |
| **Zdroj** | Doména záznamu | Neukládá se, odvodí build z `url` |

Rozlišení `kind`:
- `link` – jen odkaz + vlastní poznámka
- `article` – celý článek jako Markdown
- `video` – YouTube (`video_id`)
- `clip` – výstřižek, tedy krátký úryvek stránky

## 2. Struktura vaultu

```
kavka/
  items/            plochý adresář, soubory YYYY-MM-DD-slug.md (sem zapisuje Web Clipper)
  attachments/      obrázky z článků
  collections/      (2. fáze)
  tags/             (volitelné popisy tagů)
  _clipper/         exportované šablony Web Clipperu (JSON), verzované v gitu
  _templates/       šablony pro ruční zápis v Obsidianu
```

Plochý `items/` je záměr. Nevznikají konflikty při iCloud synchronizaci a Web Clipper si nemusí vybírat složku podle typu.

### Frontmatter záznamu

```yaml
---
title: Jak funguje CSS anchor positioning
url: https://example.com/clanek
kind: article            # link | article | video | clip
author: Jan Novák
published: 2026-11-30
saved: 2026-12-01T10:15
tags: [css, web]
status: inbox            # inbox | reading | done | archived
favorite: false
image: attachments/abc.jpg
video_id:                # jen u kind: video
note: proč mě to zajímá (jedna věta)
---
Tělo: Markdown článku, nebo u clipu jen úryvek.

## Anotace
> zvýrazněný text
> další zvýrazněný text
```

Web Clipper má šablony spouštěné podle vzoru URL, takže YouTube dostane šablonu `video`, ostatní `article`. Zvýraznění (highlighter) padají do proměnné `{{highlights}}`, a ta se zapíše do sekce `## Anotace`.

## 3. Build

Podle ABDUH: `scripts/build.js` projde `items/`, zvaliduje frontmatter a vyrobí:
- `public/data.json` – lehký index (id, title, kind, domain, tags, status, saved, excerpt, anotace, poznámka) pro seznamy a hledání
- `public/items/<id>.json` – tělo článku, načítá se až při otevření detailu
- `public/img/` – zmenšené obrázky (sharp)

Hledání běží v prohlížeči nad indexem (MiniSearch nebo Fuse). Fulltext přes těla článků je 2. fáze.

## 4. Aplikace (mobile first)

Navigace dole: **Záznamy · Hledat · Tagy · Kolekce**. Router v hashi (`#/…`), aby fungoval na statickém hostingu.

```
┌─────────────────────┐   ┌─────────────────────┐
│ kaVka               │   │ ←            ★   ⤴  │
│ [vše][články][video]│   │ Jak funguje CSS…    │
│ [inbox ▾]           │   │ example.com · 30.11. │
│─────────────────────│   │ #css #web           │
│ ▢ Jak funguje CSS…  │   │─────────────────────│
│   example.com · 📰  │   │ (tělo článku)       │
│ ▢ Rozhovor s …      │   │                     │
│   youtube · ▶       │   │ Anotace             │
│ ▢ Zajímavá věta…    │   │ │ zvýrazněný text   │
│   blog.cz · ✂       │   │                     │
│─────────────────────│   │ [Otevřít originál]  │
│ Záznamy Hledat Tagy │   └─────────────────────┘
└─────────────────────┘
```

Stránky:
- **Záznamy** – nejnovější nahoře, filtr podle `kind` a `status` (výchozí inbox)
- **Detail** – čtecí zobrazení článku, YouTube embed u videa, anotace, tlačítko "Otevřít originál", tagy
- **Hledat** – jedno pole, hledá v názvu, tagách, poznámce, anotacích a úryvku
- **Tagy** – seznam s počty, `#/tag/<tag>` je filtrovaný seznam
- **Kolekce** – 2. fáze

Vzhled: čistý, jednoduchý, bez designu (řeší se později). Světlý i tmavý režim přes CSS proměnné, ať jde později vyměnit téma.

## 5. Fáze

1. **MVP:** šablony Web Clipperu, `items/`, build, seznam + detail + hledání + tagy
2. Kolekce, fulltext, stavy čtení
3. Design, případně PWA (offline čtení)

## 6. Rizika a otevřené věci

- **Soukromí:** uložené články jsou cizí obsah a osobní poznámky. Repozitář i web by neměly být veřejné. GitHub Pages ze soukromého repa vyžaduje placený plán, jinak zvážit jiný hosting za přihlášením.
- **iCloud + `.git`:** `.git` uvnitř iCloud složky umí způsobit poškození repozitáře. Doporučuji `git init --separate-git-dir` mimo iCloud.
- **Commit z iPhonu nejde:** clipy z iPhonu doputují přes iCloud na Mac a commit + push dělá skript na Macu (launchd, třeba každých 15 minut).
- **Aplikace je jen pro čtení:** stav (`done`, `archived`) a oblíbené se mění v Obsidianu. Zápis ze SPA by vyžadoval backend, nedělám ho.
- **Rozchod s ABDUH:** nevím, zda ABDUH používá framework nebo čisté JS. Před implementací stack ověřím a převezmu ho.
