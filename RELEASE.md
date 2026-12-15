# Tokyo Night for Obsidian — 1.4.1

**English** | [Русский](#русский)

Released: 2026-12-15 · Minimum Obsidian version: 1.12.7

---

## English

### Obsidian 1.15.1 compatibility

Obsidian 1.15.1 introduced a new UI styling system with additional CSS variables:

- `--color-base-00 … --color-base-100` — new base palette used by updated UI components;
- `--color-secondary-2 … --color-secondary-6` — derived mobile surfaces for menus and settings;
- separate variables for menus, modals, settings cards, dropdowns, form fields and mobile toolbars.

The theme now maps all of these variables to the Tokyo Night palette for both dark and light modes:

- mobile bottom-sheet menus and their dividers use Tokyo Night surfaces;
- settings cards, dropdowns and search fields are no longer neutral gray;
- hover/active states, floating toolbars and header buttons use the theme accent tint;
- accent variables (`--color-accent`, `--color-accent-hsl`, `--interactive-accent-hsl`) now follow the theme accent;
- mobile-specific overrides (`body.theme-dark.is-mobile` / `body.theme-light.is-mobile`) take precedence over Obsidian's `.is-mobile.theme-dark` rules.

Note content, callouts, highlights and the black-and-white print mode are unchanged.

### Also included in this release

- restored backgrounds for the `question`, `help`, `faq`, `important` and `example` callout aliases;
- fixed nested callouts in the dark theme so their text stays readable.

### Update

- **Manual:** replace `theme.css` and `manifest.json` in `.obsidian/themes/tokyo-night-by-machineslego-wq/`.
- **BRAT:** check for updates in the BRAT panel.
- **GitHub Releases:** download the `1.4.1` ZIP from the releases page.

---

## Русский

### Совместимость с Obsidian 1.15.1

В Obsidian 1.15.1 появилась новая система стилей с дополнительными CSS-переменными:

- `--color-base-00 … --color-base-100` — новая базовая палитра для обновлённых элементов интерфейса;
- `--color-secondary-2 … --color-secondary-6` — производные мобильные поверхности для меню и настроек;
- отдельные переменные для меню, модальных окон, карточек настроек, дропдаунов, полей ввода и мобильных панелей.

Теперь тема переопределяет все эти переменные под палитру Tokyo Night для тёмного и светлого режимов:

- нижние мобильные меню и разделители используют поверхности Tokyo Night;
- карточки настроек, дропдауны и поля поиска больше не серые;
- hover/active-состояния, плавающие панели и кнопки в шапке используют акцентный оттенок темы;
- акцентные переменные (`--color-accent`, `--color-accent-hsl`, `--interactive-accent-hsl`) теперь соответствуют акценту темы;
- мобильные переопределения (`body.theme-dark.is-mobile` / `body.theme-light.is-mobile`) перебивают правила Obsidian `.is-mobile.theme-dark` по специфичности.

Контент заметок, callout'ы, маркер и ЧБ-режим печати не изменились.

### Также вошло в релиз

- восстановлены фоны для алиасов callout'ов `question`, `help`, `faq`, `important` и `example`;
- исправлены вложенные callout'ы в тёмной теме, чтобы их текст оставался читаемым.

### Обновление

- **Вручную:** замените `theme.css` и `manifest.json` в `.obsidian/themes/tokyo-night-by-machineslego-wq/`.
- **BRAT:** проверьте обновления в панели BRAT.
- **GitHub Releases:** скачайте ZIP версии `1.4.1` со страницы релизов.
