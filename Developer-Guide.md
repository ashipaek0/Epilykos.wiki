# 🛠️ Developer Guide – Energy Dashboard

Welcome! This guide explains how to extend the Energy Dashboard with new visual blocks, data sources, and metrics. It's intended for developers comfortable with **JavaScript**, **Node.js**, **SQLite**, and basic **CSS/HTML**.

> **Note:** The project is fully modularised. Backend code in `modules/`, frontend in `public/js/` (ES modules). Monolithic `script.js` and `server.js` are history.

---

## 📋 Quick Navigation

- [Prerequisites](#prerequisites)
- [Architecture Overview](#architecture-overview)
- [Adding a New Block Type](#adding-a-new-block-type)
- [Adding a New Metric / Data Source](#adding-a-new-metric--data-source)
- [Aggregated Endpoint](#understanding-the-aggregated-endpoint)
- [WebSocket Real-Time Updates](#working-with-websocket-real‑time-updates)
- [Coding Conventions](#coding-conventions)
- [Testing](#testing-your-changes)
- [Complete Example](#complete-example-adding-a-frequency-card-block)
- [FAQ](#faq--troubleshooting)

---

## Prerequisites

✅ Node.js 18+  
✅ Energy Dashboard installation (Docker or local)  
✅ JavaScript ES6+ (including ES modules)  
✅ Async/await patterns  
✅ Basic SQL (optional)  
✅ Familiar with HTML/CSS  

---

## 🏗️ Architecture Overview

### Backend Organization (`modules/`)

| Module | Responsibility |
|--------|-----------------|
| `database.js` | SQLite connection, `getConfig()`, `setConfig()`, lazy DB access |
| `auth.js` | Basic auth, rate limiting, CSRF protection |
| `ha.js` | Home Assistant polling and entity fetching |
| `mqtt.js` | MQTT broker connections and subscriptions |
| `modbus.js` | Modbus TCP and serial device polling |
| `external.js` | External REST API polling |
| `history.js` | Populate legacy `history` table from `latest_metrics` |
| `grid.js` | Grid status polling, timeline, uptime hours |
| `solar.js` | Solar forecast, power integration calculations |
| `savings.js` | Compute PV savings (today/week/month/all-time) |
| `metrics.js` | Get current metrics and historical data |
| `dashboard-config.js` | Manage dashboard layout (JSON storage) |
| `backup.js` | Database backup/restore functionality |

### Frontend Organization (`public/js/`)

All frontend code is **ES modules** loaded via `<script type="module">` in `index.html`.

| Module | Purpose |
|--------|---------|
| `main.js` | Entry point – theme init, config load, WebSocket, polling fallback |
| `dashboard.js` | Load and render dashboard, handle tab switching |
| `updater.js` | `updateAllComponents()` (REST), `updateWithState(state)` (WebSocket) |
| `components/index.js` | Export all `componentBuilders` object |
| `components/*.js` | Individual block types (builder + update functions) |
| `api.js` | Centralised fetch calls |
| `charts.js` | Chart.js lifecycle, range selectors, filtering |
| `theme.js` | Light/dark mode toggle |
| `forecast.js` | Solar forecast rendering |
| `tables.js` | Lazy-load data tables |
| `grid.js` | Grid card helpers |
| `utils.js` | Shared utilities |

### Data Flow Architecture

```
Backend Polling (30s)
    ↓
Build dashboard state
    ↓
Broadcast via WebSocket to connected clients
    ↓
Frontend calls updateWithState(state)
    ↓
Blocks update instantly
    ↓
Fallback: If WebSocket fails
    ↓
setInterval calls updateAllComponents() every 60s
```

---

## ✨ Adding a New Block Type

A **block** is a reusable dashboard widget. Adding one involves frontend changes only (no database modifications).

### Step 1: Create the Builder Function

Create `public/js/components/myBlock.js`:

```javascript
export function buildMyBlock(block = {}) {
  const config = block.config || {};
  
  const container = document.createElement('div');
  container.className = 'my-block';
  container.id = 'my-block-container';
  
  container.innerHTML = `
    <div class="my-block-title">${escapeHtml(config.title || 'My Block')}</div>
    <div class="my-block-value" id="my-block-value">--</div>
  `;
  
  return container;
}

function escapeHtml(str) {
  const div = document.createElement('div');
  div.textContent = str;
  return div.innerHTML;
}
```

**Best Practices:**
- Use semantic class names
- Escape all user-provided text via `escapeHtml()`
- Store config in `block.config` object
- Return a single container element

### Step 2: Register the Builder

Edit `public/js/components/index.js`:

```javascript
import { buildMyBlock } from './myBlock.js';

export const componentBuilders = {
  // ... existing builders ...
  'my-block': buildMyBlock
};
```

The key (e.g., `'my-block'`) must be unique and match what you'll reference in the settings UI.

### Step 3: Create the Update Function

Add to `public/js/components/myBlock.js`:

```javascript
export function updateMyBlock(state) {
  const el = document.getElementById('my-block-value');
  if (!el) return; // Block not in DOM
  
  const value = state.metrics?.some_metric?.value;
  if (value !== undefined) {
    el.textContent = value.toFixed(2);
  }
}
```

The `state` object contains:
- `state.current` – current power (kW)
- `state.metrics` – all latest metrics
- `state.savings` – savings values
- `state.gridStatus` – grid state
- `state.gridHours` – uptime hours
- `state.powerHistory` – 24h power data
- `state.dailyEnergyBar` – 7d energy data

### Step 4: Register the Update Function

Edit `public/js/updater.js`:

```javascript
import { updateMyBlock } from './components/myBlock.js';

export function updateWithState(state) {
  const activeLayout = dashboardConfig.dashboards.find(
    db => db.id === dashboardConfig.activeDashboard
  )?.layout || [];

  // ... existing updates ...

  if (activeLayout.some(b => b.type === 'my-block')) {
    updateMyBlock(state);
  }
}
```

This ensures your update function only runs if the block is in the current dashboard.

### Step 5: Register in Settings UI

Edit `public/settings.js`. Find `renderDashboardBlockEditor()` and add your block to the dropdown:

```html
<option value="my-block">My Block</option>
```

Now users can select "My Block" when editing their dashboard layout.

### Step 6: (Optional) Add Per-Block Configuration

If your block has options (title, visibility toggle, etc.), extend the config panel in `settings.js`:

```javascript
// Inside the block editor button click handler
else if (block.type === 'my-block') {
  configPanel.innerHTML = `
    <label>Title</label>
    <input type="text" class="config-title" 
      value="${escapeHtml(block.config?.title || '')}">
    <label>Show gauge?</label>
    <input type="checkbox" class="config-show-gauge" 
      ${block.config?.showGauge ? 'checked' : ''}>
    <button class="fetch-btn save-config">Save</button>
  `;
  
  // Save handler
  configPanel.querySelector('.save-config').addEventListener('click', () => {
    block.config = {
      title: configPanel.querySelector('.config-title').value,
      showGauge: configPanel.querySelector('.config-show-gauge').checked
    };
    saveConfig(); // trigger save
  });
}
```

Then in your builder and updater, read `block.config.title` and `block.config.showGauge`.

### Step 7: (Optional) Add CSS

Add styling to `public/style.css`:

```css
.my-block {
  padding: 1rem;
  background: var(--bg-secondary);
  border-radius: 8px;
  border: 1px solid var(--border-color);
}

.my-block-title {
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--text-secondary);
  font-size: 0.875rem;
}

.my-block-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--text);
}
```

---

## 🔌 Adding a New Metric / Data Source

### Option A: Use an Existing Data Source

If your data comes from **Home Assistant**, **MQTT**, **Modbus**, or an **external REST API**:

1. Go to **Settings** → appropriate device section
2. Click **+ Add Metric Mapping**
3. Enter metric name (e.g., `grid_frequency`)
4. Map to entity ID, MQTT topic, Modbus register, or JSON path
5. Click **Save**

The backend immediately starts collecting the metric. It appears in `latest_metrics` and is available to all blocks.

### Option B: Add a Completely New Data Source Type

Create `modules/mySource.js`:

```javascript
const { getConfig, getDb } = require('./database');

async function pollMySource() {
  const sources = JSON.parse(getConfig('my_sources') || '[]');
  if (!sources.length) return;
  
  const db = getDb();
  const metricInsert = db.prepare(
    'INSERT OR IGNORE INTO metrics (timestamp, metric, value) VALUES (?, ?, ?)'
  );
  const latestUpsert = db.prepare(
    'INSERT OR REPLACE INTO latest_metrics (metric, value, timestamp) VALUES (?, ?, ?)'
  );

  for (const src of sources) {
    if (!src.enabled) continue;
    try {
      // Your custom polling logic
      const data = await fetchFromMySource(src);
      const now = Math.floor(Date.now() / 1000);
      
      for (const [metric, value] of Object.entries(data)) {
        if (value !== undefined && !isNaN(value)) {
          metricInsert.run(now, metric, value);
          latestUpsert.run(metric, value, now);
        }
      }
    } catch (err) {
      console.error(`MySource ${src.name} error:`, err.message);
    }
  }
}

function startMySourcePolling() {
  const interval = setInterval(pollMySource, 60000);
  pollMySource();
  return interval;
}

async function fetchFromMySource(src) {
  // Your implementation
  return { metric1: value1, metric2: value2 };
}

module.exports = { startMySourcePolling };
```

Then in `server.js`:

```javascript
const { startMySourcePolling } = require('./modules/mySource');

// After setupMqtt()
const mySourceInterval = startMySourcePolling();
```

Add settings UI in `public/settings.html` and `public/settings.js` to manage your source (similar to external sources).

---

## 📊 Understanding the Aggregated Endpoint

The `/api/dashboard-state` endpoint returns **all data** needed by the dashboard in a single request. Built by `buildDashboardState()` in `server.js`.

If your block needs custom data not currently included, extend `buildDashboardState()`:

```javascript
async function buildDashboardState() {
  // ... existing queries ...
  
  const myExtraData = db.prepare('SELECT ...').all();
  
  return {
    // ... existing fields ...
    myExtraData
  };
}
```

Then access it in your update function:

```javascript
export function updateMyBlock(state) {
  const data = state.myExtraData;
  // render with data
}
```

**Best Practice:** Always prefer extending the aggregated endpoint over creating new API calls.

---

## ⚡ Working with WebSocket Real‑Time Updates

The backend broadcasts new state to all connected clients after every successful polling cycle (every 30s). The frontend receives it and calls `updateWithState(state)`.

### Server-Side Broadcasting

Handled automatically in `server.js` after `pollAllSources()`:

```javascript
const state = await buildDashboardState();
broadcastDashboardState(state);
```

### Client-Side WebSocket Handling

Managed in `main.js`:

```javascript
let ws;

function connectWebSocket() {
  const protocol = window.location.protocol === 'https:' ? 'wss' : 'ws';
  ws = new WebSocket(`${protocol}://${window.location.host}`);

  ws.onmessage = (event) => {
    try {
      const state = JSON.parse(event.data);
      updateWithState(state);
    } catch (err) {
      console.error('WebSocket parse error:', err);
    }
  };

  ws.onclose = () => {
    console.log('WebSocket closed, falling back to polling');
    // Polling fallback activated
  };
}

connectWebSocket();
```

### Custom Broadcast Triggers

If your custom data source updates asynchronously (e.g., MQTT message), trigger a broadcast:

```javascript
// Inside MQTT message handler
const state = await buildDashboardState();
broadcastDashboardState(state);
```

**No additional client-side work required** – new blocks automatically benefit from real-time updates.

---

## 🔐 Coding Conventions

### Security

```javascript
// ❌ NEVER use eval() or dynamic code execution
// ❌ NEVER use innerHTML with user input
element.innerHTML = userInput; // DANGEROUS

// ✅ Use textContent for user data
element.textContent = userInput;

// ✅ Use parameterised queries
db.prepare('SELECT * FROM metrics WHERE metric = ?').all(metricName);

// ✅ Use escapeHtml() for HTML attributes
element.setAttribute('data-value', escapeHtml(userInput));
```

### Frontend Modules

```javascript
// ✅ Use named exports
export function buildMyBlock() { ... }
export function updateMyBlock(state) { ... }

// ✅ Import as needed
import { buildMyBlock, updateMyBlock } from './myBlock.js';

// ✅ Use dynamic imports for lazy loading
const module = await import('./charts.js');
```

### Backend Modules

```javascript
// ✅ Use lazy database access
const { getDb } = require('./database');
const db = getDb();

// ✅ Cache prepared statements
let cachedStmt = null;
function getMyStmt() {
  if (!cachedStmt) {
    cachedStmt = getDb().prepare('SELECT ...');
  }
  return cachedStmt;
}

// ✅ Handle errors in polling without crashing
async function pollMySource() {
  try {
    // ...
  } catch (err) {
    console.error('Poll error:', err.message);
    // Silent fail – loop continues
  }
}
```

### Error Handling

```javascript
// ✅ Polling functions never throw – they log and continue
async function pollMySource() {
  try {
    // ...
  } catch (err) {
    console.error('MySource error:', err.message);
  }
}

// ✅ Frontend update functions check for null/undefined
export function updateMyBlock(state) {
  const el = document.getElementById('my-block-value');
  if (!el) return; // Block not in DOM
  
  const value = state.metrics?.my_metric?.value;
  if (value === undefined) return; // No data yet
  
  el.textContent = value;
}
```

---

## 🧪 Testing Your Changes

### Backend Testing

```bash
# Start server
npm start

# Watch console for polling logs
# Test API endpoint
curl http://localhost:3000/api/dashboard-state | jq '.'

# Check database
sqlite3 ./data/energy.db "SELECT * FROM latest_metrics LIMIT 10;"
```

### Frontend Testing

1. **Hard refresh** browser (Ctrl+Shift+R)
2. **Open console** (F12) – watch for errors
3. **Go to Settings** → add your block → Save
4. **Return to main** view and observe
5. **Network tab** – filter for WebSocket frames (type "ws")
6. **Monitor live updates** every 30s via WebSocket

### Debugging WebSocket

Add logging to `main.js`:

```javascript
ws.onmessage = (event) => {
  console.log('🔄 WebSocket update received');
  const state = JSON.parse(event.data);
  console.log('State:', state);
  updateWithState(state);
};

ws.onerror = (err) => {
  console.error('❌ WebSocket error:', err);
};
```

---

## 💡 Complete Example: Adding a Frequency Card Block

We'll add a block displaying grid frequency with colour coding.

### 1. Create the Block

Create `public/js/components/frequencyCard.js`:

```javascript
export function buildFrequencyCard(block = {}) {
  const config = block.config || {};
  
  const container = document.createElement('div');
  container.className = 'stat-card';
  container.id = 'frequency-card';
  
  container.innerHTML = `
    <div class="stat-label">${escapeHtml(config.title || 'Grid Frequency')}</div>
    <div class="stat-value" id="frequency-value">-- Hz</div>
  `;
  
  return container;
}

export function updateFrequencyCard(state) {
  const el = document.getElementById('frequency-value');
  if (!el) return;
  
  const freq = state.metrics?.grid_frequency?.value;
  if (freq !== undefined) {
    el.textContent = `${freq.toFixed(2)} Hz`;
    
    // Colour coding: green if normal (47.5–52.5), red if out of range
    if (freq < 47.5 || freq > 52.5) {
      el.style.color = '#ff6b6b'; // Red
    } else {
      el.style.color = '#51cf66'; // Green
    }
  }
}

function escapeHtml(str) {
  const div = document.createElement('div');
  div.textContent = str;
  return div.innerHTML;
}
```

### 2. Register the Builder

Edit `public/js/components/index.js`:

```javascript
import { buildFrequencyCard } from './frequencyCard.js';

export const componentBuilders = {
  // ... existing ...
  'frequency-card': buildFrequencyCard
};
```

### 3. Register the Update

Edit `public/js/updater.js`:

```javascript
import { updateFrequencyCard } from './components/frequencyCard.js';

export function updateWithState(state) {
  const activeLayout = dashboardConfig.dashboards.find(
    db => db.id === dashboardConfig.activeDashboard
  )?.layout || [];

  // ... existing updates ...

  if (activeLayout.some(b => b.type === 'frequency-card')) {
    updateFrequencyCard(state);
  }
}
```

### 4. Register in Settings

Edit `public/settings.js`:

```html
<option value="frequency-card">Frequency Card</option>
```

### 5. (Optional) Add Configuration

In `settings.js`, extend the config panel logic:

```javascript
else if (block.type === 'frequency-card') {
  configPanel.innerHTML = `
    <label>Title</label>
    <input type="text" class="config-title" 
      value="${escapeHtml(block.config?.title || '')}">
    <button class="fetch-btn save-config">Save</button>
  `;
  configPanel.querySelector('.save-config').addEventListener('click', () => {
    block.config = {
      title: configPanel.querySelector('.config-title').value
    };
    saveConfig();
  });
}
```

### 6. Map the Metric

1. Go to **Settings** → **Home Assistant**
2. Click **+ Add Metric Mapping**
3. Metric name: `grid_frequency`
4. Entity: `sensor.grid_frequency` (or your HA entity)
5. Click **Save**

### 7. Test It

1. Go to **Settings** → **Dashboard Layout**
2. Click **+ Add Block**
3. Select **Frequency Card**
4. Click **Save All Settings**
5. Return to main view – card appears and updates in real time ✨

---

## ❓ FAQ & Troubleshooting

### Q: My custom block isn't showing up on the dashboard

**Check these in order:**

1. ✅ Builder function exported from `components/myBlock.js`?
2. ✅ Builder registered in `components/index.js`?
3. ✅ `<option>` added in `settings.js`?
4. ✅ Hard refresh browser (Ctrl+Shift+R)?
5. ✅ No errors in browser console?

Use the browser console to debug:

```javascript
// Check if builder is registered
console.log(componentBuilders['my-block']);

// Check if block is in layout
console.log(dashboardConfig.dashboards);
```

### Q: WebSocket not connecting

**Likely causes:**

- Reverse proxy not supporting WebSocket upgrade
- Browser security policy blocking WebSocket

**Check:**

1. Browser console for connection errors
2. Network tab for failed WebSocket handshake
3. Reverse proxy logs for `Upgrade` header handling
4. Dashboard **still works** – falls back to polling every 60s

### Q: Metric appears in `latest_metrics` but not in my block

**Check:**

1. Metric name is **case-sensitive** and matches exactly
2. Block is in the active dashboard
3. `state.metrics.your_metric` exists:

```javascript
export function updateMyBlock(state) {
  console.log('Metrics:', state.metrics); // Log all metrics
  const val = state.metrics?.your_metric?.value;
  console.log('Your metric:', val);
}
```

### Q: How do I add a new chart range (e.g., 1 year)?

1. Edit `public/js/charts.js`
2. Find `buildChartPower()` – extend the range selector buttons
3. Add corresponding API query in `refreshPowerChart()`

### Q: How do I update the aggregated state for my custom block without waiting 30s?

Trigger a manual broadcast from the backend:

```javascript
// In your polling function
const state = await buildDashboardState();
broadcastDashboardState(state);
```

Or in the frontend:

```javascript
// Call the REST endpoint immediately
const state = await fetch('/api/dashboard-state').then(r => r.json());
updateWithState(state);
```

### Q: Can I have a block without state (static)?

Yes! Your update function can be empty:

```javascript
export function updateMyBlock(state) {
  // Intentionally empty – block is static
}
```

The block still appears and updates every 30s (it just displays the same thing).

---

## 📚 Related Documentation

- **[Main README](../README.md)** – Setup, features, usage
- **[Knowledge Base](./KNOWLEDGE_BASE.md)** – Complete architecture, API reference, database schema
- **[GitHub Issues](https://github.com/yourusername/energy-dashboard)** – Bug reports, feature requests

---

**Happy coding!** 🚀

If you have questions or run into issues, please open an issue on [GitHub](https://github.com/yourusername/energy-dashboard).