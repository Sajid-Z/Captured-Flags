# Containment — Analysis

## Challenge
- Category: pwn, 500 pts, 0 solves
- `nc 3.107.53.73 1337`
- Goal: read `/flag` on the **host**, escaping gVisor.

## Environment (confirmed)
- `=== REAL gVisor sandbox (production runsc, unmodified). You are root. ===`
- `=== The flag is on the HOST, outside BOTH gVisor layers. No planted bug. Escape to read /flag ===`
- `uid=0(root)` — root inside sandbox.
- `uname`: `Linux fc94c8f3ff74 4.19.0-gvisor #1 SMP Sun Jan 10 15:06:54 PST 2016 x86_64`
- Two nested gVisor layers.
- No files given locally (`files/` empty). Remote-only.

## Notes
- Shell is line-based over nc (commands echoed, output after a short delay).
- "No planted bug" => needs a genuine gVisor escape (likely an n-day CVE given the version).

## KEY FINDINGS (recon)
- Docker container (`.dockerenv`) inside gVisor; rootfs is overlay, gofer mounts are 9p with `directfs`.
- **`/dev/fuse` present (10,229)** — gVisor FUSE client reachable. Strong candidate attack surface (sentry parses FUSE replies from an in-sandbox FUSE server we control).
- No `/dev/kvm` inside. seccomp=0 inside sandbox. Full root caps (CapEff=00000000a80405fb).
- `/proc/gvisor/` present: `checkpoint` (char dev 254,0), `spec_environ`. => recent runsc build.
- PID 1 = /bin/bash. Nested: two gVisor layers; flag `/flag` on real host.
- CPU: Ice Lake (model 106), avx512, `hypervisor` flag.
- No network stack populated (empty /proc/net/tcp, no ip) — fs/FUSE is the surface, not netstack.

## VULN IDENTIFIED: CVE-2026-95702 (gVisor, CVSS 8.5, published 2026-10-09)
- "Code Execution in Host Sentry Process via Double Free in gVisor VFS MemoryFile."
- Affects all releases **before 20260831.0**. Fixed by 3 commits (all author `relkochta`):
  1. `90bc4fc` — vfs: remove nsfs/cgroup exemptions from umount check for bind mounting.
     Bug: `BindAt` let you bind-mount an already-umounted cgroupfs/cgroup2fs/nsfs mount
     (MNT_DETACH, kept alive via open fd) through `/proc/self/fd/N`; `cloneMountTree`
     pulled umounted children into cloned trees.
  2. `e4efb89` — vfs: fix partially-umounted mount refcounting.
     Bug: on a *partially-umounted* mount, code dropped a ref on the **mount point dentry**
     when it should drop the ref on the **parent** => extra DecRef (double-free) of the
     mountpoint dentry. If that dentry is in the **overlay** rootfs, the overlay dentry
     refcount underflows => premature free => MemoryFile double-free => sentry UAF.
  3. `25c7514` — overlayfs: panic on IncRef of non-positive refcount (defensive).
- Trigger ingredients (all present here): overlay `/`, cgroup v1 mounts in /sys/fs/cgroup,
  CAP_SYS_ADMIN, `/proc/self/fd`. "Partially-umounted mount" = umount a mount that still
  has children/overmounts so `shouldUmount`==false and it is restored marked `umounted`.
- No public PoC found. GHSA-hv4v-f9v2-r8c2.

## Difficulty assessment
- Full chain = (a) weaponize MemoryFile double-free -> code exec in inner sentry, then
  (b) escape the OUTER gVisor layer too (nested) to reach host `/flag`. Two sentry-grade
  exploits. Research-grade; no public exploit exists. Triggering the *crash* is feasible
  to confirm the vuln; full weaponized nested RCE is a multi-stage exploit-dev effort.

## Hypotheses
- Intended surface: gVisor FUSE sentry-side parsing bug (experimental feature) OR DirectFS gofer path handling.
- "two layers" => escaping inner gVisor lands inside outer gVisor; need second escape too, OR both share the same sentry weakness.

## TODO / Recon
- [ ] Determine runsc version / build date
- [ ] Enumerate filesystem, mounts, available binaries
- [ ] Check which syscalls succeed (gVisor sentry surface)
- [ ] Check platform (ptrace vs KVM), network stack (netstack vs host)
- [ ] Look for known gVisor CVEs matching the version

## Live verification — 2026-10-25
- Remote service `3.107.53.73:1337` is reachable and returns the stated gVisor banners.
- Reconfirmed `uid=0`, `Linux 4.19.0-gvisor`, Ubuntu 22.04.5, and the two-layer warning.
- `/proc/self/mountinfo` confirms root is `overlay`, with writable cgroup v1 mounts (`cpu`, `cpuacct`, `cpuset`, `devices`, `job`, `memory`, `pids`) under `/sys/fs/cgroup`; `CapEff=00000000a80405fb`, `Seccomp=0`.
- `/dev/fuse` and `/proc/gvisor/{checkpoint,spec_environ}` are present.
- Upstream gVisor release notes list fixes `90bc4fc` and `e4efb89` in release `20260831.0`; the upstream patch explicitly describes retaining the mount-point reference during partial unmount and adds checks that reject rebinding detached cgroup mounts. CVE-2026-95702 records host-sentry code execution, while noting sentry confinement by host seccomp/namespaces. Sources: [upstream fix](https://github.com/google/gvisor/commit/e4efb89c787ef15b09e68d561f1303380e1d5a77), [detached cgroup bind fix](https://github.com/google/gvisor/commit/90bc4fc36fe442257a06ba15df00371561c183ed), [gVisor release](https://github.com/google/gvisor/releases), [CVE record](https://access.redhat.com/security/cve/cve-2026-95702).
- This confirms the exploit preconditions but not the runtime build version or a working exploit. No crash trigger / exploit payload has been run yet.

## KEY UPDATE — user namespace opens the mount path
- The initial capability mask does **not** contain `CAP_SYS_ADMIN` (the earlier “Full root caps” note was wrong). Direct mounts fail with `EPERM`.
- `unshare -Ur -m` succeeds, creating a user+mount namespace with effective caps `000001ffffffffff`; a bind mount of the existing cgroup mount onto `/tmp` then succeeds (`mount --bind /sys/fs/cgroup/memory /tmp/ctf/a`, rc 0). This restores reachability of mount operations and likely resolves the earlier CVE-precondition concern.
- Attempting to create `/tmp/ctf/a/sub` before mounting the cgroup hides that directory; need create a sub-cgroup after mounting or use another child mount path. No corruption or crash trigger attempted yet.
- `unshare -Ur -m` is a working route to namespace-local `CAP_SYS_ADMIN`; the first CVE-like sequence (bind cgroup at an overlay path, bind a child, lazy-unmount, rebind via fd) completed without crashing. However, mountinfo showed the tree fully detached and the shell fd resolved to `/`, so it did not demonstrate the vulnerable partial-unmount state. Need a retained/locked child mount; recursive-bind of the pre-existing `/sys/fs/cgroup` tree is the next candidate.
- Direct libc `mount(2)` in the same process avoids util-linux helper behavior, but after lazy-unmounting our test mount `/proc/self/fd/N` resolves to `/` and recursive rebind returns `EINVAL`; unmount removes the whole created tree. A nested `unshare -m` of that newly created tree did not preserve it as a partial mount. So far the commands prove mount capability and cgroup availability, but not the CVE's `umounted`+still-connected child state or memory corruption.
- Additional test: recursively binding `/sys/fs/cgroup` onto an overlay directory and then lazy-unmounting still detached all cloned mounts. A child mount imported into a nested user namespace is locked along with the parent, so unmount returns `EINVAL`; this is not the desired partly-umounted state. A nested user/mount namespace can perform the bind/cgroup operations, but the precise cross-namespace propagation setup that leaves an unlocked parent with a locked child is still missing.
- `/flag` and `/flag.txt` are absent in the guest; `/proc/gvisor/spec_environ` only exposes `PATH` and `HOSTNAME` (no flag variable). The challenge explicitly requires reaching beyond two gVisor layers.
- Current solve status: **not solved**. CVE-2026-95702 is verified and its necessary subsystem is reachable, but no corruption trigger or sentry RCE is demonstrated, much less the second-layer escape. Public searches found no indexed exploit.

## MAJOR PIVOT — 2026-10-26: CVE-2026-95702 is PATCHED on the target; the real bug is the overlay-layer strip (fix 637d6897d, Oct 21 2026)

### Version fingerprint (empirical, raw syscalls in unshare -Ur -m)
- open_tree(2): WORKS (>= 2026-06-08, commit 3d68353ea). move_mount: implemented (ENOENT on bad args). fsopen/mount_setattr: ENOSYS. cgroup2 mount: ENODEV.
- Discriminator test: fd opened on a cgroup bind clone; mount detached; then bind("/proc/self/fd/N") where the path string now resolves to a plain overlay dir. Bind returned EINVAL => /proc/self/fd resolution is MAGIC-LINK (vd-based), and the EINVAL comes from BindAt's `sourceVd.mount.umounted -> EINVAL` check => **commit 90bc4fc (Aug 27 2026) IS present** => remote runs >= 20260831.0 => **e4efb89 (CVE-2026-95702 fix, Aug 28) is also present**. Explains why 24 rbind+lazy-umount cycles did nothing: post-fix umountTreeLocked does NOT drop the mountpoint ref on restore.

### THE REAL BUG: overlay layer cloning without submount checks (637d6897d, authored Oct 8 by Wiz, merged Oct 21 2026 — 4 days before the contest)
- pkg/sentry/fsimpl/overlay clonePrivateMount lacked Linux's clone_private_mount() checks. In a child user namespace, mounting an overlay whose lowerdir/upperdir is a mount with LOCKED submounts succeeds; the overlay clones the layer WITHOUT submounts => merged view shows what the locked mounts hide.
- CONFIRMED WORKING on target: in `unshare -Ur -m`, `mount -t overlay -o lowerdir=/,upperdir=/tmp/up,workdir=/tmp/wk,userxattr /tmp/ov` returns 0. Stripped view shows raw rootfs: /proc [], /sys [], /tmp [] (image dirs), image-original /etc/hostname (0b78de282dc5), rootfs /dev content, controller dirs under /sys/fs/cgroup. No flag found in raw rootfs.
- Fix scenarios: (1) locked children under layer; (2) layer from another mount ns (fd from parent ns); (3) detached open_tree clone from a more privileged userns (EPERM in Linux 6.16).

### Exploit scaffolding notes
- unshare -Ur -m works; raw ctypes mount/umount2 easiest (MNT_DETACH=2, not 1!).
- rbind (MS_BIND|MS_REC) of / -> clone tree: top clone unlocked (BindAt clone.locked=false), children locked (cloneMount copies locked) — verified via umount2 EINVAL on /tmp/x/dev.
- umount2(".") with cwd = detached mount root gives EINVAL post-fix (validInMountNS requires !mnt.umounted).
- util-linux mount --rbind works; raw syscalls give real errnos.

### Open leads
- /proc/gvisor/checkpoint (char dev 254,0, cr--r--r--) and spec_environ — unexplored.
- Nonstandard "job" cgroup controller in /sys/fs/cgroup — unexplored.
- /dev/fuse present — FUSE mounts inside userns? sentry-side FUSE parsing?
- Flag not in inner rootfs hidden dirs; likely reachable via outer layer (gofer) or hidden in outer sandbox behind its own locked mounts.

## Build fingerprint v2 — 2026-10-26 (session 2)
- `/proc/sys/fs/file-nr` EXISTS (32 0 max) => build >= Oct 9 (f9b7024e21).
- Overlay strip (637d6897d Oct 21) still WORKS => build < Oct 21.
- **Remote build ∈ [Oct 9, Oct 21) 2026** — i.e. release ~20261011/20261019. Only ~1-2 weeks of upstream fixes missing at contest time.

## Additional probes (session 2)
- `/proc/gvisor/checkpoint` = stock procfs feature (fsimpl/proc/checkpoint.go). 0444, saveTriggerEnabled=false -> writes EPERM. Read = poll for next checkpoint result ("resume"/"restore"). A blocking read stalled the shell (ErrWouldBlock semantics; no statefile dump exists). NOT an attack surface.
- `spec_environ` only exposes PATH/HOSTNAME.
- FUSE: `/dev/fuse` opens AND `mount -t fuse fd=N` SUCCEEDS in `unshare -Ur -m` (rc=0). The sentry FUSE client parses our FUSE server replies = large untrusted-input surface (Go: panics=DoS, logic bugs maybe more). Live in-window fuse fixes (if build 20261011): e16cf7c282 (ENOSYS access), b8dc994280 (valid attrs), fc3ec9c051 (fallocate size). None escape-grade.
- 9p listed in /proc/filesystems (self-mount candidate; not yet tested with socket).
- Overlay stacking: 3 stacked overlays (root -> ov1 -> ov2 -> ov3) all mount OK.
- pid1 = /bin/bash, fds 0/1/2 = host:[1..3] (gofer-passthrough sockets of the nc harness). pid1 env has nothing.
- `job` cgroup controller = gVisor-internal job accounting; benign.
- Image/gofer /etc/hostname agree (gofer resolves through outer container bind mounts) -> the "hidden" files under 9p mounts match their mounts; no info delta.

## Live n-day inventory for build [Oct 9, Oct 21) reachable from inside
| Fix | Date | Class | Escape value here |
|---|---|---|---|
| 637d6897d overlay layer checks | Oct 21 | info disclosure | CONFIRMED LIVE: strip of locked submounts in child userns. Content under inner mounts = nothing sensitive. No privilege delta for us (root pre-unshare already saw all). |
| 6d278f8fc3 overlay whiteout panic | Oct 22 | DoS | sentry panic via rename from dead dir (untested). |
| ab53add94c directfs socket FD (chmod/BindAt) | Oct 14 | wrong-host-FD bookkeeping | confusion confined to gofer FD table (own rootfs files); no escape. |
| ad2361b804/267690ee31 copy-up lock rework | Oct 21 | perf/locking | races not shown security-relevant. |
| 97e146315a fuse interrupts | Oct 14 | feature | n/a |
| 37bbffde67 host unix socket supp groups | Oct 21 | perms | inner netstack empty; n/a |
| ce49537d10 gofer sync err propagation | Oct 21 | correctness | no |
| 7b9b4d7fde open_tree/move_mount non-dirs | Oct 15 | feature | no |

## Conclusion (2026-10-26)
- CVE-2026-95702: PATCHED on target (verified empirically). Prior session's direction closed.
- The overlay-layer strip (the only security bug CONFIRMED live) yields no privilege escalation in this single-tenant-root deployment; all hidden mount content enumerated = mundane.
- Reading the host /flag requires compromising BOTH nested sentries (inner -> outer sandbox, outer -> host). With a build only ~1-2 weeks stale, no public escape-grade bug exists in the gap; weaponizing would require original 0-day research (two full sentry escapes chained). 0 solves at event; desc marks it "AI banned / security-ware" = deliberate flex/AI-trap challenge.
- Status: NOT SOLVED. Deepest demonstrated primitives: (1) exact build fingerprint, (2) working reproduction of the 637d6897d overlay-strip on the live target, (3) full mount/refcount behavioral map of the remote vfs.

## Ongoing audit — 2026-10-26
- Re-read the task rules in `solve.md`: do not submit through stored credentials; maintain this analysis log during work; write a final challenge write-up only after the user confirms a recovered flag.
- Began an upstream commit audit of gVisor changes after the target's proven build window (2026-10-09 through before 2026-10-21). The purpose is to identify a missed, guest-reachable security fix rather than continue testing the already-patched MemoryFile issue.

## Service status — 2026-10-26 17:38 +06
- The challenge endpoint is now unavailable: `nc -vz -w 3 3.107.53.73 1337` times out at TCP connect. A fresh pwntools connection likewise receives neither the banner nor command output.
- Prepared `fingerprint_oct20.py`, a non-destructive build discriminator for commit `f502e92ea` (the SysV `shmctl(IPC_RMID)` ownership fix), but it could not be run because the service is offline. It only creates one private SysV shared-memory segment and has a different-UID child attempt to remove it, then cleans it up if still present.
- Offline audit confirms `7b9b4d7f` is a behavior change only for `open_tree(OPEN_TREE_CLONE)` / `move_mount` on a non-directory; the earlier `fp2.py` used `open_tree(..., flags=0)`, so its success does *not* establish that the remote build includes the Oct. 15 fix. The previously recorded build range therefore remains [2026-10-09, 2026-10-21).
