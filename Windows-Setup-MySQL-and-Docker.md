# Windows Setup: MySQL and Docker

Companion to
[MySQL Persistence Setup](https://github.com/se310-fairshare/fairshare/wiki/MySQL-Persistence-Setup),
which describes what this configures and the migration workflow that follows it.

This page covers the Windows-specific parts: installing MySQL 8.4, installing a Docker runtime for
the integration test, creating the local database, and setting the environment variables.

> Sections marked "to be written" need a Windows user to complete them, matching the structure of the
> [macOS page](https://github.com/se310-fairshare/fairshare/wiki/macOS-Setup-MySQL-and-Docker).

## One-time setup

### 1. Install MySQL 8.4

To be written: which installer to use, selecting version 8.4 rather than the default latest release,
whether `mysql` is placed on `PATH`, and the administrative sign-in that results.

### 2. Install a Docker runtime

To be written: Docker Desktop with the WSL 2 backend, and whether Testcontainers requires any
configuration beyond installing it.

### 3. Set environment variables

For the current session:

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/fairshare"
$env:SPRING_DATASOURCE_USERNAME = "fairshare_dev"
$env:SPRING_DATASOURCE_PASSWORD = "your-local-password"
```

Replace `your-local-password` with a password used only for local development, and use the same
value when creating the user in step 4.

To be written: how to persist these so that they survive a new terminal and are visible to IDE run
configurations.

### 4. Create the database and user

Sign in to MySQL as an administrative user, then:

```sql
CREATE DATABASE fairshare;
CREATE USER 'fairshare_dev'@'localhost' IDENTIFIED BY 'your-local-password';
GRANT ALL PRIVILEGES ON fairshare.* TO 'fairshare_dev'@'localhost';
FLUSH PRIVILEGES;
```

To be written: verifying that the new user can sign in with the same credentials the backend uses.

### 5. Verify the stack

Run the backend verification. Testcontainers starts a throwaway MySQL container and never uses the
local database or its credentials.

```powershell
Set-Location backend
.\mvnw.cmd --batch-mode clean verify
```

Expected: `BUILD SUCCESS` with no test failures or errors. The first run pulls the `mysql:8.4` image,
about 600 MB, and takes noticeably longer than later runs.

Run the application, which does use the local database through the environment variables:

```powershell
.\mvnw.cmd spring-boot:run
```

Expected log lines: `Database JDBC URL [jdbc:mysql://localhost:3306/fairshare]`,
`Tomcat started on port 8080`, and `Started FairShareApplication`. A 404 from `/` is expected unless
a root route has been implemented. Stop with Ctrl+C.

## Every dev session

To be written: what has to be started before the verification and the application, and whether
anything registers itself to start at login.

## Troubleshooting

To be written.
