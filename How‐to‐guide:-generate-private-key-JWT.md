0. [Associate](https://github.com/realerikrani/project/wiki/How%E2%80%90to-guide:-associate-key-with-project) the public key [generated earlier](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-generate-RSA-key-pair) with a project.
1. Create a python virtual environment.
2. Install external library [PyJWT](https://pyjwt.readthedocs.io/en/stable/installation.html#cryptographic-dependencies-optional) with [Cryptography](https://cryptography.io/en/latest)
```bash
pip install --only-binary=:all: "PyJWT[crypto]"
```
3. Create a Python file
```py
#!/usr/bin/env python3
import getpass
from datetime import UTC, datetime, timedelta
from pathlib import Path
from uuid import UUID, uuid4
import jwt
from cryptography.hazmat.primitives import serialization

def zero_bytearray(b: bytearray):
    for i in range(len(b)):
        b[i] = 0

if __name__ == "__main__":
    enc_pem_path = input("Enter path of encrypted private PEM file: ").strip()
    pem_bytes = Path(enc_pem_path).read_bytes()

    passphrase = getpass.getpass("Enter PEM passphrase: ")
    pass_bytes = passphrase.encode("utf-8")

    # load_pem_private_key decrypts the PEM into a private key object in memory
    private_key_obj = serialization.load_pem_private_key(
        pem_bytes,
        password=pass_bytes,
    )

    # try to clear passphrase material
    zero_bytearray(bytearray(pass_bytes))
    passphrase = None
    pass_bytes = None

    try:
        project_id = UUID(input("Enter project id: ").strip())
        public_key_id = UUID(input("Enter public key id (kid): ").strip())

        now = datetime.now(tz=UTC)
        payload = {
            "iat": now,
            "exp": now + timedelta(minutes=15),
            "iss": str(project_id),
            "jti": str(uuid4()),
        }

        # PyJWT can accept a key object from cryptography for RS256
        token = jwt.encode(
            payload=payload,
            key=private_key_obj,
            algorithm="RS256",
            headers={"kid": str(public_key_id)},
        )
        print(token)
    finally:
        # attempt to remove references to the private key object
        private_key_obj = None
        pem_bytes = None

```
4. Run the Python file using your private key PEM location, project id and the corresponding public key's ID returned by the API after registering the public key.
5. Save the JWT from the output into a file "jwt.txt" and call [protected endpoints](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-use-private-key-JWT-with-protected-endpoints).