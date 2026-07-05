# Veloura Frontend

Veloura is a comprehensive salon booking and management platform. This repository contains ONLY the frontend application built with React, Vite, and TailwindCSS.

## Installation
1. Clone this repository.
2. Install dependencies:
   ```bash
   npm install
   ```

## Environment Variables
The application connects to the backend API via standard paths (usually `/api`). If you need to override the API base URL, you can do so in your environment settings or by updating `src/api/axios.js`.

## Running the Development Server
To start the Vite development server:
```bash
npm run dev
```

## Building for Production
To build the application for production:
```bash
npm run build
```
The compiled files will be output to the `dist/` directory.

## Architecture
- `src/components/`: Reusable UI components.
- `src/pages/`: Main page views.
- `src/context/`: React context providers (e.g., AuthContext).
- `src/api/`: API configuration and axios instance.
