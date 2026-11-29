# Tracking Trade Dashboard

Control panel dashboard for field inspections and action plans. It reads mock data from a local JSON file and shows planned versus completed inspections and the status of each action plan in charts and lists.

## Features
- Events history column chart with inspections completed and action plans created per weekday
- Pie charts for the day's inspection status and action plan status (completed, not completed, total)
- Scheduled inspections table with planned and completed counts and the last update per inspector
- Action plan updates feed with status tags, the person responsible and the date
- Collapsible sidebar
- Data served from `src/data.json` through a React context, with no backend

## Tech Stack
- **Frontend:** React 17, TypeScript, styled-components, react-google-charts, react-feather
- **Tooling:** Create React App (react-scripts 4), ESLint (Airbnb config), Yarn

## Getting Started

### Prerequisites
- Node.js 16 or earlier (react-scripts 4 does not build on newer Node.js versions), Yarn

### Installation
```bash
git clone git@github.com:IgrPhillipe/tracking-trade-dashboard.git
cd tracking-trade-dashboard
yarn install
```

### Running
```bash
yarn start
```

Other scripts:
- `yarn build`: production build in `build/`

## Project Structure
```text
src/
  assets/themes/   global styles and color theme
  components/      dashboard cards, charts, tables and inputs
  pages/Home/      dashboard page and layout
  data.json        mock inspections and action plans
  dataContext.tsx  aggregates the mock data for the components
```

## Context
Built in March 2021 for the Tracking Trade challenge. The interface is in Portuguese, and the search bar and period selectors are visual only: they are not wired to the data. No longer maintained.
