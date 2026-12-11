---
title: "Forensic 01: The Altered Account"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: easy
points: 0
flag_format: "RUETCTF{username_password}"
author: "AVENGERS"
---

# Forensic 01: The Altered Account

## Summary

A Windows 11 VirtualBox disk image (`Windows11.vdi`) contains evidence of an unauthorized password change on an existing local user account (`r.hasan`). By inspecting `Security.evtx`, `SAM`, and `tommy`'s user profile, we locate a .NET execution wrapper (`Exec.exe`) targeting `r.hasan` and recover its deleted companion `CredStore.dll` from the Recycle Bin to decode the current password.

## Solution

### Step 1: Mount the VDI and Inspect Account Activity

Extract `RUET-CTF-Windows.7z` using the archive password from Forensic 00 (`A1_V5_Hum4n_Cl4ud3_1s_4_bl3551ng_bu7_n0t_th3_l3g3nd3ry_4c4d3my_5tud3nt`), expose `Windows11.vdi` read-only via `qemu-storage-daemon` FUSE, and inspect the main NTFS partition (offset sector `104448`) with Sleuth Kit (`mmls`, `fls`, `icat`).

```bash
# Expose VDI as a read-only raw image
touch /tmp/win11.raw
qemu-storage-daemon \
  --blockdev driver=file,node-name=file0,filename="Windows11.vdi",read-only=on \
  --blockdev driver=vdi,node-name=vdi0,file=file0,read-only=on \
  --export type=fuse,id=exp0,node-name=vdi0,mountpoint=/tmp/win11.raw,writable=off &

# Identify main NTFS partition (starts at sector 104448)
mmls /tmp/win11.raw
```

Extracting `Windows/System32/winevt/Logs/Security.evtx` and `Windows/System32/config/SAM` and dumping them with `chainsaw` and `regipy-plugins-run` reveals that the pre-existing account `r.hasan` (RID 1001) had its password changed on `2026-12-02T10:27:15Z` (Event IDs `4738` and `4724`).

### Step 2: Recover `Exec.exe` and Deleted `CredStore.dll`

Listing `C:\Users\tommy\Documents\Exec` reveals `Exec.exe` (a .NET Framework 4.8 console utility). Inspecting its strings shows it runs commands as another user, defaults to `r.hasan`, and loads the password from `CredStore.dll`:

```text
-u, --user <name>      Target user        (default: r.hasan)
-p, --password <pass>  Override the password stored in CredStore.dll
```

Although `CredStore.dll` was deleted from `C:\Users\tommy\Documents\Exec\`, both its metadata (`$ICTE1CR.dll`) and intact binary (`$RCTE1CR.dll`, inode `100805-128-1`) remain in `tommy`'s Recycle Bin (`\$Recycle.Bin\S-1-5-21-702072848-2066898430-915076231-1004\`).

Decompiling `$RCTE1CR.dll` with `ilspycmd` yields `CredStore.Vault`:

```csharp
namespace CredStore
{
    public static class Vault
    {
        private static string enc_password = "7Pj36u792c3F29DW5ODRw9Y=";
        private static byte[] key = Encoding.ASCII.GetBytes("armando");

        public static string getPassword()
        {
            byte[] array = Convert.FromBase64String(enc_password);
            for (int i = 0; i < array.Length; i++)
            {
                array[i] = (byte)((uint)(array[i] ^ key[i % key.Length]) ^ 0xDFu);
            }
            return Encoding.Default.GetString(array);
        }
    }
}
```

### Step 3: Decode the Password and Build the Flag

```python
import base64

username = "r.hasan"
enc_password = base64.b64decode("7Pj36u792c3F29DW5ODRw9Y=")
key = b"armando"

password = bytes(
    (b ^ key[i % len(key)] ^ 0xDF) for i, b in enumerate(enc_password)
).decode()

print(f"RUETCTF{{{username}_{password}}}")
```

Output:
```text
RUETCTF{r.hasan_RUET_Fishing_Pond}
```

## Flag

```
RUETCTF{r.hasan_RUET_Fishing_Pond}
```
