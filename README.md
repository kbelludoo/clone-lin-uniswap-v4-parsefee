# clone-lin-uniswap-v4-parsefee

Experimental LIN clone of Uniswap v4 `ParseBytes` parseFee/parseSelector/parseReturnDelta and `BeforeSwapDelta` specified/unspecified leftover (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_parsefee/`, `make uniswap-v4-parsefee-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_parsefee.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Selector/fee/delta words and specified/unspecified amounts are function arguments.

## What this is not

- Not mainnet uint256 / Uniswap v4 pool parity
- Yul assembly, abi.decode, bytes memory, and int128 halves are **not executed** (int128+int128 in int256 is scaled to int32+int32 in i64, HALF=2^32)
- LPFeeLibrary dynamic/override validation and ProtocolFeeLibrary packed 12+12 are cloned separately
- `INT32_MIN` specified fail-closes
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/ParseBytes.sol` + `src/types/BeforeSwapDelta.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- ParseBytes blob: `3503fe4a496f194d02e2bcf722b803a17b378891` SHA-256 `6a6f3d1cec0143fd70ea68c34e6dce3bde72f368b213f1a225ada23dbfd99bb8`
- BeforeSwapDelta blob: `30fd9cef82ad61454b032cb8370d585d16b24499` SHA-256 `6aee06f1553e879f5909e8f4c0eac26ec23dd4821a7e56e4d5077db39a227e12`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
