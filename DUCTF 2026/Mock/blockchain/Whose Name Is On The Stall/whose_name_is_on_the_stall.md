===============================================================================
DUCTF 2026 Mock - Whose Name Is On The Stall Writeup
Category: Blockchain
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A money-changer's stall on the Buriganga keeps two things side by side: who holds
the stall, and the day's posted rate. The keeper swaps the pricing slip as the
market moves, and anyone may nudge the posted rate.

Watch where the new rate gets written down; the keeper's own seat is closer than
it looks. The stall lets only its keeper pocket the day's takings, guarded tighter
than the last singara in a gonoroom at midnight.

Pocket them.

FILES PROVIDED:
---------------
- Remote instance with JSON-RPC endpoint (`/rpc`), chain ID 31337, and funded player wallet.
- On-chain contracts:
  - `ProxyBazaar`: `0xe7f1725e7734ce288f8367e1bb143e90bb3f0512`
  - `RateModule`: `0x5fbdb2315678afecb367f032d93f642f64180aa3`

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Queried the `/info` endpoint and deployed contracts via the JSON-RPC interface (`/rpc`).
   Extracted runtime bytecode and storage layout for both contracts using `eth_getCode`
   and `eth_getStorageAt`.

2. CONTRACT STORAGE LAYOUT & FUNCTION SELECTORS
   
   Disassembly and ABI analysis revealed the structure of both contracts:

   - `ProxyBazaar`:
     - Slot 0: `address public keeper;` (initialized to the deployer address)
     - Slot 1:
       - Bytes 0..19: `address public module;` (address of `RateModule`)
       - Byte 20: `bool public captured;` (initialized to `false`)
     - Functions:
       - `keeper()` (`0xaced1661`): returns `slot 0`
       - `module()` (`0xb86d5298`): returns `slot 1` address
       - `captured()` (`0x2bfc8be5`): returns `slot 1` boolean flag
       - `tune(uint256)` (`0xbecda0ea`): forwards the call to `module.setRate(newRate)` using `delegatecall`
       - `capture()` (`0xd4a3e9d7`): asserts `msg.sender == keeper`, then sets `captured = true`

   - `RateModule`:
     - Slot 0: `uint256 public rate;`
     - Functions:
       - `rate()` (`0x2c4e722e`): returns `slot 0`
       - `setRate(uint256)` (`0x34fcf437`): executes `sstore(0, newRate)`

3. VULNERABILITY IDENTIFICATION (STORAGE COLLISION VIA DELEGATECALL)
   
   When `ProxyBazaar.tune(uint256 newRate)` is called:
   - It performs an EVM `delegatecall` to `RateModule.setRate(newRate)`.
   - `delegatecall` executes the target code within the caller's storage context.
   - `RateModule.setRate` writes the argument into storage Slot 0 (`rate`).
   - In `ProxyBazaar`, Slot 0 is occupied by `keeper` (`address`).
   - Thus, calling `tune` directly overwrites the stall's `keeper` with arbitrary data.

4. OVERWRITE THE KEEPER
   
   Signed and broadcasted an Ethereum transaction calling `ProxyBazaar.tune(uint256)`:
   - Target: `0xe7f1725e7734ce288f8367e1bb143e90bb3f0512`
   - Calldata: `0xbecda0ea` + `uint256(player_address)`
   - Transaction hash: `0x673b4aacec32aafc4b04b4ad218cae6e946d570087a173b04dd5e8c90564cdc5`
   - Verified that storage Slot 0 changed to `0x70997970C51812dc3A010C7d01b50e0d17dc79C8`.

5. CAPTURE THE STALL
   
   With the player address established as `keeper`:
   - Signed and sent a transaction calling `ProxyBazaar.capture()` (`0xd4a3e9d7`).
   - Transaction hash: `0x88d84eba94d63eb45616cdc51690834e130ff15e31c4341490ea6f386338de3e`
   - The transaction verified `msg.sender == keeper` and set `captured = true` in Slot 1.

6. RETRIEVE THE FLAG
   
   Queried the `/flag` endpoint on the challenge web service:
   - Returned JSON response:
     ```json
     {"flag": "DUCTF{wH03veR_repe65_th3_r473_B3coMes_tHe_ke3P3R_of_7he_Buri64N6a_st41l}"}
     ```

TOOLS USED:
-----------
- Python 3 (`requests`, `eth-account`, `eth-utils`)
- EVM Bytecode Disassembly & JSON-RPC API

FLAG: DUCTF{wH03veR_repe65_th3_r473_B3coMes_tHe_ke3P3R_of_7he_Buri64N6a_st41l}
