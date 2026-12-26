# Framework Desktop (Strix Halo / Radeon 8060S): GPU hangs with MES failures on linux-cachyos 7.3, gone on linux-cachyos-lts 6.18

**TL;DR:** On my Framework Desktop, linux-cachyos 7.3.5 caused repeated amdgpu GPU hangs. Each one was a ring timeout followed by `MES failed to respond to msg=RESET` and a full GPU reset, and one of them failed to recover. On linux-cachyos-lts 6.18 I had no hangs for four weeks, with the same Mesa and, at first, the same firmware. If you have a Strix Halo machine on CachyOS and see these messages, try `linux-cachyos-lts`.

**A note on how this was diagnosed:** I used an AI assistant (Claude, through Claude Code) heavily for this investigation. It read the kernel logs and devcoredumps, compared the events, looked up related bug reports, suggested the LTS kernel test, and helped write this post. I ran the tests and checked the results on my machine, but please read the conclusions with that in mind, and correct me if something looks wrong.

## Hardware and software

- Framework Desktop (Ryzen AI Max 300 series, Radeon 8060S iGPU, gfx1151 / GC 11.5.1), 128 GB RAM, BIOS 03.05
- VRAM carve-out 512 MiB, GTT about 62.5 GiB
- CachyOS, KDE Plasma 6.8 on Wayland (KWin)
- Kernel command line includes `amdgpu.gpu_recovery=1`, otherwise default amdgpu options
- Firmware versions reported in the devcoredump: MES 0x96, MES_KIQ 0x75, ME 0x21, PFP 0x35, MEC 0x24, RLC 0x11530506, SMC 100.6.0, DMCUB 0x09005700

| | Hanging setup | Stable setup |
|---|---|---|
| Kernel | linux-cachyos 7.3.5-2 | linux-cachyos-lts 6.18.64 to 6.18.69 |
| Mesa | 26.3.1-5 | 26.3.1-5, later 26.3.2-3 |
| linux-firmware | 20261019 | 20261019, later 20261124 |

## Symptoms

The screen froze for a few seconds, then either came back (KWin showed that desktop effects were restarted) or stayed frozen and needed a hard reboot. It mostly happened while playing modded Minecraft (NeoForge 1.21.1, large modpack), but some events were triggered by KWin itself, not the game.

## What the kernel log shows

Every event followed the same sequence (`journalctl -k`):

```
amdgpu 0000:c2:00.0: ring gfx_0.1.0 timeout, signaled seq=29256748, emitted seq=29256750
amdgpu 0000:c2:00.0:  Process kwin_wayland pid 3657 thread kwin_wayla:cs0 pid 3742
amdgpu 0000:c2:00.0: Starting gfx_0.1.0 ring reset
amdgpu 0000:c2:00.0: MES failed to respond to msg=RESET
amdgpu 0000:c2:00.0: failed to reset legacy queue
amdgpu 0000:c2:00.0: Ring gfx_0.1.0 reset failed
amdgpu 0000:c2:00.0: GPU reset begin!. Source:  1
amdgpu 0000:c2:00.0: MES failed to respond to msg=REMOVE_QUEUE
amdgpu 0000:c2:00.0: failed to unmap legacy queue
[drm:gfx_v11_0_hw_fini [amdgpu]] *ERROR* failed to halt cp gfx
amdgpu 0000:c2:00.0: MODE2 reset
amdgpu 0000:c2:00.0: GPU reset succeeded, trying to resume
amdgpu 0000:c2:00.0: GPU reset(1) succeeded!
```

The worst event did not recover. After the MODE2 reset, MES never came back:

```
amdgpu 0000:c2:00.0: [drm:amdgpu_ring_test_helper [amdgpu]] *ERROR* ring mes_kiq_3.1.0 test failed (-110)
amdgpu 0000:c2:00.0: resume of IP block <gfx_v11_0> failed -110
amdgpu 0000:c2:00.0: GPU Recovery Failed: -110
amdgpu 0000:c2:00.0: ring gfx_0.0.0 timeout, signaled seq=51987276, emitted seq=51987276
amdgpu 0000:c2:00.0:  Process java pid 3821379 thread java:cs0 pid 3821588
[drm] *ERROR* [CRTC:438:crtc-0] flip_done timed out
```

### Timeline on 7.3.5

| Time | Ring | Process named | Result |
|---|---|---|---|
| Nov 22 13:34 | gfx_0.0.0 | java (Minecraft) | GPU reset, recovered |
| Nov 22 13:40 | gfx_0.0.0 | java (Minecraft) | GPU reset, recovered |
| Nov 22 14:58 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2 reset, recovered |
| Nov 26 21:45 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2 reset, recovered |
| Nov 27 11:48 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2 reset, recovered |
| Nov 27 12:49 | gfx_0.1.0, then gfx_0.0.0 | kwin_wayland, then java | MES did not come back, recovery failed, hard reboot |

The Nov 22 13:34 and 13:40 events were on an earlier 7.3.5 build with Mesa 26.3.1-1. The rest were on linux-cachyos 7.3.5-2 with Mesa 26.3.1-5. After that update I had one clean session of over an hour, then the three hangs on Nov 26 and 27, about 35, 49 and 50 hours after boot.

### How I read it

- **The "Process" line is not the culprit.** It names whoever had work on the ring when the timeout fired. Once MES (the firmware that schedules the GPU's hardware queues) stops responding, both gfx queues stall. That is why KWin's high-priority queue (gfx_0.1.0) shows up as often as the game does. Blaming KWin or Minecraft here would be a mistake.
- **It is not the IOMMU page-fault variant.** Each devcoredump has a "[gfxhub] Page fault observed" section, but the address and status are both 0x0, and the kernel log has no page-fault lines. So `amd_iommu=off`, the workaround for the page-fault reports on gfx1151, does not apply here.
- **The CachyOS kernel and Mesa updates in between did not touch amdgpu.** I checked the 7.3.5-1 to 7.3.5-2 kernel patch diff (a single Rust kbuild change) and the Mesa 26.3.1-1 to -5 packaging (no radeonsi or RADV changes) before updating. As expected, the hangs continued.

## The test: linux-cachyos-lts 6.18

I booted `linux-cachyos-lts` 6.18.64 on Nov 28 without changing Mesa or firmware. It was clean from the start, including long Minecraft sessions and about 5 hours of Minecraft while recording video. I stayed on LTS through 6.18.66 and 6.18.69. From Nov 28 to Dec 26 there were **no amdgpu devcoredumps at all**. The udev rule below was still working, since it caught an unrelated Bluetooth firmware dump on Dec 24.

Only the kernel changed between the hanging setup and the stable one, so my conclusion is that **something in the 7.3 amdgpu driver triggers the MES failure on gfx1151**. I don't know which change. I have not yet tested linux-cachyos 7.3.7 or 7.4.0.

## If you have the same problem

1. **Check that it's the same signature:** `journalctl -k -b -1 | grep -E "ring .* timeout|MES failed"` after a hang. Look for `MES failed to respond to msg=RESET`.
2. **Install and boot the LTS kernel:** `sudo pacman -S linux-cachyos-lts linux-cachyos-lts-headers`, then pick it in the boot menu. Keep the mainline kernel installed as a fallback.
3. **Save devcoredumps automatically** so you have something to attach to a bug report. A dump is only kept in `/sys` for a few minutes, and a frozen session means you usually miss it. This udev rule copies each one to `/var/log`:
   ```
   # /etc/udev/rules.d/99-amdgpu-devcoredump.rules
   SUBSYSTEM=="devcoredump", ACTION=="add", RUN+="/bin/sh -c 'cat /sys$devpath/data > /var/log/amdgpu-devcoredump-$$(date +%%F_%%H%%M%%S).txt'"
   ```
   Then run `sudo udevadm control --reload`.
4. **Raise the journal size limit.** CachyOS ships `SystemMaxUse=50M` in `/usr/lib/systemd/journald.conf.d/00-journal-size.conf`. On a machine running Docker, a firewall that logs blocked packets, and so on, that can hold just one day, so the log for a hang can be gone by the time you look. To keep about a week:
   ```
   sudo mkdir -p /etc/systemd/journald.conf.d
   printf '[Journal]\nSystemMaxUse=1G\n' | sudo tee /etc/systemd/journald.conf.d/99-size.conf
   sudo systemctl restart systemd-journald
   ```
5. **Things that probably won't help:** `amdgpu.mes=0` (another Strix Halo user reported no change, linked below) and `amd_iommu=off` (that is for the page-fault variant, see above).

## Unrelated thing I ran into along the way

On Dec 26, still on LTS, I got heavy stuttering and my primary monitor (DisplayPort, 1440p 240 Hz) went dark. That turned out to be a separate problem. The monitor was dropping and retraining the DP link about every 19 seconds, so KWin logged `Pageflip timed out!` with 1 to 3 second stalls. There were no amdgpu ring timeouts or resets. Lowering the refresh rate didn't help, but unplugging the monitor's power for 30 seconds fixed it right away. If you see `Pageflip timed out!` without any `ring ... timeout` lines, check the monitor and cable before blaming the GPU driver.

## Related reports

- amd-gfx mailing list: [REGRESSION 7.3-rc1][gfx1150] GPU crash after recoverable gfx fault: MES reset fails and KFD queues die. A similar sequence on a closely related chip: http://www.mail-archive.com/amd-gfx@lists.freedesktop.org/msg150591.html
- Framework Community: Strix Halo / gfx1151: gfx ring timeout under mundane GL load. Same symptom; `amdgpu.mes=0` changed nothing there: https://community.frame.work/t/strix-halo-gfx1151-gfx-ring-timeout-under-mundane-gl-load/82310
- ROCm/TheRock #9271: the gfx1151 page-fault variant that `amd_iommu=off` works around: https://github.com/ROCm/TheRock/issues/9271

I plan to file this upstream on the drm/amd GitLab with the devcoredumps attached, and will link the issue here when it exists. If you're seeing the same thing, please reply with your kernel version and whether LTS fixed it for you. More data points will help get it fixed.
