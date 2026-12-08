# aknochow.openshell

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/aknochow/ansible-openshell/badge)](https://scorecard.dev/viewer/?uri=github.com/aknochow/ansible-openshell)

Ansible collection for managing [OpenShell](https://github.com/NVIDIA/OpenShell)
sandboxes — a gRPC-mediated, policy-enforced sandbox platform for running
untrusted or agentic workloads in isolation. This collection is a thin,
Ansible-native wrapper around the official `openshell` Python SDK — it
does not reimplement gateway logic, only exposes it as idempotent
Ansible modules plus one small helper script for SSH delegation.

Companion collection: [`aknochow.claude`](https://github.com/aknochow/ansible-claude)
wraps the Anthropic Messages API directly. The two compose well via
plain Ansible `delegate_to` — neither collection has any knowledge of
the other.

## Requirements

```
pip install 'openshell>=0.1.3,<0.2'
```

Install the collection itself from Galaxy (`ansible-galaxy collection install
aknochow.openshell`) or, in a venv, as a pip wheel that lands on Ansible's
`ansible_collections` sys.path (`pip install .` from this checkout). The PyPI
name is `aknochow-openshell`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
wheel layout and a two-collection smoke test.

**Version pin matters.** `SandboxClient.get()` / `.create()` /
`.delete()` / `.list()` / `.wait_ready()` require a `workspace`
keyword argument; this collection always passes it (module option
`workspace`, env `OPENSHELL_WORKSPACE`, default `""` which current
gateways map to the `default` workspace). Stay inside the bounded
range above — do not install an unpinned latest. Current PyPI stable
is 0.1.11, which the development lock tests. Plaibook records how this range relates
to the gateway installer and the review sandbox image in
[docs/dependency-map.md](https://github.com/aknochow/ansible-plaibook/blob/main/docs/dependency-map.md).
This collection does not copy that matrix.

- Python ≥ 3.11 (matches the `openshell` SDK's own floor)
- `ansible-core` ≥ 2.16 (`< 2.19`, see `pyproject.toml`)

## Modules

| Module | Purpose |
|---|---|
| `sandbox` | Create/delete sandboxes (state-based: `present`/`absent`), optionally attach providers, wait for ready |
| `sandbox_exec` | Execute a command in an existing sandbox, return `rc`/`stdout`/`stderr` |
| `sandbox_info` | List all sandboxes, or fetch one by name |
| `gateway_info` | Gateway health/version check |
| `provider` | Create/update/delete provider credential bundles on the gateway (uses raw gRPC stubs — the SDK doesn't wrap Provider RPCs) |

All modules share a common auth argspec (`module_utils/openshell_client.py`):

```yaml
gateway: https://openshell.apps.example.com   # required
tls_cert: /path/to/tls.crt                    # mTLS client cert
tls_key: /path/to/tls.key                     # mTLS client key
tls_ca: /path/to/ca.crt                       # custom CA (omit for system roots)
bearer_token: "{{ oidc_token }}"              # OIDC, alternative to mTLS
timeout: 30.0                                 # gRPC call timeout, default 30s
```

Every field has an `OPENSHELL_*` environment-variable fallback (see
`plugins/doc_fragments/auth.py` for the full list) so credentials can
come from the environment instead of being hardcoded in playbooks.

### `sandbox`

```yaml
- name: Create a sandbox
  aknochow.openshell.sandbox:
    gateway: https://openshell.apps.example.com
    tls_cert: /certs/tls.crt
    tls_key: /certs/tls.key
    tls_ca: /certs/ca.crt
    name: my-sandbox                # optional; gateway assigns one if omitted
    image: ghcr.io/nvidia/openshell-community/sandboxes/base:latest
    environment:
      MY_VAR: my_value
    providers:                      # attach pre-configured gateway providers
      - vertex
    wait: true                      # wait for READY phase (default true)
    wait_timeout: 300
    state: present
  register: sandbox

- name: Delete it
  aknochow.openshell.sandbox:
    gateway: https://openshell.apps.example.com
    name: "{{ sandbox.sandbox.name }}"
    state: absent
```

`state: present` is idempotent by name: calling it again with the same
`name` returns `changed: false` if a matching sandbox already exists,
rather than creating a duplicate.

**Providers vs. network policy — these are separate systems.**
Attaching a provider (`providers: [vertex]`) injects a credential-rewrite
placeholder into the sandbox's environment (e.g.
`GOOGLE_VERTEX_AI_TOKEN=openshell:resolve:env:...`), but does **not**
by itself open network egress to that provider's API endpoint. The
gateway's network policy (a separate mechanism — see `openshell policy
--help` on the gateway CLI) must independently allow the relevant host,
or outbound calls from inside the sandbox will simply time out /
connection-error, regardless of whether the provider is attached. We
hit this directly: a sandbox with `providers: [vertex]` still couldn't
reach Vertex AI until a matching network policy rule for
`aiplatform.googleapis.com` was added.

**Filesystem policy overrides (`policy.filesystem`).** Sandbox images
run under a Landlock filesystem policy that can be stricter than it
looks — a path can show normal POSIX permissions (`drwxrwxrwt`) while
writes are still denied below the permission-bits level. We hit this
with `/dev/shm`: some tools (ai-guardian's gitleaks integration, for
one) hardcode writing temp files there, and the gateway's default
policy doesn't necessarily extend `/dev`'s read-write grant to that
separate tmpfs mount. Fix:

```yaml
- name: Create a sandbox with a writable /dev/shm
  aknochow.openshell.sandbox:
    gateway: https://openshell.apps.example.com
    image: ghcr.io/nvidia/openshell-community/sandboxes/base:latest
    policy:
      filesystem:
        read_write: ["/sandbox", "/tmp", "/dev", "/dev/shm"]
        read_only: ["/usr", "/lib", "/etc"]
    state: present
```

**Important:** specifying `policy` at all REPLACES the gateway's
default policy wholesale — both filesystem *and* network — rather than
extending it. A policy with only `read_write: ["/dev/shm"]` crashes the
sandbox outright (`ContainerExited`, exit code 1) because the
container's own init process loses baseline paths it needs. Always
include the full baseline your image needs (the above matches
carbonite's own documented default: `/sandbox`, `/tmp`, `/dev`
read-write, `/usr`/`/lib`/`/etc` read-only) plus whatever you're
adding — and if the sandbox needs network access for anything (`pip
install`, downloading a release binary, etc.), that access is lost too
once any policy is set; this module doesn't yet expose
`policy.network_policies` to restore it — work around this by fetching
things on the controller and copying them in instead of granting
network egress.

### `sandbox_exec`

```yaml
- name: Run a command in a sandbox
  aknochow.openshell.sandbox_exec:
    gateway: https://openshell.apps.example.com
    tls_cert: /certs/tls.crt
    tls_key: /certs/tls.key
    tls_ca: /certs/ca.crt
    sandbox: "{{ sandbox.sandbox.id }}"
    command: [python3, -c, "print('hello')"]
    workdir: /workspace
    environment:
      FOO: bar
    stdin: "piped input"
    command_timeout: 120
  register: result
# result.rc, result.stdout, result.stderr
```

### `sandbox_info` / `gateway_info`

```yaml
- aknochow.openshell.sandbox_info:
    gateway: https://openshell.apps.example.com
    name: my-sandbox        # omit to list all sandboxes
  register: info
# info.sandboxes -> list of {id, name, phase, policy_version}

- aknochow.openshell.gateway_info:
    gateway: https://openshell.apps.example.com
  register: gw
# gw.status, gw.version, gw.healthy
```

### `provider`

```yaml
- aknochow.openshell.provider:
    gateway: https://openshell.apps.example.com
    name: vertex
    type: google-vertex-ai
    credentials:
      api_key: "{{ vault_vertex_key }}"
    state: present
```

## SSH delegation into a sandbox — `scripts/ssh_proxy.py`

Ansible's `delegate_to` lets you run any task (not just this
collection's modules) *inside* a sandbox — useful for isolating
untrusted script execution. The catch:
OpenShell has **no raw TCP SSH listener** — SSH bytes only travel
inside a gRPC `ForwardTcp` bidirectional stream. The vendor's own
`openshell` CLI solves this with a `ssh-proxy` subcommand acting as an
OpenSSH `ProxyCommand`.

`scripts/ssh_proxy.py` is a from-scratch Python reimplementation of
that relay, built directly on the SDK's `SandboxClient` and raw gRPC
stub (`CreateSshSession` + `ForwardTcp`) — **no `openshell` CLI binary
or CLI-registered gateway required.** Only the `openshell` pip package
+ `grpcio` (already collection dependencies).

```yaml
- name: Create a sandbox
  aknochow.openshell.sandbox:
    gateway: https://openshell.apps.example.com
    tls_cert: /certs/tls.crt
    tls_key: /certs/tls.key
    tls_ca: /certs/ca.crt
    image: ghcr.io/nvidia/openshell-community/sandboxes/base:latest
    state: present
  register: sandbox

- name: Register the sandbox as an Ansible host over SSH
  ansible.builtin.add_host:
    name: sandbox_target
    ansible_host: "{{ sandbox.sandbox.name }}"
    ansible_user: sandbox
    ansible_connection: ssh
    ansible_ssh_common_args: >-
      -o ProxyCommand="python3 /path/to/aknochow.openshell/scripts/ssh_proxy.py
      --gateway https://openshell.apps.example.com
      --tls-cert /certs/tls.crt --tls-key /certs/tls.key --tls-ca /certs/ca.crt
      --sandbox {{ sandbox.sandbox.name }}"
      -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null
      -o GlobalKnownHostsFile=/dev/null -o LogLevel=ERROR

- name: Run any task inside the sandbox
  ansible.builtin.command: whoami
  delegate_to: sandbox_target
```

Bearer-token (OIDC) auth is also supported: `--bearer-token "$TOKEN"`
instead of the three `--tls-*` flags. The token can also come from the
`OPENSHELL_BEARER_TOKEN` environment variable (preferred to avoid
`/proc/*/cmdline` exposure) or from a file via
`--bearer-token-file /path/to/token` (takes precedence over both, and
avoids even the brief argv exposure of an `env VAR=value` wrapper).

**Implementation note for future maintainers:** the stdin-forwarding
side of this relay must use `os.read(fd, n)`, not
`sys.stdin.buffer.read(n)`. A buffered `.read(n)` blocks until it fills
the *entire* buffer (or EOF) — for an interactive byte stream like SSH,
small partial writes (e.g. the client's initial handshake banner) would
never get forwarded, silently deadlocking the connection. `os.read`
returns as soon as *any* data is available, which is what an
interactive relay needs. This was a real bug caught during
development — the fix is in `stdin_reader()`.

## Known gaps

- **SDK version pin required** (see [Requirements](#requirements)) —
  stay on `openshell>=0.1.3,<0.2`. The 0.0 line encodes sandbox
  requests the 0.1 gateway rejects, and it already broke
  `SandboxClient` once (the `workspace` kwarg). `<0.2` stops a later
  major from moving method signatures or proto layout under this
  collection.
- **`provider` module uses raw gRPC stubs**, not the official SDK — the
  SDK doesn't wrap Provider CRUD RPCs at all (confirmed by inspecting
  the SDK source; only `SandboxClient`'s documented methods are
  covered). If the SDK adds provider support later, this module should
  be revisited.
- **No connection plugin** — SSH delegation works via the ProxyCommand
  pattern above, not a dedicated Ansible connection plugin. A proper
  `aknochow.openshell.sandbox` connection plugin would remove the need
  to hand-construct `ansible_ssh_common_args`, but wasn't built this
  round.
- **Sandbox start/stop is not a module state** — SDK 0.0.116 added
  `SandboxClient.start()` / `.stop()` / `.wait_stopped()` and proto
  phases STOPPING/STOPPED/STARTING. `sandbox` still only implements
  `present`/`absent`; those new phases are mapped in returned
  `phase` strings.

## Testing

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install ansible-core 'openshell>=0.1.3,<0.2'
ansible-galaxy collection install . --force
python -m pytest tests/unit/
```

Live-verified against a local mTLS gateway and a remote OIDC gateway
during development (see `tests/test_local.yml`,
`tests/test_comprehensive.yml` for real end-to-end coverage of every
module, including idempotency and error-path assertions).

## License

- **Modules** (`plugins/modules/`): GNU General Public License v3.0+ (`GPL-3.0-or-later`)
- **Module Utilities, Plugins, Tests & Documentation**: Apache License 2.0 (`Apache-2.0`)

Every source file carries an `SPDX-License-Identifier` header stating which
applies. Full license texts are in [`LICENSES/`](LICENSES/); the repository's
headline `LICENSE` is GPL-3.0-or-later, the effective license of the collection
as distributed (Apache-2.0 is compatible with GPL-3.0).
