---
name: "My Home — Design System"
description: "Картографическая дизайн-система для поиска аренды, покупки жилья и земельных участков в Нигерии с акцентом на юридическую проверку."
---

## Overview

My Home — это мобильная платформа недвижимости для рынка Нигерии и Африки, построенная вокруг быстрой интерактивной карты. Главная задача интерфейса — убрать страх мошенничества и скрытых комиссий: пользователь сразу видит проверенные юристами объекты, прямые контакты владельцев и чёткое разделение на аренду, покупку и землю.

Визуальный стиль — **Modern / Trustworthy**: чистые светлые поверхности с глубоким изумрудным цветом как символом надёжности и легальности сделок, и тёплым янтарным акцентом для ключевых статусов и действий.

## Colors

Палитра построена вокруг глубокого изумрудного (`#005137` / `#0F6B4B`), ассоциирующегося с доверием, землёй и проверенным статусом, в сочетании с чистым светло-зелёным фоном (`#F7FAF5`) и тёплым янтарным акцентом (`#D97706`) для выделения срочных уведомлений и премиальных карточек.

- **Primary:** Основной цвет ключевых действий, активных пинов на карте и бейджей юридической проверки.
- **Secondary / Accent:** Тёплый янтарный для подписок на район, выделенных ценовых меток и важных подсказок.
- **Surface & Containers:** Чистые светлые слои для карт и нижних панелей (bottom sheets), обеспечивающие высокую читаемость на ярком солнце.

```yaml
colors:
  accent: "#D97706"
  success: "#0F6B4B"
  warning: "#D97706"
  light:
    primary: "#005137"
    on-primary: "#FFFFFF"
    primary-container: "#0F6B4B"
    on-primary-container: "#97E9C0"
    secondary: "#904D00"
    on-secondary: "#FFFFFF"
    secondary-container: "#FE932C"
    on-secondary-container: "#663500"
    tertiary: "#76302F"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#934745"
    on-tertiary-container: "#FFCCC8"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7FAF5"
    on-background: "#181D1A"
    surface: "#F7FAF5"
    surface-dim: "#D7DBD6"
    surface-bright: "#F7FAF5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F5F0"
    surface-container: "#EBEFEA"
    surface-container-high: "#E5E9E4"
    surface-container-highest: "#E0E3DF"
    on-surface: "#181D1A"
    surface-variant: "#DAE5DD"
    on-surface-variant: "#3F4943"
    outline: "#6F7A72"
    outline-variant: "#BEC9C1"
    inverse-surface: "#2D312E"
    inverse-on-surface: "#EEF2ED"
    inverse-primary: "#86D7AF"
  dark:
    primary: "#86D7AF"
    on-primary: "#003825"
    primary-container: "#0F6B4B"
    on-primary-container: "#97E9C0"
    secondary: "#FFB77D"
    on-secondary: "#4D2600"
    secondary-container: "#D97707"
    on-secondary-container: "#3C1C00"
    tertiary: "#FFB3AF"
    on-tertiary: "#591B1B"
    tertiary-container: "#934745"
    on-tertiary-container: "#FFCCC8"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#101412"
    on-background: "#E0E3DF"
    surface: "#101412"
    surface-dim: "#101412"
    surface-bright: "#363A37"
    surface-container-lowest: "#0B0F0D"
    surface-container-low: "#181D1A"
    surface-container: "#1C211E"
    surface-container-high: "#272B28"
    surface-container-highest: "#313633"
    on-surface: "#E0E3DF"
    surface-variant: "#3F4943"
    on-surface-variant: "#BEC9C1"
    outline: "#89938C"
    outline-variant: "#3F4943"
    inverse-surface: "#E0E3DF"
    inverse-on-surface: "#2D312E"
    inverse-primary: "#106C4B"
```

## Typography

Система использует контрастную пару с полной поддержкой кириллицы: **PT Serif Caption** для выразительных заголовков и названий районов, **PT Sans** для интерфейса, фильтров и описаний, а также **Source Code Pro** для цен в найрах (₦), площади участков и юридических номеров.

```yaml
typography:
  display-lg:
    fontFamily: "PT Serif Caption"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "PT Serif Caption"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "PT Serif Caption"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "PT Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-price:
    fontFamily: "Source Code Pro"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: -0.2px
```

## Layout & Spacing

Мобильная сетка строится на базе **4px / 8px** с внешними отступами `16px`. Карта занимает весь экран, а поверх неё располагаются плавающая строка поиска, фильтры и выдвижная нижняя панель (bottom sheet) с карточками объектов.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Иерархия строится через **тональные слои** и мягкие диффузные тени на плавающих элементах поверх карты (поиск, чипсы фильтров, пины и нижняя панель). Карточки внутри панели используют тонкую границу `1px` цвета `outline-variant` без тяжёлых теней.

## Shapes

Мягкая модульная геометрия: крупные скругления для выдвижной панели и карточек (`16px`–`24px`) и полные капсулы (`9999px`) для фильтров, табов категорий и ценовых пинов на карте.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Анимации быстрые и отзывчивые: переключение категорий и фильтров происходит мгновенно (`120ms`), а открытие карточки или нижней панели — плавно с замедлением (`240ms`). Никаких декоративных цикличных анимаций.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Тон — деловой, понятный, без канцеляризмов и без рекламного шума. Каждое действие формулируется глаголом или чётким статусом: «Проверено юристом», «Без посредников», «Связаться с владельцем», «Подписаться на район». Цены указываются в найрах (`₦ 4.5M / год`, `₦ 85M`, `₦ 18M / участок`), площади участков — в кв. метрах (`600 м²`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
