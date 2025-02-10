## `unboc`

You can run it without installing it globally:

```shell
npx -p github:tact-lang/tact unboc path/to/file.boc
```

## `tonpy`

See https://github.com/disintar/tonpy/blob/main/src/tonpy/tests/test_disasm.py#L535.


```shell
pip install tonpy
```

## [`"Disasm.fif"`](https://github.com/ton-blockchain/ton/blob/master/crypto/fift/lib/Disasm.fif)

```shell
alias docker-run='docker run --rm -i -v $(pwd):/src -w /src'
alias tvm-action='docker-run ghcr.io/ever-guild/tvm-action'
alias fift='tvm-action fift'

echo '"Disasm.fif" include "App.boc" file>B B>boc <s disasm cr' | fift | grep -v 'ok' > App.fif
```

## https://github.com/scaleton-labs/tvm-disassembler

Can be used from TypeScript, no CLI at the time of writing.

## https://github.com/ton-community/disassembler

Can be used from TypeScript, no CLI at the time of writing.

## TVM disassembler derived from `tvm-spec`

https://github.com/hacker-volodya/tvm-spec-example

## A sub-project of `ton4j`

https://github.com/neodix42/ton4j/tree/main/disassembler

The `ton4j` is the project TON Core reference regarding unified tests for all TON SDKs out there

## https://github.com/espritoxyz/ton-disassembler

Kotlin.