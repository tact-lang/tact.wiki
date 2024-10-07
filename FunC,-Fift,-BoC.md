## How to compile a FunC file to a base64-encoded BoC using TON CLI tools

Download the FunC and Fift binaries from https://github.com/ton-blockchain/ton/releases.

```shell
func -W out.boc -o out.fif contract.fc
fift -s out.fif
cat out.boc | base64 -w0
```