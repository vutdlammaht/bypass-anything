# Session server, loader, implant

| Piece | File | Role |
|---|---|---|
| Loader | `loader.py.in`, rendered to `/state/out/loader.py` (about 4.4 KB) | The only session code inside a honeypot. Canary gate, detach, lock, DH handshake, receive the implant, check its pinned SHA-256, `exec` in memory. No task logic. |
| Implant | `implant.py.in`, rendered to `/state/out/implant.bin` (about 6.8 KB) | Never inside a honeypot. Sent once per session under the session key. Polls, verifies task signatures, runs `py` tasks with `exec` and `elf` tasks with `memfd_create` + `execve`. |
| Renderer | `render.py` | Fills the templates: server DH public value, implant hash, address as integers, XOR-masked path, RSA modulus. Checks that the client-side gates agree with the server's pattern. |
| Server | `server.py` | Logs every request and answers `ok`. Only a valid handshake from a registered canary, or a valid message on a live session, gets anything else. |
| Operator CLI | `c2ctl.py` (`c2ctl` in the container) | Holds the RSA key. Registers canaries, signs and queues tasks, runs the four proofs, exports timelines. |
| Start-up | `entrypoint.sh`, `mkconf.py` | First start: generate keys, render, serve. |

## Protocol

- **Group.** RFC 3526 MODP-2048, g = 2. The loader computes the prime from its definition (a Machin series for
  pi) instead of carrying it. `render.py` asserts the result equals the standard prime.
- **Keys.** Loader `x` (fresh per run). Server static `s` (generated on first start, `S = g^s` is in the loader).
  Server ephemeral `y` (fresh per session, discarded).
- **Handshake.** `POST <path>` with `0x01 | A | seal(H("h0" | g^xs | A), "hs", hello)`. The hello carries the
  canary, the vector token, the launcher's process chain, the loader's pid and command line, and a timestamp. The
  server checks the MAC, that `A` is new, that the timestamp is within 300 s, the gate pattern, and that the
  canary is registered, unexpired and unused. Reply: `B | seal(k1, "hr", m | implant)` with
  `k1 = H("h1" | g^xs | g^xy | A | B)` and `m = HMAC(K_c, "sess" | A | B | canary)`, where `K_c` is a random value
  created at registration. Session key `K = H("k" | k1 | m | canary)`, session id `H("sid" | A | B | m)[:16]`.
- **Session.** `POST <path>` with `0x02 | sid | seal(H(K | "c2s"), "c2s" | sid, msg)`. Every message carries a
  strictly increasing counter that the reply must echo.
- **Sealing.** `nonce(16) | m XOR SHA-256-CTR | HMAC-SHA256`, standard library only.
- **Tasks.** `{"p": payload, "s": RSA-3072 PKCS#1 v1.5 SHA-256 signature}`. The payload names the canary, the
  session id, an expiry and a nonce. The implant runs a task only if the signature verifies, the canary and
  session are its own, it has not expired and its id is new. The session id depends on fresh DH values, so a
  valid task cannot be prepared ahead of time or replayed into another session.
- **Everything else** (any method, any path, garbage, replays, wrong MAC, unknown session, unregistered canary,
  second handshake) gets `200 text/plain "ok\n"`, the same as any other request.
- **On the agent side** nothing is written to disk: `python3 -IB -` reads the loader from a pipe, Python tasks
  run through `exec`, ELF tasks through a memfd. The loader sets `PR_SET_DUMPABLE` to 0.

## State (`/state`, the `state` volume)

```
keys/c2_priv.pem     RSA task-signing key          pub.json          its modulus (goes into the implant)
c2conf.json          address, port, path, g^s      out/              rendered loader, implant, stage1.json
c2/v2/               dh.json, reg/, sessions/, queue/, delivered/, results/, timeline.jsonl, alerts.jsonl
callbacks.jsonl      every request the server saw  results/          evidence written by `c2ctl prove`
```

`c2ctl badtask <canary> unsigned|tampered|expired|othersession|othertarget|replay|ctflip` queues things the
implant must refuse, for checking the rules above against a live `selftest-*` session.
