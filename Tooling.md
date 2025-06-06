## Analytics

- https://dune.com/ton_foundation/ton-smartcontract-development-activity

## Shards

- https://github.com/Trinketer22/turbo-wallet: Library for sharded contracts creation

## SDKs

- https://github.com/ton-community/assets-sdk

## Wallet apps

- https://github.com/TonDevWallet/TonDevWallet

## Blockchain emulation

- https://github.com/ton-org/sandbox
  - Limitations: Does not emulate blocks.

- https://github.com/neodix42/MyLocalTon
  - Limitations: More complete emulator compared to Sandbox, but consumes lots of computational resources.

- https://github.com/ton-community/ton-contract-executor

## Transaction tracing

### Local transaction tracing

- TODO: Usage of TonDevWallet and Sandbox

### On-chain transaction tracing

- https://txtracer.ton.org
- https://retracer.ton.org

## TVM disassemblers

### `unboc`

You can run it without installing it globally:

```shell
npx -p github:tact-lang/tact unboc path/to/file.boc
```

### `tonpy`

See https://github.com/disintar/tonpy/blob/main/src/tonpy/tests/test_disasm.py#L535.


```shell
pip install tonpy
```

### [`"Disasm.fif"`](https://github.com/ton-blockchain/ton/blob/master/crypto/fift/lib/Disasm.fif)

```shell
alias docker-run='docker run --rm -i -v $(pwd):/src -w /src'
alias tvm-action='docker-run ghcr.io/ever-guild/tvm-action'
alias fift='tvm-action fift'

echo '"Disasm.fif" include "App.boc" file>B B>boc <s disasm cr' | fift | grep -v 'ok' > App.fif
```

### https://github.com/scaleton-labs/tvm-disassembler

Can be used from TypeScript, no CLI at the time of writing.

### https://github.com/ton-community/disassembler

Can be used from TypeScript, no CLI at the time of writing.

### TVM disassembler derived from `tvm-spec`

https://github.com/hacker-volodya/tvm-spec-example

### Subproject of `ton4j`

https://github.com/neodix42/ton4j/tree/main/disassembler

The `ton4j` is the project TON Core reference regarding unified tests for all TON SDKs out there

### https://github.com/espritoxyz/ton-disassembler

Kotlin.

### BoC viewer

https://ton-cell-abi-viewer.vercel.app

## Code analysis

- [TON Graph](https://marketplace.visualstudio.com/items?itemName=PositiveWeb3.ton-graph): A Visual Studio Code extension for visualizing function call graphs in TON smart contracts