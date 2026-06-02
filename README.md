# Learning React by reverse-engineering your own app

> A guide for Node.js developers learning React through the Australia PR Roadmap AI codebase.

Since you know Node.js, you're already 60% of the way there — React uses the same module system, same `package.json`, same `yarn`/`npm`. The new parts are: **components, JSX, state, hooks, and the browser as a runtime**.

---

## Table of Contents

1. [React mental model](#part-1--react-mental-model-the-5-minute-crash-course)
2. [How to create a React project from scratch](#part-2--how-to-create-a-react-project-from-scratch)
3. [How browser code is different from Node](#part-3--how-browser-code-is-different-from-node)
4. [Walking through the codebase, file by file](#part-4--walking-through-the-codebase-file-by-file)
5. [How everything connects](#part-5--how-everything-connects)
6. [Building habits that scale](#part-6--building-habits-that-scale)
7. [Recommended next steps for learning](#part-7--recommended-next-steps-for-learning)
8. [Cheat sheet](#tldr-cheat-sheet)

---

## Part 1 — React mental model (the 5-minute crash course)

### What React actually is

React is a **JavaScript library that turns functions into HTML**. You write functions that return what looks like HTML, React renders it to the browser, and when your data changes, React re-runs those functions and efficiently updates the screen.

In Node, you write:

```js
function getUser() {
  return { name: "Sai" };
}
```

In React, you write:

```jsx
function User() {
  return <div>Hello Sai</div>;
}
```

That `<div>Hello Sai</div>` inside JS is called **JSX**. It's not HTML — it's syntactic sugar that a compiler (Babel) transforms into:

```js
React.createElement("div", null, "Hello Sai");
```

You never write that yourself. You just write JSX.

### The 5 React concepts you'll see in your code

| Concept       | Node analogy                          | What it does                            |
| ------------- | ------------------------------------- | --------------------------------------- |
| **Component** | A function/module                     | A function returning JSX                |
| **Props**     | Function arguments                    | Data passed into a component            |
| **State**     | A variable that triggers re-render    | Local data inside a component           |
| **Hook**      | A reusable function with rules        | `useState`, `useEffect`, custom ones    |
| **JSX**       | Template literals on steroids         | HTML-like syntax inside JS              |

### The golden rule

> When state changes, React **re-runs the component function** and shows the new output. That's it. That's the whole framework.

---

## Part 2 — How to create a React project from scratch

If you wanted to recreate this app from nothing, here's the recipe.

### Step 1: Create the project

```bash
npx create-react-app my-app
cd my-app
```

This scaffolds a React project with Webpack, Babel, ESLint, hot-reload, etc., already configured. You get a folder structure like:

```
my-app/
├── public/
│   └── index.html
├── src/
│   ├── index.js
│   ├── App.js
│   └── index.css
├── package.json
└── node_modules/
```

### Step 2: Add TailwindCSS (for styling)

```bash
yarn add -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

This creates `tailwind.config.js` and `postcss.config.js`. Then in `src/index.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### Step 3: Add icons

```bash
yarn add lucide-react
```

### Step 4: Start coding

```bash
yarn start    # dev server at localhost:3000
yarn build    # production bundle
```

That's literally all the setup. Your app uses **craco** instead of plain CRA — that's just a wrapper that lets you customize webpack without "ejecting." Same concept, slightly more flexible.

---

## Part 3 — How browser code is different from Node

In Node, your code runs server-side, talks to filesystems and databases. In React (browser), your code runs **inside the user's browser tab**. Implications:

1. **No filesystem, no `fs` module** — only browser APIs (`fetch`, `localStorage`, `window`, `document`).
2. **No environment-style config baked in at runtime** — env vars must be inlined at build time (`process.env.REACT_APP_*`).
3. **The entry point is HTML, not JS** — the browser loads `index.html`, which then loads your JS bundle.
4. **One global state per tab** — closing the tab loses everything unless you persist to localStorage/IndexedDB.

---

## Part 4 — Walking through the codebase, file by file

### 📄 `public/index.html` — the HTML shell

This is the only HTML file in the entire app. It contains:

```html
<div id="root"></div>
```

That empty div is where React **mounts** your entire app. The build step injects a `<script>` tag pointing at your compiled JS bundle. The browser loads the HTML → loads the JS → JS finds `#root` and fills it with your app.

That's why React apps are called **Single Page Applications (SPAs)**: only one HTML page ever loads. Everything else is JS rendering different content into that same div.

---

### 📄 `package.json` — your dependency manifest

Same concept as Node. Let's break down each dependency in your file and **why it's there**:

```json
"dependencies": {
  "react": "19.0.0",              // The library itself
  "react-dom": "19.0.0",          // Connects React to the browser DOM
  "react-scripts": "5.0.1",       // The CRA build toolchain (webpack, babel...)
  "lucide-react": "...",          // Icons you used (Compass, ChevronRight, etc.)
  "tailwind-merge": "...",        // Used by shadcn to dedupe Tailwind classes
  "@radix-ui/*": "...",           // Headless UI primitives (came with template)
  "framer-motion": "...",         // Animation library (came with template)
  "react-hook-form": "...",       // Form library (came with template, not used by us)
  "react-router-dom": "...",      // Page routing (came with template, not used by us)
  ...
}
```

Many of those were preinstalled by the Emergent template — **your app actually only uses `react`, `react-dom`, `react-scripts`, `lucide-react`, and the Tailwind dev tooling**. The rest are unused but harmless. You could `yarn remove` them to slim the install.

**`devDependencies`** are tools that run at build time only:

- `tailwindcss` — compiles `@tailwind` directives into CSS
- `postcss`, `autoprefixer` — CSS post-processors that add browser prefixes
- `eslint` — linter that catches bugs
- `@craco/craco` — webpack customization wrapper

---

### 📄 `tailwind.config.js` — Tailwind configuration

Tailwind is a **utility-first CSS framework**. Instead of writing CSS:

```css
.my-button {
  padding: 8px;
  background: blue;
}
```

You write classes directly in JSX:

```jsx
<button className="p-2 bg-blue-500">Click</button>
```

Why? It's fast, the styles live next to the markup, and unused styles get tree-shaken out of your production build.

In `tailwind.config.js`, the important parts are:

```js
content: ["./src/**/*.{js,jsx,ts,tsx}"];
```

This tells Tailwind: "Scan all files in `src/` for Tailwind classes. Only include the CSS for classes I actually use." That's how the final CSS bundle stays tiny.

---

### 📄 `src/index.js` — the entry point

This is the **very first JavaScript that runs in the browser**:

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "@/App";
import "@/index.css";

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<App />);
```

Translation:

1. `document.getElementById("root")` finds the `<div id="root">` from `index.html`.
2. `ReactDOM.createRoot(...)` tells React: "This div is yours to manage."
3. `root.render(<App />)` says: "Render the App component into this div."

That's the whole bootstrap. After this line, React owns that div and updates it forever.

The `@/App` is a path alias (configured in `jsconfig.json` and `craco.config.js`). It's equivalent to `./App` — just a nicer-looking import path that always resolves from `src/`. Same idea as Node's import paths but customizable.

---

### 📄 `src/index.css` — global styles + design tokens

This file has 4 sections:

**1. Font import:**

```css
@import url("https://fonts.googleapis.com/...");
```

Loads Cormorant Garamond + Manrope from Google Fonts CDN. The browser downloads them when your page loads.

**2. Tailwind directives:**

```css
@tailwind base;       /* Tailwind's CSS reset + defaults */
@tailwind components; /* Component-level utilities */
@tailwind utilities;  /* All the utility classes like p-4, bg-red-500 */
```

At build time, Tailwind scans your code and **replaces these directives with only the CSS you actually use**.

**3. Custom CSS variables (design tokens):**

```css
:root {
  --bg: #f6f5f2;
  --accent: #b25e3e;
  ...;
}
```

`:root` = the `<html>` element. CSS variables are inheritable values you can reference anywhere with `var(--bg)`. This is how the entire app shares a consistent color palette — change one value here, everywhere updates.

**4. Custom utility classes:**

```css
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  ...;
}
.btn-primary {
  ...;
}
.option-pill {
  ...;
}
```

These are convenience classes for repeated patterns. Instead of writing 10 Tailwind classes every time, I write `className="card"`. Tradeoff: less explicit, but DRYer.

---

### 📄 `src/App.js` — the main component

```jsx
import { useEffect, useRef } from "react";
import { Header } from "@/components/Header";
import { Hero } from "@/components/Hero";
// ... more imports
import { usePlannerState } from "@/hooks/usePlannerState";

function App() {
  const { profile, step, hasGenerated, savedAt, updateField, setStep, markGenerated, reset } = usePlannerState();

  const wizardRef = useRef(null);
  const resultsRef = useRef(null);

  const onStart = () => scrollTo(wizardRef);
  // ...

  return (
    <div className="App">
      <Header onReset={onReset} savedAt={savedAt} />
      <Hero onStart={onStart} hasGenerated={hasGenerated} />
      <div ref={wizardRef}>
        <Wizard profile={profile} step={step} ... />
      </div>
      {hasGenerated && (
        <div ref={resultsRef}>
          <Results profile={profile} />
        </div>
      )}
      <Footer />
    </div>
  );
}

export default App;
```

Let me unpack every concept here.

#### Imports

Same as Node `require`, but ES module syntax. `import { Header }` = named import. `import App from ...` = default import.

#### Function component

`function App() { return <JSX> }` — that's a component. The first letter **must be uppercase** so React knows it's a component (lowercase = HTML tag).

#### Hooks

`usePlannerState()`, `useRef(null)`, `useEffect(...)` — these all start with `use`. That's the convention. Hooks are **special functions that let you "hook into" React features** (state, lifecycle, refs).

**Rules of hooks** (memorize these, they're enforced):

1. Only call hooks at the top of a component (not inside loops/ifs).
2. Only call hooks from components or other hooks.

#### `useRef`

```jsx
const wizardRef = useRef(null);
// later in JSX:
<div ref={wizardRef}>
```

A ref is a **direct handle to a DOM element**. After mount, `wizardRef.current` will point to the actual `<div>` in the page. I use this to scroll smoothly:

```js
wizardRef.current.scrollIntoView({ behavior: "smooth" });
```

#### Destructuring

```js
const { profile, step, ... } = usePlannerState();
```

Same as Node — pulls specific keys out of the object returned by the hook.

#### Passing props

```jsx
<Header onReset={onReset} savedAt={savedAt} />
```

`onReset` and `savedAt` are **props** — like function arguments. Inside `Header`, you receive them: `const Header = ({ onReset, savedAt }) => ...`.

#### Conditional rendering

```jsx
{hasGenerated && <Results profile={profile} />}
```

JS expressions go in `{}`. `true && X` evaluates to `X`. `false && X` evaluates to `false` (which React renders as nothing). That's how I show the Results section only after the user clicks Generate.

#### Curly braces in JSX

```jsx
<div className="App">{someVariable}</div>
```

Anything inside `{}` in JSX is a JavaScript expression. Text without braces is literal text.

#### Export

```js
export default App;
```

Standard ES modules. The component is then importable elsewhere.

---

### 📄 `src/hooks/usePlannerState.js` — a custom hook

This is where it gets interesting. A **custom hook** is just a function whose name starts with `use` and uses other hooks inside.

```jsx
import { useEffect, useState, useCallback } from "react";

export function usePlannerState() {
  const [state, setState] = useState(() => {
    try {
      const raw = window.localStorage.getItem(STORAGE_KEY);
      if (!raw) return { profile: DEFAULT_PROFILE, step: 0, ... };
      const parsed = JSON.parse(raw);
      return { profile: { ...DEFAULT_PROFILE, ...parsed.profile }, ... };
    } catch (e) {
      return { profile: DEFAULT_PROFILE, step: 0, ... };
    }
  });

  useEffect(() => {
    const payload = { ...state, savedAt: new Date().toISOString() };
    window.localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
  }, [state]);

  const updateField = useCallback((key, value) => {
    setState((s) => ({ ...s, profile: { ...s.profile, [key]: value } }));
  }, []);

  // ... more functions

  return { profile: state.profile, updateField, setStep, reset, ... };
}
```

#### `useState`

```js
const [value, setValue] = useState(initialValue);
```

Returns an array of `[current_value, setter_function]`. When you call `setValue(newValue)`, React **re-runs the component**. That's how the UI updates.

The argument can be a **lazy initializer function** — `useState(() => expensiveCalculation())` — which runs only on first mount. I use it to load from localStorage just once.

#### Updating state with the spread operator

```js
setState((s) => ({ ...s, profile: { ...s.profile, [key]: value } }));
```

React state should be **immutable** — never mutate, always create new objects. `{ ...s, profile: ... }` makes a shallow copy. The function form `(s) => ...` is safer than `setState({...state, ...})` because it always reads the latest state.

`[key]: value` is a **computed property name** — it lets you set a dynamic field like `profile["age"] = 25`.

#### `useEffect`

```js
useEffect(() => {
  // side effect: write to localStorage
}, [state]);
```

`useEffect` runs **after** the component renders. The second argument `[state]` is the **dependency array**: "Re-run this effect whenever `state` changes."

Side effects (things outside React's world) go here: API calls, localStorage writes, timers, subscriptions, document title changes.

#### `useCallback`

```js
const updateField = useCallback((key, value) => { ... }, []);
```

Returns a **memoized function** — same reference across re-renders. Useful when passing functions to optimized child components. Performance optimization; not strictly required.

#### Why a custom hook?

I could have put all this logic directly in `App.js`. By extracting it into `usePlannerState`, I get:

- **Reusable** — could call it from any component
- **Testable** — easier to reason about in isolation
- **Cleaner App.js** — separation of concerns

That's the React mental model: **break things into small, reusable functions.**

---

### 📄 `src/lib/migrationLogic.js` — pure logic, no React

```js
export function calculatePoints(p) {
  const breakdown = {
    age: agePoints(p.age),
    english: englishPoints(p),
    ...
  };
  const base = Object.values(breakdown).reduce((a, b) => a + b, 0);
  return { base, breakdown };
}
```

This file has **zero React code**. No imports from `react`. It's just JavaScript functions that take a profile object and return calculations.

**Why separate it?** Because:

1. **Easy to test** — no DOM, no hooks, just pure functions.
2. **Easy to reason about** — same input always gives same output.
3. **Reusable** — could be moved to a Node backend tomorrow with zero changes.

This is one of the most important habits in good React code: **keep logic separate from UI**. UI components should mostly just call these functions and render their results.

---

### 📄 `src/components/Header.jsx` — a simple component

```jsx
import { Compass, RotateCcw } from "lucide-react";

export const Header = ({ onReset, savedAt }) => {
  const formatted = savedAt
    ? new Date(savedAt).toLocaleString("en-AU", { ... })
    : null;

  return (
    <header className="sticky top-0 z-40 ...">
      <div className="flex items-center gap-3">
        <Compass size={18} />
        <span>Australia PR Roadmap</span>
      </div>
      <button onClick={onReset}>Reset planner</button>
    </header>
  );
};
```

Key things:

#### Arrow-function component vs `function` keyword

`const Header = () => ...` and `function Header() { ... }` are equivalent. Style preference.

#### Receiving props

```jsx
({ onReset, savedAt }) => ...
```

Destructuring the props object directly in the function signature.

#### `className` not `class`

JSX is JavaScript, and `class` is a reserved word in JS, so React uses `className` instead. Same for `htmlFor` instead of `for`.

#### Event handlers

```jsx
<button onClick={onReset}>
```

Pass a **function reference** (not call it). `onClick={onReset}` ✅. `onClick={onReset()}` ❌ (calls immediately).

#### Importing icons

```jsx
import { Compass } from "lucide-react";
// later
<Compass size={18} strokeWidth={1.6} />
```

Each icon is just a React component that returns an `<svg>`. Tree-shaking means only the icons you import get bundled — unused ones don't bloat your build.

---

### 📄 `src/components/Wizard.jsx` — the most complex file

This file uses several patterns worth understanding:

#### Inner helper components

```jsx
const Field = ({ label, hint, children, testId }) => (
  <div data-testid={testId}>
    <label>{label}</label>
    {children}
    {hint && <p>{hint}</p>}
  </div>
);
```

`children` is a special prop — it's whatever JSX you nest inside the component:

```jsx
<Field label="Age">
  <input />   {/* ← this becomes children */}
</Field>
```

This pattern (called **composition**) is React's main way of reusing UI structure without inheritance.

#### Rendering steps conditionally

```jsx
const renderStep = () => {
  switch (step) {
    case 0:
      return <StepPersonal profile={profile} set={set} />;
    case 1:
      return <StepVisa profile={profile} set={set} />;
    // ...
  }
};

return <div>{renderStep()}</div>;
```

Same `switch/case` you'd use in Node. JSX is just JS, so all your normal control flow works.

#### Mapping arrays to JSX

```jsx
{STEPS.map((s) => (
  <button key={s.id} onClick={() => setStep(s.id)}>
    {s.label}
  </button>
))}
```

`.map()` turns each array item into a JSX element. The `key={s.id}` prop is **required** when rendering lists — React uses it to track which items changed for efficient re-rendering. Always use a stable unique ID, never the array index if items can reorder.

#### Inline event handlers

```jsx
onClick={() => setStep(s.id)}
```

Arrow function created inline. Needed when you want to pass arguments to a handler. Alternative: `onClick={handleStepClick(s.id)}` won't work (calls immediately) — must be wrapped in an arrow.

#### `useMemo`

```js
const progress = useMemo(() => Math.round(((step + 1) / STEPS.length) * 100), [step]);
```

Caches the result of a calculation. Only re-computes when `step` changes. Premature optimization for trivial cases, but useful for expensive computations.

---

### 📄 `src/components/Results.jsx` — combining logic + UI

```jsx
import { calculatePoints, evaluatePathways, generateRoadmap } from "@/lib/migrationLogic";

export const Results = ({ profile }) => {
  const { base, breakdown } = useMemo(() => calculatePoints(profile), [profile]);
  const pathways = useMemo(() => evaluatePathways(profile), [profile]);
  // ...

  return (
    <section>
      <Stat label="Estimated points" value={base} />
      {pathways.slice(0, 3).map((p, i) => (
        <PathwayCard key={p.id} p={p} isTop={i === 0} />
      ))}
    </section>
  );
};
```

This component is the **glue** between the logic layer (`migrationLogic.js`) and the UI. It:

1. Receives the `profile` prop.
2. Calls pure functions to compute derived data.
3. Renders results.

Notice how the component **doesn't store state of its own** — it derives everything from `profile`. This is a key principle: **lift state up to the highest common ancestor, derive everything else.**

#### Local state in PathwayCard

```jsx
const PathwayCard = ({ p, isTop }) => {
  const [open, setOpen] = useState(isTop);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>
        {open ? "Hide details" : "See details"}
      </button>
      {open && <div>{/* details */}</div>}
    </div>
  );
};
```

`open` is UI state — purely visual, no need to persist or share. So it lives **inside the component**, not in the global planner state. Each card has its own `open` value.

#### Ternary operator in JSX

```jsx
{open ? "Hide details" : "See details"}
```

Standard JS ternary. Returns one or the other.

---

### 📄 `src/components/Footer.jsx` — the simplest component

A "presentational" component — pure JSX, no state, no logic. Just renders the disclaimer. These are the easiest to read and test.

---

## Part 5 — How everything connects

Here's the dataflow of your app:

```
[User types in Wizard input]
        ↓
updateField("age", "31") is called
        ↓
usePlannerState updates state with setState
        ↓
useEffect detects state change → writes to localStorage
        ↓
React re-renders App, which re-renders Wizard with new profile
        ↓
User clicks Generate → markGenerated() flips hasGenerated to true
        ↓
App re-renders, now {hasGenerated && <Results/>} evaluates true
        ↓
Results component mounts, calls calculatePoints(profile), evaluatePathways(profile)
        ↓
JSX is generated, React diffs against previous DOM, updates only what changed
        ↓
Browser paints the new pixels
```

That's the entire lifecycle, every interaction.

---

## Part 6 — Building habits that scale

Things you should internalize:

1. **Components are functions** — keep them small (<100 lines), do one thing each.
2. **State lives in the lowest common ancestor** — only lift it up when multiple components need it.
3. **Pure functions for logic, components for UI** — never mix.
4. **Immutability** — never mutate state, always create new objects.
5. **Dependencies arrays in `useEffect`** — always include every variable from outside the effect that it reads.
6. **Keys when mapping** — always.
7. **Conditional rendering with `&&` or ternary** — JSX is just JS expressions.
8. **Tailwind utility classes for styling** — less custom CSS = less to maintain.

---

## Part 7 — Recommended next steps for learning

1. **Build a counter app** (5 min): one `useState`, one button. The "Hello World" of React.
2. **Build a todo app** (1 hour): introduces lists, keys, removing items, controlled inputs.
3. **Read the official docs**: [react.dev](https://react.dev) — the new docs are _outstanding_, far better than older Medium articles. Start with "Learn React" tutorial.
4. **Practice with your existing code**:
   - Add a new field to the wizard (e.g., "favorite color") and watch it flow through.
   - Change the readiness score formula in `migrationLogic.js` and see the UI update with zero JSX changes.
   - Add a new step to the wizard.

### Books / resources I recommend

- **[react.dev](https://react.dev)** official docs (free, brilliant)
- **[Kent C. Dodds blog](https://kentcdodds.com)** — deeper patterns
- **[Josh Comeau](https://www.joshwcomeau.com)** — beautiful tutorials on CSS + React
- **[Tailwind docs](https://tailwindcss.com/docs)** — keep them open while coding

---

## TL;DR cheat sheet

| Question                  | Answer                                                       |
| ------------------------- | ------------------------------------------------------------ |
| Where does the app start? | `src/index.js`                                               |
| Where's the entry component? | `src/App.js`                                              |
| Where's the logic?        | `src/lib/migrationLogic.js`                                  |
| Where's the data?         | `useState` inside `usePlannerState`, mirrored to localStorage |
| What makes it re-render?  | Calling `setState`                                           |
| Where do styles live?     | Tailwind classes in JSX + custom classes in `index.css`      |
| What's `useEffect` for?   | Side effects (localStorage, timers, fetches)                 |
| What's a custom hook?     | Function starting with `use` that calls other hooks          |
| Why JSX?                  | Syntactic sugar — really just `React.createElement` calls    |

You've already shipped a real React app. You're not "starting" anymore — you have a working reference. From here, every concept you learn has a place to plug into.
