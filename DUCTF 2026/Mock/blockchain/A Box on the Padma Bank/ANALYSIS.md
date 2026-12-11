# A Box on the Padma Bank — Analysis Log

## 2026-10-22

- Read the challenge description and `solve.md` operating rules.
- The wording “pays first and remembers only afterwards” strongly suggests a Solidity withdrawal state-update-after-external-call bug (reentrancy).
- Objective: drain the vault to a zero balance; next step is to enumerate the live instance’s frontend/API and obtain the contract interface/source.

## Key finding: interface and vulnerability confirmed

- The chain is an Anvil-compatible JSON-RPC endpoint (`31337`), and the vault holds `5 ETH`.
- Runtime bytecode exposes `deposit()`, `withdraw(uint256)`, `balanceOf(address)`, and a native-balance view.
- `withdraw` makes an unrestricted value call to `msg.sender` before it debits `balances[msg.sender]`. The debit compiles to a raw `SUB` with no underflow check, so nested withdrawals can drain the vault and later decrement the internal credit repeatedly.
- Prepared a minimal attacker contract which deposits one unit and reenters until the vault has less than one unit.

## Exploit validation and completion

- Deployed `PadmaDrainer` from the provided funded Anvil wallet.
- A 1 ETH attack call was simulated successfully with sufficient gas, then broadcast. Transaction `0xc91f0b1e819e1f28a0bfac9a4683d039197ea247430b03c0ac1e8491776617e5` completed successfully using `0x211df` gas.
- Verified the vault’s on-chain balance is exactly `0 wei` before requesting `/flag`.
- The instance returned the completion flag. No CTF-platform credentials were used and no platform submission was made.
