# Jenkins Docker Nexus CI/CD Pipeline

End-to-end CI/CD pipeline using Jenkins, Docker, Nexus Repository, Docker Compose, and Nginx reverse proxy.

## Overview

A Node.js todo app is built into a Docker image by a Jenkins pipeline, pushed to a Nexus Docker registry, and deployed with Docker Compose. Nginx routes browser traffic to the services.

Repository layout:

- `app/`: the todo app and its `Dockerfile`
- `Jenkinsfile`: the 5-stage pipeline
- `docker-compose.yaml`: services, network, and volumes
- `nginx/default.conf`: reverse proxy configuration
- `moodle/`: Moodle installation notes (installed directly on the host, not part of this stack)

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

1. Start Nginx, Jenkins, and Nexus. The `app` service is not started yet, because its image only exists after the first pipeline run:

   ```bash
   docker compose up -d --no-deps nginx jenkins nexus
   ```

2. **Nexus:** get the initial admin password, then open `http://nexus.localhost` and log in:

   ```bash
   docker exec nexus cat /nexus-data/admin.password
   ```

   - Change the admin password.
   - Under Server administration > Repositories, create a `docker (hosted)` repository with HTTP port `8082`.
   - Under Security > Realms, enable the Docker Bearer Token Realm, so `docker login` works.

3. **Jenkins:** get the initial admin password, then open `http://jenkins.localhost`, and complete the setup wizard with the suggested plugins:

   ```bash
   docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```

4. **Credential:** under Manage Jenkins > Credentials, add a Username with password credential with ID `nexus-credentials` (user `admin`, your Nexus password).
5. **Job:** create a Pipeline item named `todo-app-cicd`, using "Pipeline script from SCM" with this repository and script path `Jenkinsfile`.

## Deployment

Each run of the `todo-app-cicd` job executes the `Jenkinsfile` stages:

1. **Checkout:** checks out the repository and sets `IMAGE_TAG` to `1.0.${BUILD_NUMBER}`.
2. **Build:** builds `localhost:8082/todo-app:<tag>` from `app/`.
3. **Push:** logs in to Nexus with `nexus-credentials` and pushes the image.
4. **Deploy:** pulls and runs the `app` service with `docker compose up -d app`.
5. **Verify:** checks that the app responds on port `3000` inside the `app` container.

The `docker logout` post step runs on every build.

### Quick run

```bash
docker compose up -d --no-deps nginx jenkins nexus   # once, if not already running
# In Jenkins, open todo-app-cicd and click "Build Now"
docker compose ps                          # check that app is running
```

## Verify

```bash
docker compose ps
curl -I http://app.localhost
```

## Notes

- Image tags come from the Jenkins build number, not from `app/package.json`.
- The `app` service pulls its image from Nexus, so the image must exist in the registry before stage 4 runs.
- The stock `jenkins/jenkins:lts-jdk17` image has no Docker CLI or Compose plugin. Stages 2 to 5 fail until a custom Jenkins image with both is used (the `jenkins/` directory is still empty).
- Docker accepts `localhost:8082` over HTTP without TLS, so no insecure-registry setting is needed on the host.