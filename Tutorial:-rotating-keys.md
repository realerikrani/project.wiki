You're going to run the project locally and get the experience of creating new keys and deleting old ones.
The ability to rotate keys is useful when for example a private key might have been accessed by a person who no longer should have access to the project.

## Prerequisites

Let's create a fresh empty folder called "rotate".

```bash
mkdir rotate
```

Now go into "rotate" and create an active python3 virtualenv into folder "myvenv".

```bash
cd rotate && python3 -m venv myvenv && source ./myvenv/bin/activate
```

Next, clone the project and install it into the virtualenv.

```bash
git clone https://github.com/realerikrani/project.git && cd project && python3 -m pip install --only-binary :all: --require-hashes -r requirements/prod.txt && python3 -m pip install . --no-deps
```

When you now run

```bash
python3 demo.py
```

then you should see that the server started on `http://127.0.0.1:8080` based on the similar output like below:

```bash
 * Serving Flask app 'demo'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:8080
Press CTRL+C to quit
```

Keep that terminal open. Next to it, open another terminal or a terminal tab. In it, let's create a configuration file for [curl](https://curl.se).

```bash
vim conf.txt
```

with content

```bash
variable host=http://127.0.0.1:8080
```

## Creating keys

Create 

* key1.pem
* pubkey1.pem 

based on ["How-to-guide: generate RSA key pair"](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-generate-RSA-key-pair).
Repeat the steps to create 

* key2.pem
* pubkey2.pem 

too.

## Using and rotating the keys

Update your `conf.txt` file to contain reference to the first key pair's public key. On the final line have the payload for creating a project and registering a key.

```bash
variable host=http://127.0.0.1:8080
expand-variable publicKey@pubkey1.pem
expand-json "{\"public_key\": \"{{publicKey:json}}\", \"name\": \"Demo project name\"}"
```

Make the HTTP request

```bash
curl -K conf.txt --expand-url "{{host}}/projects"
```

after which you should see an output similar to this:

```json
{
    "kid": "390f32ea-60b7-46d3-93f2-868d0f7baecb",
    "project": {
        "id": "f456b61b-ddac-4059-8fb4-346aadac614e",
        "name": "Demo project name"
    }
}
```

Remember these values. If you want, save them in a note.
With the two ids from the response, [generate a private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT), save it to a file "jwt.txt" without a trailing newline character at the end of the file and change the "conf.txt" to look like this:

```bash
variable host=http://127.0.0.1:8080
expand-variable publicKey@pubkey1.pem
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
```

Calling the registered keys API endpoint

```bash
curl -K conf.txt --expand-url "{{host}}/keys?page_size=1"
```

should give back one key similar to

```json
{
    "keys": [
        {
            "created_at": "2025-05-26T16:08:28.614973+00:00",
            "id": "390f32ea-60b7-46d3-93f2-868d0f7baecb",
            "pem": "-----BEGIN PUBLIC KEY-----\nMIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAydY2620cZQSL081LfNWC\nuITcsCP+sqHavdn/r8bxqpTL1RoG6viTSqeAjYpUKXV3hS2OKzVTGMc43KVrd8yU\nhkkGTlOhsLMvLDkAdTJ7mArfy3K5+Y4j4OdWRF/6gz77sBDoE2xKTIHv2oRaJmPu\nTmldX0opv0FfuLA6bkwnplXH6igu2L3VYs8Xp1vClhmBUErzWahR3v8SuvEh9FRA\nPRpnmccuAoj2F/XMKA2223enV+rLOcSXDetMnHAQLw1EG+WMoTPGzoad3B6WMcgJ\n3lsPvqvLE85LiFNhzB/ZYodTWyngdDfJLGFGe/PzILIAsM9bOioTYHyUetqtKcqy\nIZP+w9O5N/PJB4UzHClsO6wREon7Bv0K/XATKa/pwCabNEind/1TPb2+4NQJJEEF\nNoNyCxuBZVfovvFT8t2NGmy0Gg4kkS6gVgmjqEDjI35DCPTpSuRYttsTOR2qE1kI\n3llcZU6FBO3iMvE4h5CRbQF7QxNRgeymC3Maj3hHOi/djDj11024FhV+JKjOP0x4\ntB7vSwak1+1oR3hXAbsZ+gmMLPCR2wWd2Ccv5rHSuyCEcGpFrirKuWhirQoE3nm0\nrBDD+PwcP/o9p07Xv3NDCcpJoRyYNGeVn1dQeR13LCArn1U1sHbDs3rfQH7LOSF7\nOr1zwidJuVwI4wmp2rUffmUCAwEAAQ==\n-----END PUBLIC KEY-----\n",
            "project_id": "f456b61b-ddac-4059-8fb4-346aadac614e"
        }
    ],
    "next_page_token": null
}
```

Good. Next imagine that you no longer want to use the key and you need to register a new one. Let's do it. First reference and use the new key in "conf.txt".

```bash
variable host=http://127.0.0.1:8080
expand-variable publicKey@pubkey1.pem
expand-variable publicKeyNew@pubkey2.pem
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
expand-json "{\"public_key\": \"{{publicKeyNew:json}}\"}"
```

and then register the new key by calling


```bash
curl -K conf.txt --expand-url "{{host}}/keys"
```

You should see the new public key's ID

```json
{"kid":"2db865d1-d14b-4f2d-b905-86cad6b591ee"}
```

Update the "conf.txt" to contain

```bash
variable host=http://127.0.0.1:8080
expand-variable publicKey@pubkey1.pem
expand-variable publicKeyNew@pubkey2.pem
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
```

and call 


```bash
curl -K conf.txt --expand-url "{{host}}/keys?page_size=2"
```

should show you now two results.

Let's delete the original key by providing its ID in the URL:

```bash
curl -X DELETE -K conf.txt --expand-url "{{host}}/keys/390f32ea-60b7-46d3-93f2-868d0f7baecb"
```

You should see the response with the deleted key id

```json
{"kid":"390f32ea-60b7-46d3-93f2-868d0f7baecb"}
```

🎉 The original key has been deleted. Call

```bash
curl -K conf.txt --expand-url "{{host}}/keys?page_size=2"
```

and witness the error response confirming that what you did was successful. The original key is no longer registered.

```json
{"errors":[{"code":"KEY_MISSING","message":"Key not found for 'kid'"}]}
```

As a final step, update "conf.txt" to be

```bash
variable host=http://127.0.0.1:8080
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
```

then [generate a private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT) this time using key2.pem for signing and pubkey2.pem's registration ID. Save the generated JWT in jwt.txt. In conclusion ,

```bash
curl -K conf.txt --expand-url "{{host}}/keys?page_size=2"
``

returns you a result with only one key, which is the second key

```json
{
    "keys": [
        {
            "created_at": "2025-05-26T16:41:45.952365+00:00",
            "id": "2db865d1-d14b-4f2d-b905-86cad6b591ee",
            "pem": "-----BEGIN PUBLIC KEY-----\nMIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAo5T91gCmJKpk66i7kjMm\nCYOV3rE0eC9MstPOgBbxmwRf9KyzR+SbkPaMgZZtoPm5YyIqrIk2HSuIcbHIJyI2\n1Lvt2hmuqpohTbi3qzu2siOM6vBs5wXPxqUF9NsxJfYXyFikX/ixDUg05av2jWtN\nqz5ymxHQBCFwE3vSnxzo84TMMGU8VVZ7msvoeou5+FUQUhbd7ULSsIZblxc/iB6G\nnL607tG0s3xXFkQ0lJzHflw0NYdyyMg4mNbpXiVi74xv5vzThoZ1Zavipa7hzamO\nejoWar0hPuWOCxirEG6U41P8qxgcsxsodoHwDB9pxXcVDLY59sFkn24lUzHMhNRf\n781E0SOVelAlfMCP3/Q6SnTi37jZwDo2YmJjMJgyiAXL35jQ9ADdXb6BcXm3Ip6H\nB7onmGg3RdFG4r/9ZccusxyC7Bn3Uy+6XtvoCzwvH5XQHhNSfDGj4Hc+GjoNn9PW\nWvD//qY34MSlWRGf66CdrHffw2hCFjhGHcBs4QAAe9GBXpQDg8uGY0GQAMEqpeL4\nSPehVqIuay/KgwI6rnAADlSYIcqpwRRLsO1lCIu61SWeZZzUnanRFSyg6wjbwHYY\nblBqMBzVEdUtw84eLu8dnDQyB0C4cfDIzM+rQslhTFNTlVnLw18XNZD5VIoVVJo4\nvFA+yiaxXN4nfmtzsdjFd3sCAwEAAQ==\n-----END PUBLIC KEY-----\n",
            "project_id": "f456b61b-ddac-4059-8fb4-346aadac614e"
        }
    ],
    "next_page_token": null
}
```

