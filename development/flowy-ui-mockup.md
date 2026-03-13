# Flowy UI Mockup

> Generate JSON-based mobile UI mockups that render as iPhone device frames in-browser

---

## When to Use

- Wireframing mobile app screens before building
- Communicating UI concepts to stakeholders
- Documenting screen flows and navigation
- Quick visual prototyping without design tools

## Trigger Phrases

- "mockup this screen"
- "UI mockup"
- "wireframe this"
- "flowy ui mockup"
- "mobile mockup"

---

## How It Works

1. Create a `.flowy/` directory in the project root (if it doesn't exist)
2. Write a JSON file describing screens and components (e.g., `.flowy/onboarding-screens.json`)
3. Include the mockup viewer (`.flowy/mockup-viewer.html`) on first use
4. Open `mockup-viewer.html` in a browser and select the JSON file to render

---

## JSON Schema

```json
{
  "title": "Onboarding Flow",
  "device": "iphone-15",
  "screens": [
    {
      "id": "welcome",
      "label": "Welcome Screen",
      "statusBar": { "time": "9:41", "style": "dark" },
      "components": [
        {
          "type": "spacer",
          "height": 120
        },
        {
          "type": "image",
          "src": "icon-placeholder",
          "width": 80,
          "height": 80,
          "align": "center"
        },
        {
          "type": "text",
          "content": "Welcome to MyApp",
          "style": "title"
        },
        {
          "type": "text",
          "content": "The easiest way to track your habits",
          "style": "subtitle"
        },
        {
          "type": "spacer",
          "height": 40
        },
        {
          "type": "button",
          "label": "Get Started",
          "style": "primary"
        },
        {
          "type": "button",
          "label": "I already have an account",
          "style": "text"
        }
      ]
    }
  ],
  "flow": [
    { "from": "welcome", "to": "signup", "action": "tap Get Started" }
  ]
}
```

### Device Types

| Device | Frame | Description |
|--------|-------|-------------|
| `iphone-15` | Phone (280×608) | Default, modern iPhone |
| `iphone-se` | Phone (280×608) | Compact iPhone |
| `iphone-15-pro-max` | Phone (280×608) | Large iPhone |
| `desktop` | Browser (860px wide) | Standard desktop with browser chrome |
| `desktop-wide` | Browser (1080px wide) | Wide desktop layout |

Desktop screens render inside a browser window frame (red/yellow/green dots, URL bar). Each screen can have a `url` property shown in the address bar.

### Component Types

| Type | Properties | Description |
|------|-----------|-------------|
| `text` | `content`, `style` (title/subtitle/body/caption/label), `align`, `color` | Text element |
| `button` | `label`, `style` (primary/secondary/text/destructive), `icon` | Tappable button |
| `input` | `placeholder`, `label`, `type` (text/email/password/number) | Text field |
| `image` | `src`, `width`, `height`, `align`, `cornerRadius` | Image placeholder |
| `card` | `children` (array of components), `padding`, `cornerRadius`, `shadow` | Card container |
| `list-item` | `title`, `subtitle`, `icon`, `accessory` (arrow/toggle/check) | List row |
| `nav-bar` | `title`, `leftAction`, `rightAction` | Navigation bar |
| `tab-bar` | `tabs` (array of `{label, icon, active}`) | Bottom tab bar |
| `progress-bar` | `value` (0-1), `color` | Progress indicator |
| `toggle` | `label`, `value` (boolean) | Switch toggle |
| `divider` | `inset` (boolean) | Horizontal line |
| `spacer` | `height` | Empty vertical space |
| `segment-control` | `options` (string[]), `selected` (index) | Segmented control |

### Desktop-Only Component Types

| Type | Properties | Description |
|------|-----------|-------------|
| `site-header` | `logo`, `links` (array of `{label, active}`), `cta` | Top nav bar with logo, links, CTA button |
| `hero` | `title`, `subtitle`, `search` (placeholder text), `dark` (boolean) | Hero banner, optional dark bg + search bar |
| `grid` | `columns` (2/3/4), `cards` (array of `{image, title, subtitle, meta}`) | Responsive card grid |
| `sidebar-layout` | `sidebar` (array of `{heading}` or `{label, active}`), `content` (components) | Sidebar + main content layout |
| `section` | `title`, `subtitle`, `children` (components) | Content section with heading |
| `breadcrumb` | `items` (string[]) | Breadcrumb trail, last item is current |
| `stats-row` | `stats` (array of `{value, label}`) | Row of stat cards |
| `site-footer` | `copyright`, `links` (string[]) | Dark footer with links |

### Text Styles

| Style | Size | Weight | Color |
|-------|------|--------|-------|
| `title` | 28px | Bold | #000 |
| `subtitle` | 17px | Regular | #8e8e93 |
| `body` | 17px | Regular | #000 |
| `caption` | 13px | Regular | #8e8e93 |
| `label` | 15px | Medium | #000 |

### Button Styles

| Style | Appearance |
|-------|-----------|
| `primary` | Blue filled, white text, full width, rounded |
| `secondary` | Gray filled, dark text, full width, rounded |
| `text` | No background, blue text |
| `destructive` | Red filled, white text |

---

## Mockup Viewer HTML

On first use, create `.flowy/mockup-viewer.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Flowy Mockup Viewer</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, 'SF Pro', sans-serif; background: #f1f5f9; min-height: 100vh; }
  .toolbar { background: #fff; border-bottom: 1px solid #e2e8f0; padding: 12px 20px; display: flex; align-items: center; gap: 12px; position: sticky; top: 0; z-index: 10; }
  .toolbar h1 { font-size: 18px; color: #1e293b; }
  .toolbar .title { font-size: 14px; color: #64748b; }
  .toolbar input[type="file"] { margin-left: auto; }
  .screens { display: flex; gap: 32px; padding: 40px; overflow-x: auto; align-items: flex-start; }
  .screen-wrapper { display: flex; flex-direction: column; align-items: center; gap: 12px; }
  .screen-label { font-size: 13px; color: #64748b; font-weight: 500; }
  .device { width: 280px; height: 608px; background: #000; border-radius: 40px; padding: 12px; position: relative; overflow: hidden; }
  .device-screen { width: 100%; height: 100%; background: #fff; border-radius: 30px; overflow-y: auto; display: flex; flex-direction: column; }
  .notch { width: 120px; height: 34px; background: #000; border-radius: 0 0 20px 20px; position: absolute; top: 12px; left: 50%; transform: translateX(-50%); z-index: 5; }
  .status-bar { height: 54px; padding: 14px 24px 0; display: flex; justify-content: space-between; align-items: flex-start; font-size: 14px; font-weight: 600; flex-shrink: 0; }
  .home-bar { height: 34px; display: flex; align-items: flex-end; justify-content: center; padding-bottom: 8px; flex-shrink: 0; }
  .home-indicator { width: 134px; height: 5px; background: #000; border-radius: 3px; }
  .screen-content { flex: 1; padding: 0 20px; display: flex; flex-direction: column; overflow-y: auto; }
  /* Components */
  .c-text-title { font-size: 22px; font-weight: 700; color: #000; text-align: center; padding: 4px 0; }
  .c-text-subtitle { font-size: 15px; color: #8e8e93; text-align: center; padding: 2px 0; }
  .c-text-body { font-size: 15px; color: #000; padding: 2px 0; }
  .c-text-caption { font-size: 12px; color: #8e8e93; padding: 2px 0; }
  .c-button-primary { background: #007aff; color: #fff; border: none; border-radius: 12px; padding: 14px; font-size: 17px; font-weight: 600; width: 100%; margin: 4px 0; cursor: pointer; }
  .c-button-secondary { background: #e5e5ea; color: #000; border: none; border-radius: 12px; padding: 14px; font-size: 17px; font-weight: 600; width: 100%; margin: 4px 0; }
  .c-button-text { background: none; border: none; color: #007aff; font-size: 15px; padding: 8px; width: 100%; cursor: pointer; }
  .c-button-destructive { background: #ff3b30; color: #fff; border: none; border-radius: 12px; padding: 14px; font-size: 17px; font-weight: 600; width: 100%; margin: 4px 0; }
  .c-input { border: 1px solid #e5e5ea; border-radius: 10px; padding: 12px 14px; font-size: 17px; width: 100%; margin: 4px 0; outline: none; color: #8e8e93; }
  .c-input-label { font-size: 13px; font-weight: 500; color: #8e8e93; padding: 4px 0 0; text-transform: uppercase; }
  .c-card { background: #f2f2f7; border-radius: 12px; padding: 16px; margin: 4px 0; }
  .c-list-item { display: flex; align-items: center; padding: 12px 0; border-bottom: 1px solid #f2f2f7; }
  .c-list-item .li-content { flex: 1; }
  .c-list-item .li-title { font-size: 17px; color: #000; }
  .c-list-item .li-subtitle { font-size: 13px; color: #8e8e93; }
  .c-list-item .li-accessory { color: #c7c7cc; font-size: 20px; }
  .c-nav-bar { display: flex; align-items: center; justify-content: space-between; padding: 8px 0 12px; }
  .c-nav-bar .nav-title { font-size: 17px; font-weight: 600; }
  .c-nav-bar .nav-action { font-size: 17px; color: #007aff; }
  .c-tab-bar { display: flex; justify-content: space-around; padding: 8px 0 0; border-top: 1px solid #e5e5ea; margin-top: auto; }
  .c-tab-bar .tab { text-align: center; font-size: 10px; color: #8e8e93; padding: 4px; }
  .c-tab-bar .tab.active { color: #007aff; }
  .c-progress { width: 100%; height: 6px; background: #e5e5ea; border-radius: 3px; margin: 8px 0; overflow: hidden; }
  .c-progress-fill { height: 100%; background: #007aff; border-radius: 3px; }
  .c-divider { height: 1px; background: #e5e5ea; margin: 8px 0; }
  .c-segment { display: flex; background: #e5e5ea; border-radius: 8px; padding: 2px; margin: 8px 0; }
  .c-segment-option { flex: 1; text-align: center; padding: 6px; font-size: 13px; border-radius: 6px; }
  .c-segment-option.active { background: #fff; font-weight: 600; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
  .c-image { display: flex; justify-content: center; margin: 4px 0; }
  .c-image-placeholder { background: #e5e5ea; display: flex; align-items: center; justify-content: center; color: #8e8e93; font-size: 12px; }
</style>
</head>
<body>
<div class="toolbar">
  <h1>Flowy Mockup</h1>
  <span class="title" id="diagram-title"></span>
  <input type="file" id="file-input" accept=".json">
</div>
<div class="screens" id="screens"></div>
<script>
const screensEl = document.getElementById('screens');
const titleEl = document.getElementById('diagram-title');
const fileInput = document.getElementById('file-input');

fileInput.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  if (!file) return;
  render(JSON.parse(await file.text()));
});

if (location.hash) {
  fetch(location.hash.slice(1)).then(r => r.json()).then(render).catch(() => {});
}

function render(data) {
  titleEl.textContent = data.title || '';
  screensEl.innerHTML = '';
  (data.screens || []).forEach(screen => {
    const wrapper = document.createElement('div');
    wrapper.className = 'screen-wrapper';
    wrapper.innerHTML = `
      <div class="screen-label">${screen.label || screen.id}</div>
      <div class="device">
        <div class="notch"></div>
        <div class="device-screen">
          <div class="status-bar">
            <span>${screen.statusBar?.time || '9:41'}</span>
            <span>&#9679;&#9679;&#9679;</span>
          </div>
          <div class="screen-content" id="content-${screen.id}"></div>
          <div class="home-bar"><div class="home-indicator"></div></div>
        </div>
      </div>`;
    screensEl.appendChild(wrapper);
    const content = wrapper.querySelector(`#content-${screen.id}`);
    (screen.components || []).forEach(c => content.appendChild(renderComponent(c)));
  });
}

function renderComponent(c) {
  const el = document.createElement('div');
  switch (c.type) {
    case 'text':
      el.className = `c-text-${c.style || 'body'}`;
      if (c.align) el.style.textAlign = c.align;
      if (c.color) el.style.color = c.color;
      el.textContent = c.content || '';
      break;
    case 'button':
      const btn = document.createElement('button');
      btn.className = `c-button-${c.style || 'primary'}`;
      btn.textContent = c.label || 'Button';
      return btn;
    case 'input':
      if (c.label) {
        const lbl = document.createElement('div');
        lbl.className = 'c-input-label';
        lbl.textContent = c.label;
        el.appendChild(lbl);
      }
      const inp = document.createElement('div');
      inp.className = 'c-input';
      inp.textContent = c.placeholder || '';
      el.appendChild(inp);
      break;
    case 'image':
      el.className = 'c-image';
      const img = document.createElement('div');
      img.className = 'c-image-placeholder';
      img.style.width = (c.width || 60) + 'px';
      img.style.height = (c.height || 60) + 'px';
      img.style.borderRadius = (c.cornerRadius || 8) + 'px';
      img.textContent = c.src || 'img';
      el.appendChild(img);
      break;
    case 'card':
      el.className = 'c-card';
      (c.children || []).forEach(child => el.appendChild(renderComponent(child)));
      break;
    case 'list-item':
      el.className = 'c-list-item';
      el.innerHTML = `<div class="li-content"><div class="li-title">${c.title || ''}</div>${c.subtitle ? `<div class="li-subtitle">${c.subtitle}</div>` : ''}</div>${c.accessory === 'arrow' ? '<div class="li-accessory">›</div>' : ''}`;
      break;
    case 'nav-bar':
      el.className = 'c-nav-bar';
      el.innerHTML = `<span class="nav-action">${c.leftAction || ''}</span><span class="nav-title">${c.title || ''}</span><span class="nav-action">${c.rightAction || ''}</span>`;
      break;
    case 'tab-bar':
      el.className = 'c-tab-bar';
      (c.tabs || []).forEach(t => { el.innerHTML += `<div class="tab ${t.active ? 'active' : ''}">${t.label}</div>`; });
      break;
    case 'progress-bar':
      el.className = 'c-progress';
      el.innerHTML = `<div class="c-progress-fill" style="width:${(c.value || 0) * 100}%;${c.color ? 'background:' + c.color : ''}"></div>`;
      break;
    case 'toggle':
      el.innerHTML = `<div style="display:flex;justify-content:space-between;align-items:center;padding:8px 0"><span>${c.label || ''}</span><span style="color:${c.value ? '#34c759' : '#e5e5ea'}">●</span></div>`;
      break;
    case 'divider':
      el.className = 'c-divider';
      if (c.inset) el.style.marginLeft = '16px';
      break;
    case 'spacer':
      el.style.height = (c.height || 20) + 'px';
      break;
    case 'segment-control':
      el.className = 'c-segment';
      (c.options || []).forEach((opt, i) => { el.innerHTML += `<div class="c-segment-option ${i === (c.selected || 0) ? 'active' : ''}">${opt}</div>`; });
      break;
    default:
      el.textContent = `[${c.type}]`;
  }
  return el;
}
</script>
</body>
</html>
```

---

## Example: Settings Screen

```json
{
  "title": "Settings",
  "device": "iphone-15",
  "screens": [
    {
      "id": "settings",
      "label": "Settings",
      "statusBar": { "time": "9:41", "style": "dark" },
      "components": [
        { "type": "nav-bar", "title": "Settings", "leftAction": "‹ Back" },
        { "type": "list-item", "title": "Account", "subtitle": "john@example.com", "accessory": "arrow" },
        { "type": "list-item", "title": "Notifications", "accessory": "arrow" },
        { "type": "divider" },
        { "type": "toggle", "label": "Dark Mode", "value": false },
        { "type": "toggle", "label": "Haptic Feedback", "value": true },
        { "type": "divider" },
        { "type": "list-item", "title": "Privacy Policy", "accessory": "arrow" },
        { "type": "list-item", "title": "Terms of Service", "accessory": "arrow" },
        { "type": "spacer", "height": 20 },
        { "type": "button", "label": "Sign Out", "style": "destructive" },
        { "type": "spacer", "height": 8 },
        { "type": "text", "content": "Version 1.0.0", "style": "caption", "align": "center" }
      ]
    }
  ]
}
```

---

## Output Checklist

- [ ] `.flowy/` directory exists
- [ ] JSON file follows schema (screens array with components)
- [ ] All screen IDs are unique
- [ ] Components use valid types from the table above
- [ ] `mockup-viewer.html` exists in `.flowy/`
- [ ] Screens render in device frames when opened in browser
