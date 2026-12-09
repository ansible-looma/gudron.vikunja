# gudron.vikunja

Wrapper role that installs [Vikunja](https://vikunja.io/) on
Debian/Ubuntu with a single variable-driven interface. It contains
**no installation logic itself** — no downloads, no Docker management,
no configuration templates — only input validation and orchestration
of the ecosystem's child roles:

- `app` method — Vikunja runs from the official binary release as a
  systemd service, backed by a locally installed PostgreSQL;
- `docker` method — Vikunja and a dedicated PostgreSQL container run
  as a docker-compose stack.

## Architecture

```
                       vikunja_install_method: app | docker
                                      |
                            gudron.vikunja  (this role)
                       validation + orchestration
                                      |
                     gudron.vikunja_config (both methods)
                config.yml + vikunja.env (docker only)
                                      |
              +-----------------------+-----------------------+
              |                                               |
        app method                                      docker method
              |                                               |
              v                                               v
   gudron.postgresql                              gudron.postgresql_config
   (native PGDG server,                           postgresql.conf, pg_hba.conf,
    vikunja database/user)                        postgresql.env
              |                                               |
              v                                               v
   gudron.vikunja_app                             gudron.vikunja_docker
   (release binary, systemd                       (compose stack: Vikunja +
    service, /etc/vikunja)                         PostgreSQL containers,
                                                   depends on gudron.docker)
```

Flow:

1. The wrapper validates the whole interface (method, Vikunja and
   PostgreSQL versions, database parameters, paths, secrets, method
   prerequisites).
2. `gudron.vikunja_config` renders `config.yml` — and, for the docker
   method, the env file with `VIKUNJA_*` variables — into
   `vikunja_config_dest`.
3. The method role is invoked conditionally:
   - **app**: `gudron.postgresql` first installs the PostgreSQL server
     from the PGDG apt repository and creates the Vikunja database and
     user (through the local unix socket, no superuser password
     needed), then `gudron.vikunja_app` downloads the release binary,
     deploys the generated configuration to `/etc/vikunja` and manages
     the systemd service;
   - **docker**: `gudron.postgresql_config` renders
     `postgresql.conf` / `pg_hba.conf` and the env file with
     `POSTGRES_*` credentials into `vikunja_postgresql_config_dest`,
     then `gudron.vikunja_docker` starts the compose stack (Vikunja +
     PostgreSQL containers). Docker itself is installed by the
     `gudron.docker` role, pulled in as the meta dependency of
     `gudron.vikunja_docker`.

## Requirements

- Ansible >= 2.15.
- Collections `community.postgresql` and `community.docker`.
- The child roles installed **alongside** this role (same
  `roles_path`), resolved by name:

  - `gudron.vikunja_config` — generates the Vikunja configuration;
  - `gudron.vikunja_app` — binary-release installation (app method);
  - `gudron.vikunja_docker` — compose-stack installation (docker
    method); it declares `gudron.docker` as its own meta dependency,
    which must be resolvable for the docker method;
  - `gudron.postgresql` — local PostgreSQL provisioning (app method);
    it orchestrates `gudron.postgresql_config`,
    `gudron.postgresql_app` and `gudron.postgresql_docker`, which must
    be resolvable as well;
  - `gudron.postgresql_config` — generates the containerized
    PostgreSQL configuration (docker method).

  With a directory layout like:

  ```
  roles/
    gudron.vikunja/
    gudron.vikunja_config/
    gudron.vikunja_app/
    gudron.vikunja_docker/
    gudron.postgresql/
    gudron.postgresql_config/
    gudron.postgresql_app/
    gudron.postgresql_docker/
    gudron.docker/
  ```

  no extra configuration is needed. Otherwise point `ANSIBLE_ROLES_PATH`
  (or the `roles_path` setting) at the directories holding the
  checkouts. The same variable is needed for a clean `ansible-lint`
  run so the `include_role` names resolve.

- Debian OS family target. Platform notes:
  - the **app** method supports Debian 12/13 and Ubuntu 22.04/24.04/26.04:
    PostgreSQL is installed natively from the PGDG apt repository, and
    PGDG no longer publishes a `bullseye-pgdg` suite, so Debian 11 is
    not supported by this method;
  - the **docker** method supports Debian 11/12/13 and Ubuntu
    22.04/24.04/26.04: the host only runs Docker, and both PostgreSQL
    and Vikunja come from container images.
- Docker installation on the host is out of scope of this role — it is
  handled by the `gudron.docker` role (see above).

### Installing dependencies

The wrapper role requires the child roles (plus `gudron.docker`, the
meta dependency of `gudron.vikunja_docker`) and the
`community.postgresql` / `community.docker` collections installed
**alongside** this role — they are not vendored inside the role and
are not installed automatically when the role is installed.

The role repository ships a `requirements.yml` file (in the root of
the repository) declaring the exact dependency versions this role is
developed and tested against: the collections are pinned to galaxy
releases, while all roles are pinned to exact git commit hashes (they
have no galaxy releases). Install them at the playbook level before
the role is used:

```bash
ansible-galaxy role install -p roles -r requirements.yml
ansible-galaxy collection install -p collections -r requirements.yml
```

#### Installing dependencies via Makefile

The role repository ships a `Makefile` that automates installation of
the dependencies declared in `requirements.yml`:

  * `make update_roles` - removes the local `roles/` content and
    installs the roles declared in `requirements.yml` into `roles/`
    (if no `roles:` section is declared, the target is a no-op);
  * `make clean_roles` - removes the local `roles/` content without
    installing anything;
  * `make update_collections` - removes the local `collections/`
    content and installs the collections declared in
    `requirements.yml` into `collections/` (if no `collections:`
    section is declared, the target is a no-op);
  * `make clean_collections` - removes the local `collections/`
    content without installing anything;
  * `make update` - runs both update targets.

The `roles/` and `collections/` directories are excluded from version
control via `.gitignore`.

## Role variables

### Core

| Variable | Default | Description |
|---|---|---|
| `vikunja_install_method` | `app` | Installation method: `app` (binary release + local PostgreSQL) or `docker` (docker-compose stack). Assert-validated. |
| `vikunja_version` | `'2.8.0'` | Vikunja version. The app method requires a full release version (the binary of that exact release is downloaded); the docker method uses the major component as the image tag. Supported major versions: `1`, `2`. |
| `vikunja_postgresql_version` | `17` | PostgreSQL major version. Integer, one of `16`, `17`, `18`, `19`. Anything else fails validation. |
| `vikunja_config_dest` | `/opt/vikunja/config` | Directory the config role writes the generated Vikunja files to and the method roles read them from. |
| `vikunja_postgresql_config_dest` | `/opt/postgresql/config` | Directory with the generated PostgreSQL configuration files (docker method: output of `gudron.postgresql_config`; app method: coordination point of `gudron.postgresql`). |

### Database

| Variable | Default | Description |
|---|---|---|
| `vikunja_database_name` | `vikunja` | Database Vikunja uses. Created by `gudron.postgresql` (app method) or by the container entrypoint (docker method). |
| `vikunja_database_user` | `vikunja` | Database user Vikunja uses. Created the same way as the database. |
| `vikunja_database_password` | `''` | Database user password. **Required.** Fill from ansible-vault. |
| `vikunja_database_host` | `localhost` (app) / `postgresql` (docker) | PostgreSQL host Vikunja connects to. The docker default is the compose service name, resolved inside the stack network. |

### Vikunja settings

| Variable | Default | Description |
|---|---|---|
| `vikunja_public_url` | `''` | Public URL Vikunja is reachable at (`service.publicurl`). **Required** — Vikunja refuses to start when CORS is enabled (the default) and no public URL is set. Must start with `http://` or `https://`. |
| `vikunja_jwt_secret` | `''` | JWT signing secret. **Required** — without it Vikunja generates a random secret at every startup, invalidating all sessions on restart. Fill from ansible-vault. |

### Docker method

| Variable | Default | Description |
|---|---|---|
| `vikunja_postgresql_hba_rules` | local `trust` + host `scram-sha-256` | pg_hba.conf rules of the containerized PostgreSQL. The image entrypoint provisions the superuser over the unix socket without a password (hence local `trust`); Vikunja connects over the stack network with `scram-sha-256`. The rules are passed to `gudron.postgresql_config` with the built-in default rules disabled. |

### Explicit variable mapping to the child roles

The wrapper passes every wrapper-owned input explicitly into the
child role's own namespace on each `include_role` call (the output
directory `vikunja_config_dest` is not mapped for the config role:
the wrapper coordination variable is named exactly like the child
input, so its value reaches the child role directly):

| Include | Wrapper variable | Child input |
|---|---|---|
| `gudron.vikunja_config` | `vikunja_version` (major) | `vikunja_config_version` |
| | `vikunja_config_dest` | `vikunja_config_dest` |
| | `vikunja_public_url` | `vikunja_config_public_url` |
| | `vikunja_database_host` | `vikunja_config_database_host` |
| | `vikunja_database_name` | `vikunja_config_database_name` |
| | `vikunja_database_user` | `vikunja_config_database_user` |
| | `vikunja_database_password` | `vikunja_config_database_password` |
| | `vikunja_jwt_secret` | `vikunja_config_jwt_secret` |
| | `vikunja_install_method` | `vikunja_config_env_file_required` (`true` for the docker method — the container receives its configuration through `VIKUNJA_*` environment variables) |
| `gudron.postgresql` (app method) | `vikunja_postgresql_version` | `postgresql_version` |
| | `vikunja_install_method` (`app`) | `postgresql_install_method` |
| | `vikunja_postgresql_config_dest` | `postgresql_config_dest` |
| | `vikunja_database_name` / `vikunja_database_user` | `postgresql_databases` / `postgresql_users` (database owned by the user, user granted privileges on the database) |
| `gudron.vikunja_app` (app method) | `vikunja_config_dest` | `vikunja_app_config_dest` |
| | `vikunja_version` | `vikunja_app_version` |
| `gudron.postgresql_config` (docker method) | `vikunja_postgresql_version` | `postgresql_config_version` |
| | `vikunja_postgresql_config_dest` | `postgresql_config_dest` |
| | `vikunja_database_user` / `vikunja_database_password` / `vikunja_database_name` | `postgresql_admin_user` / `postgresql_admin_password` / `postgresql_database` (superuser and initial database of the container) |
| | (always `true`) | `postgresql_config_env_file_required` |
| | `vikunja_postgresql_hba_rules` | `postgresql_config_hba_rules` (with `postgresql_config_hba_default_rules_enabled: false`) |
| | `listen_addresses: '*'` | `postgresql_config_preset_parameters` (merged below `postgresql_config_parameters`, so your values win on conflicts) |
| `gudron.vikunja_docker` (docker method) | `vikunja_version` (major) | `vikunja_docker_vikunja_version` |
| | `vikunja_postgresql_version` | `vikunja_docker_postgresql_version` |
| | `vikunja_config_dest` | `vikunja_docker_vikunja_config_dest` |
| | `vikunja_postgresql_config_dest` | `vikunja_docker_postgresql_config_dest` |

All remaining child-role inputs are set directly from play/group vars
(standard Ansible variable precedence applies) and are validated by
the child roles themselves. Method-specific variables worth knowing
(see the child role READMEs for the full list):

- `gudron.vikunja_config` — e.g. `vikunja_config_listen_port`,
  `vikunja_config_registration_enabled`,
  `vikunja_config_mailer_*`, `vikunja_config_extra_settings`;
- `gudron.postgresql` / `gudron.postgresql_config` — e.g.
  `postgresql_config_parameters`, `postgresql_config_hba_rules`
  (app method), `postgresql_config_extra_parameters`;
- `gudron.vikunja_app` — e.g. `vikunja_app_download_url`,
  `vikunja_app_checksum`, `vikunja_app_user`, `vikunja_app_home`;
- `gudron.vikunja_docker` — e.g. `vikunja_docker_dir`,
  `vikunja_docker_host_port`, `vikunja_docker_vikunja_image_tag`,
  `vikunja_docker_postgresql_image_tag`,
  `vikunja_docker_restart_policy`, `vikunja_docker_wait_for_ready`;
- `gudron.docker` — e.g. `docker_version`, `docker_options`,
  `docker_registry_mirrors`.

One note on ports: the docker method publishes
`vikunja_docker_host_port` -> `vikunja_docker_container_port`; the
container port must match `vikunja_config_listen_port` of the
generated `config.yml` (both default to `3456`).

## Secrets

- `vikunja_database_password` and `vikunja_jwt_secret` must come from
  **ansible-vault** — use the `vault_`-prefixed pattern: store
  `vault_vikunja_database_password` (and friends) in an encrypted
  `group_vars/*/vault` file and reference them from plain variables,
  e.g. `vikunja_database_password: "{{ vault_vikunja_database_password }}"`.
- Never put real values into `defaults/`, playbooks or inventory in
  plain text.
- The generated `config.yml` and both env files are rendered with
  `no_log: true` and mode `0600` by the config roles; secrets never
  appear in the compose file or in the systemd unit (they reference
  the env files by path).

## Example playbooks

Vikunja from the binary release with a local PostgreSQL (app method):

```yaml
---
- name: Install Vikunja
  hosts: vikunja_servers
  become: true
  vars:
    vikunja_install_method: app
    vikunja_version: '2.8.0'
    vikunja_postgresql_version: 17
    vikunja_public_url: https://vikunja.example.com
    vikunja_database_password: "{{ vault_vikunja_database_password }}"
    vikunja_jwt_secret: "{{ vault_vikunja_jwt_secret }}"
    vikunja_config_registration_enabled: false
  roles:
    - role: gudron.vikunja
```

Vikunja as a docker-compose stack (docker method):

```yaml
---
- name: Install Vikunja in Docker
  hosts: vikunja_servers
  become: true
  vars:
    vikunja_install_method: docker
    vikunja_version: '2.8.0'
    vikunja_postgresql_version: 17
    vikunja_public_url: https://vikunja.example.com
    vikunja_database_password: "{{ vault_vikunja_database_password }}"
    vikunja_jwt_secret: "{{ vault_vikunja_jwt_secret }}"
  roles:
    - role: gudron.vikunja
```

## Why `dependencies: []`?

The child roles are orchestrated with `include_role`, so the method
role can be selected conditionally at runtime from
`vikunja_install_method`. Meta dependencies run unconditionally for
every role application and cannot express that choice (e.g. requiring
`gudron.docker` on app-method hosts), which is why `meta/main.yml`
declares no dependencies and the child roles are simply required to be
installed alongside this role.

## Testing

Two molecule scenarios (Docker driver) ship with the role:

- `molecule/app` — applies only `gudron.vikunja` with
  `vikunja_install_method: app` across Debian 12/13 and Ubuntu
  22.04/24.04/26.04 (full end-to-end path: `gudron.postgresql` ->
  `gudron.vikunja_config` -> `gudron.vikunja_app`). Verifies the
  service state, that the deployed configuration matches the generated
  file, that the database user can connect over TCP and that the API
  reports the requested version. Debian 11 is intentionally absent:
  PGDG no longer publishes a `bullseye-pgdg` suite.
- `molecule/docker` — privileged Docker-in-Docker across Debian
  11/12/13 and Ubuntu 22.04/24.04/26.04 (full end-to-end path:
  `gudron.postgresql_config` -> `gudron.vikunja_config` ->
  `gudron.vikunja_docker`), with the tested Vikunja (1, 2) and
  PostgreSQL (16-19) versions spread across the platforms. Verifies
  the containers and their images, the stack health, the absence of
  secrets in the compose file and the API through the published port.
  `prepare.yml` contains test-environment scaffolding only (pip,
  Docker SDK for Python, the bullseye security-archive fix, the
  containerd image store workaround for Ubuntu 26.04 and the local
  registry mirror seeding — see the `gudron.vikunja_docker` README for
  the one-time host registry setup; override the endpoints with
  `MOLECULE_REGISTRY_HOST` / `MOLECULE_REGISTRY_ENDPOINT`).

The child roles are resolved as sibling checkouts via
`ANSIBLE_ROLES_PATH` in each `molecule.yml` (the directories holding
the `gudron.vikunja_*`, `gudron.postgresql*` and `gudron.docker`
checkouts); export `ANSIBLE_ROLES_PATH` to point at your own
checkouts.

```bash
molecule test --scenario-name app
molecule test --scenario-name docker
```

To run a cycle against a single platform, pass `--platform-name` to
`molecule test` (molecule >= 6):

```bash
molecule test --scenario-name docker --platform-name debian12
```

Notes for running on Docker Desktop (macOS), baked into the
scenarios: the platforms boot systemd properly (`override_command:
false` + `cgroupns_mode: host` in the app scenario, privileged
systemd containers in the docker scenario), the app scenario shares
one molecule-managed network whose MTU defaults to 1400 (override
with `MOLECULE_DOCKER_MTU`), and the app scenario converges with
`forks: 3` to avoid exhausting the Docker NAT table with parallel apt
runs.

## License

MIT
