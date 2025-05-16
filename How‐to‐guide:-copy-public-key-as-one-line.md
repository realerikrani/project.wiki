## Using GNU sed

* `gsed ':a;N;$!ba;s/\n/\\n/g' pubkey.pem`

## Using GNU sed with awk

* `awk '{printf "%s\\n", $0}' pubkey.pem | gsed 's/\\n$//`