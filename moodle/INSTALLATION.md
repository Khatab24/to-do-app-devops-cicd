# Moodle Installation on Ubuntu 20.04

Reference guide: [Step-by-step Installation Guide for Ubuntu (Moodle 4.3 docs)](https://docs.moodle.org/403/en/Step-by-step_Installation_Guide_for_Ubuntu)

## Summary

Moodle 4.0.12 is installed on Ubuntu 20.04 with Apache 2.4.41, PHP 7.4.3, and MySQL 8.0.42. It is served at `http://localhost/moodle`, with code in `/var/www/html/moodle`, data in `/var/moodledata`, and the database `moodle` owned by `moodledude`.

Setup: install packages (Steps 2 and 3), download Moodle (Step 4), copy the code and create the data directory (Step 5), create the database (Step 6), and run the web installer (Step 7).

Run and deployment (short):

1. Start the services: `sudo service mysql start` and `sudo service apache2 start`.
2. Open `http://localhost/moodle`. Log in as the administrator at `http://localhost/moodle/login/index.php`.
3. Stop Apache when finished: `sudo service apache2 stop`.

Deployment: the code is served by Apache from `/var/www/html/moodle`. After any configuration change, reload Apache with `sudo service apache2 restart`. Keep the web root at 0755 (`sudo chmod -R 0755 /var/www/html/moodle`), except during an install or upgrade that needs write access.

Moodle 4.0 no longer receives security updates. For a supported deployment, use Moodle 4.5 LTS with PHP 8.2.

## Environment

| Component | Version |
|-----------|---------|
| OS | Ubuntu 20.04.6 LTS (focal) |
| Web server | Apache 2.4.41 |
| PHP | 7.4.3 (7.4.3-4ubuntu2.29), Ubuntu repository |
| Database | MySQL 8.0.42 |
| Moodle | 4.0.12 (branch `MOODLE_400_STABLE`, build 20231211) |

Compatibility: Moodle 4.0 supports PHP 7.4 and MySQL 8.0, so the guide's PHP 7.4 setup matches this Moodle version.
Note: Moodle 4.0 is no longer supported with security updates. It is used here because the guide targets it. For a supported version, use Moodle 4.5 LTS with PHP 8.2.

Passwords are not stored in this file. Replace `<DB_PASSWORD>` with the database password you choose, and keep it in a password manager.

---

## Step 1: Ubuntu

Ubuntu 20.04.6 LTS is already installed.

---

## Step 2: Install Apache, MySQL, PHP

```bash
sudo add-apt-repository -y ppa:ondrej/php   # added; PHP 7.4 from the Ubuntu repository is used
sudo apt update
sudo apt install apache2 mysql-client mysql-server php7.4 libapache2-mod-php
```

Notes:
- The ondrej PPA was added, but PHP 7.4 from the Ubuntu repository is what is installed. Do not run `apt purge 'php7.4*'`.
- Ubuntu 20.04 installs PHP 8 by default, so always name `php7.4` explicitly.

---

## Step 3: Additional software

```bash
sudo apt install graphviz aspell ghostscript clamav php7.4-pspell php7.4-curl php7.4-gd php7.4-intl php7.4-mysql php7.4-xml php7.4-xmlrpc php7.4-ldap php7.4-zip php7.4-soap php7.4-mbstring
sudo service apache2 restart
sudo apt install git
```

Verification:

```bash
php -v
php -m | grep -E 'intl|soap|xmlrpc|zip|mysqli|gd|ldap|pspell|mbstring|curl|xml'
```

Result: PHP 7.4.3 is active, and all required extensions are listed (curl, gd, intl, ldap, mbstring, mysqli, pspell, soap, xml, xmlrpc, zip).

---

## Step 4: Download Moodle

The guide's `git://git.moodle.org/moodle.git` command was interrupted with Ctrl+C. The GitHub mirror was used instead, and the branch is selected at clone time, which replaces the guide's `branch --track` and `checkout` steps:

```bash
cd /opt
sudo git clone -b MOODLE_400_STABLE --depth 1 https://github.com/moodle/moodle.git
```

Notes:
- The first attempt failed with `remote end hung up unexpectedly` and `index-pack failed`. The second attempt succeeded (62.27 MiB).
- Result: `/opt/moodle/version.php` reports `$release = '4.0.12 (Build: 20231211)'`.

---

## Step 5: Copy to the web root and create the data directory

```bash
sudo cp -R /opt/moodle /var/www/html/
sudo mkdir /var/moodledata
sudo chown -R www-data /var/moodledata
sudo chmod -R 777 /var/moodledata
sudo chmod -R 0755 /var/www/html/moodle
```

Result: `/var/www/html/moodle` exists, and `/var/moodledata` is owned by `www-data`.

---

## Step 6: MySQL setup

### 6.1 Secure the installation

```bash
sudo mysql_secure_installation
```

Answers given:

| Prompt | Answer |
|--------|--------|
| VALIDATE PASSWORD component | No |
| Root uses auth_socket (no root password set) | Skipped by default |
| Remove anonymous users | Y |
| Disallow root login remotely | No |
| Remove test database | No |
| Reload privilege tables | Y |

### 6.2 Create the Moodle database and user

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodledude'@'localhost' IDENTIFIED BY '<DB_PASSWORD>';
GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,CREATE TEMPORARY TABLES,DROP,INDEX,ALTER ON moodle.* TO 'moodledude'@'localhost';
quit;
```

Result: database `moodle` (utf8mb4) and user `moodledude` created, with the guide's privileges.

Notes:
- The guide's `innodb_file_format` and `default_storage_engine` settings are not needed for MySQL 8.0, so they were skipped.
- The guide's `SELECT password(...)` step is for MySQL 5.6 and is not needed for MySQL 8.0.

---

## Step 7: Web installer (completed)

### 7.1 Make the web root writable

The installer must create `config.php`. The web root was returned to 0755 before the installer ran, so it must be made writable again:

```bash
sudo chmod -R 777 /var/www/html/moodle
```

### 7.2 Run the installer

Open `http://localhost/moodle` and enter:

| Prompt | Value |
|--------|-------|
| Data directory | /var/moodledata |
| Database type | mysqli |
| Host server | localhost |
| Database | moodle |
| User | moodledude |
| Password | `<DB_PASSWORD>` |
| Table prefix | mdl_ |

Then pass the environment checks, follow the prompts, and create the site administrator account. Save its username and password.

### 7.3 Lock the permissions again

```bash
sudo chmod -R 0755 /var/www/html/moodle
```

Current status: the installation is complete. Confirm the administrator login at `http://localhost/moodle/login/index.php`. Apache and MySQL are both active.

---

## Post-install (from the guide)

1. System paths: Site administration > Server > System paths
   - Path to du: /usr/bin/du
   - Path to aspell: /usr/bin/aspell
   - Path to dot: /usr/bin/dot
2. Optional ClamAV:
   ```bash
   sudo mkdir /var/quarantine
   sudo chown -R www-data /var/quarantine
   ```
   Then enable ClamAV under Site administration > Plugins > Antivirus plugins, with clamscan at /usr/bin/clamscan and quarantine at /var/quarantine.
3. OPcache: the guide's path `/etc/php7/apache2/conf.d/05-opcache.ini` is wrong for Ubuntu 20.04. Use `/etc/php/7.4/apache2/conf.d/05-opcache.ini`, then run `sudo service apache2 restart`.
4. Verify that `$CFG->wwwroot` in `/var/www/html/moodle/config.php` is `http://localhost/moodle`.

---

## Troubleshooting log

| Issue | Cause | Fix |
|-------|-------|-----|
| `git clone git://git.moodle.org/moodle.git` hung | Unauthenticated git protocol was too slow or blocked | Interrupted, then used the GitHub HTTPS mirror |
| `remote end hung up unexpectedly` on first GitHub clone | Network interruption | Re-ran the same clone command; it succeeded |
| Installer cannot create `config.php` | Web root set to 0755 before the installer | Set it to 777 for the installer (step 7.1), then back to 0755 |
| Data directory `/var/www/moodledata` rejected | Installer default path is under `/var/www`, which is not writable | Use `/var/moodledata` |
| Database access denied for `moodleuser` | Installer default user name was used | Use `moodledude` |
