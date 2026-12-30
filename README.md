# Data Insights Dashboard

An interactive React dashboard that visualizes task/todo completion metrics using dynamic charts, summary cards, and user-level breakdowns.

---

## Project Overview

**Data Insights Dashboard** fetches and organizes todo dataset records (200 total items) into a clean visual interface. Instead of scanning raw JSON data, users can immediately see overall completion rates, identify which users have the highest and lowest task counts, and refresh the data on demand.

---

## Key Features

- **Summary KPI Cards:** Displays total todos (200), completed counts, and incomplete counts at a glance.
- **Interactive Charts:** Visualizes the overall todo completion status using Chart.js pie/doughnut visualizations.
- **User Activity Highlights:** Automatically identifies and displays the **User with Most Todos** and **User with Least Todos** with exact counts.
- **One-Click Data Refresh:** Includes a **Refresh Data** button to reload the dashboard metrics dynamically.
- **Animated Background & UI Icons:** Uses lightweight particle effects (`react-tsparticles`) and clean vector icons (`lucide-react`) for a polished interface.

---

## Technologies Used

- **Frontend Framework:** React (`19.1.0`) with Create React App (`react-scripts 5.0.1`)
- **Data Visualization:** Chart.js & `react-chartjs-2`
- **Icons & Visual Effects:** `lucide-react`, `react-tsparticles` (`2.12.2`), `tsparticles-slim` (v2), `react-confetti`, `react-use`
- **Styling:** CSS (`App.css`)
- **Package Management:** npm / Node.js

---

## How to Run Locally

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS recommended) and `npm`
- A modern web browser (Chrome, Safari, Brave, etc.)

### Installation & Setup

1. **Clone or download the repository:**
   ```bash
   git clone [https://github.com/Ved484/Data-Insights-Dashboard.git](https://github.com/Ved484/Data-Insights-Dashboard.git)
   cd Data-Insights-Dashboard
   ```

2. **Install dependencies:**
   *(Use these flags to avoid peer-dependency conflicts and deprecated-package install scripts from `react-tsparticles`.)*
   ```bash
   npm install --legacy-peer-deps --ignore-scripts
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Open in browser:**
   Navigate to `http://localhost:3000` to view the dashboard.

---

## What I Learned & Challenges Faced

### What I Learned
- **Setting up and debugging React projects locally:** Navigating project structure (`src/`, `public/`, `package.json`), managing `node_modules`, and interpreting Webpack compile errors vs. browser runtime errors.
- **Dependency & version management in npm:** Understanding why major version mismatches break libraries and how peer-dependency flags (`--legacy-peer-deps`) work.
- **Data-driven UI design:** Seeing how raw API/todo records are aggregated into KPI counters, user rankings, and Chart.js visualizations inside `src/App.js`.
- **GitHub workflow basics:** Organizing repository files properly (excluding `node_modules`) and writing clear project documentation.

### Challenges Faced & How I Resolved Them
1. **Deriving User-Level Extremes from Raw API Records:**
   - *Challenge:* The raw todo dataset only stores flat task items (`userId`, `completed`, `title`) with no pre-calculated totals, making it non-trivial to surface the most and least active users cleanly.
   - *Resolution:* Aggregated task counts per user during data processing before updating component state, allowing both KPI cards and highlight panels to read from a single consistent calculation.
2. **Keeping Charts & KPI Cards in Sync on Data Refresh:**
   - *Challenge:* Triggering a manual refresh needs to reload both the numeric counters and the Chart.js visualization together so the UI never displays stale chart data alongside updated totals.
   - *Resolution:* Tied the summary counts and chart dataset to the same state cycle triggered by the **Refresh Data** control, ensuring the entire dashboard updates as one unit.
3. **Balancing Visual Effects with Dashboard Readability:**
   - *Challenge:* Pairing animated background particles (`react-tsparticles`) with dense metric cards and charts can easily reduce contrast and distract from the actual numbers.
   - *Resolution:* Used the slim particle engine configuration and kept typography, card spacing, and chart colors clearly separated so data remains the focal point.
