---
title: "Contingency"
ctf: "RUET CTF (CSE Fest 2k27)"
date: 2026-12-09
category: reverse
difficulty: hard
points: 500
flag_format: "RUETCTF{...}"
author: "Sajid"
---

# Contingency

## Summary

The APK decrypts two custom DEX VMs and sends their outputs to a native AArch64
VM. Correctly decoding the DEX operands and modeling the native VM's per-op masks
allowed Z3 to recover the accepted 16-byte seed; native K2 then returned the flag.

## Solution

### Recover the VM seed

I extracted `vm_alpha.bin` and `vm_omega.bin` from the APK and ported their DEX
interpreters in `solver/dexvm.py`. Both `next32()` functions read big-endian words.
VM2's immediate-load instruction also has to read the destination register before
the immediate, matching DEX evaluation order.

The first native gate compares eight VM3 words against fixed constants. Opcode
`0x37` applies a decoded mask per instruction; the four masks are
`0x3c3c3c3c`. Modeling the DEX VMs and native operations as 32-bit bit-vectors
produced this seed:

```text
335494606715fe27e529cb0e2ff1df0a
```

The intermediate values are:

```text
VM1: fcae538c7940e6d2c9e1606e14ef5ee7
VM2: 4fa59e1a94b22044dda5e09e90963e37
```

The corresponding VM3 comparison words match:

```text
cab877e9 5bfd9c06 2100b22e 1714d842
e847aa54 35dabe70 b2213aa4 0a2275ca
```

The VM input construction can be checked with the included DEX port:

```python
import dexvm

seed = bytes.fromhex("335494606715fe27e529cb0e2ff1df0a")
vm1 = dexvm.vm1_program(dexvm.read_asset("vm_alpha.bin"))
vm2 = dexvm.vm2_program(dexvm.read_asset("vm_omega.bin"))
first = dexvm.run_vm1(vm1, seed)
second = dexvm.run_vm2(vm2, seed + first)
assert first.hex() == "fcae538c7940e6d2c9e1606e14ef5ee7"
assert second.hex() == "4fa59e1a94b22044dda5e09e90963e37"
```

The packaged solver combines the Z3 seed search with the native K2 probe:

```bash
python3 solver/solve_flag.py
```

It requires Z3, Unicorn, pyelftools, Capstone, and `cryptography`.

### Read the native result

I passed the seed and both VM outputs to `k2` under Unicorn. The native VM3 gate
accepted the resulting eight words. The harness skipped only the later session-proof
and integrity branches at `0xf8a0` and `0x12fa8` to expose the native return string;
it did not skip the VM3 gate. `NewStringUTF` returned:

```text
RUETCTF{do0m5DaY_MB4_5vC_CoUPl3d_7rIple_VM_SE4l}
```

## Flag

```text
RUETCTF{do0m5DaY_MB4_5vC_CoUPl3d_7rIple_VM_SE4l}
```
