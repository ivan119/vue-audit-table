# Changelog

All notable changes to `vue-audit-table` are documented here.

---

## [1.2.0] - 2026-03-28

### ✨ New Features
- **`theme` prop** (`'light' | 'dark'`): built-in light and dark mode presets — just pass `theme="dark"` and you're done
- **`colors` prop** (object): replace 5 individual color props with a single `colors` object for partial overrides on top of any theme
  ```ts
  { unchanged?: string; old?: string; new?: string; border?: string; text?: string }
  ```
- **Local dev playground** (`src/App.vue` + `src/main.ts`): interactive dark/light toggle with live JSON editing for debugging during development

### 🔄 Breaking Changes
- The following props are **removed** in favour of the new `colors` object:
  | Removed prop          | Replacement              |
  |-----------------------|--------------------------|
  | `oldValueColor`       | `colors.old`             |
  | `newValueColor`       | `colors.new`             |
  | `unchangedValueColor` | `colors.unchanged`       |
  | `borderColor`         | `colors.border`          |
  | `textColor`           | `colors.text`            |

### Migration

```vue
<!-- Before (v1.1.x) -->
<AuditTable
  :old-value="old"
  :new-value="new"
  old-value-color="#ffd6d6"
  new-value-color="#d4edda"
  unchanged-value-color="#ffffff"
  border-color="#ccc"
  text-color="#000"
/>

<!-- After (v1.2.0) -->
<AuditTable
  :old-value="old"
  :new-value="new"
  theme="light"
/>

<!-- Or with custom overrides -->
<AuditTable
  :old-value="old"
  :new-value="new"
  theme="dark"
  :colors="{ old: '#7c2d2d', new: '#14532d' }"
/>
```

---

## [1.1.0] - 2026-03-22

### ✨ New Features
- Customizable colors via individual props: `oldValueColor`, `newValueColor`, `unchangedValueColor`, `borderColor`, `textColor`
- Fully reactive: component re-renders automatically on any prop change

---

## [1.0.2] - 2026-03-17

### 🐛 Bug Fixes
- Fixed UMD/ESM build overload issue

### 📦 Chores
- Added full package metadata (license, repository, author, keywords)

---

## [1.0.0] - Initial Release

- Deep object diff with nested structure support
- Color-coded rows: unchanged (white), old/deleted (red), new/added (green)
- Zero dependencies (peer: Vue 3)
- TypeScript support
- Works with Vue 3, Nuxt 3, Nuxt 4, Vite
