# TechTalks internship assignments

Four small Next.js + TypeScript projects I built during my TechTalks web development internship (2026). Each one lives on its own branch; `main` only holds the starter app.

| Branch | Project | What it shows |
| --- | --- | --- |
| [`assignment-1-routing`](https://github.com/Abbasylas/TechTalks/tree/assignment-1-routing) | **Job Hunt Tracker** | App Router routing, dynamic routes with async `params`, nested dashboard layouts |
| [`assignment-2-asta-mvp`](https://github.com/Abbasylas/TechTalks/tree/assignment-2-asta-mvp) | **Asta's Preparation Dashboard** | An MVP from a PRD and a Stitch design (via MCP), Tailwind, progress saved in the browser, a user test write-up |
| [`assignment-3-maya-interview`](https://github.com/Abbasylas/TechTalks/tree/assignment-3-maya-interview) | **Employee Explorer** (Vinland Saga theme) | Fetching from a REST API (JSONPlaceholder), loading, empty and error states, network request checks |
| [`assignment-4-nour-order-desk`](https://github.com/Abbasylas/TechTalks/tree/assignment-4-nour-order-desk) | **Nour's Order Desk** | Route handlers for a CRUD orders API (GET, POST, PATCH, DELETE), server-side validation, a dashboard that calls it, Postman and Thunder Client tests |

Each branch has its own README with setup steps, docs and screenshots.

## Run one

```bash
git clone --branch assignment-4-nour-order-desk --single-branch https://github.com/Abbasylas/TechTalks.git
cd TechTalks
npm ci
npm run dev      # http://localhost:3000
```

Swap the branch name for any of the others.

**Stack:** Next.js (App Router) · React · TypeScript · Tailwind CSS

During the same internship I worked on BaladEye, a platform for reporting municipal infrastructure problems, where I built the backend and database with one teammate and handled the English-to-Arabic translation.

Author: Abbas Al Shab · abbasalshab.contact@gmail.com
