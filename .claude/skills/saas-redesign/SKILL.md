---
name: saas-redesign
description: Redesigns a Vue 3 application's UI into a modern SaaS-style interface with a vertical navigation sidebar, consistent spacing, and a polished professional look.
---

# SaaS UI Redesign Skill

Redesign this Vue 3 application's UI into a modern SaaS-style interface. Replace the top navigation bar with a vertical sidebar on the left, apply consistent spacing, and give the app a polished, professional look.

## Step 1 — Explore the current layout

Use the Explore agent to read and understand:
- `client/src/App.vue` — current top nav structure, layout, global styles
- `client/src/components/FilterBar.vue` — filter bar that sits below the nav
- All files in `client/src/views/` — page-level components that will become the main content area
- `client/src/components/ProfileMenu.vue` and `client/src/components/LanguageSwitcher.vue` — user controls currently in the top nav

## Step 2 — Plan the new layout

The target layout is a standard two-column SaaS shell:

```
┌──────────────────────────────────────────────┐
│  SIDEBAR (fixed, left)  │  MAIN CONTENT AREA │
│  240px wide             │  flex: 1           │
│                         │                    │
│  [Logo / Brand]         │  [FilterBar]       │
│                         │  [router-view]     │
│  [Nav links]            │                    │
│    - Overview           │                    │
│    - Inventory          │                    │
│    - Orders             │                    │
│    - Finance            │                    │
│    - Demand Forecast    │                    │
│    - Reports            │                    │
│    - Restocking         │                    │
│                         │                    │
│  [bottom section]       │                    │
│    - LanguageSwitcher   │                    │
│    - ProfileMenu        │                    │
└──────────────────────────────────────────────┘
```

## Step 3 — Delegate all .vue file changes to vue-expert

**MANDATORY**: Use the vue-expert agent for ALL modifications to .vue files.

Give the vue-expert agent the following complete task:

---

Redesign the Vue 3 app shell in `client/src/App.vue` to use a vertical sidebar layout instead of the current top navigation bar. Also update `client/src/components/FilterBar.vue` to fit seamlessly inside the main content area.

### App.vue — New template structure

Replace the current `<div class="app">` template with this two-column layout:

```html
<template>
  <div class="app-shell">
    <!-- Vertical sidebar -->
    <aside class="sidebar">
      <div class="sidebar-brand">
        <h1 class="brand-name">{{ t('nav.companyName') }}</h1>
        <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
      </div>

      <nav class="sidebar-nav">
        <router-link to="/" class="nav-item" :class="{ active: $route.path === '/' }">
          <span class="nav-icon">&#9632;</span>
          {{ t('nav.overview') }}
        </router-link>
        <router-link to="/inventory" class="nav-item" :class="{ active: $route.path === '/inventory' }">
          <span class="nav-icon">&#9632;</span>
          {{ t('nav.inventory') }}
        </router-link>
        <router-link to="/orders" class="nav-item" :class="{ active: $route.path === '/orders' }">
          <span class="nav-icon">&#9632;</span>
          {{ t('nav.orders') }}
        </router-link>
        <router-link to="/spending" class="nav-item" :class="{ active: $route.path === '/spending' }">
          <span class="nav-icon">&#9632;</span>
          {{ t('nav.finance') }}
        </router-link>
        <router-link to="/demand" class="nav-item" :class="{ active: $route.path === '/demand' }">
          <span class="nav-icon">&#9632;</span>
          {{ t('nav.demandForecast') }}
        </router-link>
        <router-link to="/reports" class="nav-item" :class="{ active: $route.path === '/reports' }">
          <span class="nav-icon">&#9632;</span>
          Reports
        </router-link>
        <router-link to="/restocking" class="nav-item" :class="{ active: $route.path === '/restocking' }">
          <span class="nav-icon">&#9632;</span>
          Restocking
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <!-- Main content area -->
    <div class="main-area">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <!-- Modals (unchanged) -->
    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />
    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>
```

### App.vue — New styles (replace all existing global/app styles)

Replace the `<style>` block with these SaaS-style global styles:

```css
/* ─── Reset & base ─── */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: 14px;
  line-height: 1.5;
  color: #0f172a;
  background: #f8fafc;
  -webkit-font-smoothing: antialiased;
}

/* ─── App shell ─── */
.app-shell {
  display: flex;
  min-height: 100vh;
}

/* ─── Sidebar ─── */
.sidebar {
  width: 240px;
  min-width: 240px;
  background: #0f172a;
  color: #e2e8f0;
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  overflow-y: auto;
  z-index: 100;
  border-right: 1px solid #1e293b;
}

.sidebar-brand {
  padding: 24px 20px 20px;
  border-bottom: 1px solid #1e293b;
}

.brand-name {
  font-size: 16px;
  font-weight: 700;
  color: #f1f5f9;
  letter-spacing: -0.01em;
  line-height: 1.3;
}

.brand-subtitle {
  display: block;
  font-size: 11px;
  color: #64748b;
  margin-top: 2px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* ─── Nav links ─── */
.sidebar-nav {
  flex: 1;
  padding: 12px 8px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 12px;
  border-radius: 6px;
  color: #94a3b8;
  text-decoration: none;
  font-size: 13.5px;
  font-weight: 500;
  transition: background 0.15s, color 0.15s;
}

.nav-item:hover {
  background: #1e293b;
  color: #e2e8f0;
}

.nav-item.active {
  background: #1e40af;
  color: #fff;
}

.nav-icon {
  font-size: 8px;
  opacity: 0.6;
  flex-shrink: 0;
}

.nav-item.active .nav-icon {
  opacity: 1;
}

/* ─── Sidebar footer ─── */
.sidebar-footer {
  padding: 16px 12px;
  border-top: 1px solid #1e293b;
  display: flex;
  align-items: center;
  gap: 8px;
}

/* ─── Main content area ─── */
.main-area {
  margin-left: 240px;
  flex: 1;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  min-width: 0;
}

.main-content {
  flex: 1;
  padding: 24px 28px;
  max-width: 1400px;
  width: 100%;
}

/* ─── Cards ─── */
.card {
  background: #fff;
  border-radius: 10px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 1px 3px rgba(0,0,0,0.06);
  padding: 20px 24px;
}

/* ─── Tables ─── */
table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

th {
  text-align: left;
  padding: 10px 12px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
  border-bottom: 1px solid #e2e8f0;
  background: #f8fafc;
}

td {
  padding: 11px 12px;
  border-bottom: 1px solid #f1f5f9;
  color: #334155;
}

tr:last-child td {
  border-bottom: none;
}

tr:hover td {
  background: #f8fafc;
}

/* ─── Buttons ─── */
button, .btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 14px;
  border-radius: 6px;
  border: 1px solid transparent;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s, box-shadow 0.15s;
}

.btn-primary {
  background: #1e40af;
  color: #fff;
  border-color: #1e40af;
}

.btn-primary:hover {
  background: #1d4ed8;
}

.btn-secondary {
  background: #fff;
  color: #334155;
  border-color: #e2e8f0;
}

.btn-secondary:hover {
  background: #f8fafc;
  border-color: #cbd5e1;
}

/* ─── Status badges ─── */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 3px 8px;
  border-radius: 99px;
  font-size: 11.5px;
  font-weight: 600;
  letter-spacing: 0.01em;
}

.badge-green  { background: #dcfce7; color: #15803d; }
.badge-blue   { background: #dbeafe; color: #1d4ed8; }
.badge-yellow { background: #fef9c3; color: #a16207; }
.badge-red    { background: #fee2e2; color: #b91c1c; }

/* ─── Section headings ─── */
h2 {
  font-size: 18px;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.01em;
}

h3 {
  font-size: 14px;
  font-weight: 600;
  color: #334155;
}

/* ─── Utility ─── */
.text-muted  { color: #64748b; }
.text-sm     { font-size: 12px; }
.font-mono   { font-family: 'Menlo', 'Monaco', monospace; }
```

### FilterBar.vue adjustments

Update the FilterBar's container styles so it sits as a top bar inside `.main-area` (not full-width across the whole viewport):
- Remove any fixed/sticky positioning
- Use `padding: 14px 28px`
- `background: #fff`
- `border-bottom: 1px solid #e2e8f0`
- Keep filter controls unchanged, just fix spacing/alignment

### Design tokens to follow throughout

| Token | Value |
|---|---|
| Sidebar bg | `#0f172a` |
| Sidebar active | `#1e40af` |
| Page bg | `#f8fafc` |
| Card bg | `#ffffff` |
| Border | `#e2e8f0` |
| Text primary | `#0f172a` |
| Text secondary | `#64748b` |
| Font | Inter / system-ui |
| Border radius (cards) | `10px` |
| Border radius (badges) | `99px` |
| Sidebar width | `240px` |

### Constraints
- Do NOT change any `<script>` logic, composables, or API calls — layout only
- Keep all existing i18n keys (`t('nav.*')`) intact
- Keep all modal components and their props/events intact
- Preserve all existing scoped styles in view components — only change App.vue global styles and FilterBar container
- No emojis in UI (per design system)
- Use the existing nav icon placeholder (a small square `&#9632;`) — a future iteration will swap in real SVG icons

---

After the vue-expert finishes, run the dev server with `npm run dev` from the `client/` directory and verify there are no console errors and the sidebar renders correctly.

## Step 4 — Review

Use the code-reviewer agent to review the changes to `App.vue` and `FilterBar.vue` for quality, responsiveness, and adherence to the design system.

## Step 5 — Report

Summarize what was changed:
- Which files were modified
- Before/after layout description
- Any follow-up recommendations (e.g., collapsible sidebar, mobile breakpoints, icon library)
