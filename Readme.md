# Jenkins Docker Nexus CI/CD Pipeline

End-to-end CI/CD pipeline using Jenkins, Docker, Nexus Repository, Docker Compose, and Nginx reverse proxy.

## Services

| Service | URL / Port | Purpose |
|---------|------------|---------|
| Nginx | `80` | Reverse proxy |
| Jenkins | `http://jenkins.localhost`, agent port `50000` | CI/CD server |
| Nexus | `http://nexus.localhost`, port `8081` | UI and API |
| Nexus Docker registry | `localhost:8082` | Image registry |
| App | `http://app.localhost`, port `3000` | Todo app |

## Prerequisites

- Docker and Docker Compose v2
- Jenkins image needs the Docker CLI and Compose plugin, because stages 2 to 5 call `docker`. The `jenkins/` directory is empty in this repo, so this setup is not yet in version control.

## Setup

1. Start the stack:

   ```bash
   docker compose up -d
   ```

2. Open Nexus at `http://nexus.localhost`. Get the initial admin password from the `nexus_data` volume, then create a Docker hosted repository listening on port `8082`.
3. Open Jenkins at `http://jenkins.localhost` and complete the setup wizard.
4. Add a username/password credential with ID `nexus-credentials` (user `admin`, your Nexus password).
5. Create a Pipeline job named `todo-app-cicd`, using "Pipeline script from SCM" with this repository and `Jenkinsfile`.

## Deployment

Each run of the `todo-app-cicd` job executes the `Jenkinsfile` stages:

1. **Checkout:** checks out the repository and sets `IMAGE_TAG` to `1.0.${BUILD_NUMBER}`.
2. **Build:** builds `localhost:8082/todo-app:<tag>` from `app/`.
3. **Push:** logs in to Nexus with `nexus-credentials` and pushes the image.
4. **Deploy:** pulls and runs the `app` service with `docker compose up -d app`.
5. **Verify:** checks that the app responds on port `3000` inside the `app` container.

The `docker logout` post step runs on every build.

## Verify

```bash
docker compose ps
curl -I http://app.localhost
```

## Notes

- Image tags come from the Jenkins build number, not from `app/package.json`.
- The `app` service pulls its image from Nexus, so the image must exist in the registry before stage 4 runs.