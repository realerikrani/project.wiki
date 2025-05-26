You're going to run the project locally and get the experience of creating new keys and deleting old ones.
The ability to rotate keys is useful when for example a private key might have accessed by a person who no longer should have access to the project.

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

```bash
{
    "kid": "390f32ea-60b7-46d3-93f2-868d0f7baecb",
    "project": {
        "id": "f456b61b-ddac-4059-8fb4-346aadac614e",
        "name": "Demo project name"
    }
}
```

With the two ids from the response, [generate a private key JWT](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-Generate-Private-Key-JWT), save it to a file "jwt.txt" and change the "conf.txt" to look like this:

```bash
variable host=http://127.0.0.1:8080
expand-variable publicKey@pubkey1.pem
expand-variable bearerToken@jwt.txt
expand-header="Authorization: Bearer {{bearerToken}}"
```
