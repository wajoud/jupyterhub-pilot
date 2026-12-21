# Architecture

One Hub VM serves every team. Each team has its own worker VM. Notebooks run on the workers; the Hub only logs users in, starts and stops their servers, and routes their traffic.

![The browser reaches the Hub VM over HTTPS; the Hub starts each user's notebooks over SSH on their team's worker VM; workers send live metrics back](images/architecture.svg)

## The machines

**Hub VM** (always on)
- JupyterHub with Google login (or the shared-password test login), behind Caddy for HTTPS.
- `CustomSpawner` (`jupyterhub_pilot/spawner.py`) starts users' servers on workers over SSH (paramiko).
- A SQLite file, `/var/lib/jupyterhub/jupyterhub_pilot_state.db`, with:

| Table | What it holds |
|---|---|
| `team_mappings` | team → worker IP, SSH key and the worker's sudo user |
| `user_sessions` | each user's running server: worker IP, port, team, status |
| `user_limits` | per-user RAM/CPU limit and terminal switch, set on `/hub/limits` |
| `user_uids` | one Linux uid per user, the same on every worker (needed for shared homes) |
| `user_usage` | CPU and memory per user every 5 minutes, kept 15 days |

- Settings in `/opt/jupyterhub-pilot/`: `hub_settings.json`, `user_mapping.json` (the same team mapping, also the fallback if SQLite cannot be read) and the SSH key for the workers.
- Pages added to JupyterHub: `/hub/monitoring` (everyone), `/hub/limits` and `/hub/secrets` (admins), `/hub/monitoring/metrics` (Prometheus, with a token).

**Worker VM** (one per team)
- `jupyterhub-singleuser` for each user of the team, each under its own Linux account.
- The data packages (pandas, polars, DuckDB, scikit-learn, …), the AI magics and the code-suggestion extension.
- `metrics_agent.py`, a systemd service that sends the machine's and every user's numbers to the Hub every 2 seconds over a WebSocket.
- Optional `/etc/jupyterhub-pilot/config.json`: which model the AI magics use (see [AI magics](AI_MAGICS.md#llm-backend-configuration-configjson)).

## Teams are JupyterHub groups

A team is a JupyterHub group whose name is in `team_mappings`. `sudo jupyterhub-pilot add-worker <team> <ip>` on the Hub writes the team to `user_mapping.json`, copies it into SQLite and checks SSH. No Hub restart is needed. Then an admin creates the group with the same name in **Admin → Groups** and adds users.

A user in several teams picks one on the start page ("Which team?"). It decides the worker, the limit and the team folder. Without a choice, the first team by name is used.

## Starting a server

When a user clicks **Start My Server**, `CustomSpawner.start()`:

1. Finds the user's team. No team: the page says to ask an admin.
2. Looks up the team's worker in SQLite (`user_mapping.json` if SQLite fails).
3. Works out the RAM and CPU limit: the user's own (Limits page), else the team's (the group's properties), else `resource_limits` in `hub_settings.json` (`limits.py`).
4. If Vault is on, reads the team's secrets and then the user's own, which win (`vault_client.py`).
5. In a background thread, over SSH:
   - as the worker's sudo user, creates the Linux account if it is missing (name = the login name before `@`, uid from `user_uids`) and links the team folders;
   - as the user, picks a free port and starts `jupyterhub-singleuser` inside `systemd-run --user --scope` with `MemoryMax` and `CPUQuota`. The environment, secrets included, goes in through stdin, so `ps` never shows it to other users.
6. Writes the session to `user_sessions` and gives JupyterHub's proxy the worker's IP and port.

A notebook over its memory limit is stopped by the kernel's cgroup; nobody else on the worker notices.

## Stopping, checking and recovering

- `poll()` asks the worker over SSH whether the PID in `~/.jupyterhub-pilot-<user>.pid` is still `jupyterhub-singleuser`. It reads the worker from SQLite, so it works after a Hub restart: running servers are picked up again and users keep working.
- A worker that cannot be reached is given 5 minutes before its servers are marked stopped, so a network blip does not drop anyone.
- `stop()` sends SIGTERM, waits 5 seconds, then SIGKILL.
- The idle culler (`idle_cull` in `hub_settings.json`) stops servers unused for 3 hours. Files stay.
- Deleting a user in the Hub archives, deletes or keeps their home on the worker (`on_user_delete`).

## Monitoring

Each worker's metrics agent connects to `/hub/monitoring/ws` with the agent token. The Hub keeps the latest snapshot per worker in memory, stores per-user usage in `user_usage` every 5 minutes, and pushes every snapshot to the open monitoring pages over `/hub/monitoring/browser`. Admins see every worker; other users see only their own team's worker and their own row. The Limits and Secrets pages read the same snapshots to show which servers run and with what limit.

## AI in the notebook

The magics (`extension.py`) and code suggestions (`complete.py`) run inside each user's notebook server on the worker, not on the Hub. They call the model set in `config.json`: a local Ollama, any cloud model through LiteLLM, or an MCP server (`provider.py`). A cloud key reaches the notebook as an environment variable, best as a team secret from Vault.

## Upgrades

`sudo jupyterhub-pilot upgrade` on each machine installs the new package, then runs only the steps newer than the version in `/etc/jupyterhub-pilot/version` (`upgrade.py`). On the Hub it also warns about workers on an older version.
