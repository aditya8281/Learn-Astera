# Canvas 2D Explained

## What Is the Canvas API?

Canvas is an HTML element that lets you draw graphics using JavaScript. Unlike HTML elements (divs, paragraphs), Canvas gives you a blank slate where you can draw anything — lines, shapes, text, images, graphs.

```html
<canvas width="800" height="600"></canvas>
```

```javascript
const canvas = document.querySelector('canvas');
const ctx = canvas.getContext('2d');

// Draw a circle
ctx.beginPath();
ctx.arc(100, 100, 50, 0, Math.PI * 2);
ctx.fillStyle = '#FF6B00';
ctx.fill();
```

Think of Canvas like a whiteboard: you have a flat surface and a marker, and you draw directly on it. You control every pixel — there's no "undo" button, no DOM tree, just raw drawing operations.

## Why Canvas for Graph Visualization?

| Approach | How It Works | Performance |
|----------|-------------|-------------|
| **SVG** | Each node/edge is a DOM element | Slow at 1000+ nodes |
| **Canvas** | One element, draw everything in pixels | Fast at 10,000+ nodes |
| **WebGL** | GPU-accelerated drawing | Fastest, most complex |

Astera uses Canvas 2D because:
1. **Performance** — can handle large codebases (10K+ nodes)
2. **Simplicity** — simpler than WebGL, easier to maintain
3. **Sufficient** — 2D is all we need (no 3D rotation needed)

**Why not SVG?** At 1,000 nodes, SVG creates 1,000 DOM elements. Each element needs its own event handlers, CSS styling, and layout calculations. Canvas draws everything in one pass — it's like the difference between placing 1,000 stickers versus painting a mural.

## How Astera's Graph Works

### Force-Directed Layout

The graph uses a force-directed layout algorithm. Imagine:
- **Nodes are magnets** — they repel each other
- **Edges are springs** — connected nodes attract each other
- **A centering force** keeps the graph from drifting off screen
- **Simulation runs** until forces balance (equilibrium)

```mermaid
flowchart TD
    A["Place nodes randomly"] --> B["Calculate repulsion forces<br/>(nodes push apart)"]
    B --> C["Calculate attraction forces<br/>(connected nodes pull together)"]
    C --> D["Apply centering force<br/>(keep graph centered)"]
    D --> E["Update node positions"]
    E --> F{"Energy below threshold?"}
    F -->|"No — still moving"| G["Cool down (reduce force strength)"]
    G --> B
    F -->|"Yes — equilibrium"| H["Layout complete"]

    style A fill:#FF6B00,color:#000
    style H fill:#00E5CC,color:#000
```

The "energy" represents how much the layout is still changing. High energy = nodes are still moving a lot. Low energy = nodes have settled into stable positions. The "cooling" reduces the force strength over time, like a cooling ball that bounces less each time.

### Render Pipeline

Every frame (60 times per second), the graph goes through a precise drawing pipeline:

```mermaid
flowchart LR
    A["Clear canvas"] --> B["Draw edges<br/>(lines between nodes)"]
    B --> C["Draw nodes<br/>(circles/rectangles)"]
    C --> D["Draw labels<br/>(text on nodes)"]
    D --> E["Draw selection<br/>(highlight active node)"]
    E --> F["Draw minimap<br/>(overview in corner)"]
    F --> G["Draw particles<br/>(edge glow animation)"]

    style A fill:#1C1C1C,color:#E8E8E8
    style G fill:#FF6B00,color:#000
```

Order matters: edges go behind nodes, nodes behind labels, labels behind selection highlights. If you drew nodes first, they'd be covered by edges.

### Interaction Flow

When you interact with the graph, here's what happens under the hood:

```mermaid
flowchart TD
    A["User event<br/>(click, drag, scroll)"] --> B["Hit testing<br/>(find what's under cursor)"]
    B --> C{"Hit something?"}
    C -->|"Yes — hit a node"| D["Select node<br/>(update Zustand store)"]
    C -->|"No — hit empty space"| E["Deselect<br/>(clear selection)"]
    C -->|"Yes — hit an edge"| F["Select edge<br/>(show connection info)"]
    D --> G["React re-renders sidebar<br/>(show node details)"]
    E --> G
    F --> G
    G --> H["Canvas re-draws<br/>(highlight selection)"]
    H --> I["Minimap updates<br/>(show current viewport)"]

    style A fill:#FF6B00,color:#000
    style H fill:#00E5CC,color:#000
```

**Hit testing** is the most important concept. Since Canvas doesn't have DOM elements, you can't use `onclick` on a node. Instead, when the user clicks, you check which node's bounding circle contains the click point:

```javascript
function hitTest(x, y, nodes) {
    for (const node of nodes) {
        const dx = x - node.x;
        const dy = y - node.y;
        if (dx * dx + dy * dy < node.radius * node.radius) {
            return node; // Click hit this node
        }
    }
    return null; // Click hit nothing
}
```

## Performance Optimizations

### 1. Dirty Flag — Only Redraw When Needed

```javascript
// Don't redraw every frame if nothing changed
function render() {
    if (needsRedraw) {
        drawGraph();
        needsRedraw = false;
    }
    requestAnimationFrame(render);
}
```

This is critical: without it, the browser draws 60 frames per second even when nothing is happening, wasting CPU and battery.

### 2. Spatial Indexing — Only Draw Visible Nodes

```javascript
function drawVisibleNodes() {
    const visible = nodes.filter(n =>
        n.x > viewport.left && n.x < viewport.right &&
        n.y > viewport.top && n.y < viewport.bottom
    );
    visible.forEach(drawNode);
}
```

Why draw 10,000 nodes when only 200 are visible? Spatial indexing skips off-screen nodes entirely.

### 3. Level of Detail — Zoom-Dependent Rendering

The amount of detail you draw depends on the zoom level:

| Zoom Level | What You Draw | Why |
|------------|--------------|-----|
| Very far out | Dots (2px circles) | Labels overlap, too cluttered |
| Medium zoom | Circles + abbreviations | Labels partially visible |
| Close up | Full circles + labels | Plenty of room |
| Very close | Circles + labels + metrics | Maximum detail |

This is like Google Maps: zoom out and you see cities, zoom in and you see street names. The graph adapts its rendering to what makes sense at each zoom level.

### 4. Batch Drawing — Minimize State Changes

```javascript
// Bad: change color for each node
nodes.forEach(n => {
    ctx.fillStyle = n.color;
    drawCircle(n);
});

// Good: group by color, change state once per group
Object.entries(grouped).forEach(([color, ns]) => {
    ctx.fillStyle = color;
    ns.forEach(drawCircle);
});
```

Changing `fillStyle` on the Canvas context is expensive. Grouping nodes by color reduces state changes from 10,000 to maybe 5.

### 5. Off-Screen Caching for Static Elements

```javascript
// Draw static elements once to an off-screen canvas
const staticLayer = document.createElement('canvas');
const staticCtx = staticLayer.getContext('2d');
// Draw all static edges once...

// Each frame: draw cached layer, then draw dynamic elements on top
function render() {
    ctx.drawImage(staticLayer, 0, 0);  // Fast: just copy pixels
    drawNodes();  // Dynamic: redraw each frame
    drawLabels();  // Dynamic: may change with zoom
}
```

If edges don't change between frames (common when not simulating), drawing them once and caching saves significant time.

### 6. requestAnimationFrame vs setInterval

```javascript
// ❌ Bad: fixed interval, may skip frames or waste cycles
setInterval(render, 16); // ~60fps

// ✅ Good: syncs with browser's refresh cycle
function loop() {
    render();
    requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
```

`requestAnimationFrame` syncs with the browser's vsync — it only fires when the browser is ready to draw a new frame, preventing janky animations and wasted CPU.

## The Complete Draw Function

Here's what Astera's main render function looks like (simplified):

```typescript
function drawGraph(ctx: CanvasRenderingContext2D, state: GraphState) {
    const { nodes, edges, viewport, selectedNode, zoom } = state;

    // 1. Clear
    ctx.clearRect(0, 0, ctx.canvas.width, ctx.canvas.height);

    // 2. Apply viewport transform
    ctx.save();
    ctx.translate(-viewport.x, -viewport.y);
    ctx.scale(zoom, zoom);

    // 3. Draw edges (behind nodes)
    ctx.strokeStyle = '#00E5CC';
    ctx.lineWidth = 1 / zoom; // Scale line width inversely with zoom
    edges.forEach(edge => drawEdge(ctx, edge));

    // 4. Draw nodes (grouped by color for batching)
    const grouped = groupByColor(nodes);
    Object.entries(grouped).forEach(([color, ns]) => {
        ctx.fillStyle = color;
        ns.forEach(node => drawNode(ctx, node, zoom));
    });

    // 5. Draw labels (only if zoomed in enough)
    if (zoom > 0.5) {
        ctx.fillStyle = '#E8E8E8';
        ctx.font = `${12 / zoom}px Inter`;
        nodes.forEach(node => drawLabel(ctx, node));
    }

    // 6. Draw selection highlight
    if (selectedNode) {
        ctx.strokeStyle = '#FF6B00';
        ctx.lineWidth = 2 / zoom;
        ctx.beginPath();
        ctx.arc(selectedNode.x, selectedNode.y, selectedNode.radius + 4, 0, Math.PI * 2);
        ctx.stroke();
    }

    ctx.restore();

    // 7. Draw minimap (in screen space, not world space)
    drawMinimap(ctx, state);
}
```

Notice the `ctx.save()` / `ctx.restore()` pattern — this saves and restores the canvas state, so transformations don't leak into other drawing operations.

## Key Terms

| Term | Meaning |
|------|---------|
| **Canvas** | HTML element for 2D drawing |
| **Context** | Drawing API for canvas (the "pen" you draw with) |
| **Frame** | One complete draw cycle (1/60th of a second) |
| **requestAnimationFrame** | Browser API for smooth animation at 60fps |
| **Viewport** | The visible area of the canvas (what you're looking at) |
| **Pan** | Moving the view without zooming |
| **Zoom** | Scaling the view in/out |
| **Force-directed** | Layout algorithm using physics simulation |
| **Spatial index** | Data structure for finding nearby objects efficiently |
| **Level of detail** | Drawing complexity based on zoom level |
| **Hit testing** | Determining which element is under the cursor |
| **Dirty flag** | Boolean that tracks whether a redraw is needed |
| **Batch drawing** | Grouping similar operations to minimize state changes |
| **Off-screen canvas** | Hidden canvas used for caching rendered content |
