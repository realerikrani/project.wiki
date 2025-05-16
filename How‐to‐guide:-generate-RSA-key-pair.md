0. Have [OpenSSL](https://github.com/openssl/openssl) installed.
    - Check if already present: `openssl version`
    - MacOS: `brew install openssl`
    - Ubuntu Linux: `apt install openssl`
1. Generate private key file "key.pem": [`openssl genrsa -out key.pem 4096`](https://docs.openssl.org/master/man1/openssl-genrsa)
2. Generate public key file "pubkey.pem": [`openssl rsa -in key.pem -pubout -out pubkey.pem`](https://docs.openssl.org/master/man1/openssl-rsa)