# FirePhenix Server Ansible

Dedicated Ansible project for rebuilding the existing FirePhenix server as a hardened Debian 13 host running the application stack via Docker and pulling images from the self-hosted registry.

## Scope

- Harden a fresh Debian 13 host with SSH key-only access, UFW, sysctl tuning, unattended upgrades (Debian, Docker and CrowdSec, with an automatic 05:00 reboot when one is required), and a non-root admin user
- Install Docker Engine and Docker Compose plugin
- Install host-level Nginx with CrowdSec protection and no GeoIP blocking
- Deploy the FirePhenix Docker stack behind host Nginx
- Restore MariaDB and TeamSpeak data from a pre-wipe backup archive
- Provide repeatable maintenance for OS packages, Docker images, Nginx, and CrowdSec

## Architecture

The new server uses host Nginx as the public edge:

- `firephenix.de` -> Nginx -> `127.0.0.1:18080` website container
- `firephenix.de/api/*` -> Nginx -> `127.0.0.1:5000` backend container
- `lukas-roth.dev` -> Nginx -> `127.0.0.1:8081` portfolio container

The Docker stack contains:

- MariaDB
- Valkey
- TeamSpeak 3
- FirePhenix backend
- FirePhenix bot
- FirePhenix website
- Portfolio

TeamSpeak is restored into a Docker bind mount from backup and then started as a Docker service. The bot connects to the `teamspeak` service on the internal Docker network.

The TeamSpeak backup and restore format has been verified on the dev server with a temporary `teamspeak:3.13` container using the real backup archive.

## Community game server

The community game server is a VM at home (`gameserver_vm` in homeserver-ansible).
Players connect to this VPS, and the `gameserver_tunnel` role forwards them through
a WireGuard tunnel that the VM opens from home:

- The ports come from the recipes in the `firephenix-gameserver-catalog` checkout
  next to this repo. Run `ansible-playbook playbooks/gameserver.yml` again after
  adding a recipe with a new port.
- The firewall in front of the server (Hetzner Cloud Console, not managed here) must
  allow udp/51820 and every game port too, otherwise nothing arrives.
- Games see the player's real address. CrowdSec bans apply to them too.
- The VM can only answer players and log in to Steam, because Steam publishes the
  address a game server logs in from and the home address must stay private. The
  allowed networks are Valve's (`gameserver_tunnel_steam_networks`). It cannot open
  connections to this server, its containers or, through it, anything else.
- After a restart of this server, players can connect again within about two and a
  half minutes, once the VM dials in anew.

Routine maintenance does not touch the tunnel.

## Project Structure

```text
firephenix-server-ansible/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   └── group_vars/
│       ├── all.yml
│       └── firephenix/
│           ├── main.yml
│           └── secrets.yml
├── playbooks/
│   ├── creation.yml
│   ├── gameserver.yml
│   └── maintenance.yml
├── requirements.txt
├── requirements.yml
├── scripts/
│   └── backup_firephenix.sh
└── roles/
    ├── auto_updates/
    ├── base_server/
    ├── ci_deploy_user/
    ├── docker_host/
    ├── firephenix_stack/
    ├── gameserver_tunnel/
    ├── nginx_edge/
    ├── restore_backup/
    └── teamspeak_restore/
```

## Prerequisites

1. You run the backup script on the current server and copy the resulting archive off-box.
2. You manually reinstall the same server with Debian 13.
3. The registry is already reachable at `registry.lukas-roth.dev`.
4. DNS stays pointed at the same VPS IP, so no DNS cutover is required.

The homeserver proxy only answers the VPS's own address and requires an mTLS client certificate, which the `docker_host` role installs under `/etc/docker/certs.d/` (issued with `scripts/mtls.sh` in homeserver-ansible).

The VPS must resolve `registry.lukas-roth.dev` to an address it can actually reach. If public DNS points that name to a private LAN IP such as `192.168.47.12`, Docker pulls from the VPS will time out. Prefer fixing public DNS to point the registry name at the public homeserver endpoint, with LAN-only DNS overrides handled inside the home network.

If you need a temporary Ansible-managed override, set:

```yaml
firephenix_registry_public_ip_override: "your.public.home.ip"
```

Only set `firephenix_registry_allow_private_dns: true` if the VPS can route to that private address.

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

## Secrets

Nothing secret is stored in this repository. Every credential is fetched at
run time from Proton Pass through [pass-cli](https://protonpass.github.io/pass-cli/)
and the `community.general.proton_pass` lookup (community.general 14.0.0 or
later, which works with pass-cli 2.3+ and reads custom item fields). The lookups
are listed in `inventory/group_vars/firephenix/secrets.yml`. SSH keys come
from the Proton Pass SSH agent, so no private key sits on the controller.

The controller setup (pass-cli, `pass-cli login`, the agent service) is the
same as in homeserver-ansible; see its README. Every playbook starts with
`playbooks/tasks/secrets_preflight.yml`, which fails early if the session or
the agent socket is missing.

### Layout in Proton Pass

All items live in the `Server` vault, sorted into folders. pass-cli looks
items up by exact (case-sensitive) title across the whole vault and cannot
address folders, so the titles used below must stay unique within `Server`.

| Folder       | Item                      | Fields                                              |
|--------------|---------------------------|-----------------------------------------------------|
| `homeserver` | `gameserver-tunnel`      | `vps_private_key`, `vm_public_key` (shared with homeserver-ansible) |
| `homeserver` | `gameserver-website`     | `agent_token` (shared with homeserver-ansible)      |
| `homeserver` | `registry` (Login)        | `password` (shared with the homeserver registry)    |
| `firephenix` | `registry-client-cert`    | `cert_b64`, `key_b64` (mTLS cert for the registry)  |
| `firephenix` | `mariadb`                 | `root_password`, `password`                         |
| `firephenix` | `backend`                 | `secret_key`, `openrouter_api_key`, `vpnapi_api_key`|
| `firephenix` | `discord`                 | `bot_token`                                         |
| `firephenix` | `teamspeak`               | `query_password` (serveradmin, enforced on start)   |
| `firephenix` | `valkey`                  | `backend`, `bot`, `ttt`, `limiter`, `health`        |
| `firephenix` | `ttt`                     | `gslt`, `rcon_password`, `server_password`          |
| `firephenix` | `admins`                  | `steam_ids` (comma-separated)                       |
| `ssh-keys`   | `firephenix-github-deploy` (SSH Key) | public half authorizes the CI deploy user; the private half is the `VPS_SSH_KEY` secret of the app repos |
| `ssh-keys`   | `firephenix-dev-vm` (SSH Key)        | the key Ansible connects with                        |

Secrets go in as *hidden* custom fields whose names match the table. The
Valkey ACL passwords must be unique, at least 32 characters, and contain no
whitespace. Rotating the TeamSpeak query password is a new value in Proton
Pass plus a maintenance run; the container restarts once with it.

## Security Defaults

The Docker stack writes separate service environment files under `firephenix_stack_dir`:

- `.env.database` for MariaDB root and app database credentials
- `.env.valkey` for the Valkey healthcheck user
- `.env.teamspeak` for the ServerQuery serveradmin password
- `.env.backend` for backend-only app credentials and backend API keys
- `.env.bot` for bot, Discord, and TeamSpeak credentials
- `.env.ttt` for the TTT manager credentials

Valkey uses an ACL file generated at `valkey-users.acl`. The default user is disabled, and each service receives only its own ACL user: backend command-bus access, bot Discord/TeamSpeak command handling, TTT `gameserver:ttt:*`, limiter `firephenix:limiter:*`, and healthcheck `PING`.

The legacy shared `.env` file is removed during deployment so app containers do not keep receiving the database root password or unrelated service tokens.

Stateless containers run with `no-new-privileges`, read-only root filesystems, tmpfs scratch space, process limits, and dropped Linux capabilities where practical. The backend and bot default to user `1000:1000`; override `firephenix_backend_container_user` or `firephenix_bot_container_user` if your images require a different runtime UID. The bot writes its legacy PID file to `/tmp/bot_runner.pid`, so it stays compatible with read-only application filesystems.

Nginx enables request and connection limits by default through `nginx_edge_rate_limit_*` and `nginx_edge_connection_limit_per_ip`; the website's hashed `/assets/` are only rate-limited (`nginx_edge_rate_limit_assets*`), since HTTP/2 counts every parallel image request against the connection limit. HSTS is enabled automatically when `nginx_edge_ssl_mode` is `letsencrypt`; leave `nginx_edge_hsts_include_subdomains` and `nginx_edge_hsts_preload` disabled until every subdomain is permanently HTTPS-ready.

## Playbooks

### Creation

Hardens and provisions the reinstalled Debian 13 server, installs Docker, configures the restricted GitHub deploy user, pulls the FirePhenix application images, configures Nginx + CrowdSec, restores backup data, and deploys the Docker stack.

Do not use this playbook for routine live updates on an already deployed server. It includes restore roles and can reset MariaDB when restore variables are enabled.

```bash
ansible-playbook playbooks/creation.yml
```

This playbook expects a local backup archive path via inventory or `-e`, for example:

```bash
ansible-playbook playbooks/creation.yml \
  -e firephenix_local_backup_archive=/path/to/firephenix-backup-20260421T120000Z.tar.gz
```

TLS starts with a self-signed bootstrap certificate so nginx can validate and start, then the FirePhenix inventory obtains a Let's Encrypt certificate for both configured domains during creation. If you need to force a certificate refresh later, run:

```bash
ansible-playbook playbooks/creation.yml \
  -e nginx_edge_ssl_mode=letsencrypt \
  -e nginx_edge_obtain_certificates=true
```

### Maintenance

Updates the live FirePhenix server without running backup restore roles. It upgrades packages, reapplies the restricted GitHub deploy user, refreshes the Docker egress sysctl, updates the FirePhenix Docker Compose and environment files, pulls only the application images (`backend`, `bot`, `website`, `portfolio`), reapplies the Nginx edge configuration without touching Certbot or CrowdSec package setup, prunes unused Docker images, and refreshes CrowdSec hub content.

Existing Docker volumes and the TeamSpeak bind mount are preserved. The playbook rejects backup and restore variables; use `creation.yml` only for an intentional rebuild/restore.

```bash
ansible-playbook playbooks/maintenance.yml
```

For an Ansible-driven deploy without package maintenance, run only the live deploy tags:

```bash
ansible-playbook playbooks/maintenance.yml --tags docker_egress,firephenix_stack,nginx_edge
```

### GitHub Actions Deploy User

For CI/CD, use a separate SSH key and a restricted server user instead of the full admin user. Generate the private key locally and put only the private key into the GitHub `VPS_SSH_KEY` secret:

```bash
mkdir -p .secrets
ssh-keygen -t ed25519 -C "github-actions-firephenix-deploy" -f .secrets/firephenix_github_deploy -N ""
```

Add the generated public key to your ignored inventory file:

```yaml
firephenix_ci_deploy_authorized_keys:
  - "ssh-ed25519 AAAA_REPLACE_WITH_GENERATED_PUBLIC_KEY github-actions-firephenix-deploy"
```

Apply only the deploy-user hardening to an existing server:

```bash
ansible-playbook playbooks/maintenance.yml --tags ci_deploy_user
```

Use these GitHub Secrets:

- `VPS_HOST`: the FirePhenix server hostname or IP
- `VPS_USER`: `github-deploy`
- `VPS_SSH_KEY`: contents of `.secrets/firephenix_github_deploy`

That SSH key is forced to run `/usr/local/bin/firephenix-ci-deploy-ssh`, which can only sudo the root-owned `/usr/local/sbin/firephenix-ci-deploy` command. The deploy command runs `docker compose pull` and `docker compose up -d --no-deps` only for `backend`, `bot`, `website`, and `portfolio` in `firephenix_stack_dir`. The user is not added to `sudo` or `docker`.

## Backup Workflow

Run the backup script on the current server before reinstalling it:

```bash
./scripts/backup_firephenix.sh /root
```

The script creates a single archive containing:

- MariaDB dump
- TeamSpeak server directory archive, if present
- backup metadata

Environment variables you can override:

```bash
DB_NAME=firephenix
DB_USER=root
DB_PASSWORD=...
TS3_DIR=/home/ts3server/serverfiles
TS3_ENABLED=true
STACK_ENV_FILE=/path/to/.env
```

Typical TeamSpeak backup command for the current server layout:

```bash
TS3_DIR=/home/ts3server/serverfiles ./scripts/backup_firephenix.sh /root
```

Typical flow:

1. Run `backup_firephenix.sh`
2. Copy the resulting `firephenix-backup-*.tar.gz` to your local machine
3. Reinstall Debian 13 manually on the same server
4. Adjust `inventory/hosts.yml` and `inventory/group_vars/firephenix.yml`
5. Run `creation.yml` with `firephenix_local_backup_archive=/path/to/archive`
6. After the stack is up, re-run `creation.yml` with Let’s Encrypt enabled if needed

- The creation playbook restores TeamSpeak directly into Docker storage from backup.
- TeamSpeak restore extracts archives with `--no-same-owner`, matching the successful dev restore test and avoiding numeric UID/GID dependency from the old host.
- The stack uses separate internal Docker networks: `db` (MariaDB, backend, bot), `cache` (Valkey, backend, bot, TTT) and the TeamSpeak query network. TTT sits on its own `gameserver` network and can only reach Valkey.
- The TeamSpeak query network is pinned to `172.30.0.0/24`; the bot connects to TeamSpeak through an internal-only DNS alias, and that CIDR is added to TeamSpeak `query_ip_allowlist.txt` so the bot is not query rate limited.
- `licensekey.dat` is not required for your current setup and is not treated as a blocker by this project.
- CrowdSec is configured for Nginx and SSH log ingestion, with the firewall bouncer blocking bad actors at the host level.
- The Docker stack itself is not internet-facing; only host Nginx is.
- I kept Nginx instead of Traefik because the CrowdSec integration is simpler and already proven in your other Ansible code.

## License

[MIT](LICENSE)
