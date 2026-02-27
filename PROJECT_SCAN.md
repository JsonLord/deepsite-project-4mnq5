# Project Scan: DeepSite Agile Dashboard

## 1. Executive Summary
This repository contains a **static single-page application (SPA)** designed as an Agile Project Dashboard ("SprintFlow"). The application is built using standard HTML5, CSS3, and Vanilla JavaScript. It simulates a project management tool with features like Kanban boards, sprint planning, and analytics.

**Crucial Finding:** This local codebase **does NOT expose any API endpoints**. It is a client-side only application that runs entirely in the browser. It does not contain any server-side code (Node.js, Python, etc.) or backend logic.

**Deployment Comparison Note:** A comparison with the external deployment at `huggingface.co/spaces/harvesthealth/deepsite-project-4mnq5` reveals a significant architectural divergence. The deployed version has evolved into a full-stack application with a Python/FastAPI backend, whereas this repository remains a static frontend prototype.

## 2. Architecture Overview
*   **Type:** Static Web Application (Local) vs. Full Stack (Deployment)
*   **Hosting Model:** Can be hosted on any static file server.
*   **State Management:** Local, in-memory JavaScript variables.
*   **Routing:** None. Single view with DOM manipulation.

## 3. Component Analysis (Local Repository)

### Core Files
*   **`index.html`**: The structural skeleton. It imports all dependencies (Tailwind via CDN, Lucide Icons, Chart.js) and defines the DOM layout.
*   **`script.js`**: Acts as the Controller and Model.
    *   **Data Models:** Hardcoded arrays (`teamMembers`, `projectGoals`, `backlogTasks`, `tasks`) serve as the database.
    *   **Logic:** Functions for rendering the board, calculating sprint capacity, and handling interactions.
*   **`style.css`**: Contains custom overrides for Tailwind CSS.

### Key Workflows
1.  **Kanban Board:** Drag-and-drop functionality modifies in-memory state.
2.  **Sprint Planning:** Auto-generate sprints based on team velocity.
3.  **Analytics:** Burndown chart with hardcoded data.

## 4. API Exposure Analysis
**Status: NO API EXPOSED (Local Repository)**

The investigation confirms that this local codebase is strictly a frontend client.
*   **Internal APIs:** None.
*   **External API Consumption:** None. All data is self-contained.
*   **URL Structure:** The application runs at the root path (`/`).

### Deployment Divergence (External Repo)
The deployed version (`deepsite-project-4mnq5`) **DOES** expose APIs:
*   **Backend:** Python with FastAPI (`app.py`).
*   **Exposed Endpoints:**
    *   `GET /api/data`: Retrieve application state.
    *   `POST /api/tasks`: Create a task.
    *   `PUT /api/tasks/{task_id}`: Update a task.
    *   `DELETE /api/tasks/{task_id}`: Delete a task.
    *   `POST /api/members`: Add a team member.
    *   `POST /api/goals`: Add a goal.
    *   `POST /api/activities`: Log activity.
    *   `POST /api/backlog`: Add to backlog.

**Implication:** This local repository is likely an earlier prototype or a "detached" frontend version of the deployed application.

## 5. External Dependencies & resources
The application relies on the following external resources loaded via CDN:
*   **Tailwind CSS:** `https://cdn.tailwindcss.com`
*   **Lucide Icons:** `https://unpkg.com/lucide@latest`
*   **Chart.js:** `https://cdn.jsdelivr.net/npm/chart.js`
*   **Fonts:** `https://fonts.googleapis.com`

## 6. Risk Assessment
*   **Data Persistence:** Major limitation in this local version; state is volatile.
*   **Version Drift:** Significant drift between this repository and the live deployment. Any changes made here will not reflect the functionality of the live site (which supports persistence).
