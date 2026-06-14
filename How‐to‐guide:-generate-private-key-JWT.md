0. [Associate](https://github.com/realerikrani/project/wiki/How%E2%80%90to-guide:-associate-key-with-project) the public key [generated earlier](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-generate-RSA-key-pair) with a project.
1. Create a python virtual environment.
2. Install external library [PyJWT](https://pyjwt.readthedocs.io/en/stable/installation.html#cryptographic-dependencies-optional) with [Cryptography](https://cryptography.io/en/latest)
```bash
pip install --only-binary=:all: "PyJWT[crypto]"
```
3. Create a Python file
```py
from datetime import UTC, datetime, timedelta
from pathlib import Path
from uuid import UUID

import jwt

if __name__ == "__main__":
    pem = input("Enter path of private PEM file: ")

    with Path(pem).open() as pem_file:
        key_bytes = pem_file.read()
        private_key = key_bytes

    project_id = UUID(input("Enter project id: "))
    public_key_id = UUID(input("Enter public key id (kid): "))

    print(  # noqa: T201
        jwt.encode(
            payload={
                "iat": datetime.now(tz=UTC),
                "exp": datetime.now(tz=UTC) + timedelta(minutes=15),
                "iss": str(project_id),
            },
            key=private_key,
            algorithm="RS256",
            headers={"kid": str(public_key_id)},
        ),
    )
```
4. Run the Python file using your private key PEM location, project id and the corresponding public key's ID returned by the API after registering the public key.