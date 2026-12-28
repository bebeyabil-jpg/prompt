Build a single-file, dark-mode interactive **Architecture Map & Call Graph Explorer** (inspired by Kernel-Map) for this project. The app visualizes the codebase as a left-to-right layered node graph powered by a single normalized JSON manifest.

### 1. Project Scan & Manifest Generation (Do This First)
Before building the UI, analyze this repository to populate a normalized JSON manifest with the structure `{ layers, domains, nodes, edges }`:
- **layers:** Order columns left-to-right by architectural flow (e.g., entry points → core logic/orchestration → models/state → persistence/external dependencies). Shape: `{ id, label, subtitle }`.
- **domains:** Group nodes by feature, module, or folder with distinct accent colors. Shape: `{ id, label, color }`.
- **nodes:** Extract core functions, classes, services, routes, or modules (aim for 15–35 meaningful nodes; omit trivial helpers/utils so the graph stays readable). Shape: `{ id, label, type, layerId, domainId, file, line, responsibility, snippet }`.
- **edges:** Trace direct calls, imports, or data-flow references between nodes. Shape: `{ from, to, kind }`.

### 2. Visual Aesthetic & Layout
- **Theme:** Deep dark slate/navy background with a subtle dot/grid canvas, crisp 1px borders, muted gray typography for inactive elements, and high-contrast glowing borders for active trace paths.
- **Top Header Bar:**
  - App title, short subtitle, and live summary metrics (`X nodes • Y edges`).
  - Global search input (`Filter by name, file, path...`).
  - View mode switcher tabs: **Layer × Domain Matrix** and **Call Graph Explorer**.
- **Trace Legend Bar (under header):**
  - Color-coded legend pills: **Upstream Callers** (blue), **Selected Node** (white/cyan glow), **Downstream Callees** (orange/amber).
  - Right-side controls: `Clear Trace (Esc)` button and helper hint (`Hover to preview flow • Click to inspect node`).
- **Main Split Workspace:**
  - **Left/Center Canvas:** Scrollable left-to-right layered call graph with curved Bezier SVG edges connecting nodes, plus a `Show unrelated edges` toggle checkbox.
  - **Right Inspector Drawer:** Collapsible detail panel for the selected node.

### 3. Node Cards
Each node card displays:
- Color-coded domain dot indicator
- Node name / symbol
- Monospace source file path + line number (e.g., `path/to/file.ext:42`)

### 4. Interactions & Tracing
- **Hover to preview:** Hovering a node highlights its immediate upstream callers (blue) and downstream callees (orange) while dimming unrelated nodes and edges.
- **Click to inspect & lock trace:** Clicking a node locks the trace path and populates the Right Inspector Drawer.
- **Reset:** Pressing `Esc` or clicking `Clear Trace (Esc)` resets the selection.
- **Graph jumping:** Clicking any upstream or downstream item inside the inspector jumps directly to that node and re-centers the trace.
- **Live filtering:** Typing in the search bar filters and highlights matching nodes by name, file path, or route/symbol.

### 5. Right Inspector Drawer Content
When a node is selected, display:
- Domain badge + node type badge
- Node title and internal ID
- **Responsibility** summary (1–2 sentences explaining what it does)
- **Architectural Layer** & **Source Location** (with a working `Copy` button)
- Optional external source link button (e.g., GitHub / local editor link)
- **Called By (Upstream)** count + clickable list with `↑ jump` indicators
- **Calls (Downstream)** count + clickable list with `↓ jump` indicators
- Collapsible **Sample Code Snippet** block with monospace syntax styling

### 6. Footer & Live Manifest Editor
- Drive the entire UI from the single embedded JSON manifest (`{ layers, domains, nodes, edges }`).
- Include an **Edit / Inspect JSON Manifest** button/modal in the footer so I can inspect, edit, or paste an updated manifest and re-render the graph live.
- Deliver everything as a single standalone HTML file (no build step required).
