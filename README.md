# reflect-pow-mint-redeem

Native Solana program for a single mint-and-redeem vault. A user deposits the vault asset token and receives receipt tokens. Burning those receipt tokens pays out a pro-rata share of the assets currently booked in the vault.

This repository is unaudited. Do not use it with real funds.

## What it does

Each vault is a program-derived address seeded by `b"vault"`, an authority pubkey, and the asset mint. The vault PDA is the mint authority for the receipt mint and the owner of the vault asset token account.

Share math uses a virtual offset so a donation sitting in an empty vault is not captured by the first depositor:

- `VIRTUAL_ASSETS = 1`
- `VIRTUAL_SHARES = 1_000_000`
- deposit shares = `amount * (total_shares + VIRTUAL_SHARES) / (total_assets + VIRTUAL_ASSETS)`
- redeem assets = `shares * (total_assets + VIRTUAL_ASSETS) / (total_shares + VIRTUAL_SHARES)`

Integer division floors both quotes. Mint and redeem refresh booked assets from the vault token account before quoting, so a donation or other balance increase is included in the share price. `sync_nav` does the same refresh and writes `nav`, the price of `VIRTUAL_SHARES` raw receipt units scaled by `NAV_SCALE` (`1_000_000`).

The last full redeem can leave the virtual asset unit in the vault. That leftover is part of the offset, not a user balance.

## Build and test

The crate pins Rust `1.89.0` in `rust-toolchain.toml`. These commands were run from the repository root:

```
cargo build --offline
RUST_LOG=error cargo test --offline -- --test-threads=1
```

`cargo build` and `cargo test` also completed successfully. The tests use `solana-program-test` and do not deploy to a cluster.

## Instructions

Instruction data starts with a one-byte tag. Mint and redeem append a little-endian `u64`.

| Tag | Instruction | Data |
| --- | --- | --- |
| 0 | `initialize` | tag only |
| 1 | mint / deposit | tag + asset amount |
| 2 | redeem | tag + receipt share amount |
| 3 | `sync_nav` | tag only |

### Initialize accounts

| Index | Account | Notes |
| --- | --- | --- |
| 0 | authority | signer, writable, pays rent |
| 1 | vault | writable PDA |
| 2 | asset mint | SPL Token mint |
| 3 | receipt mint | SPL Token mint, supply 0, mint authority = vault PDA, no freeze authority |
| 4 | vault asset account | SPL Token account, owner = vault PDA, mint = asset mint, no close authority, no delegate, not frozen |
| 5 | system program | |

If the vault PDA already holds lamports and is still an empty system account, initialize tops up rent if needed, then allocates and assigns the PDA. A second initialize on the same PDA fails.

### Mint and redeem accounts

| Index | Account | Notes |
| --- | --- | --- |
| 0 | user | signer |
| 1 | vault | writable |
| 2 | user asset account | writable, user-owned, asset mint |
| 3 | vault asset account | writable, must match the vault |
| 4 | user receipt account | writable, user-owned, receipt mint |
| 5 | receipt mint | writable, must match the vault |
| 6 | SPL Token program | |

### `sync_nav` accounts

| Index | Account | Notes |
| --- | --- | --- |
| 0 | vault | writable |
| 1 | vault asset account | must match the vault |

`sync_nav` is permissionless. It books the live vault token balance when that balance is at least the currently booked `total_assets`.

## Errors

Custom program errors:

| Code | Name |
| --- | --- |
| 1 | `NotInitialized` |
| 2 | `ZeroAmount` |
| 3 | `BadAccount` |
| 4 | `Insolvent` |

## Status

Unaudited sample program. Not for real funds.
