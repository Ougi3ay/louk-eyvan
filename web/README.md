# Louk Eyvan Web

> React, TypeScript, Tailwind CSS, and **React Compiler** admin workspace for **Louk Eyvan (លក់អីវ៉ាន់)**, featuring catalog/knowledge management, KHQR/COD payment slip review, and `AiChatDrawer`.

## Prerequisites

* **Node.js** 20+ and **npm**
* Running **Louk Eyvan API** backend (`http://localhost:8000`)

## Setup

```bash
cd web
cp .env.example .env
npm install
```

## Run

```bash
npm run dev
```

The workspace runs at `http://localhost:5173`.

## Build & Checks

```bash
npm run build
npm run lint
```

## Environment Configuration

Copy the template and adjust values if needed (only `VITE_*` variables are exposed to the browser—never put secrets here):

```bash
cp .env.example .env
```

### Key Variables

| Variable | Default / Example | Notes |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:8000/api/v1` | Backend API base URL |
| `VITE_DEFAULT_CURRENCY_RATE_KHR` | `4000` | Default USD to KHR exchange rate |
| `VITE_APP_NAME` | `Louk Eyvan` | App display title |


## Project Structure

```text
web/
├── .env.example
├── .gitignore
├── README.md
├── package.json
├── tsconfig.json
├── vite.config.ts
└── src/
    ├── app/
    │   ├── main.tsx
    │   ├── App.tsx
    │   ├── router.tsx
    │   └── providers.tsx
    ├── components/
    │   ├── ui/
    │   ├── layouts/
    │   └── shared/
    ├── lib/
    │   ├── client.ts
    │   ├── sse.ts
    │   ├── formatters.ts
    │   └── utils.ts
    └── features/
        ├── auth/
        ├── inbox/
        │   └── components/
        │       └── AiChatDrawer.tsx
        ├── commerce/
        ├── knowledge/
        ├── finetune/
        ├── telemetry/
        └── settings/
```

## Architecture Boundaries

* `src/app/` — App entrypoint, router, and global providers.
* `src/components/` — Reusable UI primitives (`ui/`), shells (`layouts/`), and shared widgets (`shared/`).
* `src/lib/` — API client, SSE streaming helper, and USD/KHR formatters.
* `src/features/` — Domain modules (`auth`, `inbox`, `commerce`, `knowledge`, `finetune`, `telemetry`, `settings`).