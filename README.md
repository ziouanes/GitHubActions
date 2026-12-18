# GitHub Actions Docker Build

A minimal Flask web application packaged with Docker, used to practice continuous integration with GitHub Actions. Every push to the `master` branch builds a Docker image of the app and pushes it to Docker Hub.

## Features

- Single Flask route (`/`) that returns a plain-text greeting
- Dockerfile based on `python:3.9-slim` that installs the dependencies and starts the app
- GitHub Actions workflow that logs in to Docker Hub, builds the image and pushes it with the `latest` tag

## Tech Stack

- Python 3.9
- Flask
- Docker
- GitHub Actions (`actions/checkout@v3`, `docker/login-action@v2`)

## Project Structure

```
.
├── app.py                              # Flask application
├── requirements.txt                    # Python dependencies (flask)
├── Dockerfile                          # Container image definition
└── .github/workflows/docker-image.yml  # CI workflow: build and push the image
```

## Getting Started

### Run locally

```bash
pip install -r requirements.txt
python app.py
```

The app listens on port 5000: open http://localhost:5000.

### Run with Docker

```bash
docker build -t flask-app .
docker run -p 5000:5000 flask-app
```

## Continuous Integration

The workflow in `.github/workflows/docker-image.yml` runs on every push to `master`. It needs two repository secrets, configured under Settings > Secrets and variables > Actions:

| Secret            | Description               |
| ----------------- | ------------------------- |
| `DOCKER_USERNAME` | Your Docker Hub username  |
| `DOCKER_PASSWORD` | Your Docker Hub password or access token |

The workflow then:

1. Checks out the code
2. Logs in to Docker Hub with the secrets above
3. Builds the image as `<DOCKER_USERNAME>/GitHubActions:latest`
4. Pushes the image to Docker Hub

Note that Docker Hub repository names must be lowercase, so adjust the image name in the workflow if the build step rejects it.
