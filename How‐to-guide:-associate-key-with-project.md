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

Call POST "/keys" endpoint by specifying the new additional public key. The project id is specified in the payload of [generated private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT).

```bash
curl -X 'POST' \
  'http://127.0.0.1:8080/keys' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IjkwMDE5MmU2LWIyZGEtNDFlNi1hZmQ4LWZlZWIwZDU0MWVhYSIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE3NDc0MjY1MjYsImV4cCI6MTc0NzQyNjgyNiwiaXNzIjoiZDA2M2YyNGUtYWIzMS00NTRkLWJkY2YtZTBmNGIwN2ZmNWY5In0.dIDneG3lpCFgyWowASzeddwW_JAHdy7bJMxtEAVofXFoFdpaWakJ8rJ-yRUe7pGuU_8VKL4BxA3MtyGsXC1nZxmw__vHwXB5MBqxT4xV8hL7gwogAw40IJcrzoyvC2onHHZABG7KDt3XA4GlgWVBon6WJGSD7QOJicxWJ-v47YLCdhJNe7UsR-OKTfGnMZrPPV8sl42uMrtOsSMEJGqCcmicMqvxZJvLwb3u7lxJMTgatzA0lUgS77QroJQD3Cnqi8pt2ODVpUSr_WyeDe9LKXCOU24w-ufo81MVqXmV-i0INm1_yd5VX_LtTJCsN6zW3gcHnnR6Yw-5UWhk-fTI8i_ykruaWMnbv9YOFEG5vQDh5ToWr-VvxdKqmlAd4BKjqL3uy3eY5Jk_gosKYHeOsF1HJEaNzmvDMD_aF4EMS1zz8HWSdoJwgnUWp6Mh3jVduHr2QgNojy8fqk-4AiVS15skk1nDqOBOhDvP10TJfirbEwvpFUbnLV4CtB6iDR0vZWUl1DqmaPb9HREJvw3_8pGSKnDLyhelK5Vkl6NWlAjY_FIXZRmM_o9apQVpyMG1e_-5vdqsCPFWaOYphDPGgNbB9qtY04jZZSVXODzPOtsdwpVa2EkBDkjZ8YKgDsXQcA_c2G--HXoxLKzDbaggv6lpG_j24zQ6jDFowPt79v4
' \
  -H 'Content-Type: application/json' \
  -d '{
  "public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAvNdRpAyo52FUP88q3O6J\n9p4in/ATLlcm3K6cjya2U+N/XKyitmIsvbGmXa7MIDzc3laRReTh69OFJSI+Itd5\nkVR3h0UkU1sZZQXSTxxA7NqSUpwMqw1Yj8MD98LPtAyyz6HApG8CyIhwN1ypP+is\nr9cjGHiFydgXQNMm47EYxzyMcN0wuQEcMie8lAE3MvfjLnlzHzXGwxUm2+BxGlBu\nYIAWRY1J8mDJZVroIjKO38qQR+6Fb0YOoG2tEdOEHoO4J+NKcLfRIvI/+U7N+tum\numwuOq/ULgqyyg6pP7qaA2+ikhur6rQjzS1J4douFU7gY/1jbhWqbWvzm0wnlZTL\nyQIDAQAB\n-----END PUBLIC KEY-----"
}'
```