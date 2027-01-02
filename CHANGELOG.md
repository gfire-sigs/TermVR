# Changelog

This file records notable user-visible, build, and release changes across `TermVR` versions.

---

## [Unreleased]

This section tracks changes staged on `main` after `0.46.10042026123100`.

---

## [0.46.10042026123100]

**Back up important volumes before updating.** Resume frozen containers and move files from RAM-backed mounts to persistent storage. TermVR restarts containers from disk when the runtime changes.

`gvx` `v0.46.10042026123100` fixes a crash recovery bug that could lose files on a named volume after a large allocation or deletion. It can't recover data already overwritten. Apps using private file mappings no longer read stale pages after truncating a file.

---

## [0.46.10032026123100]

TermVR updates `gvx` to `v0.46.10032026123100`, based on gVisor `release-20261231.0`. A process inside a container now needs permission in the namespace that owns the resource to mount proc, sysfs, cgroups or mqueue.

TermVR starts containers from disk when the runtime version changes. Resume frozen containers before updating and copy files from the in-memory root or CoW Scratch to a persistent volume.

---

## [0.46.10022026122900]

**Before updating from `0.46.10012026122900`, resume frozen containers and copy any files you need out of RAM.** Use a persistent volume or the default host-backed `/workspace`, not a CoW Scratch mount. TermVR starts from disk because the new runtime can't load older checkpoints.

With `gvx` `v0.46.10022026122900`, containers below their memory limit need fewer memory scans. When a named volume runs out of space, synchronous writes now flush the part of the file they report as written.

---

## [0.46.10012026122900]

Before updating, resume frozen containers and save important files to a persistent volume or the default host-backed `/workspace`. If you use CoW Scratch (RAM) at `/workspace`, save elsewhere. TermVR restarts containers from disk when the runtime version changes. Files in the in-memory root or a scratch mount won't survive that restart.

With `gvx` `v0.46.10012026122900`, guest apps can release unused pages from shared memory files without shrinking them. This helps programs that keep large memory pools open between jobs.

---

## [0.45.10042026122900]

**Resume frozen containers before updating.** Copy important files to a persistent volume or the default host-backed `/workspace`. If `/workspace` uses CoW Scratch (RAM), choose another persistent location. This update cannot restore older memory snapshots. Changes in the in-memory root and scratch mounts disappear on restart.

TermVR bundles `gvx` `v0.45.10042026122900`, a security update for asynchronous I/O and file mappings. Existing profiles and persistent volumes remain usable.

---

## [0.45.10032026122900]

Before updating, resume frozen containers and copy important files to the default host-backed `/workspace` or a mounted persistent volume. If you mounted CoW Scratch (RAM) at `/workspace`, use a different persistent location. TermVR starts containers from disk with the new runtime. Changes in the default in-memory root and scratch mounts are lost.

TermVR now uses `gvx` `v0.45.10032026122900`. Starting containers repeatedly no longer fills the session keyring quota with unused keys. Apps that list network interfaces now get the full list even when a container has many virtual links.

---

## [0.45.10012026122900]

Save your work and shut down running containers before updating. Frozen containers start from disk on their next launch. Profiles, workspaces, persistent roots and named volumes stay on disk, but unsaved work in memory is lost.

TermVR now bundles `gvx` `v0.45.10012026122900` with gVisor `release-20261229.0`. The runtime fixes a crash when removing an empty kernel directory without a mount namespace. The new cgroup layout is incompatible with older checkpoints.

---

## [0.45.10002026122600]

Save your work before updating. Frozen containers restart from disk because the new runtime can't restore their checkpoints. The update keeps your profiles, workspaces, persistent roots, and named volumes.

The bundled `gvx` runtime is now `v0.45.10002026122600`. It fixes `io_uring` buffer cloning, multishot polling, and terminal opens from worker threads.

---

## [0.44.10022026122600]

This update bumps the bundled `librungvx.so` runtime to `gvx` `v0.44.10022026122600` (`1e186b77fe9e`, versionCode 304400020). Because TermVR discards checkpoints whenever the runtime version changes, frozen containers will cold boot on first launch. Profiles, workspaces, persistent roots, and named volumes stay on disk.

- Backing memfds on Linux and Android now set `MFD_CLOEXEC` at creation. Child processes no longer inherit them across `exec`.

---

## [0.44.10012026122600]

Upgrading to this build cold boots frozen containers. TermVR drops saved checkpoints on any `gvx` version bump, so unsaved in-memory state is lost. Profiles, workspaces, persistent roots, and named volumes stay untouched.

Bundles `librungvx.so` from `gvx` `v0.44.10012026122600` (`6bf3a3136800`, versionCode 304400010), tracking gVisor `release-20261226.0` (`07529b78c8`).

- Child processes and threads inherit the parent's scheduler policy, I/O priority, and NUMA memory policy on `clone`.
- Switching a thread to `SCHED_FIFO` or `SCHED_RR` on Android clears any earlier `SCHED_BATCH` or `SCHED_IDLE` policy before future forks.

---

## [0.44.10002026122500]

Frozen containers from older versions will cold boot after this update because `io_uring` checkpoint state changed. Container profiles, workspaces, persistent roots, and named `ext4lite` volumes stay intact, though any unsaved in-memory process state is discarded.

TermVR bundles `librungvx.so` from `gvx` `v0.44.10002026122500` (`eaaa596ff631`, versionCode `304400000`), up from `v0.43.10032026122400`. This tracks gVisor `release-20261225.0` (`b1507870c4`).

- Fixed per-link `/proc/sys/net/{ipv4,ipv6}/conf/<link>` lookups so they use the opener's network namespace instead of the root namespace, keeping that namespace and link binding on open files.
- Fixed stale `stat` attributes in `hostfs` when a host file reuses a deleted inode number (for example during `git checkout`).
- Added POSIX ACL support (`system.posix_acl_access` and `system.posix_acl_default`) on `ext4lite` volumes, including directory inheritance and `chmod` mask updates.
- Registered the remaining planned opt-in `io_uring` opcodes (0 through 62 except `URING_CMD` and `RECV_ZC`), rejected `O_PATH` descriptors with `EBADF` in both registration and normal SQEs, fixed `IORING_REGISTER_SYNC_CANCEL` argument validation and result counts, and stopped taking the task-set lock when waking an exited submitter.
- Sized in-memory `tmpfs` mounts to the larger of host RAM or `-memory` instead of reporting 8.0 EiB in `statfs`.
- Returned `ENOENT` before `EACCES` for missing paths on `overlay`, `hostfs`, and `ext4lite`.
- Populated `SO_PEERCRED` on connected `SOCK_SEQPACKET` Unix sockets.
- Added `CLOCK_REALTIME_ALARM` and `CLOCK_BOOTTIME_ALARM` support in `timerfd_create` when the caller has `CAP_WAKE_ALARM`.
- Allowed `GVX_STRACE` to take a comma-separated list of syscall names.

---

## [0.43.10032026122400]

Frozen containers from older versions cold boot after this update. The new runtime can't restore their checkpoints. Container profiles, workspaces, persistent roots and named `ext4lite` volumes stay intact. Unsaved process state is lost.

TermVR bundles `librungvx.so` from `gvx` `v0.43.10032026122400` (`3d50ceffad3b`, `gvx#654`, versionCode 304300030), up from `v0.43.10022026122300`. This tracks gVisor `release-20261224.0` (`06fa0e486e`).

- Guest programs can use `mount_setattr(2)`. A read-only switch can't interrupt file creation or truncation on `hostfs`, `ext4lite` or `rpcfs`.
- Open forwarding, `rp_filter` and bridge netfilter settings under `/proc/sys/net` keep using the opener's network namespace. Per-link settings still use the root namespace.
- TCP listeners use the updated locking rules. TCP senders track D-SACK reports per connection.

---

## [0.43.10022026122300]

Upgrades the bundled `librungvx.so` runtime from `v0.43.10012026121400` to `v0.43.10022026122300` (`fc672a10f471`, `gvx#652`, versionCode 304300020), pulling in upstream gVisor `release-20261223.0` (`2f1afbf170ab`, 246 commits).

Upstream checkpoint state schemas changed in this gVisor release, so TermVR discards checkpoints saved by older gvx builds and cold boots on first launch. Container profiles, workspaces, and ext4lite volumes stay intact.

- `inotify_add_watch(2)` checks read permissions and validates `IN_MASK_CREATE` / `IN_MASK_ADD` flags across hostfs, ext4lite, rpcfs, and upstream filesystems.
- Landlock `LANDLOCK_ACCESS_FS_TRUNCATE` enforcement on `truncate(2)` and `ftruncate(2)`.
- Drops the temporary `NoMadvFree` Linux Sentry seccomp workaround now that upstream restores unconditional `MADV_DONTNEED`.
- Two-phase veth and netstack checkpoint/restore across root and child network namespaces.
- Streaming `tun` reads (`TUN_PKT_STRIP` on truncation, `EFAULT` on partial header copies) and write size checks.
- `NETLINK_NETFILTER` batch ack and error delivery.
- Guest clock calibration switched to seqcount.

---

## [0.43.10012026121400]

This release (`versionCode` `304300010`) upgrades `gvx` to `v0.43.10012026121400` (`9a56dbbdcfa7`). Existing container profiles, workspaces, and `ext4lite` volumes stay compatible. `TermVR` supersedes checkpoints from earlier `gvx` releases and cold boots on first launch.

### Runtime upgrade to `gvx` `v0.43.10012026121400`

The bundled `librungvx.so` runtime advances from `gvx` `v0.42.10012026121400` to `v0.43.10012026121400` (`9a56dbbdcfa7`). This update fixes `iptables` panics on restore, TCP restore deadlocks in child namespaces, and clock jumps after suspend. It also adds IPv6 loopback and `RTN_LOCAL` routing.

- Fixed a Sentry panic when guests query `iptables` or `ip6tables` after restore, in child network namespaces, or with `NetRaw` disabled (`gvx#651`).
- Scoped restore wait groups for TCP per stack to fix deadlocks in child namespaces and concurrent restores (`gvx#637`).
- Paused netstack timers across child stacks and drained pending DNS and WireGuard operations before saving checkpoints (`gvx#643`, `gvx#644`).
- Configured `::1/128` on guest `lo` alongside `127.0.0.1/8`, including after checkpoint restore (`gvx#568`).
- Added `RTN_LOCAL` routes in netlink and policy routing, kept packet marks on loopback delivery, and honored `SO_BINDTODEVICE` during route lookups (`gvx#567`).
- Guarded guest monotonic clocks against timestamp jumps when Linux resumes from `s2idle` (`gvx#564`).
- Preserved literal backslashes in `fs.import` tar paths on Linux mounts and returned `EINVAL` on `rpcfs` (`gvx#569`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and license notices to `v0.43.10012026121400`.

---

## [0.42.10012026121400]

This release (`versionCode` `304200010`) upgrades `gvx` to `v0.42.10012026121400` (`14e729cb7790`). All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.42.10012026121400`

The embedded `librungvx.so` runtime advances from `gvx` `v0.41.10052026121400` to `v0.42.10012026121400` (`14e729cb7790`). This upgrade adds pre-4.11 Linux `hostfs` fallback, wires opt-in `io_uring` syscalls, and extends NAT networking with extra DNS stubs and packet-link NICs.

- Bundled `gvx` `v0.42.10012026121400` (`14e729cb7790`, including `gvx#541`, `gvx#548`, `gvx#559`, `gvx#560`, `gvx#561`, and `gvx#563`).
- Added a `hostfs` `fstatat` and `fstat` fallback after `statx` returns `ENOSYS` on pre-4.11 Linux kernels (`gvx#541`).
- Wired `io_uring_setup`, `io_uring_enter`, and `io_uring_register` behind an opt-in switch (`-io-uring`) with two-phase checkpoint quiesce (`gvx#548`).
- Refused `io_uring` file descriptors in `SCM_RIGHTS` with `EINVAL` to match Linux v6.18 `scm_fp_copy` (`gvx#561`).
- Added extra in-guest NAT DNS stub listeners (`--dns-stub`), lowercase `/etc/hosts` aliases, and extra L3 packet-link NICs (`--link-nic`) across run and restore (`gvx#559`, `gvx#560`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.42.10012026121400`.

---

## [0.41.10052026121400]

This patch release (`versionCode` `304100050`) upgrades `gvx` to `v0.41.10052026121400` (`755c432b8f5f`). All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.41.10052026121400`

The embedded `librungvx.so` runtime advances from `gvx` `v0.41.10042026120704` to `v0.41.10052026121400` (`755c432b8f5f`). This upgrade syncs upstream gVisor to `release-20261214.0` (`6ef94a75066d`) and clamps TCP receive buffers in proportion to sandbox memory.

- Bundled `gvx` `v0.41.10052026121400` (`755c432b8f5f`, including `gvx#555`).
- Synced upstream gVisor from `release-20261207.4` (`be2bd80cce`) to `release-20261214.0` (`6ef94a75066d`, 27 upstream commits) across `netstack`, `tcpip`, `erofs`, `gofer`, `tmpfs`, `iouringfs`, `lisafs`, and `nvproxy` (`gvx#555`).
- Ported memory-proportional TCP receive buffer clamping (`min(max(mem/128, 4 MiB), 32 MiB)`) to `netbackend.StackOptions.MemoryBytes` and persisted `memoryBytes` in `guestNetnsCreator` (`gvx#555`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.41.10052026121400`.

---

## [0.41.10042026120704]

This patch release (`versionCode` `304100040`) upgrades `gvx` to `v0.41.10042026120704` (`77e944fcfd46`). All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.41.10042026120704`

The embedded `librungvx.so` runtime advances from `gvx` `v0.41.10032026120704` to `v0.41.10042026120704` (`77e944fcfd46`). This upgrade fixes `AF_PACKET` `sockaddr_ll` and `PACKET_RX_RING` metadata, enables gratuitous ARP updates for neighbors, wires `drop_gratuitous_arp`, and stabilizes stall tests in `pkg/oci`.

- Bundled `gvx` `v0.41.10042026120704` (`77e944fcfd46`, including `gvx#551`, `gvx#552`, and `gvx#553`).
- Populated Linux `AF_PACKET` `sockaddr_ll` metadata and `socklen_t` for `getsockname(2)`, `recvfrom(2)`, and `PACKET_RX_RING` without holding `Stack.mu` inside `DeliverLinkPacket` (`gvx#551`, `gvx#545`).
- Enforced Linux `packet_snd()` length checks and `SOCK_DGRAM` destination MAC validation in `AF_PACKET` `SendMsg` (`gvx#551`, `gvx#545`).
- Updated existing neighbor entries on gratuitous ARP requests and replies while enforcing `drop_gratuitous_arp`, `arp_accept=0`, and proxy ARP guards (`gvx#552`, `gvx#546`).
- Stabilized `TestRegistryClientFailsWhenTheBodyStalls` in `pkg/oci` by lowering the idle timeout after the initial blob read (`gvx#553`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.41.10042026120704`.

---

## [0.41.10032026120704]

This patch release (`versionCode` `304100030`) upgrades `gvx` to `v0.41.10032026120704` (`09e2cb2c0ff2`) and supersedes unpublished tag `v0.41.10022026120704`. All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.41.10032026120704`

The embedded `librungvx.so` runtime advances from `gvx` `v0.41.10012026120704` to `v0.41.10032026120704` (`09e2cb2c0ff2`). This upgrade disables `amd64` `usertrap` syscall patching under detected gVisor hosts, fixes 13 Linux 6.18 `io_uring` engine behaviors, fixes a control-API startup memory-guard ordering race, and adds `android/arm64` runtime CI coverage.

- Bundled `gvx` `v0.41.10032026120704` (`09e2cb2c0ff2`, including `gvx#534`, `gvx#538`, `gvx#539`, `gvx#542`, `gvx#543`, `gvx#547`, `gvx#549`, and `gvx#550`).
- Disabled `amd64` `usertrap` patching under detected gVisor host kernels and added tri-state `GVX_SYSTRAP_DISABLE_SYSCALL_PATCHING` while keeping `vsyscall` emulation and checkpoint restore unpatching active (`gvx#542`, `gvx#538`).
- Restored 13 Linux 6.18 `io_uring` engine parity behaviors covering `ClearSpuriousInterrupt`, NULL register arguments across all register opcodes, 16 KiB `guestLen` mapping bounds, timeout update clock and limit handling, signal-safe `FILES_UPDATE`, uncancellable deferred drain/link requests, and `ASYNC_CANCEL_ALL` counts (`gvx#534`, `gvx#539`).
- Initialized the control-API memory guard and `liveMemoryLimit` before releasing startup `opMu`, preventing zero-limit stats samples and startup update races (`gvx#550`).
- Added `android/arm64` runtime test coverage in `gvx` CI and aligned `gvx` macOS release toolchain pins and `k3s` E2E endpoint synchronization (`gvx#543`, `gvx#547`, `gvx#549`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.41.10032026120704`.

---

## [0.41.10022026120704]

Superseded before release publication by `0.41.10032026120704`. This tag (`versionCode` `304100020`) upgrades `gvx` to `v0.41.10022026120704` (`549af05b30ce`). All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.41.10022026120704`

The embedded `librungvx.so` runtime advances from `gvx` `v0.41.10012026120704` to `v0.41.10022026120704` (`549af05b30ce`). This upgrade disables `amd64` `usertrap` syscall patching under detected gVisor hosts, fixes five Linux 6.18 `io_uring` engine behaviors, and adds `android/arm64` runtime CI coverage.

- Bundled `gvx` `v0.41.10022026120704` (`549af05b30ce`, including `gvx#534`, `gvx#538`, `gvx#542`, and `gvx#543`).
- Disabled `amd64` `usertrap` patching under detected gVisor host kernels and added tri-state `GVX_SYSTRAP_DISABLE_SYSCALL_PATCHING` while keeping `vsyscall` emulation and checkpoint restore unpatching active (`gvx#542`).
- Restored five Linux 6.18 `io_uring` engine parity behaviors covering `ClearSpuriousInterrupt`, NULL register arguments, 16 KiB `guestLen` mapping bounds, dual timeout-update flags, and drained request files (`gvx#534`).
- Added `android/arm64` runtime test coverage in `gvx` CI through the glibc loader (`gvx#543`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.41.10022026120704`.

---

## [0.41.10012026120704]

This patch release (`versionCode` `304100010`) upgrades `gvx` to `v0.41.10012026120704` (`391a90bd6990`). All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.41.10012026120704`

The embedded `librungvx.so` runtime advances from `gvx` `v0.41.10002026120704` to `v0.41.10012026120704` (`391a90bd6990`). This upgrade fixes nested `systrap` crashes and hangs caused by host-sealed `[usertrap]` pages and hardens `systrap` unmap, sub-block, and fail-closed `usertrap` handling.

- Bundled `gvx` `v0.41.10012026120704` (`391a90bd6990`, including `gvx#537`).
- Handled host-sealed `[usertrap]` pages in nested `systrap` via lock-free `sealedHolesSnapshot`, sealed-hole-aware `subprocess.Unmap` and sub-block overlap rejection, pre-switch `UnpatchSyscalls` for restored snapshots, and fail-closed `loadUsertrap` (`gvx#537`).
- Logged fatal PID 1 signal exits in `collectKernelExitStatus` (`gvx#537`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.41.10012026120704`.

---

## [0.41.10002026120704]

This release (`versionCode` `304100000`) upgrades `gvx` to `v0.41.10002026120704` (`798048b8890a`) and hardens `TermVR` release signing and version sync scripts. All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.41.10002026120704`

The embedded `librungvx.so` runtime advances from `gvx` `v0.40.10002026120704` to `v0.41.10002026120704` (`798048b8890a`). This upgrade adds the pure-Go `io_uring` engine package and `rpcfs` side-effect tracking, and hardens `hostfs`, `pgalloc`, checkpoint restore, and resource bounds.

- Bundled `gvx` `v0.41.10002026120704` (`798048b8890a`, including `gvx#409`, `gvx#517`, `gvx#518`, `gvx#520`, `gvx#529`, `gvx#533`, and `gvx#535`).
- Added the pure-Go `pkg/sentry/iouring` engine package and `rpcfs` `SideEffectTracker` support across soft interruptions (`gvx#409`, `gvx#520`, `gvx#533`).
- Hardened `hostfs` direct mmap boundaries, `pgalloc` multi-hugepage release and restore validation, post-restore kernel log sizing, and CPU quota parsing (`gvx#517`, `gvx#518`, `gvx#535`).
- Compiled all Android-divergent `gvx` package tests in CI (`gvx#529`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.41.10002026120704`.

### Release and Changelog Maintenance

- Hardened `.github/workflows/release-slsa.yml` with `umask 077`, `-storepass:env` for `keytool`, and a fail-hard check when `TERMVR_RELEASE_KEYSTORE_B64` is missing on `gfire-sigs/TermVR`.
- Hardened `scripts/sync-gvx-version.sh` to enforce downgrade protection in manual mode, fail on moved upstream tags, reject leading zeros in tags, and verify single-match manifest rewrites.
- Archived older release notes before `0.40.10002026120704` into `changelogs/`.

---

## [0.40.10002026120704]

This release (`versionCode` `304000000`) upgrades `gvx` to `v0.40.10002026120704` (`59ddf1189493`). All existing container profiles, workspaces, and persistent `ext4lite` volumes remain compatible. `TermVR` supersedes checkpoints saved by earlier `gvx` releases and starts a clean cold boot on first launch.

### Runtime upgrade to `gvx` `v0.40.10002026120704`

The embedded `librungvx.so` runtime advances from `gvx` `v0.39.10012026120704` to `v0.40.10002026120704` (`59ddf1189493`). This upgrade fixes Android `/proc/cpuinfo` detection and reflects page presence in Sentry fault frames. It also adds task hooks in the kernel, `io_uring` UAPI types for Linux 6.18, and Android 11 support in `gvx`.

- Bundled `gvx` `v0.40.10002026120704` (`59ddf1189493`, including `gvx#406`, `gvx#408`, `gvx#513`, `gvx#514`, and `gvx#515`).
- Fixed `/proc/cpuinfo` parsing on Android hosts so arm64 guests report accurate CPU implementer, architecture, variant, part, and revision fields (`gvx#515`).
- Updated Sentry fault delivery to reflect page presence in `amd64` `PF_PROT` and `arm64` `ESR` codes across `SIGSEGV` and `SIGBUS` (`gvx#513`).
- Added atomic pre-exec, exec, and exit task hooks in Sentry and `io_uring` UAPI types for Linux 6.18 (`gvx#406`, `gvx#408`).
- Lowered the minimum Android API of the upstream `gvx` library to 30 and added the `androidprobe` tool (`gvx#514`).
- Updated `CheckpointController.DEFAULT_GVX_VERSION`, `scripts/source-lock.json`, `gradle/libs.versions.toml`, `fdroid/dev.gfire.termvr.yml`, and bundled license notices to `v0.40.10002026120704`.

---

## Archived Releases

Older release notes are split by version range in `changelogs/`:

- [`changelogs/v0.30-v0.39.md`](changelogs/v0.30-v0.39.md) (`0.30.10002026112300` through `0.39.10012026120704`)
- [`changelogs/v0.20-v0.29.md`](changelogs/v0.20-v0.29.md) (`0.20.10012026111600` through `0.29.10002026112300`)
- [`changelogs/v0.15-v0.18.md`](changelogs/v0.15-v0.18.md) (`0.15.10002026110900` through `0.18.10022026111600.1`)
