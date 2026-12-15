# flint2_ansible

Ansible automation for the [GL.iNet GL-MT6000 (Flint 2)](https://www.gl-inet.com/en-us/products/gl-mt6000) running GL.iNet firmware on OpenWrt. This project configures Access Point mode, wireless networks, TLS certificates, and SSH access using the [`community.openwrt`](https://galaxy.ansible.com/community/openwrt) collection.

Configuration is driven by UCI and shell-based modules — no Python runtime is required on the router.

## Features

- **System** — hostname, LuCI 24-hour clock (`clock_hourcycle=h23`), system log buffer (`log_size=8192` KiB), and AP-mode settings validated against live device state
- **Firmware** — GL.iNet Automatic Update Check disabled (`upgrade.general.upgrade_enable=0`)
- **Scheduled reboot** — GL.iNet scheduled reboot every Tuesday at 03:17 local time (`gl_timer.reboot`)
- **Wireless** — 2.4 GHz and 5 GHz SSIDs via UCI sections (`radio0`/`default_radio0`, `radio1`/`default_radio1` on OP25)
- **LuCI** — installs bundled OP25 LuCI APKs, `uhttpd-mod-ucode`, and uHTTPd handler configuration
- **Statistics** — LuCI Statistics (`collectd`) with thermal and sensors graphs under **Statistics → Graphs**
- **Access Control** — GL.iNet admin panel, LuCI, and SSH ports, Force HTTPS, auto-logout, and OP25 4.11+ custom-domain Host allowlist (`oui-httpd.main.allowed_host`)
- **TLS** — private CA certificates on nginx (GL.iNet UI, port 443) and uHTTPd (LuCI, port 8443)
- **SSH** — OpenSSH server with ssh-audit-hardened algorithms (PQ KEX, ETM MACs), password auth off, and `authorized_keys` management (replaces stock Dropbear)
- **Verify** — post-apply checks for hostname, wireless, guest/IoT disabled state, and TLS fingerprints
- **Packages** — optional install/remove lists, plus opt-in feed upgrades (`make packages-upgrade`)
- **Tagged runs** — apply or validate individual areas via Makefile targets or `--tags`

## Requirements

| Component | Version |
| --- | --- |
| Ansible core | 2.18+ |
| `community.openwrt` collection | >= 1.6.0 |
| `community.docker` collection | >= 3.0.0 (Molecule tests) |
| Python | 3.14.x |
| [uv](https://docs.astral.sh/uv/) | Python environment and dev dependencies |
| Docker | Molecule integration tests ([Colima](https://github.com/abiosoft/colima) supported) |
| SSH access | `root` key-based login to the router |
| Make | optional but recommended |

## Manual prerequisites

These steps are **not** automated and must be completed before running the playbooks:

1. Factory reset and GL.iNet first-run wizard
2. Cable WAN1 uplink and enable **Access Point** mode in the GL.iNet UI
3. Create a pfSense (or upstream) DHCP static mapping for the management IP
4. Upgrade GL.iNet firmware via **System → Upgrade** if needed
5. Back up LuCI configuration before major changes

See the installation guides in [`docs/`](docs/) for full procedures.

## Quick start

```bash
# Install the community.openwrt collection locally
make install

# Confirm SSH connectivity
make ping

# Apply the full configuration
make site

# Validate applied settings and TLS endpoints
make verify
```

Run `make help` for all available targets.

## Development

Install the Python toolchain, Ansible collections, and Git hooks:

```bash
make setup
make install
make hooks
```

Common validation targets:

| Target | Purpose |
| --- | --- |
| `make setup` | Install Python dev dependencies from `uv.lock` |
| `make lock` | Regenerate `uv.lock` from `pyproject.toml` |
| `make deps-update` | Upgrade dependencies, refresh `uv.lock`, and sync `.venv` |
| `make lint` | ansible-lint and yamllint |
| `make syntax` | `ansible-playbook --syntax-check` |
| `make check` | Dry-run site playbook with diffs |
| `make pytest` | Project tests, `scripts/` unit tests, and coverage (`--cov-fail-under=90`) |
| `make molecule` | Molecule role integration tests (Docker/Colima) |
| `make colima-start` | Start Colima for Molecule tests |
| `make secrets` | Gitleaks secret scan |
| `make test` | lint, syntax, pytest, and secrets |
| `make test-all` | `make test` plus Molecule (Docker) |
| `make tox` | Run tox environments from `pyproject.toml` |
| `make ee-build` | Build the Ansible Execution Environment image |

Pre-commit runs the same linters and Gitleaks before each commit once hooks are installed.

### Docker via Colima

Molecule tests provision an **OpenWrt 25.12.5** container aligned with the OP25 base release. The third-party reference image is `albrechtloh/openwrt-docker:openwrt-25.12.5-2bca120`; by default Molecule builds a local rootfs container from the official 25.12.5 tarball because the albrechtloh image runs OpenWrt inside QEMU and requires `/dev/kvm` (not available on Colima/macOS).

On Apple Silicon you need Colima with Rosetta emulation:

```bash
make colima-start    # starts Colima with --vm-type vz --vz-rosetta on arm64 Macs
make test-all        # or: make molecule
```

If Colima was previously started without Rosetta, stop it first (`colima stop`) and run `make colima-start` again.

When Colima is running, Make automatically sets `DOCKER_HOST` to `unix://$HOME/.colima/default/docker.sock`. Molecule builds and runs the 25.12.5 test image for the Docker host's architecture: `armsr/armv8` (`linux/arm64`, the same aarch64 userspace as the Flint 2) on Apple Silicon, and `x86/64` (`linux/amd64`) elsewhere. Running natively avoids Rosetta or QEMU emulation, which slows every `docker exec` the `community.openwrt` modules make. The image is built once and reused; later runs skip the rootfs download. To use a different runtime, set `DOCKER_HOST` yourself before running Molecule.

Optional environment variables:

| Variable | Purpose |
| --- | --- |
| `MOLECULE_OPENWRT_BACKEND=albrechtloh` | Use the albrechtloh QEMU image over SSH (Linux host with KVM) |
| `MOLECULE_OPENWRT_ARCH=x86_64` | Force the rootfs architecture (`x86_64` or `aarch64`) instead of matching the Docker host |
| `MOLECULE_OPENWRT_REBUILD=true` | Force rebuild of the local 25.12.5 rootfs image |
| `MOLECULE_OPENWRT_PRUNE_IMAGE=true` | Remove the local 25.12.5 images during `molecule destroy` |

The Molecule scenario seeds synthetic OP25-style wireless UCI sections (`radio0`/`default_radio0`, `radio1`/`default_radio1`), a `br-lan` bridge device section, GL.iNet-style `upgrade.general` and `oui-httpd.main` sections, and a stub `/etc/nginx/conf.d/gl.conf`. It also installs `chrony` so NTP converges through the same chronyd backend as GL.iNet firmware. Prepare stops `netifd` first: in an unprivileged container it hangs, and each init script that asks it for interface state (chronyd, usteer, Dropbear) would otherwise wait out a 30-second ubus timeout. Prepare also generates throwaway self-signed TLS material in the Molecule ephemeral directory. Converge then runs the role through its main entry point, like `playbooks/site.yml`, so `tasks/main.yml`, `argument_specs` validation, and UCI apply with handlers are exercised (the `verify` tag is skipped there; the verify step runs the role's own verify tasks once instead of after every converge); the `packages`, `system`, `upgrade`, `ntp`, `network`, `wireless`, `usteer`, `tls`, `luci`, `access_control`, `statistics`, and `ssh` areas make real changes. The `usteer`, `luci`, and `statistics` steps install packages from the OpenWrt 25.12.5 feeds, so the container needs outbound network access. The test sequence is create → prepare → converge → idempotence → check (a `--check` dry run on the converged host) → verify → destroy. TLS endpoint checks, nginx hardening, and other GL.iNet-specific checks are skipped in Docker; use `make check` and `make verify` against the real router for those.

## Secrets and certificates

Sensitive files live outside the repository and are listed in [`.gitignore`](.gitignore).

### Directory layout

```
.env/                          # Public certs and SSH public keys (gitignored)
  wapap1003.crt                # TLS leaf certificate
  Federation_LCARS_Intermediate_v002.crt
  id_ed25519.pub               # SSH authorized keys
  id_ed25519_v002.pub

.secrets/                      # Private keys and passphrases (gitignored)
  wapap1003.key
  real_root_password           # GL.iNet / LuCI admin password (post-upgrade HTTPS recovery)
  ARGUS_wifi_password.env      # Main Wi-Fi passphrase (single line, no KEY=value)
  guest_passphrases.env        # Shared guest/IoT Wi-Fi passphrase (single line)

inventory/group_vars/flint2/
  main.yml                     # Device and service configuration
  vault.yml                    # Optional encrypted secrets (gitignored)
  vault.yml.example
```

The main wireless passphrase is read from `.secrets/ARGUS_wifi_password.env` via `flint2_wireless_key_file` (a role default, looked up by `flint2_wireless.key` in [`inventory/group_vars/flint2/main.yml`](inventory/group_vars/flint2/main.yml)). Guest and IoT SSIDs (kept disabled) use `.secrets/guest_passphrases.env` via `flint2_wireless_guest_key_file` with `sae-mixed` encryption so the GL.iNet factory `goodlife` / `psk2` defaults are replaced. Both secret files should contain the passphrase alone on one line. The inventory enables `ieee80211k` / `bss_transition`, and the role defaults install **usteer** for active AP-side band steering (`make usteer`).

### Bootstrap SSH (first run after reset)

Normal targets expect key-based SSH. After a factory reset or firmware upgrade, the stock **Dropbear** daemon has a temporary root password and no `authorized_keys` yet. The `ssh` role installs **OpenSSH**, deploys keys to `/root/.ssh/authorized_keys`, applies algorithm hardening, and disables Dropbear.

1. Clear stale host keys and any SSH ControlMaster still attached to the old daemon:

```bash
make known-hosts-reset
```

2. Create bootstrap connection settings:

```bash
cp inventory/bootstrap.yml.example .secrets/bootstrap.yml
# Edit ansible_ssh_pass to the current temporary root password
```

Use the example’s `ansible_ssh_common_args` as-is (`PreferredAuthentications=password,publickey`). Do **not** set `PubkeyAuthentication=no` — after OpenSSH cutover, password auth is disabled and the reconnect wait must be allowed to use your key.

3. Run the playbook with password auth (installs OpenSSH + keys, then disables password login):

```bash
make ping-bootstrap
make check-bootstrap          # optional dry-run
make site-bootstrap           # full apply
# or a subset first:
make site-bootstrap TAGS=ssh
```

4. Confirm key-based access, then remove bootstrap credentials:

```bash
make ping
rm .secrets/bootstrap.yml
```

Bootstrap vars prefer password first, then publickey, so the first connection can use the temporary root password; after keys are installed and OpenSSH is cut over, later tasks reconnect with your Ed25519 key.

### Post-upgrade SSH recovery (no LuCI checkbox)

A firmware upgrade that **keeps settings** often leaves `dropbear.main.enable=0` (from this role) while wiping the OpenSSH packages. LuCI still shows Dropbear unchecked, and nothing listens on port 22 — but the GL.iNet admin UI and LuCI HTTPS remain up.

`make post-upgrade` recovers without manually enabling Dropbear:

1. `make known-hosts-reset`
2. GL.iNet `/rpc` `local-access.set_config` enables Dropbear (HTTPS to the **management IP**; hostname SNI may 403)
3. LuCI ubus writes `.env` pubkeys to `/etc/dropbear/authorized_keys` (works even when Dropbear password auth is still off)
4. Re-applies OpenSSH via `playbooks/site.yml` (default `--tags ssh,always`)
5. `make ping`

Requirements:

| File | Purpose |
| --- | --- |
| `.secrets/real_root_password` | GL.iNet / LuCI root admin password (one line) |
| `.env/id_ed25519.pub`, `.env/id_ed25519_v002.pub` | Keys seeded onto Dropbear before SSH returns |

```bash
make post-upgrade                 # HTTPS Dropbear enable + OpenSSH (ssh tag) + ping
make post-upgrade SITE_TAGS=      # same, but full site playbook after SSH is back
make enable-dropbear-rpc          # only the HTTPS Dropbear enable step
```

If port 22 already answers, the enable step is skipped. Password-auth bootstrap (`make site-bootstrap`) remains available for factory-reset flows where LuCI/ubus is not usable yet.

## Configuration

### Inventory

| Host | Group | Connection |
| --- | --- | --- |
| `router` | `flint2` → `openwrt` | `ansible_host: wapap1003` in [`inventory/host_vars/router.yml`](inventory/host_vars/router.yml) |

Adjust host name, FQDN, management IP, wireless SSID, and certificate file names in [`inventory/group_vars/flint2/main.yml`](inventory/group_vars/flint2/main.yml). That file holds only host-specific values; everything else comes from [`roles/flint2/defaults/main.yml`](roles/flint2/defaults/main.yml), documented in [`meta/argument_specs.yml`](roles/flint2/meta/argument_specs.yml). Override a variable in inventory only when it must differ from its default: `make pytest` fails if group_vars repeat a role default verbatim, or if a default is missing from, or disagrees with, the argument specs.

### Role tags

The [`flint2`](roles/flint2/) role is split into tagged task files:

| Tag | Task file | Purpose |
| --- | --- | --- |
| `packages` | `packages.yml` | Optional package install/remove |
| `packages_upgrade` | `packages_upgrade.yml` | Opt-in apk/opkg `state=latest` upgrades (`make packages-upgrade`) |
| `system` | `system.yml` | Hostname, LuCI 24-hour clock, system log buffer (`log_size`, 8192 KiB) |
| `upgrade` | `upgrade.yml` | GL.iNet Automatic Update Check (`upgrade.general.upgrade_enable`) |
| `scheduled_reboot` | `scheduled_reboot.yml` | GL.iNet scheduled reboot (`gl_timer.reboot`, Tuesday 03:17) |
| `ntp` | `ntp.yml` | Upstream NTP time synchronization (`pool.ntp.org` via chronyd) |
| `network` | `network.yml` | `br-lan` IGMP snooping + multicast querier (E1/E2) |
| `wireless` | `wireless.yml`, `wireless_iface_options.yml` | 2.4/5 GHz wireless configuration; per-radio wifi-iface overrides (`iface_options`) |
| `usteer` | `usteer.yml` | Active AP-side band steering (usteer + luci-app-usteer) |
| `luci` | `luci.yml` | Bundled LuCI APK install and uHTTPd ucode handler (OP25) |
| `access_control` | `access_control.yml` | GL.iNet admin panel, LuCI, and SSH access settings (incl. `allowed_host`) |
| `statistics` | `statistics.yml` | LuCI Statistics, collectd, and thermal/sensors plugins |
| `tls` | `tls.yml` | Certificate deployment |
| `nginx` | `nginx.yml` | GL.iNet nginx security headers / HSTS (`gl-conf.d`) |
| `ssh` | `ssh.yml` | OpenSSH hardening drop-in, keys; disables Dropbear |
| `always` | `apply.yml` | UCI commit, then reloads only the services whose configuration changed ([handlers](roles/flint2/handlers/main.yml)); runs with every partial Make target |
| `verify` | `verify.yml`, `verify_wireless_iface_options.yml` | Post-apply validation; per-radio wifi-iface override checks |

Partial Make targets (for example `make system`) pass `--tags <area>,always` so UCI changes are committed before verification.

Run a subset with Make or Ansible directly:

```bash
make system          # hostname, 24-hour clock, 8192 KiB log buffer
make log-size         # same system tag; sets log_size
make packages         # flint2_packages_present / absent
make packages-upgrade # upgrade all installed packages from feeds (see warning below)
make packages-upgrade PACKAGES=curl,wget  # limit to named packages
make tls
make nginx            # HSTS + security headers (F-07/F-09)
make ssh              # OpenSSH algorithm hardening + authorized_keys
make ssh-audit        # re-scan the live listener (requires ~/scripts/ssh-audit)
make access-control   # includes luci tag
make statistics       # LuCI Statistics thermal graphs
make usteer           # active AP-side band steering
make network          # br-lan IGMP snooping + multicast querier (E1/E2)
ansible-playbook playbooks/site.yml --tags wireless,tls,nginx,always
```

### Package feed upgrades

`make packages-upgrade` refreshes the package cache and upgrades installed packages with `community.openwrt.apk` / `opkg` `state=latest` (requires `community.openwrt` >= 1.11.0). By default it upgrades **every** installed package (`flint2_packages_upgrade_all=true`). Pass `PACKAGES=name1,name2` to limit the set, or set `flint2_packages_upgrade` in inventory.

OpenWrt **discourages** bulk upgrades of packages that ship in the firmware image — ABI skew can leave the device unstable. Prefer **GL.iNet UI → System → Upgrade** (or Attended Sysupgrade) for a coherent image. Use `make packages-upgrade` only when you intentionally want feed updates and accept that risk. See [OpenWrt’s upgrade warning](https://openwrt.org/meta/infobox/upgrade_packages_warning).

Dry-run without applying changes:

```bash
make check
```

Services are reloaded through handlers, so a run that changes nothing restarts nothing. In `make check`, the `RUNNING HANDLER` lines show which services a real run would reload; service handlers report `changed` without acting, and command-based ones (Wi-Fi reload, nginx) are skipped.

## Project layout

```
ansible.cfg                 # Inventory path, collections, SCP settings
requirements.yml            # community.openwrt and community.docker collections
pyproject.toml              # uv-managed Python dev dependencies and tox config
execution-environment.yml   # Ansible Builder EE definition
Makefile                    # install, lint, test, site, tag-specific targets

playbooks/
  site.yml                  # Full Flint 2 configuration
  ping.yml                  # SSH connectivity test
  enable_dropbear_rpc.yml   # Post-upgrade Dropbear enable via GL.iNet / LuCI HTTPS
  post_upgrade.yml          # enable_dropbear_rpc + site (see make post-upgrade)

scripts/
  glinet_enable_dropbear.py # GL /rpc + LuCI ubus helper used by enable_dropbear_rpc

inventory/
  hosts.yml
  group_vars/
    openwrt.yml             # OpenWrt collection defaults, SCP -O (bootstrap/Dropbear safe)
    flint2/main.yml         # Host-specific overrides of role defaults
  host_vars/router.yml      # ansible_host and OpenSSH client algorithm args

roles/flint2/               # Main configuration role
  defaults/main.yml         # Default value for every role variable
  handlers/main.yml         # Change-driven service reloads
  meta/argument_specs.yml   # Role variable validation and documentation
  molecule/default/         # Docker-based integration tests

tests/
  molecule/                 # Shared Molecule create/destroy playbooks
  test_project.py           # required files, Makefile --tags / post-upgrade targets, role templates exist
  test_glinet_enable_dropbear.py  # unit tests for scripts/glinet_enable_dropbear.py
  test_role_variables.py    # defaults ↔ argument_specs parity; no inventory duplicates or redundant fallbacks

docs/
  Flint_2_AP_Installation_Guide_2026-08-01.md
  Flint_2_TLS_Certificate_Installation_Guide.md
  ansible_best_practices.md
```

## SSH (OpenSSH) and SCP

GL.iNet OP25 ships **Dropbear** by default. This role sets `flint2_ssh_backend: openssh` and:

1. Installs `openssh-server`, `openssh-keygen`, `openssh-sftp-server`, and `dropbearconvert`
2. Deploys `/etc/ssh/sshd_config.d/99-flint2-hardening.conf` (ssh-audit OpenSSH 10.x suite: PQ KEX, AEAD/CTR ciphers, ETM-only MACs, ed25519 host key)
3. Installs root keys in `/root/.ssh/authorized_keys` and disables password auth
4. Disables Dropbear (`dropbear.main.enable=0`) and binds sshd to the management IP
5. Enables sshd at boot and deploys `/etc/hotplug.d/iface/99-flint2-sshd` so a late DHCP lease can start sshd after a `ListenAddress` bind failure (stock `sshd.init` has no interface trigger; procd otherwise leaves port 22 dead after reboot)
6. Reloads sshd with a post-bounce `wait_for_connection` so Ansible reconnects cleanly

Inventory client args in [`inventory/host_vars/router.yml`](inventory/host_vars/router.yml) match the server suite. [`ansible.cfg`](ansible.cfg) keeps SSH multiplexing on (`ControlPersist=60s`, socket `~/.ansible/cp/root@<host>-22`), because every `community.openwrt` task makes several SSH round trips and a fresh key exchange for each one made `make check` and `make site` take many minutes. The mux cannot hold an old Dropbear session across cutover: each post-bounce `wait_for_connection` stops it before reconnecting. After firmware reset, run `make known-hosts-reset` (also exits stale ControlMaster sockets, including Ansible's).

Re-audit after changes:

```bash
make ssh
make ssh-audit          # SSH_AUDIT_HOST=192.168.0.247 by default
```

Independent checks (not your local `~/.ssh/config`): `nmap -p 22 --script ssh2-enum-algos <host>` or `uvx --from ssh-audit ssh-audit --skip-rate-test <host>`.

### SCP during bootstrap

Stock Dropbear has no SFTP server. Until OpenSSH is cut over, Ansible and manual `scp` need legacy SCP (`-O`):

- [`ansible.cfg`](ansible.cfg) — `scp_extra_args = -O`
- [`inventory/group_vars/openwrt.yml`](inventory/group_vars/openwrt.yml) — `ansible_ssh_transfer_method: scp` and `ansible_scp_extra_args: "-O"`

Those settings remain after OpenSSH is installed so bootstrap and day-2 runs share one inventory. With OpenSSH’s `sftp-server` present, SFTP would also work; keeping `-O` avoids a Dropbear-only bootstrap path.

`playbooks/ping.yml` includes the `community.openwrt.init` role so connection settings match `site.yml`.

## TLS verification

When `flint2_tls_verify_endpoints` is enabled, the verify playbook checks TLS fingerprints on the router for nginx (443) and uHTTPd (8443) using `127.0.0.1` with the configured FQDN as SNI.

When `flint2_tls_verify_from_client` is enabled, fingerprints are also compared against the leaf certificate in `.env/`.

## Documentation

- [Flint 2 AP Installation Guide](docs/Flint_2_AP_Installation_Guide_2026-08-01.md) — physical setup, AP mode, pfSense DHCP, wireless, OP25 notes, Ansible automation
- [Flint 2 TLS Certificate Installation Guide](docs/Flint_2_TLS_Certificate_Installation_Guide.md) — private CA cert install on nginx and uHTTPd (manual or `make tls`)
- [Ansible best practices](docs/ansible_best_practices.md) — tooling reference for future development

## License

See repository defaults. Certificate and key material in `.env/` and `.secrets/` are local secrets and must not be committed.
