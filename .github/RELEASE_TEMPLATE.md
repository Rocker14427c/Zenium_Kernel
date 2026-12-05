This kernel is built from its branch on a clean GitHub runner and packaged
with the AnyKernel3 scaffold this project has always used. **Nothing here has been
booted on a device** — flash at your own risk, keep a known-good `boot` image.

## Assets

| File | Branch | Root backend | SUSFS | NoMount |
|---|---|---|---|---|
| `Zenium-Kernel-BakaSU-*-sync-unofficial.zip` | `BakaSU` | BakaSU (`Baka-SU/BakaSU`) | v2.4.0 | v2.3.0 |

Targets: Realme C25 / Narzo 50A `even` family — RMX3430, RMX3191, RMX3193,
RMX3195, RMX3197. Flashes the `boot` partition only (`IS_SLOT_DEVICE=0`).

## Which manager do I want?

Pair the kernel with a **BakaSU manager** (`Baka-SU/BakaSU`, the project
formerly called ReSukiSU). The kernel image prints its own driver version
(`BakaSU version code: ...`) in the build log.

## What changed in this sync (V1.7)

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
* Carried over from V1.6: SUSFS `sus_path` flags `inode->i_state` (not
  `i_mapping->flags`), the `fs/stat.c` manual hooks, and the
  NoMount `rcu_guard()` back-port for 4.19.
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
