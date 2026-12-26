# Framework Desktop GPU crashes (Radeon 8060S / Strix Halo)

Evidence for recurring amdgpu GPU hangs on a Framework Desktop (Ryzen AI Max 300, Radeon 8060S, gfx1151).

## Summary: likely root causes (as of 2026-12-26)

There were two separate problems.

**1. GPU hangs (November): most likely a regression in the 7.3 kernel.**
On linux-cachyos 7.3.5 the MES firmware stopped responding three times in about two days (ring timeout, `MES failed to respond to msg=RESET`, full GPU reset), and the last event did not recover. On linux-cachyos-lts 6.18, with the same Mesa and initially the same firmware, there were no hangs and no devcoredumps for four weeks. Since only the kernel changed, 7.3's amdgpu code most likely triggers the MES failure. A similar 7.3-rc1 regression has been reported for gfx1150. Confidence: fairly high that 7.3 triggers it. The exact cause in the code is unknown. Workaround: run linux-cachyos-lts. See "Hangs continue after updating" and "LTS kernel".

**2. Stutter and a dark primary monitor (2026-12-26): most likely the monitor's own controller got stuck.**
The DisplayPort monitor kept dropping and re-requesting the link about every 19 seconds, and each retrain stalled KWin's page flips for 1 to 3 seconds. Lowering the refresh rate did not help. Unplugging the monitor's power fixed it immediately, with no change on the PC. The 2026-12-22 update (kernel, display firmware, KWin) is a possible trigger but is not proven. Confidence: medium. Hotplug events continued after the power cycle, just without stalls. Workaround: power-cycle the monitor at the wall. See "DisplayPort link drops".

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
- [x] Capture devcoredump on next hang (three captured 2026-11-26/27, in `logs/devcoredumps/`)
- [x] Boot linux-cachyos-lts 6.18.64-1 to test whether this is a 7.3 regression (running since 2026-11-28; clean so far, see "LTS kernel" below)
- [ ] File the upstream report as a 7.3 regression (LTS had no MES hangs 2026-11-28 to 2026-12-26, see "LTS kernel")
- [ ] If the DP-4 link drops return, roll back linux-firmware-amdgpu to 20261019 (see "DisplayPort link drops")
- [ ] Test Minecraft without shader pack to see if hangs stop
- [ ] Report upstream at https://gitlab.freedesktop.org/drm/amd/-/issues with the devcoredumps (it persists after the updates)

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

## Hangs continue after updating (boot started 2026-11-25 10:34)

Same versions as above. Three hangs in about 50 hours of uptime, all with devcoredumps (`logs/devcoredumps/`) and kernel lines in `logs/gpu-hang-events.log`:

| Time | Ring | Process named | Result |
|---|---|---|---|
| 2026-11-26 21:45 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2 reset recovered |
| 2026-11-27 11:48 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2 reset recovered |
| 2026-11-27 12:49 | gfx_0.1.0, then gfx_0.0.0 | kwin_wayland, then java (Minecraft) | MODE2 reset did not bring MES back (`ring mes_kiq_3.1.0 test failed (-110)`, `GPU Recovery Failed: -110`); hard reboot needed |

Every event follows the same sequence: ring timeout, `MES failed to respond to msg=RESET`, queue reset fails, full GPU reset. The process the log names is whoever had work on the ring when the timeout fired. Once MES stops responding, both gfx queues stall, which is why KWin's high-priority queue (gfx_0.1.0) appears as often as Minecraft. The failing component is still the MES firmware (MES fw 0x96, MES_KIQ fw 0x75).

No real page fault: each dump's "[gfxhub] Page fault observed" section shows address 0x0 and status 0x0, and the kernel log has no page-fault lines. So this is not the IOMMU page-fault variant that `amd_iommu=off` works around ([ROCm/TheRock #9271](https://github.com/ROCm/TheRock/issues/9271)).

Related reports:
- [amd-gfx: REGRESSION 7.3-rc1, gfx1150](http://www.mail-archive.com/amd-gfx@lists.freedesktop.org/msg150591.html): the same gfx_0.1.0 timeout followed by a failed MES RESET. This makes a 7.3 kernel regression plausible.
- [Framework Community: Strix Halo gfx ring timeout under mundane GL load](https://community.frame.work/t/strix-halo-gfx1151-gfx-ring-timeout-under-mundane-gl-load/82310): the same symptom. That user found `amdgpu.mes=0` changed nothing.

Plan: on the next hang, boot linux-cachyos-lts 6.18.64-1 (already installed) and keep 7.3.5 as a fallback entry. If hangs stop on 6.18, report it as a 7.3 regression.

## LTS kernel (boot started 2026-11-28 14:20)

Installed: linux-cachyos-lts 6.18.64-1. Mesa 26.3.1-5 and linux-firmware 20261019 unchanged, so the only difference from the hanging setup is the kernel.

- 2026-11-28: about 2 hours of modded Minecraft, no amdgpu errors.
- 2026-11-29: about 5 hours of modded Minecraft while recording video (which also loads the VCN encoder), no amdgpu errors.
- As of 2026-11-29 18:09: about 28 hours of uptime with no ring timeouts, resets or devcoredumps.

This is promising but not yet conclusive. On 7.3.5 the first hang came about 35 hours after boot, so 28 clean hours is within the range where 7.3 was also clean. The heavier load on LTS (long Minecraft sessions plus video encoding) counts in its favor. If it stays clean for a few more days, report to drm/amd that 7.3.5 hangs and 6.18.64 does not, with the devcoredumps attached.

### Update (2026-12-26)

No amdgpu devcoredumps were written between 2026-11-28 and 2026-12-26 while running LTS (6.18.64, then 6.18.66, then 6.18.69). The udev rule still works: it captured an unrelated MediaTek Bluetooth firmware dump on 2026-12-24. So the MES hang has not recurred on 6.18. The kernel log for most of that period is gone (see "Journal size" below), so the devcoredumps are the only evidence.

## DisplayPort link drops (2026-12-26)

A different problem from the MES hang. Symptoms: extreme stuttering, flickering, and the primary monitor not turning on.

Setup: linux-cachyos-lts 6.18.69-1, mesa 26.3.2-3, kwin 6.8.4, linux-firmware 20261124. All four were updated together on 2026-12-22. Primary monitor is DP-4, Acer XV272U W2, 2560x1440 at 240 Hz, 10 bits per color. Secondary is HDMI-A-1, ASUS VA279HG.

Evidence (`logs/dp-link-drops-2026-12-26.log`):
- DP-4 disconnected and reconnected on a steady cycle of about 19 seconds (two hotplug events about 2 s apart each time), first at 14:24 and continuously from 14:44.
- KWin logged `Pageflip timed out!` 13 to 58 times a minute, with frames arriving 1.1 to 3.2 s after the commit. That is the stutter.
- The monitor stopped answering DDC/CI brightness commands (libddcutil error `-3007`) from 14:39.
- A kernel worker `amdgpu_dm_hpd_rx_offload_wq` was in uninterruptible sleep. It handles DisplayPort short-pulse interrupts, which a monitor sends to report a lost link.
- No amdgpu ring timeouts, GPU resets or devcoredumps. Not the MES hang.

What was tried:
- 240 Hz to 144 Hz: no change. Bandwidth was not the cause.
- A Docker container restart loop (once a minute) was running at the same time. Its timing did not match the drops, so it is unrelated, but it floods the journal.
- Unplugging the monitor's power for about 30 seconds (around 15:07): pageflip timeouts stopped immediately. DP-4 hotplug events still appeared every ~19 s for at least a few minutes afterwards, but without stalls.

Interpretation: the monitor's scaler was stuck retrying the link, and a full power cycle cleared it. A front-panel power button does not always reset it. The Dec 22 update (new kernel, display firmware and KWin) may have triggered the stuck state, especially around sleep or resume. If the drops come back, test in this order: power-cycle the monitor; reseat or swap the DP cable or port; roll back the display firmware with `sudo pacman -U /var/cache/pacman/pkg/linux-firmware-amdgpu-1:20261019-1-any.pkg.tar.zst` and reboot; boot linux-cachyos 7.4.0 to compare kernels (6.18.66 is no longer in the package cache).

## Journal size

CachyOS ships `/usr/lib/systemd/journald.conf.d/00-journal-size.conf` with `SystemMaxUse=50M`. On this machine Docker, the firewall (UFW BLOCK lines) and Tailscale fill that in about a day, so earlier crashes are overwritten. To keep about a week:

```
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=1G\n' | sudo tee /etc/systemd/journald.conf.d/99-size.conf
sudo systemctl restart systemd-journald
```

## Capturing the devcoredump

The kernel exposes `/sys/class/drm/card1/device/devcoredump/data` only while a dump is pending and deletes it about 5 minutes after the hang, so copying it by hand usually misses it. This udev rule saves each dump automatically:

```sh
sudo tee /etc/udev/rules.d/99-amdgpu-devcoredump.rules >/dev/null <<'EOF'
SUBSYSTEM=="devcoredump", ACTION=="add", RUN+="/bin/sh -c 'cat /sys$devpath/data > /var/log/amdgpu-devcoredump-$$(date +%%F_%%H%%M%%S).txt'"
EOF
sudo udevadm control --reload
```

`$$` and `%%` are udev escapes for a literal `$` and `%`. After a hang, copy `/var/log/amdgpu-devcoredump-*.txt` into `logs/`.
