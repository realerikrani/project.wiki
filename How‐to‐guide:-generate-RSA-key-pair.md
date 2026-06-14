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
1. Generate an encrypted private key file "key.pem.enc" ([openssl genrsa](https://docs.openssl.org/master/man1/openssl-genrsa))
```bash
openssl genrsa -aes256 -out key.pem.enc 4096
```
2. Extract public key file "pubkey.pem" ([openssl rsa](https://docs.openssl.org/master/man1/openssl-rsa))
```bash
openssl rsa -in key.pem.enc -pubout -out pubkey.pem
```


