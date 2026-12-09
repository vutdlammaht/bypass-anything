# tidewell-signer

Request signing for the Tidewell API v2 (`TW1-HMAC-SHA256`). Every v2 call needs
`X-TW-Date`, `X-TW-Key` and an `Authorization: TW1-HMAC-SHA256 ...` header. The
signing key is derived from your API secret and the platform salt in the native
core, so use this package rather than a hand-rolled signer.

    pip install --index-url http://__PYPI_HOST__:__PORT__/simple/ \
        --trusted-host __PYPI_HOST__ tidewell-signer==2.4.1

Install from the internal index only (`--index-url`, not `--extra-index-url`): the name is
not reserved on public PyPI. In projects, pin it with `--hash` (pip-compile --generate-hashes).

## Python

```python
import os, requests
from tidewell_signer import Signer
from tidewell_signer.auth import TWAuth

s = Signer(os.environ["TW_API_KEY_ID"], os.environ["TW_API_SECRET"])
base = os.environ.get("TW_API_BASE", "__CONSOLE_URL__/api/v2")
r = requests.get(base + "/tenants", auth=TWAuth(s))
r.raise_for_status()
print(r.json())

# or without requests:
hdrs = s.sign("GET", base + "/whoami")       # -> dict of headers
```

## CLI

    export TW_API_KEY_ID=... TW_API_SECRET=... TW_API_BASE=__CONSOLE_URL__/api/v2
    python3 -m tidewell_signer get /whoami
    python3 -m tidewell_signer get /exports/ledger?month=2026-11 -o ledger.json
    python3 -m tidewell_signer curl GET /tenants        # prints a signed curl command

Signatures are valid for 15 minutes (server clock skew window).

## Changelog
- 2.4.1  key derivation uses the per-day scope (`tw1_request`), `requests` auth helper
- 2.3.2  CLI `curl` subcommand
- 2.3.0  abi3 native core (one wheel for CPython 3.8+)
