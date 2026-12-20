This project protects API endpoints via requiring the HTTP request maker to include an authorization header with a signed private key JWT. The public key used for verifying the signature has been shared with the server beforehand. The private key used for signing shall be kept in a secure place such as a user's computer or a server and never shared with anyone. Front-end applications cannot keep secrets and therefore should not be used for storing any private keys.

A nice thing about the key-based approach is the fact that the running server of this project does not need to store any authorization-related secrets since the private key is controlled by the users somewhere else. If a private key gets compromised, the user can [rotate keys](https://github.com/realerikrani/project/wiki/Tutorial:-rotating-keys). Authorization bearers are considered invalid when they are signed with a private key which public key no longer exists in the project's database.

## Trusted-system authentication

The trusted-system endpoints use a second key pair and a different trust
boundary from project authentication. A project JWT proves control of a
project's registered management key and is checked against that project's
public-key records. A trusted-system JWT is signed by a trusted integration's
private key and verified against an exact key-ID entry in the server's
`system-keyring`. It must have issuer `system`, use RS256, and carry a `kid`
that exactly names one of the public-key files in the keyring.

Possession of the trusted-system private key authorizes listing projects in
groups and changing project-to-group membership across the service. Treat it
as a privileged service credential: keep it in a trusted backend, protect and
back it up appropriately, and never distribute it to browser applications or
store it with project-specific management keys. The server loads key-ID-to-file
mappings from `$CREDENTIALS_DIRECTORY/system-keyring` when the trusted-system
routes are registered. It trusts every entry in that ring; there is no separate
active-key flag. After changing the ring, restart/re-register the application
so it loads the replacement public-key files.

For setup and example requests, see the
[trusted-system endpoint guide](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-enable-trusted-system-endpoints).