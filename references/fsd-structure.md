# FSD Структура проекта и правила

## Полная структура

```
project-root/
├── app/                              # Next.js App Router (только роутинг-оболочка)
│   ├── (public)/
│   │   ├── page.tsx                  # export { HomePage as default } from '@/pages/home'
│   │   ├── loading.tsx               # UI загрузки маршрута
│   │   └── error.tsx                 # Граница ошибки маршрута
│   ├── (auth)/
│   │   ├── login/
│   │   │   ├── page.tsx              # export { LoginPage as default } from '@/pages/login'
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   └── layout.tsx                # Layout для auth-группы
│   ├── (dashboard)/
│   │   ├── profile/
│   │   │   ├── page.tsx              # export { ProfilePage as default } from '@/pages/profile'
│   │   │   └── error.tsx
│   │   ├── settings/
│   │   │   └── page.tsx
│   │   └── layout.tsx                # Dashboard layout
│   ├── api/                          # API Routes (тонкие адаптеры)
│   │   ├── user/
│   │   │   └── route.ts              # export { GET } from '@/app/api-routes/user'
│   │   └── auth/
│   │       ├── login/
│   │       │   └── route.ts
│   │       └── register/
│   │           └── route.ts
│   ├── layout.tsx                    # Root layout
│   ├── error.tsx                     # Глобальная граница ошибки
│   ├── global-error.tsx              # Корневая граница ошибки
│   ├── loading.tsx                   # Глобальный loading
│   ├── not-found.tsx                 # 404 страница
│   └── globals.scss                  # Глобальные стили
│
├── pages/
│   └── README.md                     # Заглушка Pages Router (отключён)
│
├── public/
│   ├── images/
│   ├── fonts/
│   └── icons/
│
├── src/
│   ├── app/                          # FSD App layer: провайдеры, стили, API-имплементации
│   │   ├── providers/
│   │   │   ├── query-provider.client.tsx
│   │   │   ├── theme-provider.client.tsx
│   │   │   ├── error-provider.client.tsx
│   │   │   └── index.ts
│   │   ├── api-routes/               # Реализации API Routes
│   │   │   └── user/
│   │   │       ├── get-user.ts
│   │   │       ├── user-route.types.ts
│   │   │       └── user-route.constants.ts
│   │   └── styles/                   # Глобальные стили (см. scss-system.md)
│   │       ├── base/
│   │       ├── theme/
│   │       ├── mixins/
│   │       ├── utilities/
│   │       ├── _index.scss
│   │       └── globals.scss
│   │
│   ├── pages/                        # Композиции страниц (НЕТ root index.ts!)
│   │   ├── home/
│   │   │   ├── ui/
│   │   │   │   ├── HomePage.tsx              # Server Component по умолчанию
│   │   │   │   ├── HomeView.client.tsx       # Интерактивная часть
│   │   │   │   ├── HomeError.tsx
│   │   │   │   ├── HomeLoading.tsx
│   │   │   │   └── HomePage.module.scss
│   │   │   ├── model/
│   │   │   │   ├── home-page.types.ts
│   │   │   │   └── home-page.constants.ts
│   │   │   ├── lib/
│   │   │   │   └── prepare-home-data.ts
│   │   │   └── index.ts                    # Public API слайса
│   │   └── profile/
│   │       ├── ui/
│   │       │   ├── ProfilePage.tsx           # Prefetch-логика
│   │       │   ├── ProfileView.client.tsx
│   │       │   ├── ProfileError.tsx
│   │       │   └── ProfilePage.module.scss
│   │       ├── model/
│   │       │   ├── profile-page.types.ts
│   │       │   └── profile-page.constants.ts
│   │       ├── lib/
│   │       │   └── handle-profile-error.ts
│   │       └── index.ts
│   │
│   ├── widgets/                      # Составные блоки (НЕТ root index.ts!)
│   │   ├── header/
│   │   │   ├── ui/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── HeaderLogo.tsx
│   │   │   │   ├── HeaderNav.tsx
│   │   │   │   ├── UserMenu.client.tsx
│   │   │   │   ├── HeaderError.tsx
│   │   │   │   └── Header.module.scss
│   │   │   ├── model/
│   │   │   │   ├── navigation.types.ts
│   │   │   │   └── navigation.constants.ts
│   │   │   ├── lib/
│   │   │   │   └── get-nav-items.ts
│   │   │   └── index.ts
│   │   ├── footer/
│   │   │   ├── ui/
│   │   │   │   ├── Footer.tsx
│   │   │   │   └── Footer.module.scss
│   │   │   ├── model/
│   │   │   │   └── footer.constants.ts
│   │   │   └── index.ts
│   │   └── sidebar/
│   │       ├── ui/
│   │       │   ├── Sidebar.client.tsx
│   │       │   └── Sidebar.module.scss
│   │       ├── model/
│   │       │   └── sidebar.store.ts          # UI state (open/close)
│   │       └── index.ts
│   │
│   ├── features/                     # Пользовательские сценарии (НЕТ root index.ts!)
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   │   ├── ui/
│   │   │   │   │   ├── LoginForm.client.tsx
│   │   │   │   │   ├── LoginFormError.tsx
│   │   │   │   │   └── LoginForm.module.scss
│   │   │   │   ├── model/
│   │   │   │   │   ├── login.types.ts
│   │   │   │   │   ├── login.schema.ts
│   │   │   │   │   ├── login.constants.ts
│   │   │   │   │   └── login-form.store.ts   # UI state (show password)
│   │   │   │   ├── api/
│   │   │   │   │   ├── use-login-mutation.ts
│   │   │   │   │   └── login.endpoints.ts
│   │   │   │   ├── lib/
│   │   │   │   │   └── validate-credentials.ts
│   │   │   │   └── index.ts
│   │   │   ├── register/
│   │   │   │   └── ...
│   │   │   └── logout/
│   │   │       └── ...
│   │   ├── update-profile/
│   │   │   ├── ui/
│   │   │   │   ├── UpdateProfileForm.client.tsx
│   │   │   │   ├── AvatarUpload.client.tsx
│   │   │   │   └── UpdateProfileForm.module.scss
│   │   │   ├── model/
│   │   │   │   ├── update-profile.types.ts
│   │   │   │   ├── update-profile.schema.ts
│   │   │   │   ├── update-profile.constants.ts
│   │   │   │   └── update-profile-form.store.ts
│   │   │   ├── api/
│   │   │   │   ├── use-update-profile-mutation.ts
│   │   │   │   └── update-profile.endpoints.ts
│   │   │   ├── lib/
│   │   │   │   ├── transform-profile-data.ts
│   │   │   │   └── handle-update-error.ts
│   │   │   └── index.ts
│   │   └── toggle-theme/
│   │       ├── ui/
│   │       │   ├── ThemeToggle.client.tsx
│   │       │   └── ThemeToggle.module.scss
│   │       ├── model/
│   │       │   ├── theme.types.ts
│   │       │   ├── theme.constants.ts
│   │       │   └── theme.store.ts            # UI state (theme preference)
│   │       ├── lib/
│   │       │   └── apply-theme.ts
│   │       └── index.ts
│   │
│   ├── entities/                     # Бизнес-сущности (НЕТ root index.ts!)
│   │   ├── user/
│   │   │   ├── api/
│   │   │   │   ├── user.contracts.ts         # Zod схемы / DTO
│   │   │   │   ├── user.requests.ts          # Чистые fetch-функции
│   │   │   │   ├── user.queries.ts           # queryOptions / keys factories
│   │   │   │   ├── user.endpoints.ts
│   │   │   │   ├── user.fetch-config.ts
│   │   │   │   ├── user.errors.ts
│   │   │   │   ├── user.actions.ts           # Server Actions
│   │   │   │   ├── use-user-query.ts         # Client hooks (опционально)
│   │   │   │   └── index.ts
│   │   │   ├── model/
│   │   │   │   ├── user.types.ts
│   │   │   │   ├── user.schemas.ts
│   │   │   │   ├── user.constants.ts
│   │   │   │   └── user.enums.ts
│   │   │   ├── ui/
│   │   │   │   ├── UserAvatar.tsx            # Server component по умолчанию
│   │   │   │   ├── UserCard.tsx
│   │   │   │   ├── UserBadge.tsx
│   │   │   │   ├── UserCardError.tsx
│   │   │   │   ├── UserAvatar.module.scss
│   │   │   │   └── UserCard.module.scss
│   │   │   ├── lib/
│   │   │   │   ├── format-user-name.ts
│   │   │   │   └── user-permissions.ts
│   │   │   └── index.ts
│   │   └── post/
│   │       ├── api/
│   │       │   ├── post.contracts.ts
│   │       │   ├── post.requests.ts
│   │       │   ├── post.queries.ts
│   │       │   ├── post.endpoints.ts
│   │       │   ├── post.fetch-config.ts
│   │       │   ├── post.errors.ts
│   │       │   ├── post.actions.ts
│   │       │   ├── use-post-query.ts
│   │       │   └── index.ts
│   │       ├── model/
│   │       │   ├── post.types.ts
│   │       │   ├── post.schemas.ts
│   │       │   ├── post.constants.ts
│   │       │   └── post.enums.ts
│   │       ├── ui/
│   │       │   ├── PostCard.tsx
│   │       │   ├── PostContent.tsx
│   │       │   └── PostCard.module.scss
│   │       ├── lib/
│   │       │   └── format-post-date.ts
│   │       └── index.ts
│   │
│   └── shared/                       # Общая инфраструктура (НЕТ root index.ts!)
│       ├── api/
│       │   ├── fetch-client/
│       │   │   ├── fetch-client.ts
│       │   │   ├── fetch-client.types.ts
│       │   │   ├── fetch-client.constants.ts
│       │   │   ├── fetch-client.errors.ts
│       │   │   └── index.ts
│       │   ├── endpoints.ts
│       │   └── index.ts
│       ├── config/
│       │   ├── env.ts
│       │   ├── routes.ts
│       │   ├── app.config.ts
│       │   ├── navigation.config.ts
│       │   └── index.ts
│       ├── lib/
│       │   ├── cn.ts
│       │   ├── date/
│       │   │   ├── format-date.ts
│       │   │   ├── parse-date.ts
│       │   │   ├── date.constants.ts
│       │   │   └── index.ts
│       │   ├── storage/
│       │   │   ├── local-storage.ts
│       │   │   ├── storage.constants.ts
│       │   │   └── index.ts
│       │   ├── error/
│       │   │   ├── error.types.ts
│       │   │   ├── error.constants.ts
│       │   │   ├── error-classes.ts
│       │   │   ├── error-parser.ts
│       │   │   ├── error-logger.ts
│       │   │   └── index.ts
│       │   ├── validation/
│       │   │   ├── validation.types.ts
│       │   │   ├── validation.constants.ts
│       │   │   ├── validators.ts
│       │   │   └── index.ts
│       │   └── index.ts
│       ├── ui/                       # НЕТ root index.ts! Импорт: '@/shared/ui/button'
│       │   ├── button/
│       │   │   ├── Button.tsx
│       │   │   ├── button.constants.ts
│       │   │   ├── Button.module.scss
│       │   │   └── index.ts
│       │   ├── input/
│       │   │   ├── Input.tsx
│       │   │   ├── input.constants.ts
│       │   │   ├── Input.module.scss
│       │   │   └── index.ts
│       │   ├── dialog/
│       │   │   ├── Dialog.client.tsx
│       │   │   ├── dialog.constants.ts
│       │   │   ├── Dialog.module.scss
│       │   │   └── index.ts
│       │   ├── card/
│       │   │   ├── Card.tsx
│       │   │   ├── Card.module.scss
│       │   │   └── index.ts
│       │   ├── spinner/
│       │   │   ├── Spinner.tsx
│       │   │   ├── spinner.constants.ts
│       │   │   ├── Spinner.module.scss
│       │   │   └── index.ts
│       │   ├── skeleton/
│       │   │   ├── Skeleton.tsx
│       │   │   ├── Skeleton.module.scss
│       │   │   └── index.ts
│       │   ├── error-boundary/
│       │   │   ├── ErrorBoundary.client.tsx
│       │   │   ├── ErrorFallback.tsx
│       │   │   ├── ErrorBoundary.module.scss
│       │   │   └── index.ts
│       │   └── error-message/
│       │       ├── ErrorMessage.tsx
│       │       ├── ErrorMessage.module.scss
│       │       └── index.ts
│       ├── hooks/
│       │   ├── use-media-query/
│       │   │   ├── use-media-query.ts
│       │   │   ├── media-query.constants.ts
│       │   │   └── index.ts
│       │   ├── use-debounce.ts
│       │   ├── use-error-handler.ts
│       │   ├── use-local-storage.ts
│       │   ├── use-theme.ts
│       │   └── index.ts
│       ├── constants/
│       │   ├── common.constants.ts
│       │   ├── validation.constants.ts
│       │   ├── error.constants.ts
│       │   └── index.ts
│       └── types/
│           ├── utility.types.ts              # Только Nullable<T>, DeepPartial и т.п.
│           ├── error.types.ts
│           └── index.ts
│
├── .env.local
├── .env.example
├── .eslintrc.json
├── .prettierrc
├── next.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

## Server / Client границы

- **Server Components по умолчанию** — никакого суффикса не требуется.
- **`.client.tsx`** — только если используется состояние, эффекты или браузерные API.
- **NO `dynamic(..., { ssr: false })`** без явного обоснования.
- `QueryClient` — SSR-safe singleton (см. data-fetching.md).

## Где живут мутации

- **Мутации** — в `features/`, а не в `entities/`.
- **Queries / fetch-функции** — в `entities/<name>/api/`.
- **Server Actions** — в `entities/<name>/api/` или `features/<name>/api/`.

## Shared-слой: правила

- `shared/lib/` — сегментировать по ответственности (`date/`, `storage/`, `error/`, `validation/`), без случайных хелперов.
- `shared/types/` — только generic utility types (`Nullable<T>`, `DeepPartial`), не бизнес-сущности.
- `shared/ui/` — **нет** корневого `index.ts`, импортировать напрямую в слайс.
- `shared/hooks/` — хуки общего назначения.
- `shared/constants/` — общие константы.
- `shared/config/` — env, routes, app config.
