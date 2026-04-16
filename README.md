# Lidl Project

This is a full-stack application with a NestJS backend and a React frontend.

## Setup

1. Initialize git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Build and run with Docker Compose:
   ```bash
   docker-compose up --build
   ```

   - Backend will be available at http://localhost:3000
   - Frontend will be available at http://localhost:5173

## Development

For development, run the services separately:

### Backend
```bash
cd back-lidl-main
npm install
npm run start:dev
```

### Frontend
```bash
cd Lidl-main
npm install
npm run dev
```

## CI/CD

GitHub Actions workflow is set up in `.github/workflows/ci.yml` for testing and deploying to Render.

### Required Secrets in GitHub Repository:
- `RENDER_API_KEY`: Your Render API key
- `RENDER_BACKEND_SERVICE_ID`: Service ID for the backend on Render
- `RENDER_FRONTEND_SERVICE_ID`: Service ID for the frontend on Render

On push to `main`, it runs tests then deploys to Render.