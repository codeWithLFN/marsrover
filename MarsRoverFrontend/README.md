# Mars Rover Frontend

A React/Vite interface for a Mars Rover challenge API. Users set the grid limits, add or remove rovers, specify each rover's initial coordinates, direction and commands, then deploy them and view the API response. The UI checks initial positions against the grid bounds before submission.

## Stack

React, Vite, Tailwind CSS and Axios.

## Getting started

Use Node.js and npm. From this directory:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run preview` | Preview the build |
| `npm run lint` | ESLint checks |

## API integration

The frontend posts JSON to the `/move` endpoint configured in `src/App.jsx`, with `gridX`, `gridY`, and a `rovers` array containing each rover's `x`, `y`, `direction` and `commands`. The checked-in URL targets a hosted backend; successful deployment depends on that backend being available. For local integration, adjust the endpoint in the source to your development API. The rover movement logic is not implemented in this repository.
