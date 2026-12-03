# Enterprise React Frontend Engineering Guidelines (Principal / Architect Edition)

> **Document Status:** Canonical Engineering Standard  
> **Target Stack:** React 19+ | TypeScript 5.6+ (Strict) | Vite / Next.js App Router | TanStack Query v5  
> **Architectural Paradigm:** Clean Architecture (Frontend Hexagonal) + Feature-Sliced Design (FSD) + Repository Pattern  
> **Authoring Perspective:** Principal Frontend / UI Architect (18+ Years Enterprise Web Experience)

---

## 1. Architectural Philosophy: Clean Architecture & Repository Pattern on the Frontend

Enterprise React applications rot when UI components directly call `fetch`/`axios`, parse raw backend snake_case JSON payloads, mix business rules inside `useEffect` hooks, and couple views to specific API schemas. We enforce **Frontend Clean Architecture** paired with the **Repository & Anti-Corruption Layer (ACL) Pattern**.

### 1.1 The Dependency Rule (Concentric Frontend Layers)
Dependencies MUST strictly point inward toward the Domain. UI frameworks, router libraries, and HTTP clients are replaceable outer details.

```text
+-------------------------------------------------------------------+
|  Presentation & Infrastructure Layer (Outer Adapters)             |
|  (React Components, JSX, Tailwind, TanStack Query, Axios/Fetch)   |
|  +-------------------------------------------------------------+  |
|  |  Application Layer (Use Cases & State Orchestration)        |  |
|  |  (Custom Use-Case Hooks, Form Workflows, State Machines)    |  |
|  |  +-------------------------------------------------------+  |  |
|  |  |  Domain Core (Pure TypeScript - Zero React Imports)   |  |  |
|  |  |  (Domain Models, Business Rules, Repository Contracts)|  |  |
|  |  +-------------------------------------------------------+  |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

#### Layer Responsibilities & Strict Rules:
1. **Domain Layer (`domain/`):**
   * **Zero Framework Imports:** Strictly pure TypeScript (`.ts`). Importing `react`, `axios`, `@tanstack/react-query`, or DOM globals (`window`, `document`) is forbidden.
   * **Domain Entities & Business Logic:** Pure functions and types representing client-side business rules (e.g., `calculateCartTotals`, `canApproveInvoice`, `formatCurrency`).
   * **Repository Interfaces (Ports):** TypeScript interfaces defining data access contracts in terms of **Domain Models**, completely agnostic of REST, GraphQL, or `localStorage`.
2. **Application Layer (`application/`):**
   * **Use-Case Hooks & State Machines:** Orchestrates user workflows by combining Domain logic with Repository interfaces (e.g., `useSubmitOrder`, `useCheckoutMachine`).
   * **Query Key Factories & Cache Policies:** Encapsulates TanStack Query hooks that invoke Repository implementations.
3. **Infrastructure Layer (`infrastructure/`):**
   * **Repository Implementations (Adapters):** Concrete classes/modules implementing Domain Repository interfaces using HTTP clients (`fetch`/Axios), GraphQL, or IndexedDB.
   * **Anti-Corruption Layer (DTO Mappers):** Translates raw external API DTOs (`OrderApiDto`) into clean frontend Domain Models (`Order`), isolating the UI from backend breaking changes.
4. **Presentation Layer (`ui/`):**
   * **Declarative Views:** Purely renders state and delegates user intents to Application hooks. Components MUST NEVER contain raw `fetch()` calls, complex data transformations, or business rule calculations.

### 1.2 The Repository Pattern & Anti-Corruption Layer (ACL)
Backend schemas frequently use `snake_case`, nullable strings for dates, or denormalized structures. Components MUST NEVER consume raw API DTOs directly.

```typescript
// 1. Domain Model & Repository Port (domain/order/Order.ts) — Zero React/HTTP imports
export type OrderId = string & { readonly __brand: 'OrderId' };

export interface Order {
  readonly id: OrderId;
  readonly totalAmount: number;
  readonly createdAt: Date;
  readonly isCancellable: boolean;
}

export interface OrderRepository {
  getById(id: OrderId): Promise<Order>;
  cancelOrder(id: OrderId, reason: string): Promise<void>;
}

// 2. Infrastructure DTO, Mapper (ACL) & Repository Implementation (infrastructure/order/HttpOrderRepository.ts)
interface OrderApiDto {
  order_id: string;
  total_cents: number;
  created_at_iso: string;
  status: 'PENDING' | 'SHIPPED' | 'CANCELLED';
}

const mapOrderToDomain = (dto: OrderApiDto): Order => ({
  id: dto.order_id as OrderId,
  totalAmount: dto.total_cents / 100,
  createdAt: new Date(dto.created_at_iso),
  isCancellable: dto.status === 'PENDING',
});

export class HttpOrderRepository implements OrderRepository {
  constructor(private readonly httpClient: HttpClient) {}

  async getById(id: OrderId): Promise<Order> {
    const rawDto = await this.httpClient.get<OrderApiDto>(`/api/v1/orders/${id}`);
    return mapOrderToDomain(rawDto); // Anti-Corruption boundary
  }

  async cancelOrder(id: OrderId, reason: string): Promise<void> {
    await this.httpClient.post(`/api/v1/orders/${id}/cancel`, { reason });
  }
}
```

### 1.3 Modular Folder Architecture (Feature-Sliced + Clean Layers)
Organize code by **Business Feature** with strict unidirectional imports enforced via `eslint-plugin-boundaries`:

```text
src/
├── app/                          # App bootstrap, providers, global router, DI container/context
├── pages/                        # Route-level entry points (composes widgets & features)
├── features/                     # Isolated business capabilities (e.g., checkout/, invoicing/)
│   └── invoicing/
│       ├── domain/               # Pure TS: Invoice models, business rules, InvoiceRepository interface
│       ├── application/          # Use-case hooks (useIssueInvoice), TanStack Query hooks
│       ├── infrastructure/       # HttpInvoiceRepository, Zod DTO schemas, DTO->Domain mappers
│       └── ui/                   # Feature-specific React components (InvoiceTable, IssueModal)
├── shared/
│   ├── ui/                       # Design System primitives (Button, Dialog, Input - zero domain logic)
│   ├── api/                      # Base HTTP client, interceptors, correlation ID headers
│   └── lib/                      # Generic utilities (date formatting, money math)
```

* **Cross-Feature Isolation:** Feature `A` (`features/invoicing`) MUST NEVER import directly from Feature `B` (`features/shipping`). Cross-feature composition happens exclusively at the `pages/` layer or via shared domain events/URL state.

---

## 2. TypeScript Rigor & Runtime Boundary Validation

### 2.1 Mandatory Compiler Flags (`tsconfig.json`)
All repositories MUST enable:
* `"strict": true`
* `"noUncheckedIndexedAccess": true` (forces handling `undefined` on array/record lookups)
* `"exactOptionalPropertyTypes": true`
* `"noImplicitReturns": true`

### 2.2 Domain Modeling & Runtime Validation
* **Ban `any` and Unsafe Casts:** `any` and `@ts-ignore` are build-failing lint errors. Use `unknown` with type narrowing or Zod schemas.
* **Branded Types for Identifiers:** Prevent accidental parameter swaps (`cancelOrder(customerId, orderId)`) using Nominal/Branded types (`OrderId`, `CustomerId`).
* **Discriminated Unions for Async/UI States:** Never model complex states with multiple independent booleans (`isLoading`, `isError`, `isSuccess`—which allow impossible states like `isLoading && isError`). Use discriminated unions:
  ```typescript
  type AsyncState<T> =
    | { status: 'idle' }
    | { status: 'loading' }
    | { status: 'error'; error: DomainError }
    | { status: 'success'; data: T };
  ```
* **Runtime Schema Validation (Zod):** TypeScript types vanish at runtime. Every external boundary (API responses in Repositories, URL search params, `localStorage`, `postMessage`) MUST be parsed through **Zod** schemas inside the Infrastructure layer before entering the Domain.

---

## 3. Four-Tier State Management Taxonomy

Misplaced state is the #1 source of React bugs and unnecessary re-renders. Every piece of state MUST reside in its designated tier:

| State Tier | Canonical Tool | Ownership & Examples | Anti-Patterns (Forbidden) |
| :--- | :--- | :--- | :--- |
| **1. Server Cache State** | **TanStack Query v5** | Remote API entities, pagination, background sync, optimistic mutations. | Copying API responses into Redux/Zustand or `useState` inside `useEffect`. |
| **2. URL & Navigation State** | **Router / `nuqs`** | Search filters, active tabs, sort order, pagination page, modal deep-links. | Storing shareable filter/pagination state solely in React memory. |
| **3. Global Client UI State** | **Zustand** (or Context) | Authenticated user session, theme, sidebar collapse, multi-step wizard draft. | Using Redux/Zustand as a cache for REST endpoints. |
| **4. Ephemeral Local State** | `useState` / `useReducer` | Input focus, hover state, controlled form fields (via React Hook Form). | Lifting local UI state globally when only 1–2 child components need it. |

---

## 4. Component Engineering & Effect Hygiene

### 4.1 `useEffect` Strict Gate
`useEffect` is an escape hatch for synchronizing React with **external systems** (DOM APIs, WebSockets, third-party non-React widgets)—**not** for reactive data flow.
* **Forbidden `useEffect` Usages:**
  1. Deriving state from props or other state (compute inline during render or wrap in `useMemo` if expensive).
  2. Fetching data on mount (use TanStack Query via Application hooks).
  3. Handling user events (execute side effects inside event handlers `onClick` / `onSubmit`).
  4. Resetting component state when a prop changes (pass a `key={entityId}` prop to the component instead).

### 4.2 Component Composition & Size Budgets
* **Single Responsibility & Line Budget:** Components exceeding **150 lines** MUST be decomposed into smaller presentational sub-components or custom Application hooks.
* **Composition over Prop Drilling:** If a prop passes through more than 2 intermediate components untouched, use **Component Composition (`children` / slot props)** or feature-scoped Context.
* **Stable List Keys:** Never use array indices (`index`) as `key` props on dynamic, sortable, or filterable lists.

---

## 5. Performance Budgets & Core Web Vitals

All production releases MUST meet strict Core Web Vitals targets on mid-tier mobile devices (throttled 4x CPU, 4G network):
* **LCP (Largest Contentful Paint):** `< 2.5s`
* **INP (Interaction to Next Paint):** `< 200ms`
* **CLS (Cumulative Layout Shift):** `< 0.05` (Reserve explicit `width`/`height` or `aspect-ratio` on all images, skeletons, and async containers).

### Performance Rules:
* **Route-Level Code Splitting:** Lazy-load every route (`React.lazy` / dynamic imports) so initial JS bundle size remains `< 150 KB` gzipped.
* **List Virtualization:** Any table or list rendering `> 100` rows MUST use windowing (`@tanstack/react-virtual`).
* **Memoization Discipline:** Do not cargo-cult wrap every function in `useCallback` or `useMemo`. Apply memoization only when passing callbacks to memoized children (`React.memo`), stabilizing dependency arrays of external effects, or gating expensive computations (`> 1ms`).

---

## 6. Security, Accessibility (WCAG 2.2 AA) & Resilience

### 6.1 Enterprise Frontend Security
* **Zero Token Storage in Web Storage:** Never store JWTs, refresh tokens, or session secrets in `localStorage` or `sessionStorage` (vulnerable to XSS). Authenticate via **Backend-for-Frontend (BFF)** architecture using `HttpOnly`, `Secure`, `SameSite=Strict` cookies.
* **XSS & HTML Sanitization:** `dangerouslySetInnerHTML` is prohibited unless content is sanitized through **DOMPurify** with a strict allowlist.
* **Content Security Policy (CSP):** Enforce strict nonce-based CSP headers (`script-src 'nonce-...'`) and Subresource Integrity (SRI) for external assets.

### 6.2 Accessibility (WCAG 2.2 Level AA Mandatory)
* **Semantic HTML First:** Use native `<button>`, `<nav>`, `<main>`, `<dialog>`, and `<label htmlFor="...">`. Never attach `onClick` to a `<div>` or `<span>`.
* **Keyboard & Focus Management:** Every interactive element must be reachable via `Tab`, display a visible focus ring (`:focus-visible`), and trap/restore focus properly inside modals and drawers.
* **Automated a11y Gates:** Run `eslint-plugin-jsx-a11y` in CI and `@axe-core/playwright` on critical user flows.

### 6.3 Granular Error Boundaries & Observability
* **Multi-Tier Error Boundaries:** Wrap individual widgets, panels, and routes in `react-error-boundary` so a failure in a secondary widget (e.g., "Recommended Add-ons") degrades gracefully without crashing the entire application shell.
* **Frontend Telemetry:** Capture unhandled rejections, Error Boundary fallbacks, and Core Web Vitals via OpenTelemetry Web SDK / Sentry, propagating `traceparent` headers to backend services for end-to-end distributed tracing.

---

## 7. Testing Strategy & CI Quality Gates

1. **Domain & Mapper Unit Tests (Vitest — Fastest):**
   * 100% coverage target on `domain/` business rules and `infrastructure/` Anti-Corruption Layer DTO-to-Domain mappers.
2. **Application & Component Integration Tests (Vitest + React Testing Library + MSW):**
   * Mock at the **network boundary** using **Mock Service Worker (MSW)** or inject **Fake Repository implementations**—never mock internal hooks or child components.
   * Query elements strictly by accessible roles and labels (`getByRole`, `getByLabelText`), never `getByTestId` unless no semantic role exists.
3. **End-to-End Critical Flows (Playwright):**
   * Run deterministic E2E tests against critical revenue/auth paths in CI, including automated WCAG accessibility assertions (`axe-core`).
4. **Architectural Boundary Linting:**
   * Enforce Clean Architecture import rules (`domain` cannot import `ui` or `infrastructure`; `ui` cannot import `infrastructure` directly) via `eslint-plugin-boundaries` on every commit.
