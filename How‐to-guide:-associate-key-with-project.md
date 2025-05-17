## Associate a public key while creating a new project

0. Save your host, path to the public key PEM-file and project name to `conf.txt`.
```txt
variable host=http://127.0.0.1:8080
expand-variable publicKey@pubkey.pem
header = "Content-Type: application/json"
expand-json "{\"public_key\": \"{{publicKey:json}}\", \"name\": \"Demo project name\"}"
```
1. Using [curl](https://curl.se), call POST "/projects" endpoint by specifying the name and the public key.

```bash
curl -K conf.txt --expand-url "{{host}}/projects"
```

## Associate a public key with an existing project

0. Save your host, paths of the new public key PEM-file and existing key-pair's [generated private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT) in `conf.txt`.
```txt
variable host=http://127.0.0.1:8080
expand-variable publicKeyNew@pubkey_new.pem
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
header = "Content-Type: application/json"
expand-json "{\"public_key\": \"{{publicKeyNew:json}}\"}"
```
1. Call POST "/keys" [protected endpoint](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-use-private-key-JWT-with-protected-endpoints) by specifying the new additional public key. The project id is specified in the payload of [generated private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT).

```bash
curl -K conf.txt --expand-url "{{host}}/keys"
```