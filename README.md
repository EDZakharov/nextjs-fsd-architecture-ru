# Next.js 16 + FSD Architecture Skill (RU)

Скилл описывает production-архитектуру для проектов на **Next.js 16** с применением методологии **Feature-Sliced Design (FSD)**. Ориентирован на TypeScript, TanStack Query v5, Zustand, Zod и продвинутую SCSS-систему.

---

## 📌 Когда использовать этот скилл

- Создание новых страниц, слайсов, фич или виджетов в FSD-проекте на Next.js.
- Ревью кода на соответствие FSD-правилам зависимостей и границам server/client.
- Настройка SSR-safe QueryClient, prefetch и hydration.
- Работа с SCSS-модулями, темами, миксинами и дизайн-системой.
- Добавление сущностей, API-слоёв, мутаций и queryOptions.
- Решение архитектурных вопросов — куда поместить компонент, хук, стор или запрос.

---

## 🗂️ Структура скилла

```
nextjs-fsd-architecture.ru/
├── SKILL.md                          # Основной манифест скилла
├── README.md                         # Этот файл
└── references/
    ├── fsd-structure.md              # Полная структура проекта и правила импортов
    ├── scss-system.md                # SCSS-архитектура, темы и миксины
    ├── data-fetching.md              # SSR-safe fetching, QueryClient и prefetch
    └── examples.md                   # Примеры компонентов, страниц и чеклисты
```

---

## 🏛️ Ключевые принципы (кратко)

1. **Server Components по умолчанию** — всё является Server Component, пока не потребуется клиентское состояние или эффект.
2. **Строгие слои зависимостей**: `app → pages → widgets → features → entities → shared`.
3. **Минимальный public API** — каждый слайс экспортирует только необходимое через `index.ts` на уровне слайса.
4. **Запрещены layer-level barrels** — корневые `features/index.ts`, `entities/index.ts` и т.п. **ЗАПРЕЩЕНЫ**.
5. **Серверное состояние — в TanStack Query, UI-состояние — в Zustand**.
6. **Нет кросс-импортов** — слайсы одного слоя не импортируют друг друга.
7. **`.client.tsx`** — только при необходимости `"use client"` (состояние, эффекты, браузерные API).
8. **Нативный Next.js fetch** с кэшированием и ревалидацией.
9. **SSR-safe QueryClient** — отдельный инстанс на сервере и singleton на клиенте.

---

## 📖 Содержание reference-файлов

### `references/fsd-structure.md`
- Подробное описание каждого слоя FSD (`app`, `pages`, `widgets`, `features`, `entities`, `shared`).
- Правила импортов и запрещённые паттерны (cross-imports, barrel-экспорты).
- Примеры файловой структуры внутри слайса (`ui/`, `api/`, `model/`, `lib/`, `hooks/`).
- Рекомендации по именованию файлов и папок.

### `references/scss-system.md`
- Организация `src/app/styles/`: `base/`, `theme/`, `mixins/`, `utilities/`.
- Правила написания SCSS: `@use` вместо `@import`, naming conventions, ограничение вложенности.
- Примеры миксинов (flex, grid, responsive, effects).
- Работа с CSS custom properties и темами.
- Импорт миксинов внутри CSS Module.

### `references/data-fetching.md`
- Настройка SSR-safe `QueryProvider` с разделением серверного и клиентского `QueryClient`.
- Паттерн `queryOptions` factory для типобезопасных запросов.
- Примеры `prefetchQuery` + `dehydrate`/`HydrationBoundary` на странице.
- Рекомендации по использованию нативного `fetch` в Server Components.
- Примеры мутаций и инвалидации кэша.

### `references/examples.md`
- Готовые примеры страниц, виджетов, фич и сущностей.
- Примеры `.client.tsx` компонентов с Zustand-стором.
- Чеклисты для проверки кода перед завершением задачи.
- Типичные ошибки и их исправления.

---

## 🚀 Быстрый старт

### 1. Ознакомьтесь с `SKILL.md`
Это основной файл, который агенты используют для принятия архитектурных решений.

### 2. Выберите нужный reference
- Нужна структура папок → `fsd-structure.md`
- Нужны стили → `scss-system.md`
- Нужен fetching → `data-fetching.md`
- Нужны примеры кода → `examples.md`

### 3. Следуйте decision tree для размещения кода

| Что добавляем | Слой | Пример пути |
|---|---|---|
| Новая страница | `pages/` | `src/pages/about/` |
| Форма логина | `features/` | `src/features/auth/login/` |
| Карточка пользователя | `entities/` | `src/entities/user/ui/UserCard.tsx` |
| Header / Footer | `widgets/` | `src/widgets/header/` |
| Кнопка, Input, Dialog | `shared/ui/` | `src/shared/ui/button/` |
| Хук useDebounce | `shared/hooks/` | `src/shared/hooks/use-debounce.ts` |
| Форматирование даты | `shared/lib/date/` | `src/shared/lib/date/format-date.ts` |
| QueryClient провайдер | `app/providers/` | `src/app/providers/query-provider.client.tsx` |
| API Route обработчик | `app/api-routes/` | `src/app/api-routes/user/get-user.ts` |

---

## ✅ Чеклист перед завершением задачи

- [ ] Код размещён в правильном FSD-слое (app/pages/widgets/features/entities/shared).
- [ ] Импорты идут только из слоёв **ниже**, напрямую в слайс, без layer barrels.
- [ ] Нет `export *` в `index.ts` слайса.
- [ ] Server Component по умолчанию; `.client.tsx` только при необходимости.
- [ ] Серверное состояние — через TanStack Query (queries/mutations), не в Zustand.
- [ ] Zustand-стор — только UI-состояние (модалки, тема, сайдбар).
- [ ] SCSS-файл рядом с компонентом (`.module.scss`), использует `@use`.
- [ ] Нет хардкод-цветов — только CSS custom properties.
- [ ] Если добавлена страница — создан тонкий адаптер в `app/`.

---

## 📝 Aliases (tsconfig.json)

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@/app/*": ["./src/app/*"],
      "@/pages/*": ["./src/pages/*"],
      "@/widgets/*": ["./src/widgets/*"],
      "@/features/*": ["./src/features/*"],
      "@/entities/*": ["./src/entities/*"],
      "@/shared/*": ["./src/shared/*"]
    }
  }
}
```

---

## ⚠️ Важные ограничения

- **Не используйте** `export *` в slice-level `index.ts` — экспортируйте явно.
- **Не создавайте** корневые `index.ts` внутри слоёв (`features/index.ts`, `entities/index.ts` и т.д.).
- **Не импортируйте** слайсы одного слоя друг в друга — выносите общую логику в `shared/`.
- **Не кэшируйте** серверные данные в Zustand — используйте TanStack Query.
- **Не используйте** `@import` в SCSS — только `@use`.

---

## 📚 Полезные ссылки

- [Feature-Sliced Design](https://feature-sliced.design/) — официальная документация FSD
- [Next.js Documentation](https://nextjs.org/docs) — документация Next.js
- [TanStack Query](https://tanstack.com/query/latest) — документация TanStack Query
- [Zustand](https://github.com/pmndrs/zustand) — документация Zustand
