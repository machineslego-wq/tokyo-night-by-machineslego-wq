# Tokyo Night for Obsidian — 1.4.0

**English** | [Русский](#русский)

Released: 2026-12-09 · Minimum Obsidian version: 1.12.7

---

## English

### Highlights

- **Monochrome print & PDF mode.** A dedicated `@media print` stylesheet built for **monochrome laser printers** — the most common type of office and home printer. It keeps PDF exports readable in pure black and white without relying on color or heavy toner fills.
- **Readable light theme.** Callout text is now dark enough on pastel fills, quote and code-comment contrast is fixed, and bold / italic / bold-italic are differentiated by weight in light mode.
- **Softer callout text in both themes.** `#2a3a5a` on light callouts and `#202a44` on dark callouts instead of near-black.
- **Soft orange highlight.** Both themes now use `#e29669` for `==highlight==` — calmer than the old bright orange, but still in the Tokyo Night family.
- **New previews.** Full-note dark/light screenshots, a diagonal dark/light split preview, and a complete black-and-white print page.

### Print & PDF

1. Switch Obsidian to the **light** theme.
2. Press `Ctrl+P` → **Export to PDF**.
3. If you print from a browser, enable **Background graphics** so gray highlights and borders are preserved.

What the print mode does:

- callouts keep a white background and a black border — type is identified by the title and icon;
- `==highlight==` becomes a light gray fill with a black border;
- **bold 700 / italic 400 italic / bold-italic 700 italic** — the styles stay distinguishable without color;
- links are black and underlined;
- code is black on light gray; tables get black borders and a gray header;
- tags are white pills with black borders; images are grayscale; math is black;
- `break-inside: avoid` on callouts, code blocks, tables and images, and `break-after: avoid` on headings.

> Printing is scoped to the light theme. Exporting from the dark theme keeps the dark/colored appearance.

### Update

- **Manual:** replace `theme.css` and `manifest.json` in `.obsidian/themes/tokyo-night-by-machineslego-wq/`.
- **BRAT:** check for updates in the BRAT panel.
- **GitHub Releases:** download the `1.4.0` ZIP from the releases page.

---

## Русский

### Главное

- **ЧБ-режим печати и PDF.** Отдельный `@media print`-стиль для **монохромных лазерных принтеров** — самого распространённого типа офисной и домашней техники. PDF остаётся читаемым в чистом ЧБ и не зависит от цвета или тяжёлых заливок тонером.
- **Читаемая светлая тема.** Текст callout'ов теперь достаточно тёмный на пастельных плашках, исправлен контраст цитат и комментариев в коде, а bold / italic / bold-italic различаются весом и наклоном.
- **Мягкий текст callout'ов в обеих темах.** `#2a3a5a` на светлых callout'ах и `#202a44` на тёмных вместо почти чёрного.
- **Мягкий оранжевый маркер.** В обеих темах `==выделение==` использует `#e29669` — спокойнее прежнего яркого оранжевого, но всё ещё в палитре Tokyo Night.
- **Новые превью.** Полные скриншоты тёмной и светлой темы, диагональное превью и полная ЧБ-страница печати.

### Печать и PDF

1. Переключите Obsidian в **светлую** тему.
2. Нажмите `Ctrl+P` → **Export to PDF**.
3. Если печатаете из браузера, включите **Background graphics**, чтобы сохранились серые заливки и рамки.

Что делает print-режим:

- callout'ы: белый фон и чёрная рамка, тип определяется заголовком и иконкой;
- `==выделение==` — светло-серая заливка с чёрной рамкой;
- **bold 700 / italic 400 italic / bold-italic 700 italic** — стили различимы без цвета;
- ссылки чёрные и подчёркнутые;
- код чёрный на светло-сером; таблицы с чёрными линиями и серой шапкой;
- теги — белые «таблетки» с чёрной рамкой; картинки в grayscale; математика чёрная;
- `break-inside: avoid` для callout'ов, блоков кода, таблиц и картинок, `break-after: avoid` для заголовков.

> Печать рассчитана на светлую тему. При экспорте из тёмной темы сохранится тёмное/цветное оформление.

### Обновление

- **Вручную:** замените `theme.css` и `manifest.json` в `.obsidian/themes/tokyo-night-by-machineslego-wq/`.
- **BRAT:** проверьте обновления в панели BRAT.
- **GitHub Releases:** скачайте ZIP версии `1.4.0` со страницы релизов.
