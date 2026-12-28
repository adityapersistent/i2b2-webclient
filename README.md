# i2b2v2 Web Client Refresh

The i2b2v2 Web Client is a web based client that is installed on a web server. This client can be accessed by an authorized user who has access to a web browser. 

This web client version eliminates usage of YUI, uses the latest versions of JQuery, Bootstrap 5 and Golden-Layout libraries.

# i2b2 Webclient Login Smoke Test: Execution Guide

## 1. Overview

This guide explains how to run and verify the i2b2 Webclient login smoke test. The test opens the Webclient, waits for the Login button, clicks it, and checks whether the **Run** button becomes visible. A browser alert is treated as a login failure.

**Scope:** One Selenium-based login smoke test is present in the supplied source. It checks the login UI outcome, not the correctness of individual backend services or database queries.

## 2. Prerequisites

### Automated execution (GitHub Actions)

- Access to the repository and permission to run GitHub Actions workflows, including `workflow_dispatch` where enabled.
- The workflow uses GitHub-hosted `ubuntu-latest` runners and Docker.
- Access to the public `i2b2/i2b2-docker` repository and the required Docker images.
- The workflow's `dev` GitHub environment must allow the jobs to run.
- Docker Hub secrets are **optional for building the Webclient image**. When configured, `DOCKER_HOST` and `DOCKER_LOGIN_TOKEN` are used for registry authentication; `DOCKER_REPO` customizes the repository. Other stack images must still be obtainable.

### Manual execution (Docker)

- Docker with permission to run containers and access the Docker network.
- An already deployed, functioning i2b2 stack, with Webclient reachable from the test runner at `http://i2b2-webclient/webclient/`.
- A Docker network named `i2b2-net` that connects the test runner to the Webclient.
- The Selenium runner image `i2b2dev/i2b2:webclient_test_runner_v1` (or a compatible locally built runner image). The supplied runner Dockerfile is available at `ui-tests/Dockerfile`.

**Versions confirmed from supplied files:** Webclient Dockerfile base image `ubuntu:24.04`; GitHub Actions `actions/checkout@v4`, `actions/upload-artifact@v4`, `actions/download-artifact@v4`, and `docker/login-action@v3`. The supplied `ui-tests/Dockerfile` uses `python:3.12-slim` and installs `chromium` and `chromium-driver` using apt. `ui-tests/requirements.txt` lists `selenium` and `pytest` without version pins. Exact Chromium, ChromeDriver, Selenium and pytest versions are **not specified**. The prebuilt runner image contents have **not been independently verified**.

## 3. Project Structure

The relevant paths supplied are:

```text
i2b2-webclient/
├── ui-tests/tests/login/
│   ├── login_utils.py             # Browser setup, URL, selectors, polling and assertions
│   └── test_smoke_login.py        # Executable login smoke test
├── .github/workflows/build-image.yml # Build, deploy, test and cleanup workflow
├── ui-tests/Dockerfile            # Python/Selenium Chromium runner image
├── ui-tests/requirements.txt      # selenium and pytest dependencies
├── docker/
│   ├── create_docker_image.sh     # Build, export and optionally push Webclient image
│   ├── Dockerfile                 # Webclient Apache/PHP image
│   ├── i2b2_proxy.conf           # Apache proxy to Core Server
│   ├── run-httpd.sh               # Starts Apache in foreground
│   └── prescript.sh               # Auxiliary script, not invoked by shown startup
├── i2b2_config_domains.json      # Required by image-build script
└── proxy.php                     # Required by image-build script
```

The GitHub Actions workflow is located at `.github/workflows/build-image.yml`.

The workflow also checks out `i2b2/i2b2-docker` and runs Compose from its `pg/` directory. That repository's Compose file was not supplied for review.

## 4. Configuration

### Application address and test behavior

`ui-tests/tests/login/login_utils.py` defines these constants:

```python
WEBCLIENT_URL = "http://i2b2-webclient/webclient/"
PAGE_LOAD_TIMEOUT = 20
LOGIN_RESULT_TIMEOUT = 20
POLL_INTERVAL = 1
```

The login selector is `.login-button`; the successful-login selector is `.button-run`. The test starts headless Chrome with `--headless`, `--no-sandbox` and `--disable-dev-shm-usage`.

**These are Python constants, not environment variables.** To target a different URL or change timeouts, edit `login_utils.py` before running. The hostname `i2b2-webclient` must resolve from the runner container, typically through the shared Docker network. No username or password is configured in the supplied test code; the test clicks the UI Login button as presented.

### Webclient proxy configuration

`docker/i2b2_proxy.conf` forwards `/i2b2/` to `http://i2b2-core-server:8080/i2b2/` using Apache `ProxyPass` and `ProxyPassReverse`. The Webclient Dockerfile uses Ubuntu 24.04 with Apache/PHP, exposes ports 80 and 443, and runs `docker/run-httpd.sh` to start Apache in the foreground. Its `APP_IP` build argument defaults to `localhost`, but the supplied login test does not read it. The auxiliary `docker/prescript.sh` is present but is not invoked by the active startup script.

### Workflow inputs and image settings

| Setting | Source/default | Purpose |
|---|---|---|
| `core_server_image_branch` | Manual dispatch input, `master` | Core Server image tag suffix |
| `database_image_branch` | Manual dispatch input, `master` | PostgreSQL data image tag suffix |
| `CORE_SERVER_BRANCH` | Input or `master` | Used to construct Core Server image reference |
| `DATABASE_BRANCH` | Input or `master` | Used to construct database image reference |
| `DOCKER_USERNAME` | `DOCKER_HOST` secret or `localuser` | Image namespace |
| `DOCKER_REPOSITORY` | `DOCKER_REPO` secret or `i2b2` | Image repository |
| `TEST_RUNNER_IMAGE` | Secret or `i2b2dev/i2b2:webclient_test_runner_v1` | Selenium runner image |
| `HAS_SECRETS` | Derived from presence of `DOCKER_LOGIN_TOKEN` | Controls registry push and Compose image substitutions |

Never paste tokens into source files or logs. Use repository/environment secrets for sensitive values.

### Build a local Selenium test-runner image (optional)

The repository includes `ui-tests/Dockerfile`, which installs Python 3.12, Chromium, Chromium Driver and the Python packages in `ui-tests/requirements.txt`. From the **repository root**, build it with:

```bash
docker build -t i2b2-webclient-test-runner:local -f ui-tests/Dockerfile ui-tests
```

This is a direct Docker build command based on the supplied Dockerfile, not a command present in the CI workflow. To use the image for local execution, replace `i2b2dev/i2b2:webclient_test_runner_v1` in the manual `docker run` command with `i2b2-webclient-test-runner:local`. `pytest` is installed but the workflow executes the script directly using `python`, not pytest.

### Webclient image build configuration

From the `docker/` directory, `create_docker_image.sh`:

1. Checks that `i2b2_config_domains.json` and `proxy.php` exist at the repository root.
2. Replaces service host references with `i2b2-core-server:8080` in those files.
3. Builds the Webclient image using `docker/Dockerfile`.
4. Saves `i2b2-webclient.tar` at the repository root.
5. Pushes the image only when `HAS_SECRETS=true`.

**Caution:** The script edits the two configuration files in place. Review or restore changes before committing. Its image tag converts `/` in branch names to `-`.

## 5. How to Run the Test Cases

### Option A: GitHub Actions (recommended for repeatable execution)

1. Open the repository's **Actions** tab.
2. Select the workflow named **Docker Image Build Pipeline**.
3. Choose **Run workflow** if manual dispatch is available.
4. Select the branch and optionally set `core_server_image_branch` and `database_image_branch` (both default to `master`).
5. Start the run and inspect the **Build i2b2-webclient image** job followed by **UI Smoke Test**.
6. Expand **Execute Selenium smoke tests** and look for `Smoke test passed`. Confirm that the job completed successfully.

The workflow also runs on pushes to all branches (`'**'`). It builds and exports the Webclient image, uploads it as the `i2b2-webclient-image` artifact (one-day retention), downloads and loads the image in the UI job, checks out `i2b2/i2b2-docker`, starts the PostgreSQL stack, waits 100 seconds, runs the test, and tears the stack down.

### Option B: Manual test against an already running Docker stack

Run from the **`i2b2-webclient` repository root**:

```bash
docker run --rm \
  --network i2b2-net \
  -v "$(pwd)/ui-tests/tests/login:/tests" \
  i2b2dev/i2b2:webclient_test_runner_v1 \
  python /tests/test_smoke_login.py
```

Before executing, ensure the Webclient container is reachable on `i2b2-net` by the hostname `i2b2-webclient`. The command mounts the two Python files into `/tests`, executes the single test, and removes the runner container afterward.

To reproduce the workflow's **test execution step** from a GitHub Actions workspace, its command is:

```bash
docker run --rm \
  --network i2b2-net \
  -v "${{ github.workspace }}/i2b2-webclient/ui-tests/tests/login:/tests" \
  "${TEST_RUNNER_IMAGE}" \
  python /tests/test_smoke_login.py
```

The `${{ github.workspace }}` expression is **GitHub Actions syntax**, not a local shell variable. Use the first command for local execution.

### Optional: Build the Webclient image manually

From the repository's `docker/` directory:

```bash
bash create_docker_image.sh master
```

This produces the tagged image `localuser/i2b2:i2b2-webclient_master` with the script defaults and exports `i2b2-webclient.tar` to the repository root. It does **not** deploy the application stack. The CI workflow runs `docker compose up -d` from `i2b2-docker/pg` after replacing the Webclient image reference. For a separate manual deployment, the external `i2b2-docker/pg/docker-compose.yml` and related files must be checked before asserting equivalent network or image configuration.

### Individual tests versus all tests

Only one executable test is shown: `test_smoke_login.py`. Running it is both the individual-test procedure and the complete test execution supported by the supplied workflow. There is no demonstrated pytest/unittest discovery or multi-test suite command.

## 6. Test Execution Flow

1. Create a headless Chrome WebDriver.
2. Navigate to `http://i2b2-webclient/webclient/`.
3. Wait up to 20 seconds for `.login-button` to become clickable.
4. Click the Login button.
5. For up to 20 seconds, poll once per second:
   - If a browser alert appears, fail with its text.
   - If `.button-run` is visible, report login success.
6. If neither condition occurs before timeout, fail.
7. Close the browser in the `finally` block, regardless of outcome.

```text
Open Webclient → Wait for Login button → Click Login
                                         ↓
                              Check alert / Run button
                                ↙       ↓        ↘
                            Alert    Run shown   Timeout
                             Fail      Pass        Fail
                                         ↓
                                   Close browser
```

## 7. Expected Results

**Successful run:** The test prints the following messages (illustrative sequence directly from the supplied print statements):

```text
Opening webclient...
Waiting for login button...
Clicking login button...
Waiting for login result...
Run button detected
Login successful
Smoke test passed
```

A successful script execution exits normally, so the Docker and GitHub Actions steps should succeed.

**Failed run:** The script raises an exception and the container command exits unsuccessfully. Examples of failure conditions include:

- Unable to reach the Webclient: `Unable to access webclient (...)`.
- Login alert: `Login failed: <alert text>`.
- No login result after 20 seconds: `Timed out after 20 seconds waiting for login result.`
- Login button not clickable within 20 seconds: Selenium wait timeout.

These are code-derived examples, **not captured output from an actual execution**.

## 8. Logs and Reports

- **GitHub Actions:** Open the workflow run → **UI Smoke Test** → **Execute Selenium smoke tests** to view test output and Python tracebacks.
- **Deployment logs on failure:** The workflow runs `docker compose logs` from `i2b2-docker/pg` when a job step fails. Inspect the **Collect Docker logs** step.
- **Image artifact:** `i2b2-webclient-image` is a Docker image archive, **not a test report**, and is retained for one day.
- **Local execution:** Output appears in the terminal running `docker run`. The `--rm` option removes the test container after execution.

No JUnit XML, HTML report, screenshot capture, or persistent Selenium log/report directory is configured in the supplied files. No sample CI run or actual report was provided. Save terminal or Actions logs externally if retention is required.

## 9. Troubleshooting

| Symptom | Likely cause or check | Recommended action |
|---|---|---|
| `Unable to access webclient` | Hostname, network or service not reachable | Confirm stack is running, runner joins `i2b2-net`, and `i2b2-webclient` resolves inside that network. |
| Login button wait times out | UI did not load or `.login-button` is not clickable | Inspect Webclient startup and browser-facing page; verify selector against deployed version. |
| `Login failed: ...` | Application raised a browser alert | Read the alert text in test output; inspect Webclient and Core Server logs. |
| Login result times out | `.button-run` never became visible | Verify backend readiness, authentication behavior and expected UI selector; inspect Compose logs. |
| WebDriver startup fails | Missing/incompatible browser or driver in runner image | Confirm the selected `TEST_RUNNER_IMAGE` includes Python, Selenium, Chrome/Chromium and compatible WebDriver. |
| Docker network error | `i2b2-net` does not exist or is inaccessible | Start the intended Compose stack and verify its network name before running the test. |
| Docker image pull fails | Image unavailable or registry access denied | Verify image tags and registry access; configure permitted credentials via GitHub secrets if required. |
| Build fails at file checks | Missing `i2b2_config_domains.json` or `proxy.php` | Confirm both exist at the repository root. |
| Stack starts but test fails | Fixed 100-second startup wait may be insufficient | Inspect service readiness and Compose logs; do not treat the fixed delay as a health check. |

For CI failures, begin with the **first failing step** and its error output. The workflow's `Collect Docker logs` step may provide service-level diagnostics, and `Stop i2b2 application` executes regardless of success or failure (`docker compose down -v`, which also removes Compose-managed volumes).

## Verification Notes and Limitations

This document is based on the complete ten-file PR #148 diff supplied in chat, including `.github/workflows/build-image.yml`, both Dockerfiles, the test requirements, Webclient build and startup scripts, Apache proxy configuration, and both Python test files. The supplied code was **reviewed, not executed**.

The following could not be verified from those excerpts:

- Contents and compatibility of the published `i2b2dev/i2b2:webclient_test_runner_v1` image (the local build recipe is available).
- Contents of `i2b2-docker/pg/docker-compose.yml`, network naming, and full local deployment procedure.
- Exact installed Selenium, pytest, Chromium and ChromeDriver versions (Python base image is 3.12).
- Real execution logs, report artifacts, or observed pass/fail results.

**Source formatting note:** The diff was pasted into chat with indentation flattened in places. Validate the checked-in YAML and Python syntax before execution. The source shows no completed test run, so expected output is illustrative.
