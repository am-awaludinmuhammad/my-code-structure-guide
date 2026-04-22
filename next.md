# Next.js Project Structure Guideline

This document is the baseline guideline for structuring a Next.js project that uses **App Router**, **TypeScript**, and **TanStack Query**.

The main goals of this guideline are to:

* keep the project structure consistent
* avoid over-engineering too early
* make the codebase easier to scale
* clearly separate server state, UI state, and reusable code

---

## 1. Core Principles

### 1.1 Do not over-engineer at the start

The project structure should begin as simple as possible. New files or folders should only be introduced when there is a clear reason.

Use this rule:

* if the code is still easy to read, **do not split it yet**
* if one file starts handling multiple responsibilities, **split it**
* if logic is reused in multiple places, **extract it**

### 1.2 Organize by domain, not only by file type

Prefer:

* `features/users/users.api.ts`
* `features/users/users.hooks.ts`

Instead of:

* `api/users.ts`
* `hooks/use-users.ts`

A domain-based structure is easier to maintain as the project grows.

### 1.3 Separate server state from UI state

* **TanStack Query** is used for data coming from APIs or the backend
* **useState / useReducer / react-hook-form** is used for UI interaction state

Examples of server state:

* user list
* user detail
* dashboard statistics
* create/update/delete operations
* pagination, filtering, infinite scroll

Examples of UI state:

* modal open/close
* active tab
* selected row
* draft input
* wizard step
* dropdown state

---

## 2. Default Folder Structure

The default structure for this project is:

```txt
src/
  app/
    layout.tsx
    page.tsx
    users/
      page.tsx

  components/
    ui/
    shared/

  features/
    auth/
      auth.api.ts
      auth.hooks.ts
      auth.types.ts
    users/
      users.api.ts
      users.hooks.ts
      users.types.ts
      users.components.tsx

  lib/
    axios.ts
    query-client.ts
    utils.ts

  constants/
  types/
```

---

## 3. Folder Responsibilities

### `app/`

Only for routing and built-in Next.js route files.

Allowed here:

* `page.tsx`
* `layout.tsx`
* `loading.tsx`
* `error.tsx`
* `not-found.tsx`
* route segments

Do not keep large business logic or complex API logic here once the module starts growing.

### `components/ui/`

Generic and reusable UI components.

Examples:

* Button
* Input
* Dialog
* Table wrapper
* Skeleton

This usually contains shadcn-generated components or reusable custom UI wrappers.

### `components/shared/`

Reusable application-level components.

Examples:

* AppHeader
* Sidebar
* PageHeader
* EmptyState
* ErrorState

### `features/`

The main place for domain-based or module-based logic.

Examples of domains:

* auth
* users
* products
* profile
* dashboard

Each feature may minimally contain:

* `*.api.ts`
* `*.hooks.ts`
* `*.types.ts`
* `*.components.tsx` if needed

### `lib/`

Utility and lightweight infrastructure helpers.

Examples:

* axios instance
* query client factory
* formatter
* common helper functions
* environment parser

### `constants/`

Global application constants.

Examples:

* route names
* storage keys
* global regex patterns
* lightweight enums or configuration constants

### `types/`

Global shared types that are truly cross-feature.

If a type is only used in one feature, keep it inside that feature.

---

## 4. Naming Convention

### 4.1 File naming

Use kebab-case or a consistent feature-based naming pattern.

Examples:

* `users.api.ts`
* `users.hooks.ts`
* `users.types.ts`
* `users.components.tsx`
* `query-client.ts`
* `app-header.tsx`

### 4.2 Hook naming

Custom hooks must always start with `use`.

Examples:

* `useUsersQuery`
* `useUserDetailQuery`
* `useCreateUserMutation`

### 4.3 Component naming

Use PascalCase.

Examples:

* `UsersList`
* `UserForm`
* `AppHeader`

### 4.4 API function naming

Use clear verbs.

Examples:

* `getUsers`
* `getUserDetail`
* `createUser`
* `updateUser`
* `deleteUser`

---

## 5. TanStack Query Usage Rules

### Use TanStack Query for:

* fetching list data
* fetching detail data
* create/update/delete mutations
* caching server responses
* automatic refetching
* pagination
* infinite scroll
* backend-driven filtering
* optimistic updates when necessary

### Do not use TanStack Query for:

* modal state
* dropdown state
* tab state
* local form input state
* UI toggles
* stepper state
* temporary selected items that do not need backend synchronization

---

## 6. Standard Layout Inside a Feature

Example for the `users` feature:

### `users.types.ts`

Contains types or interfaces for that feature.

### `users.api.ts`

Contains request functions for the backend.
It must not contain JSX.

### `users.hooks.ts`

Contains `useQuery` and `useMutation` wrappers.
It must not contain UI components.

### `users.components.tsx`

Contains small components specific to that feature.
If the number of components grows, move them into a `components/` folder inside the feature.

---

## 7. When a File Should Be Split

A file may stay combined if:

* it is still short
* it still has one clear responsibility
* it is not reused yet
* it is still easy to read

A file should be split if:

* it becomes too long, for example more than around 200 lines and mixes multiple concerns
* one file contains types, API logic, hooks, and components all together
* one feature starts having many queries and mutations
* the number of feature-specific components increases
* schema validation starts becoming a separate concern

Allowed evolution:

From this:

```txt
features/
  users/
    users.api.ts
    users.hooks.ts
    users.types.ts
    users.components.tsx
```

Into this when the project grows:

```txt
features/
  users/
    api/
      get-users.ts
      get-user-detail.ts
      create-user.ts
    hooks/
      use-users-query.ts
      use-user-detail-query.ts
      use-create-user-mutation.ts
    types/
      user.type.ts
    components/
      users-table.tsx
      user-form.tsx
```

The principle is: **start simple, split only when needed**.

---

## 8. Query Key Convention

Every feature that uses TanStack Query should have consistent query keys.

Example:

```ts
export const userQueryKeys = {
  all: ['users'] as const,
  lists: () => [...userQueryKeys.all, 'list'] as const,
  list: (params?: Record<string, unknown>) =>
    [...userQueryKeys.lists(), params] as const,
  details: () => [...userQueryKeys.all, 'detail'] as const,
  detail: (id: string) => [...userQueryKeys.details(), id] as const,
};
```

Do not hardcode query keys everywhere without a pattern.

---

## 9. Rules for `app/` vs `features/`

### `app/`

Used for:

* composing pages
* route structure
* layouts
* server component entry points

### `features/`

Used for:

* domain logic
* API calls
* TanStack Query hooks
* feature-specific components
* schemas and feature-specific types

Simple rule:

* if the logic belongs to a business/domain module, place it in `features`
* if the logic belongs to routing or Next.js layout composition, place it in `app`

---

## 10. General Code Rules

### Required

* use TypeScript
* avoid `any` unless absolutely necessary
* separate API functions from UI
* use query hooks instead of fetching directly in many components
* keep naming consistent
* only create reusable components when they are actually reusable

### Avoid

* global folders becoming bloated too early
* one file owning every responsibility
* random hardcoded query keys
* storing API logic inside page components without a reason
* splitting files too early

---

## 11. Baseline Decisions for This Project

The default decisions for this project are:

1. use **App Router**
2. use **TypeScript**
3. use **TanStack Query** for client-side server state
4. use a **simple feature-based structure**
5. do not start with a fully enterprise-level folder split
6. split files **gradually**, not from day one

---

## 12. Checklist When Adding a New Feature

When creating a new feature, check the following:

* is this a new domain?
* does it need API requests?
* does it need queries or mutations?
* are the types only used inside this feature?
* does it need feature-specific components?

If yes, start with the minimum structure below:

```txt
features/
  feature-name/
    feature-name.api.ts
    feature-name.hooks.ts
    feature-name.types.ts
```

Add `feature-name.components.tsx` only if needed.

---

## 13. Final Note

This guideline is not meant to be rigid. It is a baseline to keep the project clean, lightweight, and scalable.

The principle is:

* not too little until it becomes messy
* not too much until it becomes over-engineered
* start simple, then scale intentionally
