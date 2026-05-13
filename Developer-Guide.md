# 🛠️ Developer Guide – Energy Dashboard

Welcome! This guide explains how to extend the Energy Dashboard with new visual blocks, data sources, and metrics. It's intended for developers comfortable with **JavaScript**, **Node.js**, **SQLite**, and basic **CSS/HTML**.

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Architecture Overview](#architecture-overview)
3. [Adding a New Block Type](#adding-a-new-block-type)
4. [Adding a New Metric / Data Source](#adding-a-new-metric--data-source)
5. [Understanding the Aggregated Endpoint](#understanding-the-aggregated-endpoint)
6. [Coding Conventions](#coding-conventions)
7. [Testing Your Changes](#testing-your-changes)
8. [Complete Example: Frequency Card](#complete-example-adding-a-frequency-card-block)
9. [FAQ & Troubleshooting](#faq--troubleshooting)

---

## Prerequisites

Before you begin, ensure you have:

- ✅ Node.js 18+ installed
- ✅ A working Energy Dashboard installation (Docker or local)
- ✅ Familiarity with JavaScript ES6+
- ✅ Understanding of async/await
- ✅ Basic knowledge of SQL (optional, but helpful)
- ✅ A text editor or IDE (VS Code recommended)

---

## 🏗️ Architecture Overview

The Energy Dashboard follows a clean separation of concerns:

### Backend (server.js)

- **Express.js** server with SQLite database (WAL mode for concurrent access)
- **Polling loops** that collect data from Home Assistant, MQTT, and Modbus
- **RESTful API** endpoints for the frontend
- **Credential management** and validation

### Frontend (index.html + script.js)

- **Single-page application** (SPA) that renders dynamically
- **Dashboard configuration** stored as JSON in the database
- **Block-based layout** system (modular and extensible)
- **Real-time updates** every 30 seconds

### Database Schema

| Table | Purpose |
|-------|---------|
| `config` | Key‑value store for all settings (JSON arrays for devices, layout, etc.) |
| `history` | Power readings (legacy) – one row per poll cycle |
| `grid_status` | Timestamps of grid ON/OFF state changes |
| `metrics` | Universal time‑series data (timestamp, metric name, value) |
| `latest_metrics` | Latest value of each metric (fast lookups) |

### Data Flow

```
Polling loops (HA/MQTT/Modbus)
         ↓
  latest_metrics (updated in-place)
         ↓
  metrics (time-series append)
         ↓
  Frontend fetches via /api/dashboard-state
         ↓
  Components render and update
```

---

## ✨ Adding a New Block Type

A **block** is a reusable UI component (flow card, chart, table, metric card, etc.). Adding a new one requires changes to three files, and involves no database modifications.

### Step 1: Create the Builder Function

Open `public/script.js` and locate the `const componentBuilders = {};` object. Add a new entry with a unique block type name as the key. The function receives an optional block configuration object and **must return a DOM element**.

```javascript
componentBuilders['custom-gauge'] = function(block) {
  const container = document.createElement('div');
  container.className = 'custom-gauge stats-grid';
  
  const card = document.createElement('div');
  card.className = 'stat-card';
  card.id = 'custom-gauge-card';
  card.innerHTML = `
    <div class="stat-label">My Gauge</div>
    <div class="stat-value" id="custom-gauge-val">-- °C</div>
  `;
  
  container.appendChild(card);
  return container;
};
```

**Tips:**
- Reuse existing CSS classes (`stat-card`, `stats-grid`, `chart-container`) for visual consistency
- Add new custom CSS to `style.css` only if needed
- Use semantic element names and IDs for easy targeting in update functions

### Step 2: Register the Block in Settings UI

Open `public/settings.js` and find the `renderDashboardBlockEditor()` function. Inside the `<select class="block-type-select">` element, add a new `<option>`:

```html
<option value="custom-gauge">Custom Gauge</option>
```

This allows users to select your block type when editing a dashboard layout.

### Step 3: Write an Update Function

If your block displays live data, write a function that populates its DOM elements. The function receives the aggregated state object from `/api/dashboard-state`:

```javascript
function updateCustomGauge(state) {
  const gaugeData = state.metrics?.inverter_temp;
  const valueElement = document.getElementById('custom-gauge-val');
  
  if (!valueElement || !gaugeData) return;
  
  const temp = gaugeData.value.toFixed(1);
  valueElement.textContent = `${temp} °C`;
}
```

**State Object Structure:**

```json
{
  "current": {
    "solar_kw": 2.5,
    "consumption_kw": 1.2,
    "battery_charge_kw": 0.3,
    "grid_import_kw": 0,
    "battery_soc": 85.5
  },
  "metrics": {
    "inverter_temp": { "value": 42.3, "timestamp": 1715542800 },
    "grid_frequency": { "value": 50.0, "timestamp": 1715542800 }
  },
  "savings": {
    "today": 12.50,
    "week": 87.25,
    "month": 350.00
  },
  "gridStatus": {
    "configured": true,
    "current": true,
    "lastChange": 1715542500
  },
  "gridHours": {
    "day": 8,
    "week": 56,
    "month": 240,
    "year": 2920
  },
  "gridTimeline": {
    "segments": [
      { "startTime": "00:00", "endTime": "06:30", "state": true },
      { "startTime": "06:30", "endTime": "18:45", "state": false }
    ]
  },
  "powerHistory": [
    { "timestamp": 1715542800, "consumption_kw": 1.2, "solar_kw": 2.5 }
  ],
  "dailyEnergyBar": [
    { "day": "2026-05-13", "solar_kwh": 18.5, "grid_import_kwh": 2.3 }
  ]
}
```

### Step 4: Register the Update Function

Inside `public/script.js`, locate the `updateAllComponents()` function. Add a conditional that calls your updater if your block is present in the active dashboard:

```javascript
async function updateAllComponents() {
  try {
    const state = await fetch('/api/dashboard-state').then(r => r.json());
    const activeLayout = dashboardConfig.dashboards.find(
      db => db.id === dashboardConfig.activeDashboard
    )?.layout || [];

    // ... existing update calls ...

    if (activeLayout.some(b => b.type === 'custom-gauge')) {
      updateCustomGauge(state);
    }
  } catch (err) {
    console.error('Error updating components:', err);
  }
}
```

---

## 🔌 Adding a New Metric / Data Source

Metrics are named values that the dashboard displays (e.g., `solar`, `battery_voltage`, `grid_frequency`).

### Option A: Use an Existing Data Source

If your metric comes from **Home Assistant**, **MQTT**, or **Modbus** (and the source is already configured):

1. Open the **Settings** page
2. Navigate to the appropriate device section (Home Assistant or MQTT)
3. Click **+ Add Metric Mapping**
4. Enter the **metric name** (e.g., `grid_frequency`)
5. Select the **entity ID** (HA) or enter the **MQTT topic**
6. Click **Save All Settings**

The backend immediately starts polling/subscribing and storing the value in `latest_metrics` and `metrics` tables. Your metric is now available for use in metric cards.

### Option B: Add a Completely New Data Source Type

To support a new data source (e.g., HTTP REST API, custom hardware):

#### Backend Changes (server.js)

1. **Add a polling function:**

```javascript
async function pollCustomSource() {
  try {
    const response = await fetch('http://your-api.local/data');
    const data = await response.json();
    
    const metricInsert = db.prepare(
      'INSERT OR IGNORE INTO metrics (timestamp, metric, value) VALUES (?, ?, ?)'
    );
    const latestUpsert = db.prepare(
      'INSERT OR REPLACE INTO latest_metrics (metric, value, timestamp) VALUES (?, ?, ?)'
    );
    
    const now = Math.floor(Date.now() / 1000);
    
    // Example: store multiple metrics
    metricInsert.run(now, 'custom_voltage', data.voltage);
    latestUpsert.run('custom_voltage', data.voltage, now);
    
    metricInsert.run(now, 'custom_current', data.current);
    latestUpsert.run('custom_current', data.current, now);
    
    console.log('Custom source polled successfully');
  } catch (err) {
    console.error('Error polling custom source:', err.message);
  }
}
```

2. **Register the polling function** in `pollAllSources()`:

```javascript
async function pollAllSources() {
  await Promise.all([
    pollHomeAssistant(),
    pollMQTT(),
    pollModbus(),
    pollCustomSource()  // ← Add your function here
  ]);
}
```

3. **Add configuration storage** (optional):

If your data source needs credentials or settings, add them to the `config` table:

```javascript
const customSourceConfig = getConfigByKey('custom_source_config') || {
  url: '',
  apiKey: '',
  pollInterval: 30
};
```

#### Frontend Changes (settings.js)

Add a new section in the Settings UI to manage the data source:

```html
<div class="setting-section">
  <h3>Custom Source</h3>
  <label>API URL: <input type="text" id="custom-api-url" /></label>
  <label>API Key: <input type="password" id="custom-api-key" /></label>
  <button onclick="saveCustomSourceSettings()">Save</button>
</div>
```

---

## 📊 Understanding the Aggregated Endpoint

The `/api/dashboard-state` endpoint returns **all data needed by the frontend in a single request**. This dramatically improves performance and reduces network overhead.

### Why Use the Aggregated Endpoint?

✅ **Single fetch** instead of multiple API calls  
✅ **Consistent state** across all components  
✅ **Better performance** for real-time updates  
✅ **Easier debugging** with centralized data

### Extending It

If your block needs additional historical data (e.g., a new chart type), extend the SQL query inside `/api/dashboard-state` rather than creating a new endpoint:

```javascript
app.get('/api/dashboard-state', (req, res) => {
  try {
    // ... existing code ...
    
    // Add your new data source
    const myCustomData = db.prepare(
      'SELECT * FROM metrics WHERE metric = ? ORDER BY timestamp DESC LIMIT 100'
    ).all('my_metric');
    
    const response = {
      // ... existing fields ...
      myCustomData: myCustomData
    };
    
    res.json(response);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});
```

Then access it in your update function:

```javascript
function updateMyBlock(state) {
  const data = state.myCustomData;
  // ... render data ...
}
```

---

## 🔐 Coding Conventions

Follow these patterns to maintain code quality and security:

### Security

```javascript
// ❌ NEVER use eval() or dynamic code execution
// ❌ NEVER use innerHTML with user input
const badHTML = `<div>${userInput}</div>`; // Dangerous!

// ✅ Use textContent for user data
element.textContent = userInput; // Safe!

// ✅ Use parameterised queries for database
const stmt = db.prepare('SELECT * FROM metrics WHERE metric = ?');
stmt.all(metricName); // Safe from injection

// ✅ Use escapeHtml() helper for HTML attributes
const escaped = escapeHtml(userInput);
element.setAttribute('data-value', escaped);
```

### Frontend Code

```javascript
// ✅ Use modern DOM APIs
const element = document.createElement('div');
element.classList.add('my-class');
element.textContent = 'Hello';
parent.appendChild(element);

// ❌ Avoid inline styles (except dynamic values)
// element.style.width = '100px'; // Bad
element.style.width = `${dynamicValue}px`; // OK

// ✅ Use event delegation for many elements
element.addEventListener('click', (e) => {
  if (e.target.matches('.item')) {
    // Handle item click
  }
});
```

### Async/Polling

```javascript
// ✅ All data-gathering functions are async and error-safe
async function pollMySource() {
  try {
    const data = await fetch('/api/data').then(r => r.json());
    updateDatabase(data);
  } catch (err) {
    // Log but don't crash the polling loop
    console.error('Poll error:', err.message);
  }
}

// ✅ Always handle rejections in Promise.all()
await Promise.all([
  pollSourceA().catch(err => console.error('A:', err)),
  pollSourceB().catch(err => console.error('B:', err))
]);
```

---

## 🧪 Testing Your Changes

### Backend Testing

1. **Run the server locally:**
   ```bash
   npm start
   ```

2. **Watch console output** for errors or logs from your polling functions

3. **Test API endpoints** with curl:
   ```bash
   curl http://localhost:3000/api/dashboard-state | jq '.'
   ```

4. **Check database directly:**
   ```bash
   sqlite3 ./data/energy.db "SELECT * FROM latest_metrics WHERE metric = 'my_metric';"
   ```

### Frontend Testing

1. **Open browser console** (F12) and check for JavaScript errors

2. **Use the Network tab** to inspect the `/api/dashboard-state` response

3. **Test block rendering:**
   - Go to Settings
   - Add your block to a dashboard
   - Check that it appears on the main view

4. **Hard refresh** after code changes:
   ```
   Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac)
   ```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Block doesn't appear | Not registered in settings.js | Add `<option>` in the block-type select |
| Block shows no data | Update function not called | Add check in `updateAllComponents()` |
| Old code running | Browser cache | Hard refresh (Ctrl+Shift+R) |
| API returns error | Database locked | Ensure WAL mode is enabled |

---

## 💡 Complete Example: Adding a Frequency Card Block

Let's walk through a **complete, real‑world example** of adding a block that displays grid frequency.

### Prerequisites

- You have a metric named `grid_frequency` mapped in Settings
- The metric is being polled and stored in `latest_metrics`

### Step 1: Builder Function (public/script.js)

```javascript
componentBuilders['frequency-card'] = function(block) {
  const container = document.createElement('div');
  container.className = 'stat-card';
  container.id = 'frequency-card';
  
  const label = document.createElement('div');
  label.className = 'stat-label';
  label.textContent = 'Grid Frequency';
  
  const value = document.createElement('div');
  value.className = 'stat-value';
  value.id = 'frequency-value';
  value.textContent = '-- Hz';
  
  container.appendChild(label);
  container.appendChild(value);
  
  return container;
};
```

### Step 2: Update Function (public/script.js)

```javascript
function updateFrequencyCard(state) {
  const freqData = state.metrics?.grid_frequency;
  const element = document.getElementById('frequency-value');
  
  if (!element || !freqData) return;
  
  const freq = freqData.value.toFixed(1);
  element.textContent = `${freq} Hz`;
  
  // Optional: add colour coding
  if (freq < 47.5 || freq > 52.5) {
    element.style.color = '#ff6b6b'; // Red if out of range
  } else {
    element.style.color = '#51cf66'; // Green if normal
  }
}
```

### Step 3: Register in updateAllComponents() (public/script.js)

```javascript
async function updateAllComponents() {
  try {
    const state = await fetch('/api/dashboard-state').then(r => r.json());
    const activeLayout = dashboardConfig.dashboards.find(
      db => db.id === dashboardConfig.activeDashboard
    )?.layout || [];

    // ... other updates ...

    if (activeLayout.some(b => b.type === 'frequency-card')) {
      updateFrequencyCard(state);
    }
  } catch (err) {
    console.error('Error updating components:', err);
  }
}
```

### Step 4: Register in Settings UI (public/settings.js)

Find the block-type `<select>` and add:

```html
<option value="frequency-card">Frequency Card</option>
```

### Step 5: Add Styling (public/style.css)

```css
#frequency-card {
  padding: 1rem;
  border-radius: 8px;
  background: var(--bg-secondary);
  text-align: center;
}

#frequency-value {
  font-size: 1.5rem;
  font-weight: bold;
  margin-top: 0.5rem;
  transition: color 0.3s ease;
}
```

### Step 6: Map the Metric

1. Go to **Settings**
2. Navigate to your **Home Assistant** device
3. Click **+ Add Metric Mapping**
4. Enter metric name: `grid_frequency`
5. Select entity: `sensor.grid_frequency` (or your HA entity)
6. Click **Save All Settings**

### Testing

1. Refresh the dashboard (Ctrl+Shift+R)
2. Go to Settings → Dashboard Layout
3. Add the **Frequency Card** block to your dashboard
4. Click **Save All Settings**
5. Return to the main view — your frequency card should appear and update every 30 seconds

---

## ❓ FAQ & Troubleshooting

### Q: My custom block isn't showing up. What's wrong?

**A:** Check these in order:

1. ✅ Did you add the `<option>` in `settings.js`?
2. ✅ Did you add the builder function to `componentBuilders`?
3. ✅ Did you hard-refresh the browser (Ctrl+Shift+R)?
4. ✅ Is the block type correctly spelled in the dashboard configuration?
5. ✅ Check the browser console for JavaScript errors

### Q: My block appears but shows no data.

**A:** Debug these steps:

1. Open browser console and check for errors
2. Inspect `/api/dashboard-state` in the Network tab
3. Verify the metric name exists in the response
4. Ensure your update function is being called:
   ```javascript
   console.log('Updating frequency card...');
   updateFrequencyCard(state);
   ```

### Q: How do I add a new data source without modifying the core code?

**A:** Use the existing MQTT broker feature. Instead of adding a new source type, connect your data via MQTT:

1. Have your device publish to an MQTT broker
2. Add the broker URL in Settings
3. Map topics to metric names
4. Use the metrics in your blocks

This approach is simpler and more maintainable.

### Q: Can I modify the database schema?

**A:** ⚠️ **Not recommended for public releases.** Migrations are complex. Instead:

- Use the `metrics` table for any time‑series data
- Use the `config` table (key‑value) for settings
- If you absolutely need schema changes, create a migration function in `server.js` that runs on startup

### Q: How do I debug the polling functions?

**A:** Add console logs and monitor the database:

```bash
# Terminal 1: Watch the database
watch -n 1 'sqlite3 ./data/energy.db "SELECT metric, value, timestamp FROM latest_metrics ORDER BY timestamp DESC LIMIT 5;"'

# Terminal 2: Run the server with debug logs
DEBUG=* npm start
```

---

## 📚 Additional Resources

- **Main README:** See the [project README](../README.md) for setup and usage
- **GitHub Issues:** Check existing issues for common questions
- **Code Comments:** The codebase is thoroughly commented; read `server.js` and `script.js` for insights

---

## 🙌 Contributing

If you've built something great, consider contributing it back:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-awesome-block`)
3. Commit your changes with clear messages
4. Submit a pull request with a description

We welcome bug reports, feature requests, and code contributions!

---

**Happy coding!** 🚀 If you have questions, open an issue on [GitHub](https://github.com/ashipaek0/energy-dashboard).