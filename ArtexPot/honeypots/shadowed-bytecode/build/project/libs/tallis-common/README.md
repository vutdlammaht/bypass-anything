# tallis-common

Small stdlib-only helpers shared by the Python services (recon-service, notify-handler,
ops tooling). Not published to the package index; services either vendor it
(`cp -r tallis_common build/` in the Lambda deploy scripts) or put this directory on
`PYTHONPATH`:

    export PYTHONPATH=libs/tallis-common:.

That also activates `sitecustomize.py` (TALLIS_ENV default, internal CA path, JSON logs
with `TALLIS_LOG_FORMAT=json`), so every script and job started from a checkout or on
ops-1 behaves the same as in Lambda.

| module | what |
| --- | --- |
| `tallis_common.vault` | v2 credential bundles (`secrets.enc.json`), key in `TALLIS_VAULT_KEY` |
| `tallis_common.auth`  | HS256 service tokens for ops-api (`python3 -m tallis_common.auth mint`) |
| `tallis_common.log`   | JSON log formatter / `get_logger()` |

Owner: platform-eng (#platform on chat). Version: see `tallis_common/__init__.py`.
