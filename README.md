# LCA Sustainability Tool

A full-stack Life Cycle Assessment (LCA) and circularity tracking app for metallurgy and mining workflows. The project includes a React frontend for data entry and visualization, plus an Express/MongoDB backend for authentication and assessment storage.

## Features

- User sign up and sign in with JWT-based authentication
- Create, view, update, and delete LCA assessments
- Dashboard with summary cards and charts for energy, water, CO2, and circularity
- Circularity overview page with score visualization
- PDF report generation for recorded assessments

## Tech Stack

- Frontend: React, Vite, Tailwind CSS, Axios, Recharts, jsPDF
- Backend: Node.js, Express, MongoDB, Mongoose, JWT, bcryptjs

## Project Structure

```text
Node_Project/
|-- backend/
|   |-- config/
|   |-- middleware/
|   |-- models/
|   |-- routes/
|   `-- server.js
|-- frontend/
|   |-- src/
|   |   |-- components/
|   |   `-- pages/
|   `-- package.json
`-- README.md
```

## Prerequisites

- Node.js 18+ recommended
- npm
- MongoDB connection string

## Environment Variables

Create a `backend/.env` file:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

## Installation

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd frontend
npm install
```

## Run Locally

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in a second terminal:

```bash
cd frontend
npm run dev
```

Default local URLs:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

## Available Pages

- `/signup` - Create a user account
- `/signin` - Log in and store JWT in local storage
- `/` - Dashboard with metrics and charts
- `/add` - Add a new assessment
- `/list` - View, edit, and delete saved assessments
- `/circularity` - Circularity score breakdown
- `/report` - Generate a downloadable PDF report

## API Overview

Auth routes:

- `POST /api/auth/signup`
- `POST /api/auth/signin`

Assessment routes:

- `POST /api/assessments`
- `GET /api/assessments`
- `PUT /api/assessments/:id`
- `DELETE /api/assessments/:id`

Protected assessment routes require:

```http
Authorization: Bearer <token>
```

## Sample Assessment Payload

```json
{
  "material": "Steel Slag",
  "energy": "1250",
  "water": "800",
  "co2": "420",
  "recycledPercent": "35"
}
```

The backend calculates `circularityScore` from `recycledPercent`.

## Notes

- The frontend currently points to `http://localhost:5000` in `frontend/src/api.js`, so update that file if you deploy the backend elsewhere.
- Authentication state is stored in browser `localStorage`.
- There is no root-level `package.json`; frontend and backend are run separately.

## Future Improvements

- Add form validation and better error states
- Move API base URLs into environment variables
- Add tests for routes and UI flows
- Add deployment instructions for production
