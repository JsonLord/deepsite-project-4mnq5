# Project Scan: DeepSite Agile Dashboard

## 1. Executive Summary
This repository contains a **static single-page application (SPA)** designed as an Agile Project Dashboard ("SprintFlow"). The application is built using standard HTML5, CSS3, and Vanilla JavaScript. It simulates a project management tool with features like Kanban boards, sprint planning, and analytics.

**Crucial Finding:** This application **does NOT expose any API endpoints**. It is a client-side only application that runs entirely in the browser. It does not contain any server-side code (Node.js, Python, etc.) or backend logic.

## 2. Architecture Overview
*   **Type:** Static Web Application
*   **Hosting Model:** Can be hosted on any static file server (e.g., GitHub Pages, Netlify, Vercel, Apache/Nginx static serve).
*   **State Management:** Local, in-memory JavaScript variables. State is lost upon page refresh (volatile).
*   **Routing:** None. Single view with DOM manipulation to toggle "pages" (Board vs. Sprint Planner).

## 3. Component Analysis

### Core Files
*   **`index.html`**: The structural skeleton. It imports all dependencies (Tailwind via CDN, Lucide Icons, Chart.js) and defines the DOM layout for the Sidebar, Header, Kanban Board, and Sprint Planner views.
*   **`script.js`**: Acts as the Controller and Model.
    *   **Data Models:** Hardcoded arrays (`teamMembers`, `projectGoals`, `backlogTasks`, `tasks`) serve as the database.
    *   **Logic:** Functions for rendering the board (`renderBoard`), calculating sprint capacity (`generateSprints`), and handling user interactions (drag-and-drop, modal forms).
*   **`style.css`**: Contains custom overrides for Tailwind CSS, scrollbar styling, and animations (e.g., slide-in effects).

### Key Workflows
1.  **Kanban Board:** Users can view tasks in columns (Todo, In Progress, Review, Done). Drag-and-drop functionality modifies the `status` property of task objects in memory.
2.  **Sprint Planning:** A dedicated view to manage Backlog and Goals. It includes an algorithm to auto-generate sprints based on team velocity and task priority.
3.  **Analytics:** A Burndown chart rendered using `Chart.js` with hardcoded data.

## 4. API Exposure Analysis
**Status: NO API EXPOSED**

The investigation confirms that this codebase is strictly a frontend client.
*   **Internal APIs:** None. There are no `/api/*` routes or server definitions.
*   **External API Consumption:** None. The application does not fetch data from any external REST or GraphQL APIs. All data is self-contained in `script.js`.
*   **URL Structure:** The application runs at the root path (`/`).

## 5. External Dependencies & resources
The application relies on the following external resources loaded via CDN:
*   **Tailwind CSS:** `https://cdn.tailwindcss.com` (Styling)
*   **Lucide Icons:** `https://unpkg.com/lucide@latest` (Icons)
*   **Chart.js:** `https://cdn.jsdelivr.net/npm/chart.js` (Data Visualization)
*   **Fonts:** `https://fonts.googleapis.com` (Inter font)
*   **Images:** Uses `http://static.photos/people/...` for user avatars.

## 6. Risk Assessment
*   **Data Persistence:** Major limitation. Any changes made by the user (moving cards, adding tasks) are lost when the browser tab is closed or refreshed because there is no backend or local storage implementation.
*   **Security:** As a static site with no backend, the attack surface is minimal. However, reliance on external CDNs introduces a dependency risk if those services go down.
