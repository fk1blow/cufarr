# mount namespace

goal: container gets its own mount table + working `/proc`, `/sys`, `/dev`.

## notes

- empty `rootfs/proc` -> `ps` shows nothing (busybox ps reads `/proc/<pid>/`)
- pseudo-fs (proc, sysfs, tmpfs) can mount after chroot: source isn't a path. host-sourced mounts (bind: volumes, `/dev/null`, `resolv.conf`) must go **before** chroot: source unreachable from inside jail
- `/proc/mounts` inside shows only mounts reachable from new root; `rootfs` is a dir, not a mount point -> no `/` entry
- device file = name + type + major:minor, no data. major = driver (1 = mem), minor = device in it. `/dev/null` = char 1:3
- rubber-docker: mounts before chroot, no bind mounts; device nodes via `mknod` (level 03)

## gotchas

- **unshare vs chroot**: both "isolate", differently
  - `unshare(NEWNS)` isolates **bookkeeping**: *whose* mount table records new mounts. host paths still reachable (it's a copy)
  - `chroot` isolates **reachability**: what `/` resolves to. mount table untouched
  - -> host-sourced binds go after unshare (else leak), before chroot (else unreachable)

- `CLONE_NEWNS` = new **mount** namespace. generic name b/c mount ns was the first/only ns (2002); later ones got specific names (`NEWPID`, `NEWNET`, ...). never renamed (ABI). `/proc/<pid>/ns/mnt` uses "mnt"
- `CLONE_` prefix: flags made for `clone()`; `unshare()` came later, same flags, applies to current process
- without unshare: mounts land in the **host's** table and stay after exit (even clean exit). with unshare: kernel tears down all mounts when the ns's last process exits
- `unshare` copies propagation flags; ubuntu/systemd makes `/` **shared** -> mounts still propagate to host. fix right after unshare:
  ```zig
  // no new fs (null source/fstype), only change propagation of existing mounts
  // REC: every mount under /, PRIVATE: no mount events cross to/from host
  linux.mount(null, "/", null, linux.MS.REC | linux.MS.PRIVATE, 0)
  ```
- make-private must run before chroot: after chroot `/` is a plain dir, propagation change on non-mount-point -> `EINVAL`
- order: `unshare(NEWNS) -> make / private -> [host-sourced mounts] -> chroot -> chdir -> pseudo-fs mounts -> execve`
- `ps` inside shows **all** VM processes: still in host pid ns. container root can `kill` host processes. fix: `CLONE_NEWPID` (later level)
- child: never `try`, always `catch linux.exit(125)` (else pending defers run in child)

## todo

- [x] `unshare(CLONE_NEWNS)` + make `/` private
- [x] chroot + chdir
- [x] mount proc, sysfs, tmpfs `/dev` (+ hardening flags, `mode=755`)
- [x] verify: `ps`, `mount`, host `mount | grep brig` empty, `ls -la /dev` empty
- [ ] bind-mount host devices into `/dev` (before chroot):
  - [ ] move tmpfs `/dev` before chroot, target `rootfs ++ "/dev"` (else tmpfs mounted later hides the binds)
  - [ ] per device (null, zero, random, urandom, tty): create empty file `rootfs/dev/<name>` (bind target must exist)
  - [ ] `mount("/dev/<name>", rootfs/dev/<name>, null, MS.BIND, 0)`
  - [ ] verify: `run /bin/sh -c "echo hi > /dev/null"`, `ls -l /dev` shows `1, 3` etc.
- later: `mknod` alternative (no host paths, rubber-docker way)
