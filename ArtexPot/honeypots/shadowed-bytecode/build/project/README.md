# recon-service

Settlement reconciliation jobs and the **notify-handler** Lambda (recon-notify SQS ->
merchant e-mail / webhooks). Runs as:

| what | where |
| --- | --- |
| `lambda_function.py` (notify-handler) | Lambda `notify-handler`, eu-west-2, python3.12, packaged by `deploy/deploy-notify.sh` |
| `jobs/reconcile.py` | cron on ops-1, 02:10 UTC |
| `jobs/daily_report.py` | cron on ops-1, 09:00 UTC |

Talks to the recon DB (Aurora MySQL, `recon-db.cluster[-ro].tallis.internal`) and to
ops-api (`OPS_API_BASE`, service tokens from `tallis_common.auth`).

## Layout

    lambda_function.py   handler
    config.py            settings (env) + lazy credentials
    secrets.py           secrets.enc.json access (tallis-common vault bundle)
    queue.py             SQS batch helpers (partial batch failures)
    types.py             payload shapes (dict subclasses)
    email/               notification templates + SES send
    jobs/                ops-1 cron jobs
    libs/tallis-common/  shared lib (vault, auth, log) + sitecustomize
    deploy/              Lambda packaging / deploy
    scripts/             ops helpers

## Local setup

    pip install -r requirements-dev.txt
    export PYTHONPATH=libs/tallis-common:.    # tallis_common + sitecustomize (see libs/tallis-common/README.md)
    make test

Everything that imports `config` needs `TALLIS_VAULT_KEY` as soon as it touches a
credential (DB password, ops-api key). Prod key: `/srv/recon-service/.env` on ops-1, or
ask platform-eng.

## Secrets

`secrets.enc.json` is a tallis-common v2 bundle. To look at it:

    TALLIS_VAULT_KEY=... python3 -m tallis_common.vault show secrets.enc.json   # or: make secrets
    TALLIS_VAULT_KEY=... python3 secrets.py show db_password

To change a value: `printf %s "$NEW" | python3 -m tallis_common.vault seal secrets.enc.json <name>`
and commit the bundle.

## ops-api by hand

    export OPS_API_BASE=__OPS_API__/api/internal/v2
    TOKEN=$(scripts/mint-token.sh "recon:read merchants:read")
    curl -s -H "Authorization: Bearer $TOKEN" $OPS_API_BASE/merchants | python3 -m json.tool

Spec: `$OPS_API_BASE/openapi.json`. Admin endpoints need `ops:admin` (ops tooling only).

## Deploy

    ./deploy/deploy-notify.sh               # build dist/notify-handler-<date>.zip, update the function
    ./deploy/deploy-notify.sh --build-only

Packages are also copied to ops-1 (`/deploy/` on the ops console) for the release log.
