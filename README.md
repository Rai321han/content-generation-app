# Content Generation Frontend

A lightweight React + Vite frontend for submitting content-generation jobs to a backend API.

The app provides a simple form where users can submit:

- `title`
- `description`
- `site URL`
- a `.csv` file

## Tech Stack

- React 19
- Vite 8
- ESLint 9

## Features

- Client-side validation for required fields
- CSV file type validation (`.csv` only)
- Form submission using `FormData`
- Success and error feedback messages

## Prerequisites

Make sure you have installed:

- Node.js 18+ (recommended: latest LTS)
- npm 9+

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/Rai321han/content-generation-app.git
```

2. Navigate to the project directory:

```bash
cd content-generation-app
```

3. Install dependencies:

```bash
npm install
```

4. Create an environment file in the project root: and set the API base URL:

```bash
cp .env.example .env
```

5. Start the development server:

```bash
npm run dev
```

Open the URL shown in your terminal (typically `http://localhost:5173`).

## Environment Variables

The app expects the following Vite environment variable:

- `VITE_API_BASE_URL` (required)
  - Base URL of the backend API
  - Example: `http://localhost:8000`

## Project Structure

```text
content-generation/
├── public/
├── src/
│   ├── assets/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── eslint.config.js
├── index.html
├── package.json
├── README.md
└── vite.config.js
```

## Validation Rules

Before submission, the app checks:

- Title is not empty
- Description is not empty
- Site URL is not empty
- CSV file is selected
- Selected file has `.csv` extension
