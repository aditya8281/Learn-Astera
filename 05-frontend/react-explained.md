# React Explained

## What Is React?

React is a JavaScript library for building user interfaces. Instead of manually manipulating the DOM (the browser's representation of the page), you describe what the UI should look like, and React figures out how to update it efficiently.

Think of it like a TV remote: you press a button (declare intent), and the TV changes channel (React updates the DOM). You never reach behind the TV and rewire anything yourself.

## Core Concept: Components

Everything in React is a **component** — a reusable piece of UI:

```tsx
// A simple component
function Greeting({ name }: { name: string }) {
    return <h1>Hello, {name}!</h1>;
}

// Using it
<Greeting name="Astera" />
// Renders: <h1>Hello, Astera!</h1>
```

Components are like functions: they take inputs (props) and return UI (JSX). The same component can be used hundreds of times with different props — just like calling the same function with different arguments.

## Astera's Component Tree

Here's how Astera's frontend components fit together:

```mermaid
graph TD
    App["App (root)"]

    App --> Sidebar["Sidebar"]
    App --> GraphPage["GraphPage"]
    App --> Overlay["Overlay"]
    App --> CommandPalette["CommandPalette"]

    GraphPage --> Canvas["Canvas2D (graph)"]
    GraphPage --> MiniMap["MiniMap"]
    GraphPage --> Toolbar["Toolbar"]

    Overlay --> SymbolsPanel["SymbolsPanel"]
    Overlay --> FilesPanel["FilesPanel"]
    Overlay --> MetricsPanel["MetricsPanel"]
    Overlay --> ImpactPanel["ImpactPanel"]
    Overlay --> BrokenRefsPanel["BrokenRefsPanel"]
    Overlay --> SettingsPanel["SettingsPanel"]

    Sidebar --> SidebarNav["Navigation items"]

    CommandPalette --> SearchResults["Search results"]

    style App fill:#FF6B00,color:#000
    style GraphPage fill:#1C1C1C,color:#E8E8E8
    style Canvas fill:#141414,color:#E8E8E8
```

Each component owns its own piece of the UI. The `App` component doesn't know or care how `Sidebar` renders its navigation items — it just says "render a Sidebar here" and passes whatever props are needed.

## JSX: HTML in JavaScript

JSX looks like HTML but is actually JavaScript:

```tsx
// This JSX:
<div className="container">
    <h1>Title</h1>
    <p>Content</p>
</div>

// Becomes this JavaScript:
React.createElement('div', { className: 'container' },
    React.createElement('h1', null, 'Title'),
    React.createElement('p', null, 'Content')
);
```

JSX is just syntactic sugar — the compiler transforms it into nested function calls. This means you can use all of JavaScript's power inside JSX: conditionals, loops, expressions.

```tsx
// Conditional rendering
{isLoggedIn ? <Dashboard /> : <Login />}

// List rendering
{items.map(item => <Item key={item.id} {...item} />)}

// Dynamic attributes
<img src={imageUrl} alt={description} />
```

## React Render Lifecycle

When state changes, React goes through a precise sequence:

```mermaid
flowchart TD
    A["State changes (setState, props, store)"] --> B["React marks component as 'dirty'"]
    B --> C["Reconciliation: compare old vs new Virtual DOM"]
    C --> D{"DOM changes needed?"}
    D -->|"Yes"| E["Calculate minimal DOM updates (diffing)"]
    D -->|"No"| F["Skip DOM update (same output)"]
    E --> G["Apply DOM updates (batched)"]
    G --> H["Browser repaints screen"]
    F --> H

    style A fill:#FF6B00,color:#000
    style H fill:#00E5CC,color:#000
```

The magic is in **reconciliation** — React compares the old Virtual DOM tree with the new one and figures out the minimum number of DOM operations needed. It doesn't tear down and rebuild the entire page; it surgically updates only what changed.

## Props: Passing Data

Props are how you pass data to components:

```tsx
// Parent component
function App() {
    return <Sidebar items={['Home', 'Settings', 'About']} />;
}

// Child component receives props
function Sidebar({ items }: { items: string[] }) {
    return (
        <nav>
            {items.map(item => (
                <a key={item}>{item}</a>
            ))}
        </nav>
    );
}
```

**Props are read-only.** A component can never modify its own props — they flow one way, from parent to child. This makes the data flow predictable and easy to debug.

## State: Managing Data

State is data that changes over time:

```tsx
function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

When `setCount` is called, React re-renders the component with the new value. The component "remembers" its state between renders — it's like the function's local variables persisting.

**Key rule**: Never modify state directly. Always use the setter function:
```tsx
// ❌ Wrong — React won't detect the change
count = count + 1;

// ✅ Correct — React sees the new value
setCount(count + 1);
```

## Common Hooks

Hooks are functions that let you "hook into" React's features. Astera uses several:

### useState — Local State

```tsx
const [value, setValue] = useState(initialValue);

// Example: search query
const [query, setQuery] = useState('');
```

### useEffect — Side Effects

Effects run after rendering, for things like API calls or subscriptions:

```tsx
function SymbolList() {
    const [symbols, setSymbols] = useState([]);

    useEffect(() => {
        // Fetch data from API
        fetch('/api/symbols')
            .then(res => res.json())
            .then(data => setSymbols(data.data));
    }, []); // Empty array = run once on mount

    return (
        <ul>
            {symbols.map(s => <li key={s.id}>{s.name}</li>)}
        </ul>
    );
}
```

**Dependency array matters:**
```tsx
useEffect(() => { ... }, []);      // Run once on mount
useEffect(() => { ... }, [id]);    // Run when `id` changes
useEffect(() => { ... });          // Run after EVERY render (usually wrong)
```

### useRef — Mutable References

```tsx
const canvasRef = useRef<HTMLCanvasElement>(null);

// Access the actual DOM element
useEffect(() => {
    const ctx = canvasRef.current?.getContext('2d');
    // Draw on canvas...
}, []);

return <canvas ref={canvasRef} />;
```

### useMemo — Expensive Calculations

```tsx
// Only recompute when dependencies change
const filteredSymbols = useMemo(() => {
    return symbols.filter(s => s.kind === filterKind);
}, [symbols, filterKind]);
```

## React Query: Server State

React Query manages data from the API — it's like a smart cache for server data:

```tsx
function SymbolList() {
    const { data, isLoading, error } = useQuery({
        queryKey: ['symbols'],
        queryFn: () => api.symbols(),
    });

    if (isLoading) return <Spinner />;
    if (error) return <ErrorMessage error={error} />;

    return (
        <ul>
            {data.data.map(s => <li key={s.id}>{s.name}</li>)}
        </ul>
    );
}
```

React Query handles:
- **Caching** — don't refetch if data is fresh
- **Loading states** — provides `isLoading` so you can show spinners
- **Error states** — provides `error` so you can show error messages
- **Background refetching** — stale data is refreshed automatically
- **Retry on failure** — retries 3 times before giving up

## Zustand: Global State

Zustand manages state that multiple components need:

```tsx
// Create a store
const useAppStore = create((set) => ({
    selectedNode: null,
    setSelectedNode: (node) => set({ selectedNode: node }),
}));

// Use in any component
function NodeInfo() {
    const selectedNode = useAppStore(state => state.selectedNode);
    return <div>{selectedNode?.name}</div>;
}

function Graph() {
    const setSelectedNode = useAppStore(state => state.setSelectedNode);
    return <canvas onClick={() => setSelectedNode(node)} />;
}
```

Zustand is like a shared whiteboard — any component can read from it, and any component can update it. When the whiteboard changes, all readers re-render.

## Component Composition Patterns

### Children Pattern

```tsx
function Panel({ title, children }) {
    return (
        <div className="panel">
            <h2>{title}</h2>
            <div className="panel-content">{children}</div>
        </div>
    );
}

// Usage — children go between the tags
<Panel title="Symbols">
    <SymbolList />
    <SymbolFilters />
</Panel>
```

### Container/Presentational Split

```tsx
// Container: handles data fetching
function SymbolContainer() {
    const { data } = useQuery({ queryKey: ['symbols'], queryFn: api.symbols });
    return <SymbolList symbols={data.data} />;
}

// Presentational: just renders UI
function SymbolList({ symbols }) {
    return (
        <ul>
            {symbols.map(s => <li key={s.id}>{s.name}</li>)}
        </ul>
    );
}
```

This separation makes components easier to test, reuse, and understand.

## Key Concepts Summary

| Concept | What It Does | Example |
|---------|-------------|---------|
| **Component** | Reusable UI piece | `<Sidebar />` |
| **Props** | Data passed to component | `name="Astera"` |
| **State** | Data that changes | `useState(0)` |
| **Effect** | Side effects after render | `useEffect(() => fetch(...))` |
| **React Query** | Server state management | `useQuery({ queryFn })` |
| **Zustand** | Global client state | `useAppStore()` |
| **JSX** | HTML-like syntax in JS | `<div>Hello</div>` |
| **Hook** | Function that uses React features | `useState`, `useEffect` |
| **Re-render** | React updating the UI | Triggered by state/prop changes |

## Key Terms

| Term | Meaning |
|------|---------|
| **React** | JavaScript UI library by Meta |
| **Component** | Reusable piece of UI (a function that returns JSX) |
| **JSX** | HTML-like syntax in JavaScript |
| **Props** | Data passed to components (read-only) |
| **State** | Data that changes over time (triggers re-renders) |
| **Effect** | Code that runs after rendering (API calls, subscriptions) |
| **Hook** | Function that lets you use React features (useState, useEffect, etc.) |
| **DOM** | Document Object Model — browser's page representation |
| **Virtual DOM** | React's in-memory representation for efficient diffing |
| **Re-render** | React updating the UI when data changes |
| **Reconciliation** | The process of comparing old and new Virtual DOM trees |
| **Composition** | Building complex UIs from simple, reusable components |
