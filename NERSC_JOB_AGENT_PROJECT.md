# NERSC Job Management Agent Project

This note is a seed document for a separate project: a small, auditable agent/CLI
for managing NERSC jobs without relying on ad-hoc SSH sessions.

## Official NERSC Interface

NERSC provides the **Superfacility API (SF API)** for programmatic workflows:

- Main documentation: <https://docs.nersc.gov/services/sfapi/>
- Authentication: <https://docs.nersc.gov/services/sfapi/authentication/>
- Examples: <https://docs.nersc.gov/services/sfapi/examples/>
- API endpoint: <https://api.nersc.gov/api/v1.2/>

The SF API is intended for scripting NERSC workflows, including:

- checking system status,
- listing files,
- running commands on login nodes,
- submitting Slurm jobs,
- querying API task status,
- retrieving the Slurm job id associated with submitted jobs.

Useful endpoint families:

- `GET /status/perlmutter`
- `GET /utilities/ls/perlmutter/<path>`
- `POST /utilities/command/perlmutter`
- `POST /compute/jobs/perlmutter`
- `GET /tasks/<task_id>`

NERSC examples show Slurm job submission through:

```python
system = "perlmutter"
submit_script = "<path to script>"
r = session.post(
    "https://api.nersc.gov/api/v1.2/compute/jobs/" + system,
    data={"job": submit_script, "isPath": True},
)
```

The immediate response is an SF API task id. The actual Slurm job id is obtained
by querying the task later via `GET /tasks/<task_id>`.

## Authentication Model

Authenticated SF API calls require creating a **Superfacility API Client** in
Iris.

NERSC uses OIDC/OAuth2 client-credentials authentication. Their docs show
`authlib` with `PrivateKeyJWT`:

```python
from authlib.integrations.requests_client import OAuth2Session
from authlib.oauth2.rfc7523 import PrivateKeyJWT

token_url = "https://oidc.nersc.gov/c2id/token"
client_id = "<your client id>"
private_key = "<your private key>"

session = OAuth2Session(
    client_id,
    private_key,
    PrivateKeyJWT(token_url),
    grant_type="client_credentials",
    token_endpoint=token_url,
)
session.fetch_token()
```

Access tokens are short-lived. The agent should refresh tokens automatically.

## Security Principles

Do not give a general-purpose LLM raw long-lived credentials or private keys.

Recommended design:

- The NERSC agent is a normal local CLI/service.
- The CLI owns the SF API client id/private key.
- Credentials are stored in local secure storage or a protected config file.
- Codex or any LLM calls narrow CLI commands, not raw API credentials.
- Every command should print what it is about to do and write logs.
- Destructive actions, such as canceling jobs or deleting files, should require
  explicit flags.

Examples of safe LLM-facing commands:

```bash
nersc-agent queue --jobs 53016648,53005134
nersc-agent tail-job 53016648
nersc-agent repo-sync /global/cfs/cdirs/hadron/jaxQFT-o3-triv codex/o3-trivial
nersc-agent submit /global/cfs/cdirs/hadron/jaxQFT-o3-triv/runs/on/bundles/job.sbatch
```

## Project Goal

Build a generic job-management agent for NERSC first, but keep the abstraction
portable to other Slurm systems.

Core abstraction:

```text
Backend = sfapi | ssh
Scheduler = slurm
Storage = posix filesystem
Repo = git
```

SF API should be the primary backend for NERSC. SSH can remain a fallback backend
for clusters that do not provide an equivalent API.

## Proposed Repository Layout

```text
nersc-job-agent/
  AGENTS.md
  README.md
  pyproject.toml
  src/nersc_agent/
    __init__.py
    cli.py
    config.py
    logging.py
    auth.py
    sfapi.py
    models.py
    jobs.py
    files.py
    repo.py
    diagnostics.py
    backends/
      __init__.py
      base.py
      sfapi.py
      ssh.py
    workflows/
      __init__.py
      slurm_bundle.py
      repo_sync.py
      collect_results.py
      diagnose_job.py
  tests/
    test_parsers.py
    test_diagnostics.py
    test_slurm_scripts.py
  examples/
    o3_thmc_bundle.yaml
    repo_sync.yaml
```

## Initial CLI Surface

### Status

```bash
nersc-agent status perlmutter
```

Reports SF API status for Perlmutter and optionally NERSC center status.

### Queue

```bash
nersc-agent queue --user orginos
nersc-agent queue --jobs 53016648,53005134
nersc-agent queue --grep o3
```

Equivalent information to common `squeue` calls.

### Accounting

```bash
nersc-agent sacct --jobs 53016648,53005134
```

Reports state, elapsed time, exit code, and job name.

### Submit

```bash
nersc-agent submit /path/to/job.sbatch
```

Submits an existing Slurm script through SF API `POST /compute/jobs/perlmutter`.
Returns both SF API task id and Slurm job id after task completion.

### Tail Logs

```bash
nersc-agent tail-job 53016648
nersc-agent tail-file /global/cfs/cdirs/hadron/.../slurm/job.err --lines 80
```

Uses SF API file utilities or command execution to retrieve log tails.

### Repository Sync

```bash
nersc-agent repo-sync \
  /global/cfs/cdirs/hadron/jaxQFT-o3-triv \
  codex/o3-trivial
```

Performs:

```bash
git fetch origin <branch>
git merge --ff-only origin/<branch>
git status --short
```

It should refuse to proceed if tracked files are dirty unless `--stash` or
`--force-reset` is explicitly provided.

### Collect Results

```bash
nersc-agent collect \
  /global/cfs/cdirs/hadron/jaxQFT-o3-triv/runs/on/perlmutter_thmc_stepjit_bench \
  --patterns "*.json,*.out,*.err" \
  --dest ./docs/on/perlmutter/
```

Copies or archives result files for local analysis.

### Diagnose

```bash
nersc-agent diagnose 53016648
```

Fetches:

- Slurm state and exit code,
- Slurm stdout/stderr,
- task logs under likely run directories,
- recent JSON outputs if present.

Then classifies common failures:

- `TIMEOUT`,
- `CANCELLED`,
- `RESOURCE_EXHAUSTED`,
- GPU BFC allocator OOM,
- Python import error,
- missing file,
- Git dirty checkout,
- quota failure,
- scheduler rejection.

## O(3) Workflow Examples

### Submit Transformed-HMC Bundle

```bash
nersc-agent repo-sync \
  /global/cfs/cdirs/hadron/jaxQFT-o3-triv \
  codex/o3-trivial

nersc-agent submit \
  /global/cfs/cdirs/hadron/jaxQFT-o3-triv/runs/on/bundles/o3_thmc_stepjit_L32_L44_rerun/job.sbatch

nersc-agent queue --grep o3-thmc
```

### Diagnose Step-JIT Run

```bash
nersc-agent diagnose 53016648
```

Expected useful output:

```text
Job: 53016648
Name: o3-thmc-stepjit-rerun
State: <PENDING|RUNNING|COMPLETED|FAILED>
Elapsed: ...
ExitCode: ...
Detected logs:
  runs/on/bundles/o3_thmc_stepjit_L32_L44_rerun/slurm/...
  runs/on/perlmutter_thmc_stepjit_bench/L32_b1p4403_nmd32/slurm/thmc.out
  runs/on/perlmutter_thmc_stepjit_bench/L32_b1p4403_nmd32/slurm/thmc.err
Detected outputs:
  runs/on/perlmutter_thmc_stepjit_bench/L32_b1p4403_nmd32/results.json
Summary:
  L32: A=..., tau_chi=..., ms/traj=...
  L36: ...
```

## Implementation Milestones

### Milestone 1: Read-Only SF API Client

- Implement auth.
- Implement `/status/perlmutter`.
- Implement file listing.
- Implement task query.
- Add CLI commands:
  - `status`
  - `ls`
  - `task`

### Milestone 2: Job Monitoring

- Implement queue/accounting via safe login-node command execution or SF API job
  endpoints where available.
- Add:
  - `queue`
  - `sacct`
  - `tail-file`
  - `tail-job`

### Milestone 3: Job Submission

- Implement `submit`.
- Submit existing Slurm scripts only at first.
- Return SF API task id and Slurm job id.
- Store a local submission record as JSON.

### Milestone 4: Diagnostics

- Implement failure classifiers.
- Parse common logs:
  - Slurm `.out` and `.err`,
  - Python tracebacks,
  - JAX/XLA OOM messages,
  - missing import/path errors.
- Add `diagnose JOBID`.

### Milestone 5: Workflow Layer

- Add repo synchronization workflow.
- Add bundle submission workflow.
- Add result collection workflow.
- Add project-specific templates for O(3) and later other workflows.

## Configuration Sketch

```toml
[nersc]
system = "perlmutter"
api_base = "https://api.nersc.gov/api/v1.2"
token_url = "https://oidc.nersc.gov/c2id/token"

[auth]
client_id = "..."
private_key_path = "~/.config/nersc-agent/sfapi-client.pem"

[projects.jaxqft_o3]
repo = "/global/cfs/cdirs/hadron/jaxQFT-o3-triv"
branch = "codex/o3-trivial"
account = "hadron"
default_queue = "gpu_ss11"
```

## Agent-Oriented Guardrails

An `AGENTS.md` for the new project should include:

- Prefer SF API backend for NERSC.
- Never print secrets, private keys, or access tokens.
- Never delete remote files unless the user explicitly requests deletion.
- Never cancel jobs unless the user explicitly asks.
- Always report:
  - job id,
  - state,
  - run directory,
  - log paths,
  - output paths.
- Before submitting jobs, validate:
  - repo branch and Git status,
  - Slurm script exists,
  - account/QOS/partition are set,
  - expected output directory is writable.
- After submission, write a local JSON submission record.

## Why This Is Worth Doing

For the O(3) project, most friction came from:

- fragile SSH/proxy access,
- dirty remote checkouts,
- manual `scp` source-file drift,
- repeated status/log parsing,
- distinguishing real physics failures from script/import/queue failures.

A small SF-API-backed job agent would make this reproducible:

```bash
nersc-agent repo-sync jaxqft_o3
nersc-agent submit-bundle o3_thmc_L32_L44.yaml
nersc-agent watch 53016648
nersc-agent diagnose 53016648
nersc-agent collect 53016648
```

That is a good standalone project and should be generic enough to manage other
Slurm workflows after the NERSC backend is working.
