# Testing with @stencil/vitest

`@stencil/vitest` is the officially recommended testing solution for Stencil
projects ("the recommended testing solution for most Stencil projects" —
https://stenciljs.com/docs/testing-overview, API details at
https://stenciljs.com/docs/testing-vitest). The integrated Stencil Test Runner
(Jest v27–v29 + Puppeteer) is deprecated as of Stencil v4.43 and removed in v5.

Package: `@stencil/vitest` (+ `vitest`)
Component API: `import { render, h } from '@stencil/vitest'` (`h` is re-exported
from `@stencil/core`).
Test globals: `import { describe, it, expect, vi, beforeEach } from 'vitest'`.

Custom matchers and the HTML snapshot serializer are installed automatically when
you import from `@stencil/vitest` (which re-exports all of `vitest`).

Tests live in `<topic>/tests/*.spec.ts(x)` — separate from components and
services. `.tsx` is required whenever a spec uses JSX (see the JSX note below).

---

## Config

`@stencil/vitest` ships `defineVitestConfig` (from `@stencil/vitest/config`) and an
optional on-the-fly compile plugin `stencilVitestPlugin` (from
`@stencil/vitest/plugin`). Spec tests run in the `stencil` environment, which uses
Stencil's own mock-doc DOM — no real browser needed.

```ts
// vitest.config.ts
import { defineVitestConfig } from '@stencil/vitest/config';
import { stencilVitestPlugin } from '@stencil/vitest/plugin';

export default defineVitestConfig({
  plugins: [stencilVitestPlugin()],
  test: {
    projects: [
      {
        plugins: [stencilVitestPlugin()], // register per-project too
        test: {
          name: 'stencil',
          include: ['src/**/*.spec.{ts,tsx}'],
          environment: 'stencil',
          setupFiles: ['./vitest-setup.ts'],
        },
      },
    ],
  },
});
```

**Two modes, one difference to know:**
- **Pre-built dist (default):** components are compiled once and tests run against
  the built bundles. Fast, but `vi.mock()` cannot intercept a component's own
  imports (they are already bundled away).
- **`stencilVitestPlugin()` (experimental):** compiles component files on the fly so
  each becomes its own module in Vitest's graph — this is what makes `vi.mock()` of a
  component's dependencies work, and it is what the component examples below rely on.

**JSX in `.tsx` specs:** Vitest 4 defaults to the `oxc` transformer, which compiles
JSX with the React factory unless told otherwise — every vnode then comes back with
`tag === undefined` and mock-doc render blows up. Configure the `h` pragma:

```ts
// inside defineVitestConfig({ ... })
oxc: {
  jsx: { runtime: 'classic', pragma: 'h', pragmaFrag: 'Fragment' },
},
```

**vitest-setup.ts** — declare module mocks and any browser-API polyfills the
`stencil` environment does not provide (Vitest does not auto-load `__mocks__/`):

```ts
import { vi } from 'vitest';

// Every module mock the suite relies on is declared here or per-spec via vi.mock().
vi.mock('@sentry/browser', () => ({
  init: vi.fn(),
  captureException: vi.fn(),
  addBreadcrumb: vi.fn(),
}));
```

---

## Testing Components — render()

`render(template, options?)` accepts either a **JSX vnode** (`h('tag', props, ...)`)
or an **HTML string**, and returns
`{ root, waitForChanges, instance, setProps, unmount, spyOnEvent, spies }`.

Register the component via a **side-effect import** — with `stencilVitestPlugin()`
the component's named class export is stripped and `customElements.define()` is
appended, so the tag is registered by importing the file, not by importing the class.

```tsx
// chat/tests/chat-bubble.spec.tsx
import { describe, it, expect } from 'vitest';
import { render, h } from '@stencil/vitest';

// Side-effect import registers <chat-bubble>.
import '../components/chat-bubble/chat-bubble';

describe('chat-bubble', () => {

  it('renders with text', async () => {
    const { root, waitForChanges } = await render(
      <chat-bubble text="Hallo Welt"></chat-bubble>,
    );
    await waitForChanges();

    expect(root.querySelector('.bubble')).not.toBeNull();
    expect(root.querySelector('.bubble')).toEqualText('Hallo Welt');
  });

});
```

> **Light DOM vs. serialized-HTML matchers.** For a **shadow-DOM** component,
> `toEqualHtml()`, `toEqualLightHtml()`, and `toMatchSnapshot()` serialize the
> rendered tree and are the natural assertions (see the shadow example next). For a
> **light-DOM / scoped** component, mock-doc may not serialize the child subtree
> through the vnode-render path (`root.outerHTML` can come back empty) — a snapshot
> of empty output silently "passes" and pins nothing. There, assert on queried
> elements (`root.querySelector(...)`) or on the `instance` state that drives the
> render, not on serialized HTML.

Shadow-DOM component — serialized-HTML matchers apply cleanly:

```tsx
// my-badge/tests/my-badge.spec.tsx  (@Component({ shadow: true }))
import { describe, it, expect } from 'vitest';
import { render } from '@stencil/vitest';
import '../my-badge';

describe('my-badge', () => {

  it('renders its shadow tree', async () => {
    const { root } = await render(<my-badge label="New"></my-badge>);

    expect(root).toHaveShadowRoot();
    expect(root).toEqualHtml(`
      <my-badge label="New">
        <mock:shadow-root>
          <span class="badge">New</span>
        </mock:shadow-root>
      </my-badge>
    `);
  });

  it('matches snapshot', async () => {
    // toMatchSnapshot() is Vitest core; @stencil/vitest installs the Stencil HTML
    // snapshot serializer so <mock:shadow-root> output stays stable.
    const { root } = await render(<my-badge label="Snapshot"></my-badge>);
    expect(root).toMatchSnapshot();
  });

});
```

Pass **object props** with the JSX form — the HTML-string form can only carry
string attributes. `instance` is the component class instance (the `dist-custom-
elements` output makes `instance === root`):

```tsx
const { root, instance } = await render<HTMLElement, MyComp>(
  h('my-comp', { data: { id: 1, name: 'Test' } }),
);
```

> Note: `render()` waits for the component to be ready by default. If you hit a
> hydration-timeout edge case, pass `{ waitForReady: false }` and drive the render
> yourself with `await waitForChanges()` (this is what async `componentWillLoad`
> flows need — the initial DOM is empty until changes flush).

---

## Testing Props & State

Mutate state/props via the `instance` handle, or use `setProps()`, then flush with
`waitForChanges()`:

```tsx
it('updates when prop changes', async () => {
  const { root, setProps, waitForChanges } = await render(
    <chat-bubble text="Alt"></chat-bubble>,
  );

  await setProps({ text: 'Neu' });
  await waitForChanges();

  expect(root.querySelector('.bubble')).toEqualText('Neu');
});

it('reacts to internal @State via the instance handle', async () => {
  const { root, instance, waitForChanges } = await render<HTMLElement, FollowButton>(
    '<follow-button user-id="u-1"></follow-button>',
  );

  instance.isFollowing = true;
  await waitForChanges();

  expect(root.querySelector('ion-button')).toHaveAttribute('color', 'secondary');
});
```

---

## Testing Events

Use `spyOnEvent(name)` from the render result together with the Stencil event
matchers. `spyOnEvent` returns an `EventSpy` with `.events`, `.firstEvent`,
`.lastEvent`, and `.length`.

```tsx
it('emits buttonClick with detail', async () => {
  const { root, spyOnEvent, waitForChanges } = await render(<my-button></my-button>);

  const clickSpy = spyOnEvent('buttonClick');

  root.click();
  await waitForChanges();

  expect(clickSpy).toHaveReceivedEvent();
  expect(clickSpy).toHaveReceivedEventTimes(1);
  expect(clickSpy).toHaveReceivedEventDetail({ buttonId: 'my-button' });

  // Or inspect the raw events directly:
  expect(clickSpy.firstEvent?.detail).toEqual({ buttonId: 'my-button' });
});
```

> **Timing:** `spyOnEvent()` attaches after `render()` resolves, so it misses events
> a component emits during `componentWillLoad`. To capture those, render with
> `{ waitForReady: false }`, attach the spy, then flush with `await waitForChanges()`.

You can also spy on the `@Event()` emitter on the instance, or add a plain DOM
listener:

```tsx
const emitSpy = vi.spyOn(instance.reSendMessage, 'emit');
// ...trigger...
expect(emitSpy).toHaveBeenCalledWith(expect.objectContaining({ message: instance.message }));

// or:
const spy = vi.fn();
root.addEventListener('toggleFollow', spy);
root.querySelector('ion-button')!.click();
await waitForChanges();
expect((spy.mock.calls[0][0] as CustomEvent).detail).toBe('user-3');
```

---

## Testing Services — plain unit tests

Services are plain TypeScript — no `render()` needed, just instantiate directly.
Run these in a `node`/`unit` project (no `stencil` environment required).

```ts
// chat/tests/chat.service.spec.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { ChatService, resetChatService } from '../services/chat.service';

describe('ChatService', () => {
  let service: ChatService;

  beforeEach(() => {
    resetChatService(); // reset singleton
    service = new ChatService();
  });

  it('returns empty list when no messages', () => {
    expect(service.getMessages()).toEqual([]);
  });

  it('adds a message', () => {
    service.addMessage({ text: 'Hello', from: 'user' });
    expect(service.getMessages()).toHaveLength(1);
  });
});
```

---

## Mocking Services in Component Tests

Use `vi.mock()` (not `jest.mock()`). For a component's own dependencies to be
mockable, run with `stencilVitestPlugin()` (see Config). Use `importOriginal` to
partially mock a module:

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render } from '@stencil/vitest';

// replace service via vi.mock()
vi.mock('../../services/auth.service', () => ({
  getAuthService: () => ({
    isAuthenticated: () => true,
    getUser: () => ({ id: '1', email: 'test@test.de' }),
  }),
}));

// partial mock — keep the rest of the module intact
vi.mock('../../helpers/moment', async (importOriginal) => {
  const actual = await importOriginal<typeof import('../../helpers/moment')>();
  return { ...actual, GetDateFormat: vi.fn(() => '12:00') };
});

// Side-effect import must come AFTER the mocks are declared.
import '../pages/my-page/my-page';

describe('my-page', () => {
  it('shows user email when logged in', async () => {
    const { root, waitForChanges } = await render(<my-page></my-page>);
    await waitForChanges();

    expect(root).toHaveTextContent('test@test.de');
  });
});
```

> `vi.mock()` calls are hoisted above imports, but declare them **before** the
> component's side-effect import to keep intent clear. Reset spies between tests
> with `vi.clearAllMocks()` in `beforeEach`.

### Spying on lifecycle / methods via render options

`render()` can spy on the component without manual wiring via the `spyOn` option;
the spies come back on the `spies` result:

```tsx
const loadUserMock = vi.fn().mockResolvedValue({ id: 1, name: 'Test' });
const { spies } = await render(<my-component></my-component>, {
  spyOn: { mocks: { loadUser: loadUserMock }, lifecycle: ['componentDidLoad'] },
});
expect(loadUserMock).toHaveBeenCalled();
expect(spies?.lifecycle.componentDidLoad).toHaveBeenCalled();
```

---

## Custom Matchers Overview

Provided by `@stencil/vitest` (installed on import). Standard Vitest matchers
(`toBe`, `toEqual`, `toHaveBeenCalled`, `toMatchSnapshot`, …) are available too.

| Matcher | Description |
|---------|-------------|
| `toEqualHtml(html)` | Serialized HTML (incl. shadow DOM) matches |
| `toEqualLightHtml(html)` | Light-DOM HTML matches (excludes shadow internals) |
| `toHaveClass(name)` / `toHaveClasses([...])` | Element has class(es) |
| `toMatchClasses([...])` | Element has exactly these classes |
| `toHaveAttribute(attr, value?)` / `toEqualAttribute(attr, value)` | Attribute checks |
| `toEqualAttributes({...})` | All attributes match exactly |
| `toHaveProperty(prop, value?)` | Element property check |
| `toHaveTextContent(text)` / `toHaveLightTextContent(text)` | Text contains |
| `toEqualText(text)` / `toEqualLightText(text)` | Trimmed text equals exactly |
| `toHaveShadowRoot()` | Element has an attached shadow root |
| `toHaveReceivedEvent()` | Event spy received at least one event |
| `toHaveReceivedEventTimes(n)` | Event spy received exactly n events |
| `toHaveReceivedEventDetail(obj)` | Last received event detail matches |
| `toHaveFirstReceivedEventDetail(obj)` | First received event detail matches |
| `toHaveLastReceivedEventDetail(obj)` | Last received event detail matches |
| `toHaveNthReceivedEventDetail(i, obj)` | Nth (0-indexed) event detail matches |

---

## Filename Convention

```
chat/
└── tests/
    ├── chat-bubble.spec.tsx      ← component test (.tsx for JSX)
    ├── chat-input.spec.tsx
    ├── chat.service.spec.ts      ← service test (plain unit)
    └── chat-detail-modal.spec.tsx ← modal test
```

- Filename = tag name or service name + `.spec.ts` (`.tsx` when the spec uses JSX)
- One `.spec` file per component/service
- All tests for a topic go in that topic's `tests/` folder
