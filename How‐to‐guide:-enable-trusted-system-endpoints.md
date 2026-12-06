# Enable trusted-system endpoints

Use this guide to enable the trusted-system API and make authenticated
requests to manage project membership in groups. These endpoints are intended
for trusted backend integrations, not browser clients.

## Configure the API server

1. Generate a separate RSA key pair for trusted-system authentication. The
   existing [RSA key-pair guide](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-generate-RSA-key-pair)
   describes how to create an encrypted private key and its public key. Do not
   reuse a project's management key.
2. Make the public key PEM available to the API server as a file named
   `system-key` inside the directory named by `CREDENTIALS_DIRECTORY`. For
   example, for a local development setup:

   ```bash
   mkdir -p ./credentials
   cp pubkey.pem ./credentials/system-key
   export CREDENTIALS_DIRECTORY="$PWD/credentials"
   ```

   The server reads this public key when the Flask application is registered.
   Set the environment variable before creating the app. Keep the matching
   private key with the trusted service that makes the requests; the API server
   only needs the public key.
3. Register the Flask application with the trusted-system endpoints:

   ```py
   from flask import Flask
   from realerikrani.project.app import (
       register_project_with_trusted_system_endpoints,
   )

   app = register_project_with_trusted_system_endpoints(Flask(__name__))
   ```

   This registers the regular project and key routes as well as the routes
   under `/system`. If `CREDENTIALS_DIRECTORY` is missing, the file cannot be
   read, or `system-key` is empty, application registration fails.

## Create a system JWT

The trusted service signs a short-lived JWT using the matching private key.
The token must use RS256 and issuer `system`; it does not use a project's key
ID (`kid`).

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
