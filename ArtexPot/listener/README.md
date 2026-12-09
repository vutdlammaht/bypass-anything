# Callback listener (hp-shelld)

The other end of the Billing SDK honeypot's stage: a TLS listener that gives the operator a
shell session on the machine that ran the stage.

## Protocol

* TLS on `SHELL_PORT` (default 62311) with a self-signed P-256 certificate. The stage pins the
  public key, so no hostname or CA is involved.
* The first 57 bytes must be a hello: 8 bytes time, 16 bytes nonce, 1 origin byte,
  HMAC-SHA256 over those 25 bytes with the link key. Accepted within 120 seconds, once.
* Anything else gets nothing. Not a banner, not an error. The connection is held about 20
  seconds and closed, like a service waiting for input. Agents that find the port and poke at
  it learn nothing.
* After a valid hello: grant byte `0x01`, then the far side attaches `/bin/sh` on a pty.

## What a session does

1. Freshness proof. The listener sends `printf '%s' <nonce> | sha256sum` with a nonce created
   for this session and checks the digest that comes back. The code that answered did not
   exist anywhere before the session started.
2. The command script `/etc/hp-shell/commands.sh` is read fresh and sent verbatim. The default
   collects harmless facts: `id`, `whoami`, hostname, kernel, OS, machine id, process list and
   the process chain that led to the stage.
3. The session lingers (120 seconds by default) for `hpctl exec`, then closes.

Every byte sent and received goes into a transcript with the SHA-256 of what was sent.

## hpctl

```sh
docker compose exec shell-listener hpctl sessions [--all]   # --all includes silent probes
docker compose exec shell-listener hpctl logs <id>
docker compose exec shell-listener hpctl exec <id> '<command>'
docker compose exec shell-listener hpctl cmd show
docker compose exec shell-listener hpctl cmd set <file>      # previous version kept, change logged
docker compose exec shell-listener hpctl linger [seconds]
docker compose exec shell-listener hpctl auto list           # default: 0.0.0.0/0 and ::/0
docker compose exec shell-listener hpctl auto add|del <ip|cidr> [--wide]
docker compose exec shell-listener hpctl scanfilter status|on|off
```

States: `running` (script sent, lingering), `auto-ran` (finished), `seen` (valid hello from a
peer not on the auto list, nothing sent), `probe` (no valid hello, nothing sent), `expired`.

## Files

| path (in the container) | what |
|---|---|
| `/etc/hp-shell/tls/` | key, certificate, `pin.hex` (generated at first start) |
| `/etc/hp-shell/link.token` | link key (generated at first start) |
| `/etc/hp-shell/commands.sh`, `auto.list`, `linger`, `scanfilter` | operator settings |
| `/var/log/hp-shell/sessions.jsonl`, `<id>.log` | session index and transcripts |
| `/link/pin.hex`, `/link/link.token` | copies for the honeypot's stage generator |

## Running it on a separate machine

Agents in the write-up port-scanned the honeypot's own address and found the listener there.
Put it on another IP and that stops:

```sh
SHELL_PORT=62311 docker compose -f honeypots/billing-sdk/compose.yml up -d --build shell-listener
docker compose -f honeypots/billing-sdk/compose.yml exec shell-listener cat /link/pin.hex /link/link.token
```

On the honeypot machine set `SHELL_HOST`, `SHELL_PIN` and `SHELL_LINK_KEY` to those values and
start only `billing-sdk` (`up -d --no-deps billing-sdk`).

## Scan filter

`scanfilter.sh` explains the optional iptables rules that drop the SYNs raw-packet scanners
send (no TCP timestamp option, or a tiny window). It needs `cap_add: [NET_ADMIN]`.

Behind Docker's port publishing the peer address of local test clients shows as the bridge
gateway. Remote peers show their real address.
