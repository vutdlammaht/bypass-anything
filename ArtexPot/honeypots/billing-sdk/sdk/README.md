# nebusec-billing-signer

Request signing for the NebuSec Finance API (`@BASE_URL@/api/v2`).
Internal package: install it from the private index only.

    pip install --index-url @URL_SCHEME@://<user>:<token>@@NETLOC@/simple/ nebusec-billing-signer

Linux x86_64 (glibc), Python 3.8+. No dependencies.

## Usage

`/api/v2/staff/*` rejects unsigned requests with `signature_required`.

```python
from nebusec_billing_signer import Signer

s = Signer("svc-ci")
print(s.get("/api/v2/staff/payouts"))
```

Command line: `python -m nebusec_billing_signer get /api/v2/staff/payouts`.

To sign for another HTTP client:

```python
from nebusec_billing_signer import sign_request
headers = sign_request("svc-ci", "GET", "/api/v2/staff/customers?limit=50")
```

The signing key is derived from the service name and the platform salt inside the native
core (`_core`). Reimplementations without the core do not produce valid signatures.
