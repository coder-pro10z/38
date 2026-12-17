# DevOps & Kubernetes Interview Study Dashboard - Project Overview

## 1. Purpose
The **DevOps & Kubernetes Interview Study Dashboard** is an interactive, browser-based learning platform designed to help candidates master complex infrastructure, Kubernetes, and DevOps concepts. It provides a robust interface for active recall (flashcards), structural learning (categories), and scenario-based troubleshooting across multiple interview datasets (e.g., Hexaview, Noventiq, Azure Infra).

## 2. Architecture & Design
The application is built using an ultra-lightweight **Single Page Application (SPA)** architecture relying entirely on vanilla HTML, CSS, and JavaScript. 

### Single Source of Truth (SSOT)
The core architectural principle of this production build is the **SSOT (Single Source of Truth)** pattern. 
Instead of fragmented `.json` files and complex Node.js build pipelines, all 254+ interview questions are permanently unified into a single `database.json` file. 

This provides massive benefits:
- **Instant Load Times:** The frontend makes exactly one fetch request upon initialization.
- **In-Memory Filtering:** Switching between interview decks (e.g., "Default Scenarios" to "Azure Infra") filters the master array natively in memory without triggering network latency.
- **Unified State:** Your progress tracking (ratings and last viewed indices) is globally tracked against a unique Question ID (`Q0001`, `Q0045`), meaning "Done" status traverses seamlessly across different dataset views.

## 3. Structure & List of Items
The `dist/` folder represents the pure, production-ready build. It requires zero build tools and can be hosted statically via GitHub Pages, Netlify, or Vercel.

```text
dist/
├── index.html                 # The master Single Page Application (HTML/CSS/JS)
├── PROJECT_OVERVIEW.md        # This architectural documentation file
└── data/                      # SSOT databases
    ├── database.json          # Master SSOT database (254+ questions & answers)
    ├── category_config.json   # Configuration mapping for C001-C017 categorization
    ├── glossary.json          # Dictionary dataset for on-the-fly concept definitions
    └── keyword-links.json     # Relationship mapping for cross-referencing keywords
```

## 4. Data Flows
1. **Initialization:** Upon opening `index.html`, the `loadScenarios()` function fetches `database.json`, `glossary.json`, and `keyword-links.json`.
2. **Hydration:** The JSON data is parsed and stored in the `globalDatabase` variable.
3. **Filtering:** The `selectDataset(type)` function filters `globalDatabase` by the `sourceDataset` property to generate the localized `scenarios` array.
4. **State Restoration:** The app reads `localStorage` to check the `last_slide_index_` and `global_interview_ratings` to instantly resume the user's progress where they left off.

## 5. Features & Components

### 5.1 The Glossary & Index Drawer (Different Views)
- **Index View:** A modal that lists all available questions in the currently selected deck, allowing users to jump directly to specific topics (e.g., `SC-15`).
- **Glossary Drawer:** A slide-out panel that displays definitions for specific technical terms (e.g., *Pod*, *StatefulSet*). It is triggered by clicking highlighted keywords within the question or answer text.

### 5.2 The Category System
Questions are tagged with categorical identifiers (`C001`, `C002`, etc.). The `category_config.json` drives the UI to display visually distinct tags (e.g., colored pills) for categories like **Networking**, **Security**, or **CI/CD**. This allows users to mentally group and structure the concepts they are learning.

### 5.3 Flashcard Mode
The dashboard supports an **Active Recall** learning mode:
- **Card Flipping:** Users read the prompt, attempt to recall the answer, and then click to "flip" the card and reveal the solution.
- **Progress Tracking:** Users rate their confidence (e.g., Needs Work, Good, Mastered). This data updates the `global_interview_ratings` object in `localStorage`.

### 5.4 Keyword Links
The `keyword-links.json` maps specific concepts to the scenarios in which they appear. This creates an interconnected web of knowledge: when viewing a glossary definition, users can see a list of "Mentioned In" scenarios and instantly jump to those questions to see the concept applied in practice.
