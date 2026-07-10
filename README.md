# FTMS - Family Travel Management System

A mobile-first web app that reads your FTMS Excel file locally in the browser and turns it into a travel dashboard.

## What it does

- Imports `.xlsx`, `.xls`, or `.xlsm` in the browser
- Reads sheets such as:
  - Phase 7 Dashboard
  - Executive Analytics
  - Actual Expense Log
  - Trip Plan
  - Calculation Engine
  - Map Overview
- Creates:
  - Dashboard KPIs
  - Daily trip timeline
  - Planned vs actual expense view
  - Category budget bars
  - Places list with Google Maps links
  - Raw structure viewer for checking Excel parsing
- Saves imported data only to the device browser local storage
- PWA-ready and deployable to Vercel

## Local development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy on Vercel

1. Upload this folder to GitHub.
2. Import the repository in Vercel.
3. Framework Preset: Vite.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Deploy.

## Privacy

Do not upload your private Excel file to GitHub. Import it from inside the app after deployment. The Excel file is parsed locally in your browser.
