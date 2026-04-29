# 🎨 OmniDraw

A real‑time, collaborative drawing application built with a modern monorepo
architecture. OmniDraw lets multiple users sketch, brainstorm, and create
together on an infinite canvas—changes appear instantly for everyone in the
room.


## ✨ Features

- **Real‑time multi‑user drawing** – Low‑latency synchronisation using
  WebSockets and Redis pub/sub.
- **Infinite canvas** – Pan, zoom, and draw without limits.
- **Rich toolset** – Pen, shapes, text, and more, rendered smoothly with
  React and Canvas APIs.
- **Room‑based collaboration** – Create private rooms and invite others via
  a simple link or code.
- **User authentication** – Sign‑up, login, and session management via JWT
  and express-session.
- **AI‑powered suggestions** – Integrated Groq AI assists with generating
  or refining shapes and text.
- **Health monitoring** – Built‑in health endpoints for uptime checks.
- **Responsive UI** – Tailwind CSS ensures a great experience on all screen
  sizes.
- **Scalable backend** – HTTP API (Express) and WebSocket server (Express‑ws)
  decoupled for independent scaling.

## 🧱 Tech Stack

| Layer          | Technology |
|----------------|------------|
| **Frontend**   | Next.js 15, React 19, Tailwind CSS, Zustand |
| **HTTP API**   | Express.js + TypeScript |
| **WebSocket**  | Express‑ws + Redis (pub/sub for cross‑server scaling) |
| **Database**   | MongoDB (via `connect-mongo`), Prisma ORM |
| **Auth**       | JWT + express-session |
| **AI**         | Groq SDK |
| **Email**      | Resend / Nodemailer |
| **Validation** | Zod |
| **Monorepo**   | pnpm workspaces + Turborepo |

## 📁 Project Structure

OmniDraw/
├── apps/
│ ├── client/ # Next.js frontend (React, Tailwind)
│ ├── http-server/ # Express REST API (auth, rooms, shapes)
│ └── ws-server/ # WebSocket server for real‑time sync
├── packages/
│ ├── backend-common/ # Shared backend utilities & config
│ ├── common/ # Zod schemas, TypeScript types
│ ├── db/ # Prisma schema & database client
│ ├── eslint-config/ # Shared ESLint configuration
│ ├── typescript-config/ # Shared tsconfig presets
│ └── ui/ # Shared React UI components
├── nginx-conf/ # Nginx configuration for reverse proxy
├── pnpm-workspace.yaml
├── turbo.json
└── ...


## 🛠 Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **pnpm** ≥ 8
- **Docker** (to run Redis)
- **MongoDB** instance (local or cloud)

### Installation

```bash
# Clone your fork
git clone https://github.com/YOUR_GITHUB_USERNAME/OmniDraw.git
cd OmniDraw

# Install dependencies
pnpm install



Author: Sachin Kumar

Happy Drawing! 🎨