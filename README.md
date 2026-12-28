# STrans_AI

STrans_AI is an npm-workspaces monorepo containing the route-pricing backend and web frontend. The project uses a DQN to calculate route prices.
Developed by por: Francisco Rech e Eduardo Vigil
Main libraries used: Express.js, TensorFlow, Vite, React

## Requirements

- Node.js
- npm

## Setup

Install dependencies once from the repository root:

```sh
npm install
```

## Development

Run the frontend and backend in separate terminals:

```sh
npm run dev
npm run dev:backend
```

Other root-level commands:

```sh
npm run build
npm run lint
npm test
npm start
npm run train
```

`npm start` runs the backend server. Individual packages can also be targeted with npm's `--workspace` option, for example `npm run build --workspace strans-frontend`.

## Workspaces

- `backend` — Express API, route optimization, and tests
- `frontend/strans-frontend` — Vite and React web application
