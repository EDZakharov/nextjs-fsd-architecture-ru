---
name: nextjs-fsd-architecture
description: >
  Архитектура Next.js 16 + Feature-Sliced Design (FSD) для production-проектов с TypeScript,
  TanStack Query v5, Zustand, Zod и продвинутой SCSS-системой. Использовать при: (1) создании
  новых страниц, слайсов, фич или виджетов в FSD-проекте на Next.js, (2) ревью кода на
  соответствие FSD-правилам зависимостей и границам server/client, (3) настройке SSR-safe
  QueryClient, prefetch и hydration, (4) работе с SCSS-модулями, темами, миксинами и
  дизайн-системой, (5) добавлении сущностей, API-слоёв, мутаций и queryOptions, (6) решении
  архитектурных вопросов — куда поместить компонент, хук, стор или запрос.
---

# Next.js 16 + FSD Architecture v2.5

## Быстрая навигация

- **Полная структура проекта и правила импортов**: см. [fsd-structure.md](references/fsd-structure.md)
- **SCSS-архитектура, темы и миксины**: см. [scss-system.md](references/scss-system.md)
- **SSR-safe fetching, QueryClient и prefetch**: см. [data-fetching.md](references/data-fetching.md)
- **Примеры компонентов, страниц и чеклисты**: см. [examples.md](references/examples.md)

## Ключевые принципы

1. **Server Components по умолчанию** — всё является Server Component, пока не потребуется клиентское состояние или эффект.
2. **Строгие слои зависимостей**: `app → pages → widgets → features → entities → shared`.
3. **Минимальный public API** — каждый слайс экспортирует только необходимое через `index.ts` на уровне слайса.
4. **Запрещены layer-level barrels** — корневые `features/index.ts`, `entities/index.ts` и т.п. **ЗАПРЕЩЕНЫ**.
5. **Серверное состояние — в TanStack Query, UI-состояние — в Zustand**.
6. **Нет кросс-импортов** — слайсы одного слоя не импортируют друг друга.
7. **`.client.tsx`** — только при необходимости `"use client"` (состояние, эффекты, браузерные API).
8. **Нативный Next.js fetch** с кэшированием и ревалидацией.
9. **SSR-safe QueryClient** — отдельный инстанс на сервере и singleton на клиенте.

## Правила зависимостей

```
app → pages → widgets → features → entities → shared
 ↓      ↓        ↓          ↓          ↓
(импорты только из слоёв ниже, НАПРЯМУЮ в слайсы, НЕ через layer barrels)
```

- `app/` — только роутинг-обёртки, layout, re-export из `pages/`.
- `pages/` — композиция страниц, prefetch данных, server logic.
- `widgets/` — составные блоки (Header, Footer, Sidebar).
- `features/` — пользовательские сценарии (auth, update-profile, toggle-theme).
- `entities/` — бизнес-сущности (user, post, order).
- `shared/` — инфраструктура: UI-kit, хуки, lib, конфиг, типы.

## Куда поместить код (decision tree)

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

## Строгие правила и антипаттерны

### ❌ Barrel-экспорты на уровне слоя

```tsx
// ПЛОХО: layer-level barrel вызывает циклические импорты и ломает tree-shaking
import { LoginForm } from '@/features'

// ХОРОШО: прямой импорт в слайс
import { LoginForm } from '@/features/auth/login'
```

### ❌ Серверное состояние в Zustand

```tsx
// ПЛОХО: кэширование серверных данных в Zustand
const useUserStore = create((set) => ({ user: null, fetchUser: ... }))

// ХОРОШО: серверное состояние — в TanStack Query, Zustand — только UI
const useSidebarStore = create((set) => ({ isOpen: true, toggle: () => ... }))
```

### ❌ Cross-imports внутри слоя

Слайсы одного слоя **не импортируют друг друга**. Если требуется shared-логика — вынести в `shared/`.

### ❌ `export *` в slice-level `index.ts`

Экспортируй явно то, что является public API слайса.

### ❌ `shared/ui` root barrel

В `shared/ui` **нет** корневого `index.ts`. Импортировать напрямую:

```tsx
import { Button } from '@/shared/ui/button'
```

## SSR-safe Data Fetching (кратко)

Полные примеры: [data-fetching.md](references/data-fetching.md)

### QueryProvider

```tsx
'use client'
import { isServer, QueryClient, QueryClientProvider } from '@tanstack/react-query'

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: { queries: { staleTime: 60 * 1000 } },
  })
}

let browserQueryClient: QueryClient | undefined

function getQueryClient() {
  if (isServer) return makeQueryClient()
  if (!browserQueryClient) browserQueryClient = makeQueryClient()
  return browserQueryClient
}

export function QueryProvider({ children }: { children: React.ReactNode }) {
  return <QueryClientProvider client={getQueryClient()}>{children}</QueryClientProvider>
}
export { getQueryClient }
```

### queryOptions фабрика

```tsx
import { queryOptions } from '@tanstack/react-query'
import { getCurrentUser } from './user.requests'

export const userQueries = {
  all: () => ['user'] as const,
  current: () => queryOptions({
    queryKey: [...userQueries.all(), 'current'],
    queryFn: getCurrentUser,
  }),
}
```

### Prefetch на странице

```tsx
import { dehydrate, HydrationBoundary } from '@tanstack/react-query'
import { getQueryClient } from '@/app/providers/query-provider.client'
import { userQueries } from '@/entities/user/api'
import { ProfileView } from './ProfileView.client'

export async function ProfilePage() {
  const queryClient = getQueryClient()
  await queryClient.prefetchQuery(userQueries.current())

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <ProfileView />
    </HydrationBoundary>
  )
}
```

## SCSS-архитектура (кратко)

Полная система: [scss-system.md](references/scss-system.md)

### Структура

```
src/app/styles/
├── base/         # _reset.scss, _layout.scss, _animations.scss
├── theme/        # _variables.scss, _colors.scss, _spacing.scss, _breakpoints.scss
├── mixins/       # _flex.scss, _grid.scss, _responsive.scss, _theme.scss, _effects.scss и др.
├── utilities/    # _spacing.scss, _display.scss, _text.scss, _effects.scss, _animations.scss
├── _index.scss   # @forward всех файлов
└── globals.scss  # @use '@/app/styles/index' as *
```

### Правила

- Использовать `@use` вместо `@import`.
- Имена файлов: `kebab-case`.
- Классы в CSS Modules: `camelCase`.
- CSS-переменные: `--kebab-case`.
- SCSS-переменные: `$kebab-case`.
- Максимальная вложенность: 3 уровня.
- Мобильный-first (`min-width`).
- `dvh` вместо `vh` для мобильных.

### Импорт в CSS Module

```scss
@use '@/app/styles/mixins/flex' as *;
@use '@/app/styles/mixins/responsive' as *;
@use '@/app/styles/mixins/effects' as *;
```

## Aliases (tsconfig.json)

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

## Чеклист перед завершением задачи

- [ ] Код размещён в правильном FSD-слое (app/pages/widgets/features/entities/shared).
- [ ] Импорты идут только из слоёв **ниже**, напрямую в слайс, без layer barrels.
- [ ] Нет `export *` в `index.ts` слайса.
- [ ] Server Component по умолчанию; `.client.tsx` только при необходимости.
- [ ] Серверное состояние — через TanStack Query (queries/mutations), не в Zustand.
- [ ] Zustand-стор — только UI-состояние (модалки, тема, сайдбар).
- [ ] SCSS-файл рядом с компонентом (`.module.scss`), использует `@use`.
- [ ] Нет хардкод-цветов — только CSS custom properties.
- [ ] Если добавлена страница — создан тонкий адаптер в `app/`.
