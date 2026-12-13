# DevOps Quick Guide

Both projects use port 80. Run one at a time. Before Project 1, stop Apache: `sudo service apache2 stop`.

## 1. Installation (first time)

- **Project 1:** Docker Engine and Compose v2. The `jenkins/` folder is empty, so the stock Jenkins image lacks the Docker CLI and pipeline stages 2 to 5 fail until a custom image exists.
- **Project 2:** full steps in [moodle/INSTALLATION.md](moodle/INSTALLATION.md).

---

## 2. Configuration

- **Hostnames** (Nginx, port 80, in [nginx/default.conf](nginx/default.conf)): `jenkins.localhost`, `app.localhost`, `nexus.localhost`.
- **Ports** ([docker-compose.yaml](docker-compose.yaml)): Nexus UI 8081, Nexus registry 8082, app 3000, Jenkins agent 50000.
- **Jenkins credential ID:** `nexus-credentials`.
- **Moodle:** `http://localhost/moodle`, code in `/var/www/html/moodle`, data in `/var/moodledata`.
- Passwords are set during setup and are never stored in this repo.

---

## 3. Run Project 1

First time only:

```bash
docker compose up -d --no-deps nginx jenkins nexus
docker exec nexus cat /nexus-data/admin.password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

- **Nexus** (`http://nexus.localhost`): change the password, create a `docker (hosted)` repository on port 8082, and enable the Docker Bearer Token Realm.
- **Jenkins** (`http://jenkins.localhost`): finish the wizard, add the credential `nexus-credentials`, and create a Pipeline job `todo-app-cicd` from SCM using [Jenkinsfile](Jenkinsfile).

Every run: in Jenkins, open `todo-app-cicd` and click Build Now. Then check `http://app.localhost`.

---

## 4. Run Project 2

```bash
sudo service mysql start
sudo service apache2 start
```

Open `http://localhost/moodle`.

---

## 5. Useful commands

```bash
docker compose ps                              # Project 1 status
docker compose logs -f jenkins                 # logs (also nginx, nexus, app)
docker compose stop                            # stop Project 1
sudo service apache2 stop                      # stop Project 2
sudo service mysql stop
sudo tail -n 50 /var/log/apache2/error.log     # Apache/Moodle errors
```
