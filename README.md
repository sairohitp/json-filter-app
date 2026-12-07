## JSON Filter App

React app that filters a JSON list of records as you type and shows only the matches.

- Live app: https://sairohitp.github.io/json-filter-app/
- Project page: https://sairohitp.github.io/json-filter-app/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Live filtering while you type
- Works on a JSON dataset
- Single-page React app

### Tech stack

React (Create React App).

### Run locally

| Task | Command |
|---|---|
| Install | `npm install` |
| Run the dev server | `npm start` |
| Build | `npm run build` |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `public` | Static assets |
| `src` | Application source |
