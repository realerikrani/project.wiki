- Using GNU sed

```bash
gsed ':a;N;$!ba;s/\n/\\n/g' pubkey.pem
```

- Using GNU sed with awk

```bash
`awk '{printf "%s\\n", $0}' pubkey.pem | gsed 's/\\n$//`
```