You're going to run the project locally and get the experience of creating new keys and deleting old ones.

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

Create a key1.pem and pubkey1.pem based on ["How-to-guide: generate RSA key pair"](https://github.com/realerikrani/project/wiki/How%E2%80%90to%E2%80%90guide:-generate-RSA-key-pair).
Repeat the steps to create key2.pem and pubkey2.pem too.

