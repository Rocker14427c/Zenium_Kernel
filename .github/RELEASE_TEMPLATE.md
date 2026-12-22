This kernel is built from its branch on a clean GitHub runner and packaged
with the AnyKernel3 scaffold this project has always used. **Nothing here has been
booted on a device** — flash at your own risk, keep a known-good `boot` image.

## Assets

| File | Branch | Root backend | SUSFS | NoMount |
|---|---|---|---|---|
| `Zenium-Kernel-BakaSU-*-sync-unofficial.zip` | `BakaSU` | BakaSU (`Baka-SU/BakaSU`) | v2.4.0 | v2.4.0 |

Targets: Realme C25 / Narzo 50A `even` family — RMX3430, RMX3191, RMX3193,
RMX3195, RMX3197. Flashes the `boot` partition only (`IS_SLOT_DEVICE=0`).

## Which manager do I want?

Pair the kernel with a **BakaSU manager** (`Baka-SU/BakaSU`, the project
formerly called ReSukiSU). The kernel image prints its own driver version
(`BakaSU version code: ...`) in the build log — this V1.7 build reports
**35341**.

## What changed in this sync (V1.7)

* **Random-reboot fix — FUSE stack use-after-return.** Backport of upstream
  `3e8cb8b2eaeb` ("fuse: fix stack use after return in fuse_request_end",
  shipped in stable v5.4.22). Synchronous FUSE requests keep their `args`
  structure on the requesting task's stack; once `FR_FINISHED` was set the
  task could return and `fuse_request_end()` read freed stack memory, then
  call a garbage function pointer — matching the field-observed oops
  (`lr: fuse_request_end+0x394 ... Kernel panic - not syncing: Fatal
  exception`) behind random reboots during normal phone use, since Android
  routes `/storage` through FUSE. Async-ness is now recorded on the request
  (`FR_ASYNC`) at setup time instead of being read back from the stack.
* BakaSU submodule bumped `ee6f4c6d` → `5a0e8dd6` (33 commits). Kernel
  highlights: mmap_min_addr panic fix for old kernels, KSU marks separated
  from `TIF_SYSCALL_TRACEPOINT`, UID policy snapshots, wrapped-file
  reference balancing, non-exported SELinux symbol resolution via
  kallsyms, allowlist sync on late-load — plus manager/ksud/CI updates.
  Kernel driver version: **35341**.
* SUSFS 4.19 patch updated `5e6dc1130b` → `9cf4a5cf` (source:
  `JackA1ltman/NonGKI_Kernel_Build_2nd` `mainline`): kstat and open-redirect
  hash lookups now also match `target_ino` (bucket-collision fixes),
  open-redirect refuses `atomic_open` filesystems, the readlink spoof is
  clamped to the PAGE_SIZE buffer (overflow fix), sdcard-monitor
  error-path hardening, and the open-redirect spoof handles files that are
  not yet opened. Kallsyms hiding moved from a runtime `/proc` filter to
  build-time symbol removal in `scripts/kallsyms.c`. SUSFS stays at
  **v2.4.0** (`susfs.h`/`susfs_def.h` unchanged).
* NoMount updated `6849f00a` → `cd1cc93` (**v2.3.1 → v2.4.0**, base
  version 24): kernel-side rework (backing-inode caching, virtual-dir
  lookup fast paths, salt-hash boot randomization, statx/getattr API
  detection) plus module/webui updates and four follow-up kernel fixes
  (tmpfs excluded from direct path, overlay files kept on proxied
  backing open, `->iterate` field detection, pre-4.13
  `file_write_and_wait_range` compat); the kernel files stay
  byte-identical to upstream `maxsteeel/nomount`.
* Synced with upstream `Badmaneers/zenium_realme_even` branch `rui4-clean`.
  The **cip137 import** (`e38c83e13`, "cip: update to v4.19.325-cip137")
  is deliberately **not applied**: it rewrites the cfg80211/nl80211/scan
  and net-core code that the MediaTek Wi-Fi driver sits on and is reported
  to break Wi-Fi on this device. Everything else from upstream is in; the
  cip137 changes will be pulled in once upstream ships a Wi-Fi fix.
* `CAP_CHECKPOINT_RESTORE` (capability 40) is defined and added to the
  SELinux classmap so Android 17 zygote can use it.
* MTK video: the missing `mt-plat`/`smi` include paths are added to the
  video Makefile (upstream `e1eaa830d`).
* Version string bumped to `-V1.7` to match upstream's release line.
* Carried over from V1.6: the `fs/stat.c` manual hooks and the NoMount
  `rcu_guard()` back-port for 4.19.
* KernelSU-Next is no longer built or shipped; releases are BakaSU-only
  from V1.7 on.

## Before you flash

1. Confirm your manager matches the kernel's driver version.
2. Back up the current `boot` image (or make sure a fastboot cable and a stock
   boot image are within reach).
3. Install NoMount userspace only if you actually use it; the kernel side is
   independent of the root manager.

## Reporting a problem

Grab `dmesg` from right after the problem, plus the kernel banner
(`uname -a`). SUSFS/NoMount/KSU bring-up messages print there and usually name the
component that gave up.
