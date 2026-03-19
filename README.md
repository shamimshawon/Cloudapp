# CloudApp Django Project

This sample Django application demonstrates a cloud computing landing page and shows how to containerize the project with Docker, connect to a PostgreSQL database, and deploy to Azure App Service using a CI/CD pipeline.

## Features

* Landing page with four sections: overview of cloud computing, containerization with Docker, CI/CD pipeline, and Azure hosting.
* Dockerized using a multi-stage `Dockerfile` and a `compose.yml` file that runs both the Django application and a PostgreSQL database.
* Environment variables defined in a `.env` file.
* GitHub Actions workflow for building and pushing the Docker image to GitHub Container Registry and deploying to Azure App Service.

## Local Development

1. **Install dependencies**: Make sure you have [Docker](https://www.docker.com/products/docker-desktop) and [Docker Compose](https://docs.docker.com/compose/install/) installed.
2. **Create `.env` file**: The `.env` file contains the secret key and database credentials. You can edit the values as needed.
3. **Build and start containers**:

   ```bash
   docker compose up --build
   ```

4. **Apply migrations**:

   ```bash
   docker compose run web python manage.py migrate
   ```

5. **Access the app**: Open http://localhost:8000 to see the landing page.

## CI/CD Pipeline

The `.github/workflows/deploy.yml` workflow file builds the Docker image, pushes it to GitHub Container Registry (`ghcr.io`) and deploys it to Azure App Service.

1. **Create a GitHub repository** and push your code.
2. **Create an Azure App Service for Containers** and generate the publish profile from the Azure portal.
3. **Add secrets** to your GitHub repository:
   * `AZURE_WEBAPP_PUBLISH_PROFILE` – the XML content of your publish profile.
4. **Set the `AZURE_WEBAPP_NAME`** environment variable in the workflow file to match your app name.
5. On every push to the `main` branch, GitHub Actions will build and deploy your container.

## Deployment to Azure

1. **Provision PostgreSQL**: In production, use Azure Database for PostgreSQL or another managed database. Update the database connection settings in the Azure App Service configuration to point to the managed database.
2. **Set environment variables**: In the Azure portal, configure the same environment variables used in `.env` (e.g., `DJANGO_SECRET_KEY`, `DATABASE_NAME`, `DATABASE_USERNAME`, etc.).
3. **CI/CD with GitHub Actions**: The workflow deploys the image automatically whenever you push to `main`.

