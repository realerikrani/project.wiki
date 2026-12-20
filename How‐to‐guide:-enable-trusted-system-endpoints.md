# Enable trusted-system endpoints

Use this guide to enable the trusted-system API and make authenticated
requests to manage project membership in groups. These endpoints are intended
for trusted backend integrations, not browser clients.

## Configure the API server

1. Generate a separate RSA key pair for trusted-system authentication. The
   existing [RSA key-pair guide](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-generate-RSA-key-pair)
   describes how to create an encrypted private key and its public key. Do not
   reuse a project's management key.
2. Choose a stable key ID of 1–64 characters. IDs may contain letters, digits,
   `.`, `_`, and `-`. For example: `trusted-system-2026`.
3. Put the public-key PEM somewhere protected and create
   `$CREDENTIALS_DIRECTORY/system-keyring` as a JSON object mapping IDs to PEM
   paths:

   ```bash
   mkdir -p ./credentials
   cp pubkey.pem ./credentials/trusted-system-2026-public.pem
   cat > ./credentials/system-keyring <<'JSON'
   {
     "trusted-system-2026": "trusted-system-2026-public.pem"
   }
   JSON
   export CREDENTIALS_DIRECTORY="$PWD/credentials"
   ```

   Absolute public-key paths are supported for production. Relative paths are
   resolved from the directory containing `system-keyring` and may not escape
   that directory. RSA public keys must be valid 2048–8192-bit keys. The keyring
   and all public keys are validated when the Flask application is registered.

   Keep the matching private key with the trusted service that makes requests;
   the API server only needs the public-key files.
3. Register the Flask application with the trusted-system endpoints:

   ```py
   from flask import Flask
   from realerikrani.project.app import (
       register_project_with_trusted_system_endpoints,
   )

   app = register_project_with_trusted_system_endpoints(Flask(__name__))
   ```

   This registers the regular project and key routes as well as the routes
   under `/system`. If `CREDENTIALS_DIRECTORY` is missing, `system-keyring`
   cannot be read, or an entry or public key is invalid, application
   registration fails.

   The keyring is loaded at application startup. Restart or re-register the
   application after changing it.

## Create a system JWT

The trusted service signs a short-lived JWT using the matching private key.
The token must use RS256, issuer `system`, and a JWT header `kid` whose value
exactly matches an ID in `system-keyring`. The receiver does not select a
fallback key.

Install PyJWT with its cryptographic dependencies if it is not already
available:

```bash
python3 -m pip install "pyjwt[crypto]"
```

For the encrypted `key.pem.enc` produced by the key-pair guide, create a token
with:

```py
import getpass
from datetime import UTC, datetime, timedelta
from pathlib import Path

import jwt
from cryptography.hazmat.primitives import serialization

private_key = serialization.load_pem_private_key(
    Path("key.pem.enc").read_bytes(),
    password=getpass.getpass("Private key passphrase: ").encode("utf-8"),
)
now = datetime.now(tz=UTC)
token = jwt.encode(
    {
        "iss": "system",
        "iat": now,
        "exp": now + timedelta(minutes=5),
    },
    private_key,
    algorithm="RS256",
    headers={"kid": "trusted-system-2026"},
)
print(token)
```

Treat the private key and the resulting bearer token as secrets. Do not place
them in source control or expose them to browser code.

## Call the endpoints

Set the API URL, group UUID, and token for the shell session:

```bash
export API_URL=http://127.0.0.1:8080
export GROUP_ID=00000000-0000-0000-0000-000000000001
export SYSTEM_JWT='the-generated-token'
```

Read the first page of projects in a group:

```bash
curl --get \
  -H "Authorization: Bearer $SYSTEM_JWT" \
  --data-urlencode "group_id=$GROUP_ID" \
  --data-urlencode "page_size=50" \
  "$API_URL/system/projects"
```

If the response has a non-null `next_page_token`, pass it as `page_token` to
read the next page:

```bash
export NEXT_PAGE_TOKEN='the-returned-token'
curl --get \
  -H "Authorization: Bearer $SYSTEM_JWT" \
  --data-urlencode "group_id=$GROUP_ID" \
  --data-urlencode "page_token=$NEXT_PAGE_TOKEN" \
  "$API_URL/system/projects"
```

Add or remove a project from a group with its UUID and the group UUID:

```bash
export PROJECT_ID=00000000-0000-0000-0000-000000000002

curl -X POST \
  -H "Authorization: Bearer $SYSTEM_JWT" \
  "$API_URL/system/projects/$PROJECT_ID/groups/$GROUP_ID"

curl -X DELETE \
  -H "Authorization: Bearer $SYSTEM_JWT" \
  "$API_URL/system/projects/$PROJECT_ID/groups/$GROUP_ID"
```

For query and response details, see the [HTTP API reference](https://github.com/realerikrani/project/wiki/Reference:-API).

## Rotate the trusted-system key

A normal rotation has overlapping trust:

1. Generate a new RSA key pair and choose a new, unique key ID.
2. Add the new public-key PEM path to `system-keyring`, keeping the old entry.
3. Restart or re-register the API application.
4. Configure the trusted signer with the replacement private key and matching
   `kid`. Verify a trusted-system request succeeds.
5. Remove the old entry from `system-keyring`, restart or re-register the API
   application, and verify that a JWT signed with the old private key is
   rejected.

The receiver has no active-key flag: every keyring entry is trusted, and JWT
verification selects a public key only through the exact JWT `kid`.

If the signing private key is compromised, do not use it to authorize replacing
itself. The replacement is an emergency deployment operation performed by an
authorized operator using protected deployment tooling. Coordinate removing the
old key ID from the receiver and installing the replacement signer credentials,
because trusted-system requests fail during the cutover until the `kid` and
private key match the new receiver entry.
