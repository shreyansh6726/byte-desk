# ByteDesk

ByteDesk is a responsive workspace app for account sign-up/sign-in, a personalized home screen, and a browser-based whiteboard. The React frontend talks to an Express API; MongoDB stores account records, with passwords hashed using bcrypt.

## Features

- Sign up and log in with a user ID and password
- Choose persistent (`localStorage`) or tab-scoped (`sessionStorage`) sessions
- Use a responsive workspace layout and interactive whiteboard
- Get animated transitions and registration feedback

## Tech stack

- **Frontend:** React, React Router, Framer Motion
- **Backend:** Node.js, Express, Mongoose, bcryptjs
- **Database:** MongoDB
- **Backend development environment:** Docker Compose

## Project layout

```text
.
├── backend/
│   ├── Dockerfile
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── App.jsx
│   │   └── config.js
│   └── package.json
└── docker-compose.yml
```

## Prerequisites

- Docker Desktop (or Docker Engine with the Compose plugin)
- Node.js and npm for running the frontend

The Compose setup starts the backend and a local MongoDB database in containers. You do not need to install or run the backend with Node.js on your host.

## Getting started

1. Clone the repository and enter it:

   ```sh
   git clone https://github.com/shreyansh6726/byte-desk.git
   cd byte-desk
   ```

2. Create the local environment files from the examples:

   ```sh
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env
   ```

   On Windows PowerShell, use:

   ```powershell
   Copy-Item backend/.env.example backend/.env
   Copy-Item frontend/.env.example frontend/.env
   ```

3. Start the backend and MongoDB:

   ```sh
   docker compose up --build -d
   ```

   The API is available at <http://localhost:5000>. To follow backend logs, run `docker compose logs -f backend`. Stop the services with `docker compose down`; the MongoDB data remains in the `mongodb_data` volume.

4. Install and start the frontend in a separate terminal:

   ```sh
   cd frontend
   npm ci
   npm start
   ```

   The frontend opens at <http://localhost:3000> and calls the API at `REACT_APP_BACKEND_URL`.

## Environment variables

### Frontend (`frontend/.env`)

| Variable | Description | Local value |
| --- | --- | --- |
| `REACT_APP_BACKEND_URL` | Base URL of the backend API | `http://localhost:5000` |

Restart the frontend development server after changing environment variables.

### Backend (`backend/.env`)

| Variable | Description | Local value |
| --- | --- | --- |
| `MONGO_URI` | MongoDB connection string used by the backend container | `mongodb://mongo:27017/byte_desk` |
| `PORT` | Port the backend listens on inside the container | `7860` |
| `CORS_ORIGINS` | Comma-separated browser origins permitted to call the API | `http://localhost:3000` |

For deployment, configure these values in the hosting environment rather than committing secrets. Use a secured MongoDB connection string and set `CORS_ORIGINS` to the deployed frontend origin(s).

## API routes

- `GET /` — backend health message
- `POST /api/signup` — create an account
- `POST /api/login` — authenticate an account

## Useful commands

From the repository root:

```sh
docker compose up --build       # Build and start the backend and MongoDB
docker compose logs -f backend  # Follow backend logs
docker compose down             # Stop the containers (keeps database volume)
```

From `frontend/`:

```sh
npm start  # Run the development server
npm test   # Run tests
npm run build  # Create a production build
```

## Security and session behavior

Passwords are hashed before they are stored. Selecting “Remember Me” stores the signed-in user details in `localStorage`; otherwise, the app uses `sessionStorage`, which is cleared when the browser tab session ends. This client-side session behavior is not a substitute for server-managed authentication tokens.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
