# KipuBank V3

A Solidity learning project implementing a multi-token vault with Uniswap V2 integration. ETH and supported ERC-20 deposits are converted to USDC, while user balances and the vault-wide deposit cap are tracked in USDC.

## What the contract implements

- Direct USDC deposits and USDC withdrawals.
- ETH/ERC-20 swaps through a Uniswap V2 router, requiring a direct liquidity pair with USDC.
- A unified balance per user and a global deposit cap.
- Minimum swap output set to 95% of the router quote.
- Checks against the cap before and after each swap.
- Deposit, withdrawal, and swap events, plus per-user/global counters.
- OpenZeppelin token-transfer helpers and reentrancy/access-control components.

## Architecture

```text
ETH / ERC-20 deposit -> Uniswap V2 swap -> USDC balance
USDC deposit --------------------------> USDC balance
USDC balance -> withdrawal -> user
```

The contract stores user balances internally. Withdrawals return USDC rather than the originally deposited asset.

## Source and dependencies

- [Contract source](src/kipu-bank-v3.sol).
- Solidity compiler specified by the source: `0.8.30`.
- External components: OpenZeppelin Contracts and Uniswap V2 router/factory interfaces.

The repository currently contains the contract source and documentation, without an automated test suite or a pinned build configuration. OpenZeppelin imports and constructor compatibility need to be aligned to one version before establishing a reproducible build. This project is presented as a learning exercise; the repository does not establish production readiness or an independent security audit.

## Technical decisions

- **USDC accounting:** keeps balances and the vault cap in a single unit.
- **Direct swap paths:** keeps routing simple, but requires a direct liquidity pair.
- **USDC-only withdrawals:** avoids a reverse swap during withdrawal.
- **Immutable configuration:** the USDC address, router, factory, and deposit cap are set at construction.

## Additional documentation

[Original design notes and interaction examples in Spanish](README.es.md). These notes describe the intended behavior and include illustrative scenarios; they are not an executed automated test report.
