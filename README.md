# Smart Fashion Stylist

A responsive full-stack web application that recommends outfits based on live weather conditions, event types, seasons, and user wardrobe preferences. Developed as a collaborative academic project (**01/2026–03/2026**, project grade: **97/100**).

> **Note:** This repository is a sanitized public showcase copy originally developed in a private academic environment. Teammate national IDs and private credentials have been removed for privacy.

## Screenshots

| Main Dashboard (`index.html`) | Landing Screen (`open.html`) |
| :---: | :---: |
| ![Smart Fashion Stylist Dashboard](assets/result2.jpeg) | ![Smart Fashion Stylist Landing](assets/result1.jpeg) |

## Key Features
- **Weather & Event Recommendations:** Combines event selection and live weather data (**Open-Meteo REST API**) to suggest appropriate garments.
- **Wardrobe & Favorites Management:** Upload garment images (with preview and file validation), filter by season, event, weather, and color, save favorite outfits, and delete saved combinations.
- **Authentication & Persistence:** User registration, login/logout session handling, and preference persistence.

## System Architecture & Flows
- **Recommendation Flow:** User selects event and weather conditions → sent to the server → returns matching garment recommendations.
- **Authentication Flow:** User submits identifying details and secret code → verified against the server.
- **Backend & Data:** Python backend (`server.py` & `database.py`) with relational **SQLite** storage (`database2.db`) and frontend built with HTML, CSS, and JavaScript (`open.html`, `index.html`, `script.js`, `style.css`).

## Quality Assurance & Agile Delivery
- **End-to-End Testing:** Automated browser tests in **Playwright** on Chromium covering registration, login/logout, favorites, item upload, filters, and edge cases (**8/8 passed**; reports in `report.html` and `results.xml`).
- **Performance & Bug Tracking:** Tracked and resolved **36 work items** in **Azure DevOps** across 5 sprints, including **Bug #102** (post-upload gallery sync, verified and closed).
- **CI Configuration:** Workflow definitions under `.github/workflows/` and runner setup in `playwright.config.ts`.

## Repository Structure
- `smart-fashion-main/smart-fashion-main/` — Application source code, SQLite database (`database2.db`), media (`open.mp4`, `assets/`), and tests (`tests/`)
- `.github/workflows/` — CI / automation workflow files
- `package.json` & `package-lock.json` — Node/Playwright dependencies
- `playwright.config.ts` — Playwright configuration
- `.gitignore` — Ignored files and build artifacts

## Collaboration & My Contributions
- **Team:** 4-member academic software engineering team using **Azure DevOps** boards, sprints, and retrospectives.
- **My Contributions:**
  - Designed the SQLite database schema, Python backend, and recommendation logic.
  - Owned event/season garment-selection backlog work items and UI components.
  - Contributed to favorites persistence, garment image upload functionality, and Playwright E2E test verification.

## Getting Started
1. Clone the repository:
   ```bash
   git clone [https://github.com/meshibaruchel/smart-fashion-stylist.git](https://github.com/meshibaruchel/smart-fashion-stylist.git)
   cd smart-fashion-stylist
