# Hashi-Flow (The Face) 🎭

**Hashi-Flow** is the visual designer for **Project Hashi**. It allows you to build complex, local-first automation workflows using a drag-and-drop interface inspired by n8n, but optimized for local execution and CLI-first delegation.

## Features

- **Visual DAG Designer:** Powered by **ReactFlow**. Drag, drop, and connect nodes to define logic.
- **CLI-Native:** Unlike n8n which focuses on webhooks, Hashi-Flow is built to produce execution plans for local CLI tools (Git, Rclone, Ffmpeg, etc.).
- **n8n Import:** Compatibility layer to import n8n JSON exports and map them to local Hashi primitives.
- **Local Engine:** Exported flows are executed by the **Hashi (Go)** binary on the local machine.

## Tech Stack

- **Frontend:** React + TypeScript + Vite.
- **Graph Engine:** ReactFlow.
- **Icons:** Lucide-React.
- **Communication:** JSON-based DAG exports.

## Workspace Status
- [x] Repository Initialized
- [x] React + TS Scaffolding Complete
- [x] ReactFlow installed
- [ ] First "Hello Flow" prototype
- [ ] n8n Schema Mapper
