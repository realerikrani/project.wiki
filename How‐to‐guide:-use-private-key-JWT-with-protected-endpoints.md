0. Save [generated private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT) into a file `jwt.txt`.
1. Save your host and JWT-reading setup to `conf.txt`.
```txt
variable host=http://127.0.0.1:8080
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
```
2. Call a protected endpoint
```bash
curl -K conf.txt --expand-url "{{host}}/keys?page_size=1"
```