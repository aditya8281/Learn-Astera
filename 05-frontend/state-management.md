# State Management Explained

## What Is State?

**State** is the data that changes over time in your application. When you click a button, type in a search box, or navigate to a page, the state changes and the UI updates.

Think of state like the variables in a program — except instead of storing numbers and strings, it stores the entire "situation" of your app: which page you're on, what's selected, what data has been loaded, what the user is typing.

## Two Types of State

### 1. Server State (Data from the API)

Data that lives on the server and is fetched by the client:

```
API Server: "Here are the symbols"
Frontend: Displays symbols in a list
User clicks a symbol
Frontend: "Give me details for symbol #42"
API Server: "Here are the details"
Frontend: Displays details
```

**Managed by**: React Query

### 2. Client State (UI state)

Data that lives in the browser and doesn't come from the server:

```
User clicks "Show only Functions"
Frontend: Filters the list to show only functions
User expands a node
Frontend: Shows the expanded subtree
User opens the command palette
Frontend: Shows the command palette overlay
```

**Managed by**: Zustand

## Why Two Systems?

The key insight: server state and client state have fundamentally different problems.

| Concern | React Query | Zustand |
|---------|-------------|---------|
| **What it manages** | Server data (API responses) | Client UI state |
| **Source of truth** | Server (database) | Browser (memory) |
| **Caching** | ✅ Automatic | ❌ Manual |
| **Background refetch** | ✅ Built-in | ❌ Manual |
| **Loading/error states** | ✅ Built-in | ❌ Manual |
| **Cross-component sharing** | ✅ Via query keys | ✅ Via store |
| **Persistence** | ❌ (server is source of truth) | ✅ (can persist to localStorage) |
| **Staleness** | ✅ Detects stale data | ❌ Data is always "current" |

Using one system for both creates problems. React Query is overkill for UI state (you don't need to "cache" whether a sidebar is open). Zustand doesn't handle server data well (you'd have to manually manage loading states, caching, and refetching for every API call).

## Data Flow: The Complete Picture

Here's how data flows through Astera's frontend:

```mermaid
flowchart TD
    API["REST API Server<br/>(localhost:3000)"]
    RQ["React Query<br/>(cache + background sync)"]
    Comp1["React Component<br/>(SymbolList)"]
    Zustand["Zustand Store<br/>(app-wide state)"]
    Comp2["React Component<br/>(Sidebar, Canvas)"]

    API -->|"fetch + JSON"| RQ
    RQ -->|"data, isLoading, error"| Comp1
    Comp1 -->|"user clicks node"| Zustand
    Zustand -->|"selectedNode, filters"| Comp2
    Comp2 -->|"render UI"| User["User sees updated UI"]

    style API fill:#1C1C1C,color:#E8E8E8
    style RQ fill:#FF6B00,color:#000
    style Zustand fill:#00E5CC,color:#000
```

**The flow is unidirectional:**
1. API data flows through React Query into components
2. User actions flow through Zustand into other components
3. Components re-render when their data changes

This one-way flow makes the app predictable. You always know where data comes from and where it goes.

## React Query in Detail

### How It Works

```tsx
// Define a query
const { data, isLoading, error } = useQuery({
    queryKey: ['symbols', { kind: 'Function' }],  // Cache key
    queryFn: () => api.symbols({ kind: 'Function' }),  // Fetch function
    staleTime: 5000,  // Don't refetch for 5 seconds
});
```

The `queryKey` is like a label for this data. React Query uses it to know when to return cached data vs. fetch fresh data.

### Cache Lifecycle

React Query's cache goes through a precise lifecycle:

```mermaid
flowchart TD
    A["Component mounts<br/>needs data"] --> B{"Data in cache?"}
    B -->|"No — cache miss"| C["Fetch from API<br/>(show loading spinner)"]
    B -->|"Yes — cache hit"| D{"Data stale?"}
    D -->|"No — data fresh"| E["Return cached data<br/>(instant!)"]
    D -->|"Yes — data stale"| F["Return cached data<br/>(show stale indicator)"]
    F --> G["Refetch in background"]
    G --> H["Update cache<br/>Re-render components"]
    C --> I["Store in cache<br/>with timestamp"]
    I --> H

    style A fill:#FF6B00,color:#000
    style E fill:#00E5CC,color:#000
```

**Stale vs. fresh:** When data is first fetched, it's "fresh." After `staleTime` milliseconds, it becomes "stale" — the cache still returns it (so the UI is instant), but React Query also triggers a background refetch. When the fresh data arrives, it updates the cache and re-renders components.

This gives you the best of both worlds: instant UI from cache, and eventually consistent data from the server.

### Cache Invalidation

When data changes on the server, you need to tell React Query its cache is outdated:

```tsx
const queryClient = useQueryClient();

// After deleting a symbol
await api.deleteSymbol(id);
queryClient.invalidateQueries(['symbols']);  // Refetch all symbol queries
```

**Invalidation patterns:**

```tsx
// Invalidate specific query
queryClient.invalidateQueries(['symbols', { kind: 'Function' }]);

// Invalidate all queries matching a prefix
queryClient.invalidateQueries({ queryKey: ['symbols'] });

// Invalidate everything (nuclear option — use sparingly)
queryClient.invalidateQueries();
```

### Optimistic Updates

For instant UI feedback, update the cache *before* the server responds:

```tsx
const queryClient = useQueryClient();

// Optimistic delete: remove from UI immediately
await queryClient.cancelQueries(['symbols']);

queryClient.setQueryData(['symbols'], (old) =>
    old.filter(s => s.id !== deletedId)
);

try {
    await api.deleteSymbol(deletedId);
} catch (error) {
    // Rollback: refetch from server
    queryClient.invalidateQueries(['symbols']);
}
```

This makes the UI feel instant — the item disappears immediately, and if the server rejects the delete, it reappears.

## Zustand in Detail

### How It Works

```tsx
// Create a store
const useAppStore = create((set) => ({
    // State
    selectedNode: null,
    sidebarOpen: true,
    commandPaletteOpen: false,

    // Actions (functions that change state)
    setSelectedNode: (node) => set({ selectedNode: node }),
    toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
    openCommandPalette: () => set({ commandPaletteOpen: true }),
}));
```

A Zustand store is a plain JavaScript object with actions. The `set` function merges new state into the existing state.

### Using the Store

```tsx
// In any component
function Sidebar() {
    const sidebarOpen = useAppStore(state => state.sidebarOpen);
    const toggleSidebar = useAppStore(state => state.toggleSidebar);

    return (
        <div className={sidebarOpen ? 'open' : 'closed'}>
            <button onClick={toggleSidebar}>Toggle</button>
        </div>
    );
}
```

Any component can read from or write to the store. When the store changes, only the components that use the changed state re-render.

### Selectors (Performance Optimization)

Only re-render when specific parts of state change:

```tsx
// ❌ Bad: re-renders on ANY state change
const state = useAppStore();

// ✅ Good: only re-renders when selectedNode changes
const selectedNode = useAppStore(state => state.selectedNode);

// ✅ Good: only re-renders when selectedNode.name changes
const name = useAppStore(state => state.selectedNode?.name);
```

**Why this matters:** Without selectors, changing `sidebarOpen` would re-render every component that uses the store — even if they don't care about the sidebar. With selectors, only components that depend on `sidebarOpen` re-render.

```mermaid
flowchart TD
    Store["Zustand Store<br/>{selectedNode, sidebarOpen, commandPaletteOpen}"]
    CompA["Sidebar<br/>uses: sidebarOpen"]
    CompB["NodeInfo<br/>uses: selectedNode"]
    CompC["Canvas<br/>uses: selectedNode + sidebarOpen"]

    Store -->|"sidebarOpen changed"| CompA
    Store -->|"selectedNode changed"| CompB
    Store -->|"both changed"| CompC

    style Store fill:#00E5CC,color:#000
```

### Store Patterns in Astera

Astera uses several Zustand stores:

```tsx
// Graph state — what's visible in the canvas
const useGraphStore = create((set) => ({
    nodes: [],
    edges: [],
    viewport: { x: 0, y: 0, zoom: 1 },
    selectedNode: null,
    hoveredNode: null,

    setNodes: (nodes) => set({ nodes }),
    setEdges: (edges) => set({ edges }),
    selectNode: (node) => set({ selectedNode: node }),
    setViewport: (viewport) => set({ viewport }),
}));

// UI state — what panels are open
const useUIStore = create((set) => ({
    sidebarOpen: true,
    commandPaletteOpen: false,
    activePanel: null,

    toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
    openCommandPalette: () => set({ commandPaletteOpen: true }),
    closeCommandPalette: () => set({ commandPaletteOpen: false }),
}));
```

Separating stores by domain keeps them focused and prevents unrelated state changes from causing unnecessary re-renders.

## Key Terms

| Term | Meaning |
|------|---------|
| **State** | Data that changes over time |
| **Server state** | Data that lives on the server (fetched via API) |
| **Client state** | Data that lives in the browser (UI state) |
| **Cache** | Stored data for quick access (avoids redundant fetches) |
| **Invalidation** | Marking cached data as stale (triggers refetch) |
| **Stale** | Data that might be outdated (needs background refetch) |
| **Optimistic update** | Updating cache before server confirms (instant UI) |
| **Selector** | Function that extracts specific state (prevents re-render waste) |
| **Store** | Central place for client state (Zustand pattern) |
| **Re-render** | Updating the UI when state changes |
| **Unidirectional flow** | Data flows one way: API → Query → Component → Store → Component |
