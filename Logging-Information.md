# Supabase Logging (Backend)

Supabase in our backend runs inside Docker containers under the `ubuntu_vm` service. All logging is handled through Docker’s built‑in logging system, which means Supabase logs are printed directly to the terminal through **standard output** and **standard error**.

Each Supabase service (Development Tools, APIs, Database, Auth, Storage) writes log messages as it starts up, shuts down, or encounters errors. Docker automatically collects these logs, so no additional logging setup is required.

When Supabase is started using the **Supabase CLI** inside the `ubuntu_vm` container, logs include:

*   Startup messages for each Supabase service
*   Messages when containers are skipped or reused
*   Database restore messages
*   Errors related to networking, configuration, or missing resources

# How to View Supabase Logs

Logs can be viewed using Docker Compose commands from the `backend` directory.

To view **all logs**:

```bash
docker compose -f backend/docker-compose.yml logs
```

To **follow live logs for the ubuntu\_vm container**:

```bash
docker compose -f backend/docker-compose.yml logs -f ubuntu_vm
```

This is how Supabase errors and startup messages were checked during development and testing.

***

# Backend Integration Test

An integration test has been created to test the backend (using a bash script).

### Command to run the integration test:

```bash
chmod +x backend/tests/backend_init_test.sh
./backend/tests/backend_init_test.sh
```

### What the script does (steps):

1.  Stops and removes any existing backend containers to prevent conflicts.
2.  Removes all Supabase containers left over from previous runs.
3.  Starts backend services via Docker Compose.
4.  Restarts Supabase in the `ubuntu_vm` container to avoid conflicts between instances.
5.  Waits for each backend service to become accessible.
6.  Exits with an exception if a service is missing or unreachable.
7.  Cleans up all containers when finished.

***

# Stability, Error Visibility, and Safety (`docker-compose.yml`)

Backend containers are configured with:

```yaml
restart: unless-stopped
stop_grace_period:
depends_on:
```

These settings improve stability and reduce silent failures:

*   **restart: unless-stopped** ensures containers automatically restart if they crash.
*   **stop\_grace\_period** helps ensure clean shutdowns.
*   **depends\_on** enforces correct startup order between services.

These options help ensure reliable behavior throughout the entire backend process.
