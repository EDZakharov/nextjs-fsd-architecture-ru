# SCSS-архитектура

## Структура

```
src/app/styles/
├── base/
│   ├── _reset.scss
│   ├── _typography.scss
│   ├── _layout.scss
│   └── _animations.scss
├── theme/
│   ├── _variables.scss
│   ├── _colors.scss
│   ├── _spacing.scss
│   ├── _breakpoints.scss
│   ├── _shadows.scss
│   └── _radius.scss
├── mixins/
│   ├── _flex.scss
│   ├── _grid.scss
│   ├── _responsive.scss
│   ├── _theme.scss
│   ├── _effects.scss
│   ├── _typography.scss
│   ├── _animations.scss
│   ├── _scrollbar.scss
│   └── _skeleton.scss
├── utilities/
│   ├── _spacing.scss
│   ├── _display.scss
│   ├── _text.scss
│   ├── _effects.scss
│   └── _animations.scss
├── _index.scss
└── globals.scss
```

## Темы

### `_variables.scss`

```scss
:root {
  // Backgrounds
  --bg-primary: #e4e3e3;
  --bg-secondary: #fefefe;
  --bg-secondary-stable: #fefefee3;
  --bg-tertiary: #eeeeee;
  --bg-tertiary-stable: #d3d3d349;

  // Interactive
  --bg-button-primary: #75b1ffd5;
  --bg-button-secondary: #75b1ff3a;
  --bg-button-hover: #5e9ae6;
  --bg-button-active: #4a7bc2;

  // Text
  --text-primary: #1a1a1a;
  --text-secondary: rgba(0, 0, 0, 0.8);
  --text-tertiary: rgba(0, 0, 0, 0.6);
  --text-disabled: rgba(0, 0, 0, 0.4);
  --text-inverted: #ffffff;

  // Semantic
  --color-success: #13d159;
  --color-warning: #fbbf24;
  --color-error: #ef4444;
  --color-info: #75b1ffec;
  --color-purple: #5e5ce6;

  // Borders
  --border-primary: rgba(29, 29, 29, 0.6);
  --border-secondary: rgba(211, 211, 211, 0.47);
  --border-tertiary: #75b1ffd5;
  --border-focus: #5e5ce6;

  // Nav
  --nav-active: #4387df;
  --nav-inactive: #9ca3af;
  --nav-bg: rgba(255, 255, 255, 0.9);

  // Shadows
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);

  // Blur
  --blur-sm: 4px;
  --blur-md: 8px;
  --blur-lg: 12px;
  --blur-xl: 16px;

  // Radius
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-3xl: 32px;
  --radius-full: 9999px;

  // Spacing
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;

  // Skeleton
  --skeleton-base: #f7f7f7;
  --skeleton-highlight: #ffffff;
  --skeleton-base-alt: #e9e7e7;

  // Brand
  --brand-purple: #5e5ce6;
  --brand-blue: #75b1ffd5;
  --brand-green: #13d159;
}

.dark {
  --bg-primary: #0f0f0f;
  --bg-secondary: #1a1a25;
  --bg-secondary-stable: #232330f1;
  --bg-tertiary: #2b2b3b;
  --bg-tertiary-stable: #2d2d44;

  --bg-button-primary: #5e5ce6;
  --bg-button-secondary: #5e5ce633;
  --bg-button-hover: #7371ff;
  --bg-button-active: #4846b8;

  --text-primary: #ffffff;
  --text-secondary: rgba(255, 255, 255, 0.8);
  --text-tertiary: rgba(255, 255, 255, 0.6);
  --text-disabled: rgba(255, 255, 255, 0.4);
  --text-inverted: #000000;

  --color-success: #22c55e;
  --color-warning: #fbbf24;
  --color-error: #ef4444;
  --color-info: #60a5fa;
  --color-purple: #5e5ce6;

  --border-primary: rgba(255, 255, 255, 0.1);
  --border-secondary: rgba(255, 255, 255, 0.05);
  --border-tertiary: #5e5ce6;
  --border-focus: #7371ff;

  --nav-active: #5e5ce6;
  --nav-inactive: #6b7280;
  --nav-bg: rgba(28, 28, 28, 0.8);

  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.3);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.3);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.4);

  --skeleton-base: #232330f1;
  --skeleton-highlight: #41476d46;
  --skeleton-base-alt: #2a2a3a;

  --brand-purple: #5e5ce6;
  --brand-blue: #75b1ffd5;
  --brand-green: #22c55e;
}
```

### `_colors.scss`

```scss
:root {
  --white-100: #ffffff;

  --purple-100: #f3f2ff;
  --purple-200: #e0deff;
  --purple-300: #c9c6ff;
  --purple-400: #a7a3ff;
  --purple-500: #5e5ce6;
  --purple-600: #4846b8;
  --purple-700: #37359a;
  --purple-800: #282674;
  --purple-900: #1c1a54;

  --blue-100: #eff6ff;
  --blue-200: #dbeafe;
  --blue-300: #bfdbfe;
  --blue-400: #93c5fd;
  --blue-500: #60a5fa;
  --blue-600: #3b82f6;
  --blue-700: #2563eb;
  --blue-800: #1e40af;
  --blue-900: #1e3a8a;

  --green-100: #d1fae5;
  --green-200: #a7f3d0;
  --green-300: #6ee7b7;
  --green-400: #34d399;
  --green-500: #22c55e;
  --green-600: #16a34a;
  --green-700: #15803d;
  --green-800: #166534;
  --green-900: #14532d;

  --red-100: #fee2e2;
  --red-200: #fecaca;
  --red-300: #fca5a5;
  --red-400: #f87171;
  --red-500: #ef4444;
  --red-600: #dc2626;
  --red-700: #b91c1c;
  --red-800: #991b1b;
  --red-900: #7f1d1d;

  --yellow-100: #fef3c7;
  --yellow-200: #fde68a;
  --yellow-300: #fcd34d;
  --yellow-400: #fbbf24;
  --yellow-500: #f59e0b;
  --yellow-600: #d97706;
  --yellow-700: #b45309;
  --yellow-800: #92400e;
  --yellow-900: #78350f;

  --gray-100: #f3f4f6;
  --gray-200: #e5e7eb;
  --gray-300: #d1d5db;
  --gray-400: #9ca3af;
  --gray-500: #6b7280;
  --gray-600: #4b5563;
  --gray-700: #374151;
  --gray-800: #1f2937;
  --gray-900: #111827;
}
```

### `_spacing.scss`

```scss
:root {
  --space-0: 0;
  --space-px: 1px;
  --space-0-5: 2px;
  --space-1: 4px;
  --space-1-5: 6px;
  --space-2: 8px;
  --space-2-5: 10px;
  --space-3: 12px;
  --space-3-5: 14px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-7: 28px;
  --space-8: 32px;
  --space-9: 36px;
  --space-10: 40px;
  --space-11: 44px;
  --space-12: 48px;
  --space-14: 56px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;
  --space-28: 112px;
  --space-32: 128px;

  --safe-area-top: env(safe-area-inset-top);
  --safe-area-bottom: env(safe-area-inset-bottom);
  --safe-area-left: env(safe-area-inset-left);
  --safe-area-right: env(safe-area-inset-right);
}
```

### `_breakpoints.scss`

```scss
$breakpoint-xs: 375px;
$breakpoint-sm: 640px;
$breakpoint-md: 768px;
$breakpoint-lg: 1024px;
$breakpoint-xl: 1280px;
$breakpoint-2xl: 1536px;

:root {
  --breakpoint-xs: #{$breakpoint-xs};
  --breakpoint-sm: #{$breakpoint-sm};
  --breakpoint-md: #{$breakpoint-md};
  --breakpoint-lg: #{$breakpoint-lg};
  --breakpoint-xl: #{$breakpoint-xl};
  --breakpoint-2xl: #{$breakpoint-2xl};
}
```

## Миксины

### `_responsive.scss`

```scss
@use '../theme/breakpoints' as *;

@mixin xs { @media (min-width: $breakpoint-xs) { @content; } }
@mixin sm { @media (min-width: $breakpoint-sm) { @content; } }
@mixin md { @media (min-width: $breakpoint-md) { @content; } }
@mixin lg { @media (min-width: $breakpoint-lg) { @content; } }
@mixin xl { @media (min-width: $breakpoint-xl) { @content; } }
@mixin xxl { @media (min-width: $breakpoint-2xl) { @content; } }

@mixin max-xs { @media (max-width: calc($breakpoint-xs - 1px)) { @content; } }
@mixin max-sm { @media (max-width: calc($breakpoint-sm - 1px)) { @content; } }
@mixin max-md { @media (max-width: calc($breakpoint-md - 1px)) { @content; } }
@mixin max-lg { @media (max-width: calc($breakpoint-lg - 1px)) { @content; } }
@mixin max-xl { @media (max-width: calc($breakpoint-xl - 1px)) { @content; } }

@mixin between($min, $max) {
  @media (min-width: $min) and (max-width: calc($max - 1px)) { @content; }
}

@mixin mobile { @media (max-width: calc($breakpoint-md - 1px)) { @content; } }
@mixin tablet { @media (min-width: $breakpoint-md) and (max-width: calc($breakpoint-lg - 1px)) { @content; } }
@mixin desktop { @media (min-width: $breakpoint-lg) { @content; } }

@mixin portrait { @media (orientation: portrait) { @content; } }
@mixin landscape { @media (orientation: landscape) { @content; } }

@mixin hover-supported { @media (hover: hover) and (pointer: fine) { @content; } }
@mixin touch-device { @media (hover: none) and (pointer: coarse) { @content; } }
```

### `_flex.scss`

```scss
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

@mixin flex-column($gap: 0) {
  display: flex;
  flex-direction: column;
  @if $gap > 0 { gap: $gap; }
}

@mixin flex-row($gap: 0) {
  display: flex;
  flex-direction: row;
  @if $gap > 0 { gap: $gap; }
}

@mixin flex-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

@mixin flex-align($align: center) {
  display: flex;
  align-items: $align;
}

@mixin flex-justify($justify: center) {
  display: flex;
  justify-content: $justify;
}

@mixin flex-center-full {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

@mixin flex-wrap($gap: 0) {
  display: flex;
  flex-wrap: wrap;
  @if $gap > 0 { gap: $gap; }
}
```

### `_grid.scss`

```scss
@mixin grid-auto-fit($min-width: 250px, $gap: var(--space-4)) {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax($min-width, 1fr));
  gap: $gap;
}

@mixin grid-auto-fill($min-width: 250px, $gap: var(--space-4)) {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax($min-width, 1fr));
  gap: $gap;
}

@mixin grid-columns($columns: 3, $gap: var(--space-4)) {
  display: grid;
  grid-template-columns: repeat($columns, 1fr);
  gap: $gap;
}

@mixin grid-responsive($columns-mobile: 1, $columns-tablet: 2, $columns-desktop: 3, $gap: var(--space-4)) {
  display: grid;
  grid-template-columns: repeat($columns-mobile, 1fr);
  gap: $gap;
  @include md { grid-template-columns: repeat($columns-tablet, 1fr); }
  @include lg { grid-template-columns: repeat($columns-desktop, 1fr); }
}

@mixin grid-area($area-name) { grid-area: $area-name; }

@mixin grid-center {
  display: grid;
  place-items: center;
}
```

### `_theme.scss`

```scss
@mixin dark-theme {
  :global(.dark) & { @content; }
}

@mixin light-theme {
  :global(:root:not(.dark)) & { @content; }
}

@mixin themed-property($property, $light-value, $dark-value) {
  #{$property}: $light-value;
  @include dark-theme { #{$property}: $dark-value; }
}

@mixin themed-bg($light-color, $dark-color) {
  @include themed-property(background-color, $light-color, $dark-color);
}

@mixin themed-text($light-color, $dark-color) {
  @include themed-property(color, $light-color, $dark-color);
}

@mixin themed-border($light-color, $dark-color, $width: 1px, $style: solid) {
  border: $width $style $light-color;
  @include dark-theme { border-color: $dark-color; }
}
```


### `_effects.scss`

```scss
@mixin blur-backdrop($size: md) {
  $blur-map: (sm: var(--blur-sm), md: var(--blur-md), lg: var(--blur-lg), xl: var(--blur-xl));
  backdrop-filter: blur(map-get($blur-map, $size));
  -webkit-backdrop-filter: blur(map-get($blur-map, $size));
}

@mixin shadow($size: md) {
  $shadow-map: (sm: var(--shadow-sm), md: var(--shadow-md), lg: var(--shadow-lg), xl: var(--shadow-xl));
  box-shadow: map-get($shadow-map, $size);
}

@mixin gradient-bg($angle: 135deg, $color1: var(--brand-purple), $color2: var(--brand-blue)) {
  background: linear-gradient($angle, $color1, $color2);
}

@mixin gradient-animated($angle: 135deg, $color1: var(--brand-purple), $color2: var(--brand-blue), $duration: 8s) {
  background: linear-gradient($angle, $color1, $color2, $color1);
  background-size: 200% 200%;
  animation: gradient-shift $duration ease infinite;
}

@keyframes gradient-shift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

@mixin focus-ring($color: var(--border-focus), $width: 2px, $offset: 2px) {
  outline: $width solid $color;
  outline-offset: $offset;
}

@mixin truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

@mixin truncate-lines($lines: 2) {
  display: -webkit-box;
  -webkit-line-clamp: $lines;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

@mixin glass($blur: var(--blur-lg), $opacity: 0.8, $border-opacity: 0.2) {
  background: rgba(255, 255, 255, $opacity);
  backdrop-filter: blur($blur);
  -webkit-backdrop-filter: blur($blur);
  border: 1px solid rgba(255, 255, 255, $border-opacity);
  @include dark-theme {
    background: rgba(0, 0, 0, $opacity);
    border-color: rgba(255, 255, 255, $border-opacity);
  }
}
```

### `_scrollbar.scss`

```scss
@mixin scrollbar(
  $width: 8px,
  $track-color: transparent,
  $thumb-color: var(--gray-400),
  $thumb-hover-color: var(--gray-500),
  $border-radius: calc($width / 2)
) {
  scrollbar-width: thin;
  scrollbar-color: $thumb-color $track-color;

  &::-webkit-scrollbar {
    width: $width;
    height: $width;
  }
  &::-webkit-scrollbar-track {
    background: $track-color;
    border-radius: $border-radius;
  }
  &::-webkit-scrollbar-thumb {
    background: $thumb-color;
    border-radius: $border-radius;
    &:hover { background: $thumb-hover-color; }
  }
  &::-webkit-scrollbar-corner {
    background: $track-color;
  }
}

@mixin scrollbar-hide {
  scrollbar-width: none;
  &::-webkit-scrollbar { display: none; }
  -ms-overflow-style: none;
}

@mixin scrollbar-styled($width: 8px) {
  @include scrollbar($width: $width, $track-color: var(--bg-tertiary), $thumb-color: var(--gray-400), $thumb-hover-color: var(--gray-500));
  @include dark-theme {
    @include scrollbar($width: $width, $track-color: var(--bg-tertiary), $thumb-color: var(--gray-600), $thumb-hover-color: var(--gray-500));
  }
}
```

### `_skeleton.scss`

```scss
@keyframes skeleton-shimmer {
  0% { background-position: 200% 50%; }
  100% { background-position: -200% 50%; }
}

@mixin skeleton-base($duration: 1.5s, $angle: -45deg) {
  width: 100%;
  background: linear-gradient(
    $angle,
    var(--skeleton-base) 0%,
    var(--skeleton-highlight) 25%,
    var(--skeleton-base-alt) 50%,
    var(--skeleton-highlight) 75%,
    var(--skeleton-base) 100%
  );
  background-size: 200% 100%;
  animation: skeleton-shimmer $duration linear infinite;
}

@mixin skeleton-custom($base-color, $highlight-color, $duration: 1.5s) {
  width: 100%;
  background: linear-gradient(
    -45deg,
    $base-color 0%,
    $highlight-color 25%,
    $base-color 50%,
    $highlight-color 75%,
    $base-color 100%
  );
  background-size: 200% 100%;
  animation: skeleton-shimmer $duration linear infinite;
}

@mixin skeleton-text($width: 100%, $height: 1em, $radius: var(--radius-sm)) {
  @include skeleton-base;
  width: $width;
  height: $height;
  border-radius: $radius;
}

@mixin skeleton-circle($size: 40px) {
  @include skeleton-base;
  width: $size;
  height: $size;
  border-radius: 50%;
}

@mixin skeleton-rect($width: 100%, $height: 200px, $radius: var(--radius-md)) {
  @include skeleton-base;
  width: $width;
  height: $height;
  border-radius: $radius;
}
```

### `_animations.scss`

```scss
@mixin transition($property: all, $duration: 0.15s, $timing: ease, $delay: 0s) {
  transition: $property $duration $timing $delay;
}

@mixin transition-smooth($property: all) {
  @include transition($property, 0.3s, cubic-bezier(0.4, 0, 0.2, 1));
}

@mixin spinner($size: 24px, $border-width: 2px, $color: var(--brand-purple), $duration: 1s) {
  width: $size;
  height: $size;
  border: $border-width solid rgba($color, 0.2);
  border-top-color: $color;
  border-radius: 50%;
  animation: spin $duration linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@mixin fade-in($duration: 0.3s, $timing: ease-out) {
  animation: fade-in $duration $timing;
}
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@mixin slide-up($duration: 0.3s, $timing: ease-out) {
  animation: slide-up $duration $timing;
}
@keyframes slide-up {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

@mixin pulse($duration: 2s) {
  animation: pulse $duration cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

@mixin bounce($duration: 1s) {
  animation: bounce $duration infinite;
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

@mixin scale-hover($scale: 1.05, $duration: 0.2s) {
  @include transition(transform, $duration);
  @include hover-supported {
    &:hover { transform: scale($scale); }
  }
}
```

### `_typography.scss`

```scss
@mixin heading-base($size, $weight: 600, $line-height: 1.2) {
  font-size: $size;
  font-weight: $weight;
  line-height: $line-height;
  color: var(--text-primary);
}

@mixin h1 { @include heading-base(2.5rem, 700, 1.2); }
@mixin h2 { @include heading-base(2rem, 600, 1.3); }
@mixin h3 { @include heading-base(1.75rem, 600, 1.3); }
@mixin h4 { @include heading-base(1.5rem, 600, 1.4); }
@mixin h5 { @include heading-base(1.25rem, 600, 1.4); }
@mixin h6 { @include heading-base(1rem, 600, 1.5); }

@mixin body-text($size: 1rem, $weight: 400, $line-height: 1.6) {
  font-size: $size;
  font-weight: $weight;
  line-height: $line-height;
  color: var(--text-secondary);
}

@mixin small-text($size: 0.875rem, $weight: 400) {
  font-size: $size;
  font-weight: $weight;
  line-height: 1.5;
  color: var(--text-tertiary);
}

@mixin caption($size: 0.75rem, $weight: 400) {
  font-size: $size;
  font-weight: $weight;
  line-height: 1.4;
  color: var(--text-tertiary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

@mixin code-text($size: 0.875rem) {
  font-family: 'Fira Code', 'Courier New', monospace;
  font-size: $size;
  background: var(--bg-tertiary);
  padding: 0.125rem 0.375rem;
  border-radius: var(--radius-sm);
  color: var(--text-primary);
}
```

## Базовые стили

### `_reset.scss`

```scss
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-rendering: optimizeLegibility;
  font-size: 16px;
  @media (max-width: 768px) { font-size: 14px; }
  scroll-behavior: smooth;
}

body {
  min-height: 100vh;
  min-height: 100dvh;
  overflow-x: hidden;
  position: relative;
}

ul, ol { list-style: none; }
a { color: inherit; text-decoration: none; }
button {
  font: inherit;
  cursor: pointer;
  background: none;
  border: none;
  color: inherit;
}
img, picture, svg {
  display: block;
  max-width: 100%;
}
input, textarea, select {
  font: inherit;
  color: inherit;
  background: transparent;
  border: none;
  outline: none;
  &::placeholder { color: var(--text-tertiary); }
}
table {
  border-collapse: collapse;
  border-spacing: 0;
}
pre, code {
  font-family: 'Fira Code', 'Courier New', monospace;
}
:focus { outline: none; }
:focus-visible {
  outline: 2px solid var(--border-focus);
  outline-offset: 2px;
}
input:-webkit-autofill,
input:-webkit-autofill:hover,
input:-webkit-autofill:focus,
input:-webkit-autofill:active {
  -webkit-box-shadow: 0 0 0 30px var(--bg-secondary) inset !important;
  -webkit-text-fill-color: var(--text-primary) !important;
}
```

### `_layout.scss`

```scss
@use '../mixins/flex' as *;
@use '../mixins/scrollbar' as *;

body {
  font-family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: var(--bg-primary);
  color: var(--text-primary);
  position: fixed;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

#root, #__next {
  position: relative;
  height: 100%;
  width: 100%;
  @include flex-column;
  overflow: hidden;
  overscroll-behavior: none;

  &::after {
    content: "";
    overflow: hidden;
    position: absolute;
    bottom: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    opacity: 0.2;
    background-repeat: no-repeat;
    background-size: 250px;
    background-position: center calc(100% - 120px);
    background-image: url('/images/logo-light.png');
    pointer-events: none;
    .dark & { background-image: url('/images/logo-dark.png'); }
  }
}

.layout {
  display: flex;
  flex-direction: column;
  height: 100dvh;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  @include scrollbar-styled;
}

.page {
  flex: 1;
  @include flex-column;
  padding: var(--space-20) 0;
  @media (max-width: 768px) { padding: var(--space-16) 0; }
}

.page-content {
  @include flex-column(var(--space-4));
  padding: 0 var(--space-4);
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
}

input:focus, textarea:focus {
  overscroll-behavior: none;
}
```

### `_animations.scss` (base)

```scss
@keyframes gradient-shift {
  0% { background-position: 200% 50%; }
  100% { background-position: 0% 50%; }
}
@keyframes gradient-reverse {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
@keyframes slide-up {
  from { transform: translateY(100%); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
@keyframes slide-down {
  from { transform: translateY(-100%); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
@keyframes skeleton-shimmer {
  0% { background-position: 200% 50%; }
  100% { background-position: -200% 50%; }
}
```

## Утилиты

### `_animations.scss` (utilities)

```scss
.animate-gradient { animation: gradient-shift 8s linear infinite; }
.animate-gradient-reverse { animation: gradient-reverse 18s ease infinite; }
.animate-spin { animation: spin 1s linear infinite; }
.animate-fade-in { animation: fade-in 0.3s ease-out; }
.animate-slide-up { animation: slide-up 0.3s ease-out; }
.animate-slide-down { animation: slide-down 0.3s ease-out; }
.animate-pulse { animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite; }
.animate-bounce { animation: bounce 1s infinite; }
```

### `_effects.scss` (utilities)

```scss
.blur-sm { backdrop-filter: blur(var(--blur-sm)); -webkit-backdrop-filter: blur(var(--blur-sm)); }
.blur-md { backdrop-filter: blur(var(--blur-md)); -webkit-backdrop-filter: blur(var(--blur-md)); }
.blur-lg { backdrop-filter: blur(var(--blur-lg)); -webkit-backdrop-filter: blur(var(--blur-lg)); }
.blur-xl { backdrop-filter: blur(var(--blur-xl)); -webkit-backdrop-filter: blur(var(--blur-xl)); }

.shadow-sm { box-shadow: var(--shadow-sm); }
.shadow-md { box-shadow: var(--shadow-md); }
.shadow-lg { box-shadow: var(--shadow-lg); }
.shadow-xl { box-shadow: var(--shadow-xl); }
.shadow-none { box-shadow: none; }
```

### `_text.scss`

```scss
.text-truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.text-truncate-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.text-truncate-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.text-left { text-align: left; }
.text-center { text-align: center; }
.text-right { text-align: right; }

.text-thin { font-weight: 100; }
.text-normal { font-weight: 400; }
.text-medium { font-weight: 500; }
.text-semibold { font-weight: 600; }
.text-bold { font-weight: 700; }

.text-uppercase { text-transform: uppercase; }
.text-lowercase { text-transform: lowercase; }
.text-capitalize { text-transform: capitalize; }
```

## Главные файлы

### `_index.scss`

```scss
// 1. Theme
@forward 'theme/variables';
@forward 'theme/colors';
@forward 'theme/spacing';
@forward 'theme/breakpoints';
@forward 'theme/shadows';

// 2. Mixins
@forward 'mixins/flex';
@forward 'mixins/grid';
@forward 'mixins/responsive';
@forward 'mixins/theme';
@forward 'mixins/effects';
@forward 'mixins/typography';
@forward 'mixins/animations';
@forward 'mixins/scrollbar';
@forward 'mixins/skeleton';

// 3. Base
@forward 'base/reset';
@forward 'base/typography';
@forward 'base/layout';
@forward 'base/animations';

// 4. Utilities
@forward 'utilities/spacing';
@forward 'utilities/display';
@forward 'utilities/text';
@forward 'utilities/effects';
@forward 'utilities/animations';
```

### `globals.scss`

```scss
@use '@/app/styles/index' as *;
// Дополнительные глобальные стили — по необходимости
// Предпочтительнее CSS Modules на уровне компонента
```
