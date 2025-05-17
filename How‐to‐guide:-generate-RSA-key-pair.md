0. Have [OpenSSL](https://github.com/openssl/openssl) installed.
    - Check if already present: 
    ```bash 
    openssl version
    ```
    - MacOS: 
    ```bash
    brew install openssl
    ```
    - Ubuntu Linux: 
    ```bash
    apt install openssl
    ```
1. Generate private key file "key.pem" ([openssl genrsa](https://docs.openssl.org/master/man1/openssl-genrsa))
```bash
openssl genrsa -out key.pem 4096
```
2. Generate public key file "pubkey.pem" ([openssl rsa](https://docs.openssl.org/master/man1/openssl-rsa))
```bash
openssl rsa -in key.pem -pubout -out pubkey.pem
```
