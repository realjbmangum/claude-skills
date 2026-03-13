# Flowy Flowchart

> Generate JSON-based flowcharts and diagrams that render in-browser via a self-contained HTML viewer

---

## When to Use

- Visualizing system architecture, data flows, or decision trees
- Documenting API call sequences or user journeys
- Any time a diagram would clarify a concept better than text

## Trigger Phrases

- "create a flowchart"
- "diagram this"
- "visualize the architecture"
- "draw a flow"
- "flowy flowchart"

---

## How It Works

1. Create a `.flowy/` directory in the project root (if it doesn't exist)
2. Write a JSON file describing nodes and edges (e.g., `.flowy/auth-flow.json`)
3. Include the viewer HTML file (`.flowy/viewer.html`) on first use
4. Open `viewer.html` in a browser and select the JSON file to render

---

## JSON Schema

```json
{
  "title": "Auth Flow",
  "nodes": [
    {
      "id": "n1",
      "type": "rect",
      "label": "User visits /login",
      "x": 100,
      "y": 50,
      "width": 200,
      "height": 60,
      "style": {
        "fill": "#e0f2fe",
        "stroke": "#0284c7",
        "cornerRadius": 8,
        "fontSize": 14,
        "fontColor": "#0c4a6e"
      },
      "icon": "log-in"
    }
  ],
  "edges": [
    {
      "from": "n1",
      "to": "n2",
      "type": "arrow",
      "label": "submits form",
      "style": {
        "stroke": "#64748b",
        "strokeWidth": 2
      }
    }
  ]
}
```

### Node Types

| Type | Shape | Use For |
|------|-------|---------|
| `rect` | Rectangle | Actions, processes, services |
| `circle` | Circle | Start/end points, events |
| `diamond` | Diamond | Decision points, conditionals |

### Edge Types

| Type | Rendering | Use For |
|------|-----------|---------|
| `arrow` | Solid line with arrowhead | Primary flow |
| `dashed` | Dashed line with arrowhead | Optional/conditional flow |
| `curved` | Bezier curve with arrowhead | Return paths, callbacks |

### Node Style Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `fill` | string | `#f8fafc` | Background color |
| `stroke` | string | `#cbd5e1` | Border color |
| `cornerRadius` | number | `4` | Border radius (rect only) |
| `fontSize` | number | `14` | Label font size |
| `fontColor` | string | `#1e293b` | Label text color |
| `shadow` | boolean | `false` | Drop shadow |

### Edge Style Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `stroke` | string | `#94a3b8` | Line color |
| `strokeWidth` | number | `2` | Line thickness |

### Icons

Use [Lucide](https://lucide.dev/icons/) icon names: `log-in`, `database`, `server`, `user`, `shield`, `check`, `x`, `arrow-right`, `cloud`, `code`, `file`, `folder`, `globe`, `lock`, `mail`, `search`, `settings`, `zap`, etc.

---

## Viewer HTML

On first use, create `.flowy/viewer.html` with this content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flowy Viewer</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #f1f5f9; display: flex; flex-direction: column; height: 100vh; }
  .toolbar { background: #fff; border-bottom: 1px solid #e2e8f0; padding: 12px 20px; display: flex; align-items: center; gap: 12px; }
  .toolbar h1 { font-size: 18px; color: #1e293b; }
  .toolbar input[type="file"] { margin-left: auto; }
  .toolbar .title { margin-left: 16px; font-size: 14px; color: #64748b; }
  svg { flex: 1; width: 100%; }
  .node-label { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; pointer-events: none; }
  .edge-label { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; font-size: 12px; fill: #64748b; }
</style>
</head>
<body>
<div class="toolbar">
  <h1>Flowy</h1>
  <span class="title" id="diagram-title"></span>
  <input type="file" id="file-input" accept=".json">
</div>
<svg id="canvas" xmlns="http://www.w3.org/2000/svg"></svg>
<script>
const canvas = document.getElementById('canvas');
const titleEl = document.getElementById('diagram-title');
const fileInput = document.getElementById('file-input');

fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const text = await file.text();
  render(JSON.parse(text));
});

// Auto-load if JSON filename passed as hash
if (location.hash) {
  fetch(location.hash.slice(1))
    .then(r => r.json())
    .then(render)
    .catch(() => {});
}

function render(data) {
  titleEl.textContent = data.title || '';
  canvas.innerHTML = '';

  // Defs for arrowheads
  const defs = document.createElementNS('http://www.w3.org/2000/svg', 'defs');
  defs.innerHTML = `<marker id="arrow" viewBox="0 0 10 7" refX="10" refY="3.5" markerWidth="10" markerHeight="7" orient="auto-start-reverse"><polygon points="0 0, 10 3.5, 0 7" fill="#94a3b8"/></marker>`;
  canvas.appendChild(defs);

  const nodeMap = {};
  data.nodes.forEach(n => { nodeMap[n.id] = n; });

  // Draw edges
  (data.edges || []).forEach(e => {
    const from = nodeMap[e.from];
    const to = nodeMap[e.to];
    if (!from || !to) return;
    const x1 = from.x + (from.width || 120) / 2;
    const y1 = from.y + (from.height || 60);
    const x2 = to.x + (to.width || 120) / 2;
    const y2 = to.y;
    const s = e.style || {};
    const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
    line.setAttribute('x1', x1); line.setAttribute('y1', y1);
    line.setAttribute('x2', x2); line.setAttribute('y2', y2);
    line.setAttribute('stroke', s.stroke || '#94a3b8');
    line.setAttribute('stroke-width', s.strokeWidth || 2);
    if (e.type === 'dashed') line.setAttribute('stroke-dasharray', '6 3');
    line.setAttribute('marker-end', 'url(#arrow)');
    canvas.appendChild(line);
    if (e.label) {
      const txt = document.createElementNS('http://www.w3.org/2000/svg', 'text');
      txt.setAttribute('x', (x1 + x2) / 2 + 6);
      txt.setAttribute('y', (y1 + y2) / 2 - 4);
      txt.setAttribute('class', 'edge-label');
      txt.textContent = e.label;
      canvas.appendChild(txt);
    }
  });

  // Draw nodes
  data.nodes.forEach(n => {
    const s = n.style || {};
    const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
    const w = n.width || 120, h = n.height || 60;
    if (n.type === 'circle') {
      const c = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse');
      c.setAttribute('cx', n.x + w / 2); c.setAttribute('cy', n.y + h / 2);
      c.setAttribute('rx', w / 2); c.setAttribute('ry', h / 2);
      c.setAttribute('fill', s.fill || '#f8fafc'); c.setAttribute('stroke', s.stroke || '#cbd5e1');
      c.setAttribute('stroke-width', 2);
      g.appendChild(c);
    } else if (n.type === 'diamond') {
      const p = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
      const cx = n.x + w / 2, cy = n.y + h / 2;
      p.setAttribute('points', `${cx},${n.y} ${n.x + w},${cy} ${cx},${n.y + h} ${n.x},${cy}`);
      p.setAttribute('fill', s.fill || '#f8fafc'); p.setAttribute('stroke', s.stroke || '#cbd5e1');
      p.setAttribute('stroke-width', 2);
      g.appendChild(p);
    } else {
      const r = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
      r.setAttribute('x', n.x); r.setAttribute('y', n.y);
      r.setAttribute('width', w); r.setAttribute('height', h);
      r.setAttribute('rx', s.cornerRadius || 4);
      r.setAttribute('fill', s.fill || '#f8fafc'); r.setAttribute('stroke', s.stroke || '#cbd5e1');
      r.setAttribute('stroke-width', 2);
      if (s.shadow) r.setAttribute('filter', 'drop-shadow(0 2px 4px rgba(0,0,0,0.1))');
      g.appendChild(r);
    }
    const txt = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    txt.setAttribute('x', n.x + w / 2); txt.setAttribute('y', n.y + h / 2 + 5);
    txt.setAttribute('text-anchor', 'middle');
    txt.setAttribute('class', 'node-label');
    txt.setAttribute('font-size', s.fontSize || 14);
    txt.setAttribute('fill', s.fontColor || '#1e293b');
    txt.textContent = n.label || n.id;
    g.appendChild(txt);
    canvas.appendChild(g);
  });

  // Auto-size SVG
  const box = canvas.getBBox();
  canvas.setAttribute('viewBox', `${box.x - 20} ${box.y - 20} ${box.width + 40} ${box.height + 40}`);
}
</script>
</body>
</html>
```

---

## Example: 3-Node Auth Flow

```json
{
  "title": "Login Flow",
  "nodes": [
    { "id": "start", "type": "circle", "label": "User", "x": 200, "y": 20, "width": 80, "height": 80, "style": { "fill": "#dbeafe", "stroke": "#3b82f6" } },
    { "id": "auth", "type": "rect", "label": "POST /api/login", "x": 150, "y": 140, "width": 180, "height": 50, "style": { "fill": "#f0fdf4", "stroke": "#22c55e", "cornerRadius": 8 } },
    { "id": "check", "type": "diamond", "label": "Valid?", "x": 175, "y": 230, "width": 130, "height": 80, "style": { "fill": "#fefce8", "stroke": "#eab308" } },
    { "id": "ok", "type": "rect", "label": "Set JWT cookie", "x": 50, "y": 350, "width": 160, "height": 50, "style": { "fill": "#f0fdf4", "stroke": "#22c55e", "cornerRadius": 8 } },
    { "id": "fail", "type": "rect", "label": "Return 401", "x": 270, "y": 350, "width": 140, "height": 50, "style": { "fill": "#fef2f2", "stroke": "#ef4444", "cornerRadius": 8 } }
  ],
  "edges": [
    { "from": "start", "to": "auth", "type": "arrow", "label": "credentials" },
    { "from": "auth", "to": "check", "type": "arrow" },
    { "from": "check", "to": "ok", "type": "arrow", "label": "yes" },
    { "from": "check", "to": "fail", "type": "dashed", "label": "no" }
  ]
}
```

---

## Output Checklist

- [ ] `.flowy/` directory exists
- [ ] JSON file follows schema (nodes + edges arrays)
- [ ] All node IDs are unique
- [ ] All edge `from`/`to` reference valid node IDs
- [ ] `viewer.html` exists in `.flowy/`
- [ ] Diagram renders when opening `viewer.html` in browser
