---
name: ionic-stencil
description: |
  Use when building, debugging, or extending a project that uses Ionic Framework components (@ionic/core) with StencilJS (@stencil/core). Triggers: creating custom web components with StencilJS, using ion-* components in Stencil apps, styling Ionic components (Shadow DOM, CSS variables, ::part()), Ionic lifecycle hooks, setting up an Ionic + Stencil project, wiring events between components, or the @Component, @Prop, @State, @Event, @Listen, @Watch, @Element, and @Method decorators. Also for Shadow DOM encapsulation, scoped vs. shadow components, slot patterns, and theming with CSS custom properties. Performance triggers: bundle-size or cold-load optimization, ion-icon SVG fetches, manual chunk grouping via `bundles:`, `addIcons()`, or too many p-*.entry.js chunks. Use for any app or component library built with these two frameworks, even if the user doesn't say "Ionic" or "Stencil" explicitly.
---

# Ionic + StencilJS Development Skill

## Core Concept

**Stencil** is the compiler behind Ionic's components. When you build with `@stencil/core`, you're using the same toolchain Ionic itself is built on. Ionic components (`ion-*`) are just Stencil-built Web Components, so they integrate naturally into custom Stencil projects.

---

## Project Setup

```bash
# New Stencil component library (recommended for custom component libs)
npm init stencil

# With Ionic core as a dependency
npm install @ionic/core

# SCSS support via @stencil/sass (preferred over plain CSS)
npm install --save-dev @stencil/sass@3.2.3

# Testing — @stencil/vitest is the officially recommended solution
# (see https://stenciljs.com/docs/testing-overview)
npm install --save-dev @stencil/vitest vitest
```

> The integrated Stencil Test Runner (Jest v27–v29 + Puppeteer) is deprecated as of
> Stencil v4.43 and will be removed in v5. `@stencil/vitest` is the recommended path
> for unit, spec, and browser tests, and `references/testing.md` uses its API. The
> standalone `jest-stencil-runner` package (Jest v30+) remains a valid alternative for
> teams committed to Jest, but is no longer the documented default.

**stencil.config.ts** minimal setup with SCSS:
```ts
import { Config } from '@stencil/core';
import { sass } from '@stencil/sass';

export const config: Config = {
  namespace: 'my-app',
  plugins: [
    sass(), // enables .scss for all styleUrl entries
  ],
  globalStyle: 'src/theme/space/index.scss', // theme folder: name reflects the color palette
  outputTargets: [
    { type: 'dist' },
    { type: 'dist-custom-elements' },
    { type: 'www', serviceWorker: null }
  ]
};
```

**vitest.config.ts** (recommended — `@stencil/vitest`):
```ts
import { defineVitestConfig } from '@stencil/vitest/config';
import { playwright } from '@vitest/browser-playwright';

export default defineVitestConfig({
  stencilConfig: './stencil.config.ts',
  test: {
    projects: [
      {
        test: {
          name: 'unit',
          include: ['src/**/*.unit.{ts,tsx}'],
          environment: 'node',
        },
      },
      {
        test: {
          name: 'spec',
          include: ['src/**/*.spec.{ts,tsx}'],
          environment: 'stencil',
          setupFiles: ['./vitest-setup.ts'],
        },
      },
      {
        test: {
          name: 'browser',
          include: ['src/**/*.test.{ts,tsx}'],
          setupFiles: ['./vitest-setup.ts'],
          browser: {
            enabled: true,
            provider: playwright(),
            headless: true,
            instances: [{ browser: 'chromium' }],
          },
        },
      },
    ],
  },
});
```

**vitest-setup.ts** — load the built components:
```ts
await import('./dist/test-components/test-components.esm.js');
export {};
```

**package.json** scripts (via the `stencil-test` CLI):
```json
{
  "scripts": {
    "test": "stencil-test",
    "test:watch": "stencil-test --watch",
    "test:e2e": "stencil-test --project browser",
    "test:spec": "stencil-test --project spec"
  }
}
```

To register Ionic's `ion-*` in a **bundled Stencil `www` app**, use a bare import in
`globalScript` — Stencil's compiler discovers Ionic's component collection and bundles it
into your own `/build` output, on your single `@stencil/core` runtime:
```ts
// src/global/app.ts (globalScript)
import '@ionic/core';
```
> **Do NOT use `defineCustomElements` from `@ionic/core/loader` in a bundled www** — the lazy
> loader fetches per-component chunks your build never emits (they 404, so nothing renders).
> **Do NOT use eager per-component `defineCustomElement` from `@ionic/core/components/*.js`**
> either: that runs Ionic on a SECOND `@stencil/core` runtime whose scoped base styles never
> inject, leaving `ion-app` as `display:inline` and the whole app collapsed. One bare
> `import '@ionic/core'` is the single-runtime fix.

> **GOTCHA — the globalStyle `<link>` is not always auto-injected.** In some `www` setups
> Stencil emits `www/build/<namespace>.css` (your theme + any Ionic core css you `@import`)
> but never adds a `<link>` for it to `index.html`, so ALL your css silently goes missing
> (blank/unstyled page). If styles don't apply, add the link yourself in `src/index.html`:
> `<link rel="stylesheet" href="/build/<namespace>.css" />`.

---

## Folder Structure

Components are grouped **by topic** — within each topic by type. Everything for a feature lives in one place.

```
src/
├── chat/
│   ├── pages/
│   │   ├── chat-overview/
│   │   │   ├── chat-overview.tsx
│   │   │   └── chat-overview.scss
│   │   └── chat-conversation/
│   │       ├── chat-conversation.tsx
│   │       └── chat-conversation.scss
│   ├── components/
│   │   ├── chat-bubble/
│   │   │   ├── chat-bubble.tsx
│   │   │   └── chat-bubble.scss
│   │   └── chat-input/
│   │       ├── chat-input.tsx
│   │       └── chat-input.scss
│   ├── modals/
│   │   └── chat-detail-modal/
│   │       ├── chat-detail-modal.tsx
│   │       └── chat-detail-modal.scss
│   ├── services/
│   │   └── chat.service.ts     ← chat domain only
│   ├── types/
│   │   ├── chat.types.ts
│   │   └── chat.enums.ts
│   └── tests/
│       ├── chat-bubble.spec.ts
│       └── chat.service.spec.ts
│
├── user/
│   ├── pages/
│   │   └── user-profile/
│   │       ├── user-profile.tsx
│   │       └── user-profile.scss
│   ├── components/
│   │   ├── user-avatar/
│   │   │   ├── user-avatar.tsx
│   │   │   └── user-avatar.scss
│   │   └── user-badge/
│   │       ├── user-badge.tsx
│   │       └── user-badge.scss
│   ├── modals/
│   │   └── user-edit-modal/
│   │       ├── user-edit-modal.tsx
│   │       └── user-edit-modal.scss
│   ├── services/
│   │   └── user.service.ts
│   ├── types/
│   │   ├── user.types.ts
│   │   └── user.enums.ts
│   └── tests/
│       ├── user-avatar.spec.ts
│       └── user.service.spec.ts
│
├── shared/              ← components without a clear topic
│   └── components/
│       └── loading-spinner/
│           ├── loading-spinner.tsx
│           └── loading-spinner.scss
│
├── guards/              ← global route guards
│   ├── auth.guard.ts
│   └── admin.guard.ts
│
├── services/            ← only cross-cutting global services
│   ├── auth.service.ts  ← tokens, roles, refresh — used by guards & all topics
│   └── api.service.ts   ← base HTTP client — used by all topic services
│
└── theme/
    └── space/
        ├── variables.scss
        ├── components.scss
        └── index.scss
```

### Rules

- **Topic first** — everything for a feature lives in one place (`chat/`, `user/`, ...)
- **Type as subfolder** — `pages/`, `components/`, `modals/`, `services/`, `types/` within the topic
- **Each component gets its own folder** — tag name = folder name = file name
- **`pages/`** — components referenced directly in `ion-router`
- **`modals/`** — components opened exclusively via `modalController.create()`
- **`components/`** — reusable building blocks without a direct route
- **`services/`** in topic — responsible for that topic only, uses global services as base
- **`types/`** — interfaces & types in `xxx.types.ts`, enums separately in `xxx.enums.ts`
- **`shared/`** — for anything without a clear topic (spinners, generic UI elements)
- **`tests/`** in topic — `.spec.ts` files for components and services of that topic
- **Never define interfaces directly in component files** — always extract to `types/`



---



> **Rule:** New components start with no custom styles. Use standard Ionic components first — layout and appearance are controlled centrally through a theme file.

### Why?

- Ionic components already ship with a consistent design — no need to reinvent the wheel
- CSS variables cascade through the entire Shadow DOM → one central value changes everything
- An empty `styleUrl` keeps the component free of overrides that conflict with the theme later
- New components stay lean and easy to maintain

### New component structure — create `styleUrl` but leave it empty

The style file is **always** created (clean structure, clear place for future adjustments), but starts empty. All visual defaults come from the theme.

```ts
import { Component, ComponentInterface, Prop, h } from '@stencil/core';

// ✅ styleUrl present but empty — styling comes from the theme
@Component({
  tag: 'my-user-card',
  styleUrl: 'my-user-card.scss', // create file, leave empty for now
  shadow: false, // Light DOM so theme variables apply
})
export class MyUserCard implements ComponentInterface {
  @Prop() name: string;
  @Prop() subtitle: string;

  render() {
    return (
      <ion-card>
        <ion-card-header>
          <ion-card-title>{this.name}</ion-card-title>
          <ion-card-subtitle>{this.subtitle}</ion-card-subtitle>
        </ion-card-header>
        <ion-card-content>
          <slot />
        </ion-card-content>
      </ion-card>
    );
  }
}
```

### Theme file — central place for all visuals

Themes live in a named subfolder — the name reflects the color palette (e.g. `space` for dark purple, `sand` for warm earth tones). Each theme has two files:

```
src/theme/
└── space/
    ├── variables.scss    ← CSS custom properties & brand colors
    └── components.scss   ← all ion-* overrides
```

**`src/theme/space/variables.scss`** — variables only, no selectors:
```scss
// ============================================
//   src/theme/space/variables.scss
//   Brand colors & Ionic CSS custom properties
// ============================================

// SCSS variables for reuse within the theme
$primary:     #7c4dff;
$primary-rgb: 124, 77, 255;
$bg:          #0d0d1a;
$surface:     #1a1a35;
$surface-2:   #12122a;
$text:        #f0f0f0;

:root {
  --ion-color-primary:          #{$primary};
  --ion-color-primary-rgb:      #{$primary-rgb};
  --ion-color-primary-contrast: #ffffff;
  --ion-color-primary-shade:    #6d44e0;
  --ion-color-primary-tint:     #895fff;

  --ion-background-color:       #{$bg};
  --ion-text-color:             #{$text};
  --ion-toolbar-background:     #{$surface-2};
  --ion-toolbar-color:          #{$text};
  --ion-item-background:        #{$surface};
  --ion-card-background:        #{$surface};
}
```

**`src/theme/space/components.scss`** — all ion-* overrides in one place:
```scss
// ============================================
//   src/theme/space/components.scss
//   Ionic component overrides for the space theme
// ============================================
@import './variables';

ion-button {
  --border-radius: 8px;
}

ion-card {
  border-radius: 12px;
}

ion-input, ion-textarea {
  --background: rgba(255, 255, 255, 0.05);
  --padding-start: 12px;
}

ion-item {
  --border-color: rgba(255, 255, 255, 0.08);
}
```

Include both files in `stencil.config.ts` as `globalStyle` — via an index file:

```
src/theme/
└── space/
    ├── variables.scss
    ├── components.scss
    └── index.scss        ← imports both
```

```scss
// src/theme/space/index.scss
@import './variables';
@import './components';
```

```ts
// stencil.config.ts
globalStyle: 'src/theme/space/index.scss',
```

### Workflow for new components

```
1. Write new component
   → Standard ion-* components only
   → create styleUrl (leave empty — room for later)

2. Adjust layout & appearance?
   → Always via src/theme/variables.scss
   → Set CSS variable — applies globally to ALL instances of that tag
   → Override Ionic components directly (ion-button, ion-card, ...)

3. Only when a truly component-specific layout is needed
   → fill the component's styleUrl and style only what's necessary
```

> ❌ No `style={{'--background': '...'}}` directly in JSX — hard to maintain and bypasses the central theme.

---

## StencilJS Decorators Reference

### @Component — Component Metadata
```ts
import { Component, ComponentInterface, h } from '@stencil/core';

@Component({
  tag: 'my-card',           // required — must contain a dash
  styleUrl: 'my-card.scss', // or styleUrls: { ios: '....ios.scss', md: '....md.scss' }
  shadow: false,            // true = Shadow DOM | false = Light DOM (default for this project)
  // scoped: true,          // alternative to shadow: Scoped encapsulation (auto-prefixed CSS)
                             // NOTE: shadow and scoped are mutually exclusive — pick one
})
export class MyCard implements ComponentInterface {
  render() {
    return <ion-card><slot /></ion-card>;
  }
}
```
> **CSS wrapper rule:**
> - `shadow: false` (Light DOM) → use tag name as wrapper in `.scss`: `my-card { ... }`
> - `scoped: true` or `shadow: true` → use `:host { ... }`
>
> → Details & examples in `references/shadow-dom.md`

---

### @Prop — Public API / Attributes
```ts
@Prop() label: string = 'Click me';
@Prop({ mutable: true }) isOpen: boolean = false;
@Prop({ reflect: true }) color: string; // reflects to DOM attribute
```
- Props are **immutable by default** — set `mutable: true` to change from inside
- Use `reflect: true` when the attribute must stay in sync with the DOM (e.g. for CSS selectors)
- camelCase prop → kebab-case HTML attribute automatically (`myProp` → `my-prop`)

---

### @State — Internal Reactive State
```ts
@State() count: number = 0;
@State() items: string[] = [];

// ✅ Triggers re-render (new reference)
this.items = [...this.items, 'new item'];

// ❌ Does NOT trigger re-render (mutation in place)
this.items.push('new item');
```

---

### @Watch — Reactivity on Prop/State Changes
```ts
@Prop() value: string;

@Watch('value')
onValueChange(newVal: string, oldVal: string) {
  // fires on every change EXCEPT initial render
  // use { immediate: true } to also fire on first load:
}

@Watch('value', { immediate: true })
onValueChangeImmediate(newVal: string) { ... }
```

---

### @Event + EventEmitter — Emit Custom Events
```ts
import { Event, EventEmitter } from '@stencil/core';

@Event() myChange: EventEmitter<string>;

handleClick() {
  this.myChange.emit('hello');
}
```
Options: `@Event({ eventName: 'customName', bubbles: true, composed: true, cancelable: false })`
> `composed: false` = event stays within Shadow DOM, doesn't reach outer DOM

---

### @Listen — Listen to DOM Events
```ts
import { Listen } from '@stencil/core';

@Listen('click')
handleClick(e: MouseEvent) { ... }

// Listen on window/document/body:
@Listen('scroll', { target: 'window', passive: true })
onScroll() { ... }

// Listen for a custom event from a child:
@Listen('myChange')
onMyChange(e: CustomEvent<string>) { ... }
```

---

### @Element — Reference to Host Element
```ts
import { Element } from '@stencil/core';

@Element() el: HTMLElement;

componentDidLoad() {
  const input = this.el.querySelector('ion-input');
}
```

---

### @Method — Public Methods
```ts
import { Method } from '@stencil/core';

@Method()
async open(): Promise<void> {
  this.isOpen = true;
}
```
> All `@Method` functions **must** return a Promise. Use `async` or wrap manually.

---

## Lifecycle Hooks

| Hook | When |
|------|------|
| `connectedCallback()` | Component added to DOM |
| `componentWillLoad()` | Before first render — best place for async data fetch |
| `componentDidLoad()` | After first render — DOM is available |
| `componentWillUpdate()` | Before re-render (not called on first render) |
| `componentDidUpdate()` | After re-render |
| `componentDidRender()` | After every render (first + updates) |
| `disconnectedCallback()` | Component removed from DOM |

```ts
async componentWillLoad() {
  this.data = await fetchSomething();
}

componentDidLoad() {
  // safe to query this.el here
}
```

---

## Using Ionic Components in Stencil

> **No manual `<ion-page>` for ROUTED components** — `ion-router` (via its `ion-router-outlet`) automatically gives every routed component's host the `.ion-page` treatment. An additional `<ion-page>` in `render()` causes double wrapping and breaks layout (scrolling, safe-area insets).
>
> **BUT a component rendered OUTSIDE an `ion-router-outlet` gets NO automatic `ion-page`** — e.g. a login screen rendered conditionally straight inside `<ion-app>` (`{authed ? <app-tabs/> : <login-view/>}`). `ion-content` only gets its flex sizing inside an `.ion-page` column, so without it the content **collapses to the header height (~56px)** and everything below the first row renders off-box and invisible. It looks like "Ionic styles didn't load", but the DOM is all there — it's a layout collapse.
>
> The fix is **`<Host class="ion-page">`** on that standalone view — the exact treatment the outlet applies automatically, done manually for the one non-routed page. Do NOT reach for an inner `<ion-page>` in `render()`: the component's own host is still a 0-height block, so the inner `ion-page` (absolute inset:0) has nothing to size against and still collapses. It must be the HOST that becomes the page.
>
> ```tsx
> import { Component, Host, h } from '@stencil/core';
> // A view rendered directly under <ion-app> (not via the router-outlet):
> render() {
>   return (
>     <Host class="ion-page">
>       <ion-header>…</ion-header>
>       <ion-content>…</ion-content>
>     </Host>
>   );
> }
> ```
>
> Symptom-diagnosis tip: measure it, don't guess. `getComputedStyle(el)` + `getBoundingClientRect()` on `ion-content` — a ~56px height with a taller inner form is this exact bug.

```tsx
import { Component, ComponentInterface, h } from '@stencil/core';

@Component({ tag: 'my-page', styleUrl: 'my-page.scss', shadow: false })
export class MyPage implements ComponentInterface {
  render() {
    return [
      <ion-header>
        <ion-toolbar>
          <ion-title>My Page</ion-title>
        </ion-toolbar>
      </ion-header>,
      <ion-content>
        <ion-button color="primary" onClick={() => this.doSomething()}>
          Click
        </ion-button>
      </ion-content>
    ];
  }
}
```

> **Tip:** Routed pages return an array (fragment) — `ion-header` + `ion-content` side by side, without a wrapper element. `ion-router` handles the rest.

**Important:** If your custom component uses `shadow: true`, Ionic components inside it won't receive global CSS variables unless you pass them through. Prefer `shadow: false` or `scoped: true` for page-level components.

---

## Styling Ionic Components

Read `references/shadow-dom.md` for full details. Quick rules:

| Component type | How to style internal elements |
|---|---|
| **Light DOM** (no badge) | Direct CSS selectors |
| **Scoped** (orange badge) | CSS vars + global styles; controller `cssClass` (Alert, Loading, Action Sheet) |
| **Shadow** (blue badge) | CSS variables + `::part()` only — incl. **Modal**, **Popover** & **Toast** |

> **Modal/Popover note:** `ion-modal` is Shadow DOM. Style via `::part()` + CSS vars. For an inline
> `<ion-modal>` use `class="…"` (not `cssClass="…"` — that's an `@internal` JSX attribute that can
> break on an `@ionic/core` bump); `cssClass` is only a `modalController.create()` option.
> See `references/shadow-dom.md` → "Shadow Overlays".

```css
/* CSS variable (works for all types) */
ion-button {
  --background: hotpink;
  --color: white;
}

/* ::part() for Shadow components */
ion-button::part(native) {
  border-radius: 12px;
  border: 2px solid white;
}
```

---

## Recommended Class Structure (Ionic Style Guide)

```ts
import { Component, ComponentInterface, Element, Event, EventEmitter, Listen, Method, Prop, State, Watch, h } from '@stencil/core';

@Component({ tag: 'my-component', styleUrl: 'my-component.scss', shadow: false })
export class MyComponent implements ComponentInterface {
  // 1. Own (private) properties
  private timer: ReturnType<typeof setTimeout>;

  // 2. @Element
  @Element() el: HTMLElement;

  // 3. @State
  @State() isActive: boolean = false;

  // 4. @Prop (+ @Watch directly after the Prop it watches)
  @Prop() label: string;
  @Watch('label')
  onLabelChange(newVal: string) { ... }

  // 5. @Event
  @Event() myEvent: EventEmitter<void>;

  // 6. Lifecycle hooks (in natural order)
  componentWillLoad() { ... }
  componentDidLoad() { ... }

  // 7. @Listen
  @Listen('click')
  onClick() { ... }

  // 8. @Method
  @Method()
  async doSomething(): Promise<void> { ... }

  // 9. Private helpers
  private helperMethod() { ... }

  // 10. render()
  render() { return <div />; }
}
```

---

## Common Patterns

> **Stencil JSX vs. React JSX:** Always use `class`, never `className` — Stencil follows the HTML standard.
> ```tsx
> // ✅ correct
> <div class="wrapper">
> // ❌ wrong — this is React
> <div className="wrapper">
> ```

### Slots (Light DOM content projection)
```tsx
// Definition
render() {
  return (
    <div class="wrapper">
      <slot name="header" />   {/* named slot */}
      <slot />                  {/* default slot */}
    </div>
  );
}

// Usage
<my-component>
  <span slot="header">Title</span>
  <p>Body content</p>
</my-component>
```

### Two-way Binding Pattern
```ts
@Prop({ mutable: true }) value: string;
@Event() valueChange: EventEmitter<string>;

onInput(e: Event) {
  const newVal = (e.target as HTMLInputElement).value;
  this.value = newVal;
  this.valueChange.emit(newVal);
}
```

### Conditional Rendering
```tsx
render() {
  return (
    <div>
      {this.isLoading ? <ion-spinner /> : <ion-list>...</ion-list>}
    </div>
  );
}
```

### `@stencil/store` — per-instance store does NOT auto-re-render

`@stencil/store`'s automatic subscription (read `state.x` in `render()` → component re-renders when `x` changes) is reliable for a **module-level / shared** store. It is **NOT reliable for a store created PER COMPONENT INSTANCE** (e.g. in `componentWillLoad`): the store's `state` updates, but the component that reads it never re-renders — the view goes stale silently, no error.

Diagnosis that pins it fast: log inside the store's mutation AND inside the component's `render()`. If you see the mutation + the store-side update but NO matching component render, this is it.

Fix — subscribe explicitly and bump a `@State`:

```ts
// store factory
const { state, on, dispose } = createStore<S>({ /* ... */ });
return { state, subscribe: (cb: () => void) => on('set', () => cb()), dispose };
```
```tsx
// component
private unsubscribe?: () => void;
componentWillLoad() {
  this.store = createMyStore(...);
  this.unsubscribe = this.store.subscribe(() => { this.rev += 1; }); // @State() rev = 0
}
disconnectedCallback() { this.unsubscribe?.(); this.store?.dispose(); }
render() { return <x-list items={this.store?.state.rows ?? []} />; } // reads fresh each render
```

`on('set', …)` fires on any property write, so one subscription covers the whole store. Reading `state.rows` fresh in `render()` (driven by the `@State` bump) is what actually updates the view.

---

## Production Performance

Two cold-load optimizations that compound and are config-only:

- **Inline `<ion-icon>` SVGs via `addIcons()`** — eliminates ~50–80 per-icon `/svg/<name>.svg` HTTP fetches on first paint. Add to your `globalScript` entry. Adds ~50–70 kB gzipped to the bundle.
- **Manual `bundles:` config in `stencil.config.ts`** — groups your `@Component` tags (and the Ionic `ion-*` tags you use) into ~10 feature chunks instead of ~150 per-component lazy chunks. Stencil's auto lazy-load still applies; bundles only forces the listed tags into one entry.

Use both as soon as the app's DevTools Network tab on cold load shows hundreds of requests with `time-outline.svg`, `mail-outline.svg`, … or `p-XYZ.entry.js`, `p-ABC.entry.js`, … patterns.

→ Full setup, drift-audit greps, grouping rules + rationale, real-world numbers in `references/performance.md`.

---

## Further Reference

- `references/shadow-dom.md` — Shadow DOM types, CSS variables, ::part() styling patterns
- `references/ionic-components.md` — Common Ionic component usage patterns & gotchas
- `references/services.md` — service pattern, singleton factory, AuthService method reference
- `references/testing.md` — @stencil/vitest setup, render(), props/state, events (spyOnEvent), service unit tests, vi.mock(), matchers
- `references/performance.md` — `addIcons()` inlining + `bundles:` config; cold-load chunk-count optimization
