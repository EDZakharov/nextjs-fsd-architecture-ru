# Примеры и конфигурации

## Компонент с CSS Module

### `src/shared/ui/button/Button.tsx`

```tsx
import { cn } from '@/shared/lib/cn'
import { BUTTON_VARIANTS, BUTTON_SIZES } from './button.constants'
import type { ButtonVariant, ButtonSize } from './button.constants'
import styles from './Button.module.scss'

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant
  size?: ButtonSize
  isLoading?: boolean
}

export function Button({
  variant = 'primary',
  size = 'md',
  isLoading = false,
  className,
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      className={cn(styles.button, className)}
      data-variant={variant}
      data-size={size}
      disabled={isLoading || props.disabled}
      {...props}
    >
      {isLoading ? <span className={styles.spinner} /> : children}
    </button>
  )
}
```

### `src/shared/ui/button/Button.module.scss`

```scss
@use '@/app/styles/mixins/responsive' as *;
@use '@/app/styles/mixins/effects' as *;
@use '@/app/styles/mixins/animations' as *;

.button {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  font-weight: 500;
  border-radius: var(--radius-lg);
  cursor: pointer;
  @include transition(all, 0.15s);

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  &[data-variant='primary'] {
    background: var(--bg-button-primary);
    color: var(--text-inverted);
    &:hover:not(:disabled) { background: var(--bg-button-hover); }
  }

  &[data-variant='secondary'] {
    background: var(--bg-button-secondary);
    color: var(--text-primary);
    border: 1px solid var(--border-primary);
    &:hover:not(:disabled) { background: var(--bg-tertiary); }
  }

  &[data-size='sm'] { padding: var(--space-2) var(--space-3); font-size: 0.875rem; }
  &[data-size='md'] { padding: var(--space-3) var(--space-4); font-size: 1rem; }
  &[data-size='lg'] { padding: var(--space-4) var(--space-6); font-size: 1.125rem; }
}

.spinner {
  @include spinner(16px, 2px, currentColor);
}
```

## Страница с SCSS

### `src/pages/home/ui/HomePage.tsx`

```tsx
import { Header } from '@/widgets/header'
import { Footer } from '@/widgets/footer'
import styles from './HomePage.module.scss'

export function HomePage() {
  return (
    <div className={styles.page}>
      <Header />
      <main className={styles.main}>
        <h1 className={styles.title}>Welcome</h1>
        <p className={styles.description}>
          Built with Next.js 16 & FSD Architecture
        </p>
      </main>
      <Footer />
    </div>
  )
}
```

### `src/pages/home/ui/HomePage.module.scss`

```scss
@use '@/app/styles/mixins/flex' as *;
@use '@/app/styles/mixins/responsive' as *;
@use '@/app/styles/mixins/typography' as *;

.page {
  @include flex-column;
  min-height: 100dvh;
}

.main {
  flex: 1;
  @include flex-center;
  @include flex-column(var(--space-6));
  padding: var(--space-8);
  @include mobile { padding: var(--space-4); }
}

.title {
  @include h1;
  text-align: center;
  @include mobile { font-size: 2rem; }
}

.description {
  @include body-text;
  text-align: center;
  max-width: 600px;
}
```

## Конфигурации

### `tsconfig.json`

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

### `next.config.ts`

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  sassOptions: {
    includePaths: ['./src/app/styles'],
  },
}

export default nextConfig
```

### `package.json` (ключевые зависимости)

```json
{
  "dependencies": {
    "next": "^16.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@tanstack/react-query": "^5.0.0",
    "zustand": "^5.0.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "sass": "^1.69.0",
    "typescript": "^5.3.0"
  }
}
```

## Чеклисты

### SCSS

- [ ] Тема-переменные в `theme/`
- [ ] Миксины в `mixins/`
- [ ] Базовые стили в `base/`
- [ ] Утилиты в `utilities/`
- [ ] Компонентные стили — `.module.scss` рядом с компонентом
- [ ] `kebab-case` для файлов, `camelCase` для классов в CSS Modules
- [ ] `--kebab-case` для CSS custom properties, `$kebab-case` для SCSS переменных
- [ ] `@use` вместо `@import`
- [ ] Mobile-first (`min-width`)
- [ ] `dvh` вместо `vh` для мобильных
- [ ] CSS custom properties для тем, без хардкод-цветов
- [ ] Вложенность максимум 3 уровня
- [ ] Минимум `@extend`

### Архитектура

- [ ] Dependency rule: `app → pages → widgets → features → entities → shared`
- [ ] Нет layer-level `index.ts` (например, `features/index.ts`)
- [ ] Нет `export *` в slice-level `index.ts`
- [ ] `app/` — только роутинг, layout, re-export
- [ ] Server Components по умолчанию, `.client.tsx` — только при необходимости
- [ ] `QueryClient` — SSR-safe singleton
- [ ] TanStack Query — серверное состояние, Zustand — только UI
- [ ] `queryOptions` фабрики для reuse prefetch/hook
- [ ] Мутации в `features/`, не в `entities/`
- [ ] `shared/lib` — сегментирован по ответственности
- [ ] `shared/types` — только generic utility types
- [ ] `shared/ui` — нет root `index.ts`
