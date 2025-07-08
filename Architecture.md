# Architecture

For the full diagram and details, see docs/architecture-overview.md in the repository. This page provides a concise summary.

## Layered Overview

1. **Presentation Layer** – React Native screens/components.
2. **State/Context** – Auth, Theme contexts.
3. **Domain Hooks** – Stateless business logic.
4. **Services** – Side-effects (notifications, biometric auth).
5. **Data Layer** – SQLite via utils/database.ts.

---

## Data Flow

```
UI → Context/Hook → Service / SQLite → Context update → UI
```

All data is stored locally (offline-first). 