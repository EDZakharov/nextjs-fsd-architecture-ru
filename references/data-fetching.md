# SSR-safe Data Fetching

## QueryProvider (обязательный паттерн)

Единственно правильный способ создавать QueryClient в Next.js App Router. Предотвращает утечки памяти на сервере и hydration mismatches.

### `src/app/providers/query-provider.client.tsx`

```tsx
'use client'

import { isServer, QueryClient, QueryClientProvider } from '@tanstack/react-query'

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        // Критично для SSR: предотвращает немедленный refetch на клиенте после hydration
        staleTime: 60 * 1000,
      },
    },
  })
}

let browserQueryClient: QueryClient | undefined

function getQueryClient() {
  if (isServer) {
    // Сервер: новый инстанс на каждый запрос
    return makeQueryClient()
  }
  // Клиент: singleton
  if (!browserQueryClient) browserQueryClient = makeQueryClient()
  return browserQueryClient
}

export function QueryProvider({ children }: { children: React.ReactNode }) {
  const queryClient = getQueryClient()

  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  )
}

// Экспорт для prefetch в Server Components
export { getQueryClient }
```

## queryOptions фабрика

Паттерн `queryOptions` позволяет делить конфигурацию между Server Prefetch и Client Hooks.

### `src/entities/user/api/user.queries.ts`

```tsx
import { queryOptions } from '@tanstack/react-query'
import { getCurrentUser, getUserById } from './user.requests'

export const userQueries = {
  all: () => ['user'] as const,

  current: () =>
    queryOptions({
      queryKey: [...userQueries.all(), 'current'] as const,
      queryFn: getCurrentUser,
    }),

  byId: (id: string) =>
    queryOptions({
      queryKey: [...userQueries.all(), 'byId', id] as const,
      queryFn: () => getUserById(id),
    }),
}
```

## Prefetch на уровне FSD Pages

В строгом FSD `app/profile/page.tsx` — только адаптер. Логика страницы живёт в `pages/`.

### `src/pages/profile/ui/ProfilePage.tsx`

```tsx
import { dehydrate, HydrationBoundary } from '@tanstack/react-query'
import { getQueryClient } from '@/app/providers/query-provider.client'
import { userQueries } from '@/entities/user/api'
import { ProfileView } from './ProfileView.client'
import styles from './ProfilePage.module.scss'

export async function ProfilePage() {
  const queryClient = getQueryClient()

  // Prefetch на сервере
  await queryClient.prefetchQuery(userQueries.current())

  return (
    <div className={styles.page}>
      <HydrationBoundary state={dehydrate(queryClient)}>
        {/* Интерактивная часть — клиентский компонент */}
        <ProfileView />
      </HydrationBoundary>
    </div>
  )
}
```

### `app/(dashboard)/profile/page.tsx` (роутинг-оболочка)

```tsx
// Тонкий адаптер: только связывает Next.js роутинг с FSD-реализацией
export { ProfilePage as default } from '@/pages/profile'
```

## Fetch-функции (entities)

### `src/entities/user/api/user.requests.ts`

```tsx
import { fetchClient } from '@/shared/api'
import { userEndpoints } from './user.endpoints'

export async function getCurrentUser() {
  const response = await fetchClient(userEndpoints.current)
  if (!response.ok) throw new Error('Failed to fetch user')
  return response.json()
}

export async function getUserById(id: string) {
  const response = await fetchClient(userEndpoints.byId(id))
  if (!response.ok) throw new Error('Failed to fetch user')
  return response.json()
}
```

## Endpoints и constants

### `src/entities/user/api/user.endpoints.ts`

```tsx
export const userEndpoints = {
  current: '/api/user',
  byId: (id: string) => `/api/user/${id}`,
} as const
```

## Client hooks (опционально)

### `src/entities/user/api/use-user-query.ts`

```tsx
'use client'

import { useQuery } from '@tanstack/react-query'
import { userQueries } from './user.queries'

export function useUserQuery() {
  return useQuery(userQueries.current())
}
```

## Mutations (features)

### `src/features/auth/login/api/use-login-mutation.ts`

```tsx
'use client'

import { useMutation } from '@tanstack/react-query'
import { loginRequest } from './login.requests'

export function useLoginMutation() {
  return useMutation({
    mutationFn: loginRequest,
  })
}
```
