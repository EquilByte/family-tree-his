# Family Tree

An interactive Vietnamese family-tree viewer built with React, TypeScript, React Flow, and Vite. The application presents maternal and paternal branches on a zoomable canvas, highlights the central family, and lets the viewer add profile details locally in the browser.

> [!IMPORTANT]
> The repository contains real family names in `src/data/familyTree.ts`. Review that data before publishing a fork or deploying the application publicly. Profile details and uploaded photos are stored only in the current browser's `localStorage`; the application does not provide authentication, cloud synchronization, or access control.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [How it works](#how-it-works)
- [Technology](#technology)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Available scripts](#available-scripts)
- [Editing the family tree](#editing-the-family-tree)
- [Local data and privacy](#local-data-and-privacy)
- [Current limitations](#current-limitations)
- [Validation status](#validation-status)
- [Project status](#project-status)

## Overview

Family Tree renders a predefined genealogy as connected cards. Each card represents one person or a couple, while the graph edges describe relationships between generations. Dagre calculates a top-to-bottom layout before React Flow renders the result.

The interface is written in Vietnamese and is designed for both desktop and smaller screens. A first-run guided tour introduces navigation, filtering, profile editing, and the React Flow controls. The top-left panel includes the tree legend and profile filters, and it collapses on small screens to preserve canvas space.

The repository currently focuses on a single family's data. It is not a general-purpose genealogy database or multi-user family-history service.

## Features

### Interactive family-tree canvas

- Pan across the family tree by dragging the canvas.
- Zoom with a mouse wheel, trackpad gesture, or the built-in controls.
- Fit the complete graph into view with the React Flow control panel.
- Display relationships as smooth-step connectors.
- Distinguish the maternal and paternal connections to the central family with color.
- Emphasize the central family with rose-colored cards and animated relationship edges.
- Arrange generations automatically with a top-to-bottom Dagre layout.

### Search and filtering

- Search people by name with case-insensitive matching.
- Filter for people whose local profile contains a biography.
- Filter for people whose local profile contains a birth date.
- Dim nonmatching cards while keeping the complete family structure visible.
- Combine the search field with either or both profile filters.

### Local profile editor

Select a person's name or avatar to open the profile sidebar. The editor supports:

- Birth date
- Death date
- Short biography
- Notable achievements
- A profile photo selected from the local device

Profile edits are serialized to the browser under the `familyProfiles` local-storage key. Uploaded images are converted to data URLs before they are stored.

### Guided onboarding

React Joyride displays a four-step tour for first-time visitors. Completing or skipping the tour writes `tourCompleted=true` to `localStorage`, so the tour does not automatically run again in the same browser profile.

## How it works

1. `src/data/familyTree.ts` defines the initial people, family cards, and relationship edges.
2. `src/utils/layout.ts` sends those nodes and edges through Dagre to calculate their positions.
3. `src/App.tsx` initializes React Flow with the calculated graph and mounts the tour, legend, filter panel, and profile sidebar.
4. `FilterContext` holds the active name and profile-completeness filters.
5. Each `FamilyNode` evaluates its people against those filters and visually dims nonmatching results.
6. `ProfileContext` loads saved profile information from `localStorage` and writes changes back whenever a profile is updated.

The genealogy itself is source-controlled and static. Profile fields edited through the interface are browser-local overlays; they do not modify `familyTree.ts` or create Git commits.

## Technology

| Area | Library or tool | Role in the project |
| --- | --- | --- |
| UI framework | React 19 | Component rendering and local state |
| Language | TypeScript | Typed application code |
| Build tooling | Vite 6 | Development server and production build |
| Styling | Tailwind CSS 4 | Utility-first layout and visual styling |
| Graph canvas | `@xyflow/react` | Nodes, edges, panning, zooming, and canvas controls |
| Graph layout | Dagre | Automatic top-to-bottom node positioning |
| Product tour | `react-joyride` | First-run guided walkthrough |
| Motion | Motion | Installed animation dependency |
| Icons | Lucide React | Interface icons |
| Class utilities | `clsx` and `tailwind-merge` | Conditional and conflict-aware class composition |

The package manifest also includes Google GenAI, Express, SQLite, and dotenv dependencies, but the current client application does not import them. No API call, server route, or database connection is used by the present interface.

## Project structure

```text
.
├── index.html                    # Vite HTML entry point
├── metadata.json                 # App name, description, and frame permissions
├── package.json                  # Scripts and dependencies
├── src
│   ├── App.tsx                   # Main graph, controls, tour, and panels
│   ├── components
│   │   ├── FamilyNode.tsx        # Person and couple cards on the graph
│   │   ├── FilterPanel.tsx       # Name and profile-completeness filters
│   │   └── ProfileSidebar.tsx    # Local profile viewer and editor
│   ├── context
│   │   ├── FilterContext.tsx     # Shared filter state
│   │   └── ProfileContext.tsx    # Selection and local profile persistence
│   ├── data
│   │   └── familyTree.ts         # People, family nodes, and relationship edges
│   ├── index.css                 # Tailwind import and global styles
│   ├── main.tsx                  # React entry point
│   └── utils
│       ├── cn.ts                 # Tailwind-aware class-name helper
│       └── layout.ts             # Dagre graph layout helper
├── tsconfig.json                 # TypeScript compiler configuration
└── vite.config.ts                # React, Tailwind, alias, and Vite settings
```

## Getting started

### Prerequisites

- Node.js
- npm
- Git, if cloning the repository from the command line

The repository does not declare an exact Node.js version in `package.json`.

### Installation

```bash
git clone https://github.com/EquilByte/family-tree-his.git
cd family-tree-his
npm install --legacy-peer-deps
```

The `--legacy-peer-deps` option is currently needed because `react-joyride@2.9.3` declares React support through version 18 while this repository uses React 19. A standard `npm install` or `npm ci` can stop with an `ERESOLVE` peer-dependency conflict.

### Start the development server

```bash
npm run dev
```

Vite is configured to listen on `0.0.0.0` at port `3000`. Open `http://localhost:3000` in a browser on the same machine.

No environment variable is required by the current family-tree interface. `vite.config.ts` still defines `process.env.GEMINI_API_KEY` from the local environment as part of the original AI Studio scaffold, but the application source does not currently use that value.

### Create and preview a production build

```bash
npm run build
npm run preview
```

The production build is generated in `dist/`. The preview command serves that generated output through Vite's local preview server.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite on port 3000 and expose it to the local network. |
| `npm run build` | Build the production bundle into `dist/`. |
| `npm run preview` | Preview the production bundle locally. |
| `npm run lint` | Run TypeScript in no-emit mode. Despite the script name, this is a type check rather than an ESLint run. |
| `npm run clean` | Remove the generated `dist/` directory. |

## Editing the family tree

Permanent genealogy changes are made in `src/data/familyTree.ts`.

### People and cards

Each entry in `initialNodes` is a React Flow node with a unique node `id`, a `family` node type, and a `data.people` array. A person has a unique `id`, a display `name`, and optional role, gender, and emphasis fields. A card may also represent a couple or receive a generation label.

When adding or changing people:

- Keep every node ID unique.
- Keep every person ID unique because it is also the key used for locally saved profiles.
- Use the existing `M` and `F` gender values only where the corresponding visual treatment is intended.
- Set `isCouple` only for cards that should display the couple indicator.
- Use `isCenter` and `isMain` only for the cards and people that should receive central-family emphasis.

Changing a person's ID disconnects any profile information previously saved for that ID in a visitor's browser.

### Relationships

`initialEdges` connects card-level node IDs through `source` and `target` values. An edge may also define animation, stroke color, width, or a dashed pattern. Every edge needs a unique ID, and both referenced nodes must exist.

The layout helper currently uses a top-to-bottom (`TB`) graph direction with fixed node dimensions and spacing. Layout behavior can be adjusted in `src/utils/layout.ts`.

## Local data and privacy

The application has no backend persistence in its current implementation. This has several practical consequences:

- Profile edits are available only in the browser profile where they were entered.
- Opening the app in another browser, device, or private window will not show the same edits.
- Clearing site data removes locally saved profiles and the tour-completion flag.
- There is no built-in import, export, backup, account, or synchronization flow.
- Uploaded photos are stored as data URLs and count against the browser's local-storage quota.
- The source-controlled names and relationships remain visible to anyone who can access the repository or a public deployment.

Do not enter information that should not be stored on the current device. Before making the repository or a deployment public, obtain appropriate permission for any personal data included in the tree and remove details that should remain private.

## Current limitations

- The tree data is hard-coded in TypeScript rather than created through the interface.
- Profile changes do not update the repository or the static genealogy.
- There is no authentication or per-user authorization.
- There is no shared database, cloud backup, or multi-device synchronization.
- Search and filters dim nonmatching cards instead of removing them or navigating directly to one result.
- Edges added interactively through React Flow are held in component state and reset after a reload.
- The tour-completion state has no in-app reset button.
- Large uploaded photos may exceed the browser's local-storage capacity.
- The current production bundle produces a Vite warning because the main JavaScript chunk exceeds 500 kB after minification.
- The current TypeScript check reports type errors in the graph-layout result and React namespace references.

## Validation status

The following checks were run against the default `main` branch while preparing this documentation:

| Check | Result |
| --- | --- |
| Dependency installation | Succeeds with `npm install --legacy-peer-deps`; standard npm resolution reports a React peer-dependency conflict with React Joyride. |
| Production build | Succeeds with `npm run build`. |
| Type check | `npm run lint` currently fails with TypeScript errors in `src/App.tsx`, `src/components/ProfileSidebar.tsx`, and `src/context/FilterContext.tsx`. |

These results describe the repository at the time of this README update and are included to make the setup expectations explicit.

## Project status

This repository is an application-specific family-tree prototype. Its interactive canvas, filtering, profile editing, local persistence, and production build are implemented. The known dependency-resolution and TypeScript issues above remain open, and the project does not currently include a license file.
