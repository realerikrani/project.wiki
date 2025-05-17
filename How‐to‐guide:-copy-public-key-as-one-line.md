- Using [GNU sed](https://www.gnu.org/software/sed)

```bash
gsed ':a;N;$!ba;s/\n/\\n/g' pubkey.pem
```