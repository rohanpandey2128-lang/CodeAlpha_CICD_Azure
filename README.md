# CodeAlpha_CICD_Azure

Automated CI/CD pipeline built with Azure DevOps for the CodeAlpha DevOps Internship (Task 1).

## Tech Stack
- Node.js + Express
- Docker
- Azure Pipelines
- Azure Container Registry (ACR)
- Azure App Service

## How it works
1. Code is pushed to the `main` branch on GitHub.
2. Azure Pipelines builds the Docker image and pushes it to ACR.
3. The new image is deployed automatically to Azure App Service.

## Endpoints
- `/` : Home page
- `/health` : Health check (`{"status":"ok"}`)

## Run locally
```bash
npm install
npm start
```
