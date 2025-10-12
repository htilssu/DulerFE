# Angular Project Structure - Best Practices Guide

This document explains the folder structure and purpose of each directory in this Angular application.

## 📁 Project Structure Overview

```
src/
│
├── app/
│   ├── core/                 # Singleton services and app-wide utilities
│   ├── shared/               # Reusable components, directives, pipes
│   ├── features/             # Feature modules (lazy-loaded)
│   ├── layouts/              # Application layouts
│   ├── app-routing.module.ts # Root routing configuration
│   ├── app.component.ts      # Root component
│   └── app.module.ts         # Root module
│
├── assets/                   # Static assets
├── environments/             # Environment configurations
├── index.html                # Main HTML file
├── main.ts                   # Application entry point
└── styles.scss               # Global styles
```

---

## 📂 Detailed Folder Structure

### 1. **`app/core/`** - Core Module (Singleton Services)

**Purpose:** Contains singleton services, interceptors, and guards that are used throughout the entire application. This module should be imported **only once** in `AppModule`.

```
core/
├── interceptors/         # HTTP interceptors
│   ├── auth.interceptor.ts
│   ├── error.interceptor.ts
│   └── loading.interceptor.ts
│
├── guards/               # Route guards
│   ├── auth.guard.ts
│   ├── role.guard.ts
│   └── unsaved-changes.guard.ts
│
├── services/             # Global singleton services
│   ├── auth.service.ts
│   ├── storage.service.ts
│   ├── notification.service.ts
│   └── api.service.ts
│
├── core.module.ts        # Core module definition
└── index.ts              # Barrel export
```

**What belongs here:**
- Authentication/Authorization services
- HTTP interceptors (auth tokens, error handling)
- Route guards (auth, role-based access)
- Global state management services
- API services
- Logger services
- Storage services (LocalStorage, SessionStorage)

**Best Practices:**
- Import `CoreModule` only in `AppModule`
- Use `@Injectable({ providedIn: 'root' })` for singleton services
- Add guard in `CoreModule` to prevent re-import:
  ```typescript
  constructor(@Optional() @SkipSelf() parentModule: CoreModule) {
    if (parentModule) {
      throw new Error('CoreModule is already loaded. Import it only in AppModule');
    }
  }
  ```

---

### 2. **`app/shared/`** - Shared Module (Reusable Components)

**Purpose:** Contains reusable components, directives, pipes, and utilities that can be shared across multiple feature modules.

```
shared/
├── components/           # Dumb/presentational components
│   ├── button/
│   │   ├── button.component.ts
│   │   ├── button.component.html
│   │   ├── button.component.scss
│   │   └── button.component.spec.ts
│   ├── modal/
│   ├── table/
│   ├── pagination/
│   └── loader/
│
├── directives/           # Custom directives
│   ├── highlight.directive.ts
│   ├── click-outside.directive.ts
│   └── lazy-load.directive.ts
│
├── pipes/                # Custom pipes
│   ├── safe-html.pipe.ts
│   ├── truncate.pipe.ts
│   └── date-format.pipe.ts
│
├── models/               # Shared interfaces/types
│   ├── user.model.ts
│   ├── response.model.ts
│   └── common.types.ts
│
├── utils/                # Utility functions
│   ├── validators.ts
│   ├── helpers.ts
│   └── constants.ts
│
└── shared.module.ts      # Shared module definition
```

**What belongs here:**
- Reusable UI components (buttons, cards, modals, tables)
- Custom directives (tooltip, highlight, permissions)
- Custom pipes (date formatting, text truncation)
- Shared interfaces and types
- Utility functions and helpers
- Constants and enums

**Best Practices:**
- Components should be "dumb" (presentational only)
- Export all components, directives, and pipes in `SharedModule`
- Import `SharedModule` in feature modules that need these components
- Don't include services here (use CoreModule for that)

---

### 3. **`app/features/`** - Feature Modules (Lazy Loading)

**Purpose:** Each feature is self-contained with its own routing, components, services, and models. Features should be lazy-loaded for better performance.

```
features/
├── auth/                     # Authentication feature
│   ├── login/
│   │   ├── login.component.ts
│   │   ├── login.component.html
│   │   ├── login.component.scss
│   │   └── login.component.spec.ts
│   ├── register/
│   ├── forgot-password/
│   ├── services/
│   │   └── auth-api.service.ts
│   ├── auth-routing.module.ts
│   └── auth.module.ts
│
├── dashboard/                # Dashboard feature
│   ├── components/           # Feature-specific components
│   │   ├── stats-card/
│   │   └── chart-widget/
│   ├── pages/                # Smart/container components
│   │   └── dashboard-home/
│   ├── services/
│   │   └── dashboard.service.ts
│   ├── dashboard-routing.module.ts
│   └── dashboard.module.ts
│
└── products/                 # Products feature
    ├── components/           # Reusable within this feature
    │   ├── product-card/
    │   └── product-list/
    ├── pages/                # Route components
    │   ├── product-detail/
    │   ├── product-list/
    │   └── product-create/
    ├── services/
    │   └── product.service.ts
    ├── models/
    │   └── product.model.ts
    ├── product-routing.module.ts
    └── product.module.ts
```

**What belongs here:**
- Feature-specific components (smart and dumb)
- Feature routing configuration
- Feature-specific services (not singletons)
- Feature-specific models and interfaces
- State management for the feature (NgRx, etc.)

**Best Practices:**
- Each feature should be lazy-loaded
- Use `pages/` for route components (smart/container)
- Use `components/` for presentational components
- Feature services are provided at the module level
- Example routing:
  ```typescript
  // In app-routing.module.ts
  {
    path: 'products',
    loadChildren: () => import('./features/products/product.module').then(m => m.ProductModule)
  }
  ```

---

### 4. **`app/layouts/`** - Layout Components

**Purpose:** Contains layout templates that wrap around feature components (header, sidebar, footer).

```
layouts/
├── main-layout/              # Authenticated user layout
│   ├── main-layout.component.ts
│   ├── main-layout.component.html
│   ├── main-layout.component.scss
│   ├── header/
│   ├── sidebar/
│   └── footer/
│
├── auth-layout/              # Authentication pages layout
│   ├── auth-layout.component.ts
│   ├── auth-layout.component.html
│   └── auth-layout.component.scss
│
├── admin-layout/             # Admin panel layout
└── layout.module.ts
```

**What belongs here:**
- Main application layout (with header, sidebar, footer)
- Authentication layout (login, register pages)
- Admin layout
- Layout-specific components

**Best Practices:**
- Use `<router-outlet>` in layouts to render feature components
- Import layouts in routing configuration
- Example:
  ```typescript
  {
    path: '',
    component: MainLayoutComponent,
    children: [
      { path: 'dashboard', loadChildren: ... },
      { path: 'products', loadChildren: ... }
    ]
  }
  ```

---

### 5. **`assets/`** - Static Assets

**Purpose:** Store all static files like images, icons, fonts, and i18n translations.

```
assets/
├── images/                   # Image files
│   ├── logo.png
│   └── background.jpg
├── icons/                    # Icon files (SVG, PNG)
│   └── user-icon.svg
├── fonts/                    # Custom fonts
│   └── custom-font.woff2
└── i18n/                     # Translation files
    ├── en.json
    ├── vi.json
    └── ja.json
```

**What belongs here:**
- Images (logos, backgrounds, product images)
- Icons (SVG, PNG, ICO)
- Fonts (WOFF, WOFF2, TTF)
- i18n/l10n translation files
- Static JSON data files
- Audio/video files

---

### 6. **`environments/`** - Environment Configuration

**Purpose:** Store environment-specific configurations (API URLs, feature flags, etc.).

```
environments/
├── environment.ts            # Development environment
├── environment.prod.ts       # Production environment
└── environment.staging.ts    # Staging environment
```

**What belongs here:**
- API base URLs
- Feature flags
- Third-party API keys (non-sensitive)
- Environment-specific settings

**Example:**
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  firebase: { /* config */ },
  enableDebug: true
};
```

**Best Practices:**
- Never commit sensitive API keys
- Use Angular's build configurations to swap environments
- Access via `import { environment } from '@environments/environment'`

---

## 📋 File Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Component | `*.component.ts` | `product-list.component.ts` |
| Service | `*.service.ts` | `auth.service.ts` |
| Module | `*.module.ts` | `shared.module.ts` |
| Routing | `*-routing.module.ts` | `app-routing.module.ts` |
| Directive | `*.directive.ts` | `highlight.directive.ts` |
| Pipe | `*.pipe.ts` | `date-format.pipe.ts` |
| Guard | `*.guard.ts` | `auth.guard.ts` |
| Interceptor | `*.interceptor.ts` | `error.interceptor.ts` |
| Model/Interface | `*.model.ts` or `*.interface.ts` | `user.model.ts` |
| Spec (test) | `*.spec.ts` | `auth.service.spec.ts` |

---

## 🎯 Best Practices Summary

### Module Organization
1. **CoreModule**: Import once in `AppModule` - singleton services only
2. **SharedModule**: Import in every feature that needs shared components
3. **Feature Modules**: Lazy-load for better performance
4. **Layout Module**: Define layouts and use with routing

### Component Structure
- **Smart Components** (Container): In `pages/` - handles business logic, data fetching
- **Dumb Components** (Presentational): In `components/` - receives data via `@Input()`, emits via `@Output()`

### Lazy Loading
```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: '',
    component: MainLayoutComponent,
    children: [
      {
        path: 'dashboard',
        loadChildren: () => import('./features/dashboard/dashboard.module').then(m => m.DashboardModule)
      },
      {
        path: 'products',
        loadChildren: () => import('./features/products/product.module').then(m => m.ProductModule)
      }
    ]
  },
  {
    path: 'auth',
    component: AuthLayoutComponent,
    children: [
      {
        path: '',
        loadChildren: () => import('./features/auth/auth.module').then(m => m.AuthModule)
      }
    ]
  }
];
```

### State Management (if using NgRx/NGXS)
```
features/products/
├── store/
│   ├── actions/
│   ├── effects/
│   ├── reducers/
│   └── selectors/
```

### Testing
- Place test files next to the source files: `*.spec.ts`
- Use `ng test` for unit tests
- Use `ng e2e` for end-to-end tests

### Path Aliases (tsconfig.json)
```json
{
  "compilerOptions": {
    "paths": {
      "@core/*": ["src/app/core/*"],
      "@shared/*": ["src/app/shared/*"],
      "@features/*": ["src/app/features/*"],
      "@layouts/*": ["src/app/layouts/*"],
      "@environments/*": ["src/environments/*"]
    }
  }
}
```

---

## 🚀 Quick Start Checklist

- [ ] Create `CoreModule` with singleton services
- [ ] Create `SharedModule` with reusable components
- [ ] Organize features into separate modules
- [ ] Configure lazy loading for feature modules
- [ ] Set up layouts (main, auth, admin)
- [ ] Configure environment files
- [ ] Set up path aliases in `tsconfig.json`
- [ ] Implement route guards and interceptors
- [ ] Add i18n support if needed
- [ ] Configure state management if needed (NgRx, Akita, etc.)

---

## 📚 Additional Resources

- [Angular Style Guide](https://angular.io/guide/styleguide)
- [Angular Architecture Best Practices](https://angular.io/guide/architecture)
- [Lazy Loading Feature Modules](https://angular.io/guide/lazy-loading-ngmodules)
- [Angular Folder Structure by Experts](https://itnext.io/choosing-a-highly-scalable-folder-structure-in-angular-d987de65ec7)

---

**Last Updated:** 2024
**Maintained By:** Development Team
