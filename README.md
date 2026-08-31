# Vault Signers

Multi-signature wallet for secure treasury management on Base.

## Features

- Configurable number of required confirmations
- Deposit ETH via `receive()`
- Submit, confirm, revoke, and execute transactions
- View owners and transaction history

## Usage

1. Deploy with an array of owner addresses and required confirmations
2. Owners call `submitTransaction()` to propose a transfer or contract call
3. Other owners call `confirmTransaction()` on the proposed index
4. Once enough confirmations are collected, any owner can call `executeTransaction()`

## Security

Reference implementation only. Use after thorough review and testing.
