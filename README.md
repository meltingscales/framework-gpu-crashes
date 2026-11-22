# Framework Desktop GPU crashes (Radeon 8060S / Strix Halo)

Evidence for recurring amdgpu GPU hangs on a Framework Desktop (Ryzen AI Max 300, Radeon 8060S, gfx1151).

## Hardware / software

- Framework Desktop, board A6, BIOS 03.05 (2026-01-21)
- Kernel: 7.3.5-1-cachyos, `amdgpu.gpu_recovery=1`
- linux-firmware 20261019, Mesa 26.3.1
- VRAM carve-out 512 MiB, GTT ~62.5 GiB

See `system/` for full details.

## Observed events (boot started 2026-11-20)

| Time (CST)          | Ring       | Process                  | Result |
|---------------------|------------|--------------------------|--------|
| 2026-11-22 13:34:10 | gfx_0.0.0  | java (modded Minecraft)  | GPU reset, recovered |
| 2026-11-22 13:40:51 | gfx_0.0.0  | java (modded Minecraft)  | GPU reset(2), recovered |
| 2026-11-22 14:58:42 | gfx_0.1.0  | kwin_wayland             | Ring reset failed, MODE2 reset(3), recovered |

Key failure signature on the 14:58 event:

```
ring gfx_0.1.0 timeout, signaled seq=6702185, emitted seq=6702186
MES failed to respond to msg=RESET
failed to reset legacy queue
MES failed to respond to msg=REMOVE_QUEUE
[drm:gfx_v11_0_hw_fini [amdgpu]] *ERROR* failed to halt cp gfx
MODE2 reset
```

Per-queue ring reset fails because the MES firmware stops responding, forcing a full MODE2 GPU reset.

## Files

- `logs/gpu-hang-events.log` - context around each ring timeout
- `logs/kernel-amdgpu-boot0.log` - all amdgpu/drm kernel lines for the current boot
- `system/` - kernel, packages, DMI, lspci, memory info

## Next steps

- [x] Update to Mesa 26.3.1-5 and linux-cachyos 7.3.5-2 (done 2026-11-22; see "After updating" below)
- [ ] Capture devcoredump on next hang (see below)
- [ ] Test Minecraft without shader pack to see if hangs stop
- [ ] Report upstream at https://gitlab.freedesktop.org/drm/amd/-/issues if it persists

## Pending updates reviewed (2026-11-22)

None of the pending updates address this hang.

- **linux-cachyos 7.3.5-1 to 7.3.5-2:** the CachyOS patch tag diff (`cachyos-7.3.5-1...cachyos-7.3.5-2`) is a single kbuild commit for Rust (`kbuild: rust: support stabilized flag -Cprofile-sample-use`). No amdgpu changes.
- **mesa 26.3.1-1 to 26.3.1-5 (CachyOS):** packaging changes (venus-protocol now a system dependency, `panfrost-virtio` enabled) plus two patches: a panfrost type fix and a revert of "mesa: don't advertise APIs that are not built" (mesa work item 16934). No radeonsi or RADV changes.
- **linux-firmware:** installed 20261019 is the newest packaged version. Upstream linux-firmware has no new GC 11.5.1 (gfx1151) firmware since then; the November amdgpu commits are for other chips (GC 11.7.x, PSP 15, VCN 5.3, etc.).

The failing component in the 14:58 event is the MES firmware, so a real fix most likely needs new GC 11.5.1 firmware from AMD.

## After updating (boot started 2026-11-22 15:19)

Installed: linux-cachyos 7.3.5-2, mesa 26.3.1-5, linux-firmware 20261019 (unchanged).

- 16:38: the first Minecraft launch froze during mod construction. A Java thread dump showed a deadlock between two `modloading-worker` threads (Mixin's `MixinLaunchPluginLegacy` lock against a class-loader lock). This was a modloader race, not a GPU problem: CPU and GPU were idle and the kernel logged no amdgpu errors. Relaunching fixed it.
- Around 16:50 to 18:00: modded Minecraft (Exosphere 2) ran for over an hour with no amdgpu ring timeouts or resets.

Neither update changed amdgpu code or GC 11.5.1 firmware, and earlier hangs were sometimes hours apart, so one clean session does not prove a fix. Keep watching.

## Capturing the devcoredump

The kernel exposes `/sys/class/drm/card1/device/devcoredump/data` only while a dump is pending and deletes it about 5 minutes after the hang, so copying it by hand usually misses it. This udev rule saves each dump automatically:

```sh
sudo tee /etc/udev/rules.d/99-amdgpu-devcoredump.rules >/dev/null <<'EOF'
SUBSYSTEM=="devcoredump", ACTION=="add", RUN+="/bin/sh -c 'cat /sys$devpath/data > /var/log/amdgpu-devcoredump-$$(date +%%F_%%H%%M%%S).txt'"
EOF
sudo udevadm control --reload
```

`$$` and `%%` are udev escapes for a literal `$` and `%`. After a hang, copy `/var/log/amdgpu-devcoredump-*.txt` into `logs/`.
