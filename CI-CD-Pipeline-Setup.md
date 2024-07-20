#### Introduction

This page provides an overview and step-by-step guide for setting up a CI/CD pipeline for the Remix.js application using GitHub Actions. The pipeline includes using a script for Dockerizing the application and hosting it on an Ubuntu server.

#### GitHub Actions Workflow

Create a `.github/workflows/ci-cd.yml` file in your repository with the following content:




#### Secrets Configuration

In the GitHub repository, navigate to **Settings** > **Secrets** and add the following secrets:
- `HOST`: Your server's IP address or hostname.
- `USERNAME`: Your SSH username.
- `PASSWORD`: Your SSH password.

#### Running Tests

All existing unit and integration tests are executed against the build to maintain code quality.

#### Building the Application

The `npm build` command will build the Remix.js application, preparing it for deployment.

#### Deployment Steps

The deployment process uses an SSH action to run a deployment script (deploy_dev.sh) on the server. The script handles building the application using docker-compose and bringing them live. 