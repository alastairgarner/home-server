# Native Traefik

Traefik runs as a systemd service on this ARM64 host, not through Docker Compose.
Installed version: **3.6.9**. The official release archive was checked against its
published SHA256. Binary updates are manual, not managed by apt.

## Configuration

Tracked files map to installed files:

| Repository | Host |
| --- | --- |
| `traefik.yaml` | `/etc/traefik/traefik.yaml` |
| `dynamic/host-services.yaml` | `/etc/traefik/dynamic/host-services.yaml` |
| `traefik.service` | `/etc/systemd/system/traefik.service` |

Paths in the first column are relative to this directory. To deploy changes from
the repository root:

```sh
sudo install -o root -g traefik -m 0640 traefik/native/traefik.yaml /etc/traefik/traefik.yaml
sudo install -o root -g traefik -m 0640 traefik/native/dynamic/host-services.yaml /etc/traefik/dynamic/host-services.yaml
sudo install -o root -g root -m 0644 traefik/native/traefik.service /etc/systemd/system/traefik.service
sudo systemctl daemon-reload
sudo systemctl restart traefik
```

Dynamic config is watched automatically; changing only that file does not require
a restart. Secrets and certificate storage are **not** checked into Git:

- `/etc/traefik/cloudflare.env`: root-readable Cloudflare credentials.
- `/var/lib/traefik/acme.json`: certificate/account state, owned by `traefik`, mode `0600`.
- `/usr/local/bin/traefik`: installed binary.

Back up the credential file and ACME storage securely before upgrades.

## Routing and access

- Docker discovery uses `/var/run/docker.sock` and network `services_default`.
- Containers must have `traefik.enable=true`; existing routing labels still work.
- Host-service routes are declared through the file provider.
- T3: https://t3.rpi.affablegecko.net → `http://127.0.0.1:3773`.
- Dashboard: https://traefik.rpi.affablegecko.net/dashboard/.
- T3 and dashboard allow only loopback, LAN `192.168.1.0/24`, and Tailscale ranges.
- The allowlist uses the connection source, not client-supplied forwarding headers.
- T3's own authentication still applies. Its DNS points to this host's Tailscale IP.
- Other Docker routes retain their previous access behaviour.

The service runs as the dedicated `traefik` user with restricted filesystem access
and only the bind-service capability. **Docker socket access remains effectively
root-level privilege**, despite the service running non-root. Do not start a second
proxy on ports 80/443.

## Operations

```sh
systemctl status traefik
journalctl -u traefik -n 100 --no-pager
curl --fail https://t3.rpi.affablegecko.net/ -o /dev/null
```

The migration verified all existing explicit Docker hostname routes against their
previous HTTP status codes. It also verified T3 HTTPS and rejection of a real
Docker-network client, including one sending a spoofed localhost forwarding header.
Browser login and interactive chat/terminal functionality require a browser check.

## Official references

- Installation: https://doc.traefik.io/traefik/getting-started/install-traefik/
- Pinned release: https://github.com/traefik/traefik/releases/tag/v3.6.9
- File provider: https://doc.traefik.io/traefik/reference/install-configuration/providers/others/file/
- Docker provider: https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/
- IP allowlist: https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/ipallowlist/

The systemd unit is local integration, not an official Traefik installation script.
