<!-- Draft for https://gitlab.freedesktop.org/drm/amd/-/issues/new. Attach the three files in logs/devcoredumps/ before submitting. -->

# Title

[gfx1151 / Strix Halo] gfx ring timeout, MES fails to respond to RESET, GPU recovery fails (-110) on 7.3.5; not seen on 6.18

# Body

## Brief description

On a Framework Desktop (Strix Halo, Radeon 8060S, GC 11.5.1), kernel 7.3.5 regularly hits a gfx ring timeout where MES does not respond to the queue RESET. The driver falls back to a MODE2 reset. That usually recovers, but once the MES KIQ ring test failed after reset (-110), and the GPU did not recover and the machine needed a hard reboot.

With the same userspace and firmware, the 6.18 LTS kernel ran for four weeks (6.18.64, 6.18.66, 6.18.69) with no ring timeouts and no devcoredumps. On 7.3.5-2 there were three events in about 50 hours.

## Hardware

- Framework Desktop, Ryzen AI Max 300 series, board A6, BIOS 03.05 (2026-01-21), 128 GB RAM
- GPU: `[1002:1586] (rev c1)` Strix Halo, Radeon 8060S
- IP versions: GC 11.5.1, SDMA 6.1.1, DCN 3.5.1, MP0/MP1 14.0.1, VCN 4.0.6 / 4.0.7, VPE 6.1.1
- VBIOS: `113-STRXLGEN-001` (AMD STRIX_HALO_GENERIC), ver_str 023.011.000.039.000001 (2024/06/17)
- VRAM carve-out 512 MiB, GTT about 62.5 GiB
- Displays: one 2560x1440 DisplayPort monitor and one 1920x1080 HDMI monitor

## Software

- Distribution: CachyOS. **The kernels are CachyOS builds (linux-cachyos and linux-cachyos-lts), not vanilla.** CachyOS adds its own patches; I checked that the 7.3.5-1 to 7.3.5-2 package change touched no amdgpu code.
- Bad: linux-cachyos 7.3.5-1 and 7.3.5-2
- Good: linux-cachyos-lts 6.18.64-1, 6.18.66-2, 6.18.69-1
- Not yet tested: 7.3.7, 7.4.0, or a vanilla mainline kernel
- Mesa 26.3.1 (radeonsi), later 26.3.2
- linux-firmware 20261019 during all the bad events. The first good LTS week also used 20261019, so firmware did not change between bad and good.
- Firmware versions from the devcoredump: MES 0x96 (feature 1), MES_KIQ 0x75 (feature 6), ME 0x21, PFP 0x35, MEC 0x24, RLC 0x11530506, IMU 0x0b352300, SMC 100.6.0, DMCUB 0x09005700, VCN 0x09118037
- Desktop: KDE Plasma 6.8, KWin on Wayland
- Kernel command line: `quiet nowatchdog splash amdgpu.gpu_recovery=1` plus root and LUKS options; no other amdgpu parameters

## How to reproduce

No deterministic reproducer. It happens during normal desktop use while running a GL game (modded Minecraft 1.21.1 / NeoForge, Java 21, OpenGL through radeonsi), with KWin compositing two monitors. Time to failure ranged from 7 minutes after a previous recovered reset to about 35 hours after boot. Some events name the game's thread and some name KWin's high-priority gfx queue.

## Events on 7.3.5

| Time | Ring | Process named | Result |
|---|---|---|---|
| 2026-11-22 13:34 | gfx_0.0.0 | java | reset, recovered |
| 2026-11-22 13:40 | gfx_0.0.0 | java | reset, recovered |
| 2026-11-22 14:58 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2, recovered |
| 2026-11-26 21:45 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2, recovered |
| 2026-11-27 11:48 | gfx_0.1.0 | kwin_wayland | MES RESET failed, MODE2, recovered |
| 2026-11-27 12:49 | gfx_0.1.0, then gfx_0.0.0 | kwin_wayland, then java | MES KIQ ring test failed after MODE2, recovery failed |

## Kernel log, failed recovery (2026-11-27 12:49, 7.3.5-2)

```
amdgpu 0000:c2:00.0: ring gfx_0.1.0 timeout, signaled seq=39774023, emitted seq=39774025
amdgpu 0000:c2:00.0:  Process kwin_wayland pid 3657 thread kwin_wayla:cs0 pid 3742
amdgpu 0000:c2:00.0: Starting gfx_0.1.0 ring reset
amdgpu 0000:c2:00.0: MES failed to respond to msg=RESET
amdgpu 0000:c2:00.0: failed to reset legacy queue
amdgpu 0000:c2:00.0: Ring gfx_0.1.0 reset failed
amdgpu 0000:c2:00.0: GPU reset begin!. Source:  1
amdgpu 0000:c2:00.0: MES failed to respond to msg=REMOVE_QUEUE
amdgpu 0000:c2:00.0: failed to unmap legacy queue
amdgpu 0000:c2:00.0: MES failed to respond to msg=REMOVE_QUEUE
amdgpu 0000:c2:00.0: failed to unmap legacy queue
[drm:gfx_v11_0_hw_fini [amdgpu]] *ERROR* failed to halt cp gfx
amdgpu 0000:c2:00.0: MODE2 reset
amdgpu 0000:c2:00.0: GPU reset succeeded, trying to resume
amdgpu 0000:c2:00.0: [drm:amdgpu_ring_test_helper [amdgpu]] *ERROR* ring mes_kiq_3.1.0 test failed (-110)
amdgpu 0000:c2:00.0: resume of IP block <gfx_v11_0> failed -110
amdgpu 0000:c2:00.0: GPU reset end with ret = -110
amdgpu 0000:c2:00.0: GPU Recovery Failed: -110
amdgpu 0000:c2:00.0: ring gfx_0.0.0 timeout, signaled seq=51987276, emitted seq=51987276
amdgpu 0000:c2:00.0:  Process java pid 3821379 thread java:cs0 pid 3821588
amdgpu 0000:c2:00.0: Starting gfx_0.0.0 ring reset
amdgpu 0000:c2:00.0: MES failed to respond to msg=RESET
amdgpu 0000:c2:00.0: failed to reset legacy queue
amdgpu 0000:c2:00.0: Ring gfx_0.0.0 reset failed
amdgpu 0000:c2:00.0: GPU reset begin!. Source:  1
[drm] *ERROR* [CRTC:438:crtc-0] flip_done timed out
```

The recovered events (2026-11-26 21:45, 2026-11-27 11:48) follow the same sequence up to `MODE2 reset`, then `GPU reset(N) succeeded!` and `device wedged, but no recovery needed`.

## Notes

- Each devcoredump has a "[gfxhub] Page fault observed" section, but the faulty page address and protection fault status are both 0x0, and the kernel log has no `[gfxhub] page fault` or UTCL2 lines. So this does not look like the IOMMU/SVA page-fault variant reported in ROCm/TheRock#9271.
- I have not tried `amdgpu.mes=0`. Another Strix Halo user reports it made no difference for a similar ring timeout: https://community.frame.work/t/strix-halo-gfx1151-gfx-ring-timeout-under-mundane-gl-load/82310
- Possibly related: "[REGRESSION 7.3-rc1][gfx1150] GPU crash after recoverable gfx fault: MES reset fails and KFD queues die" on amd-gfx: http://www.mail-archive.com/amd-gfx@lists.freedesktop.org/msg150591.html
- I can test a newer 7.x kernel or a patch if that helps narrow it down. Bisecting is hard because time to failure varies so much.

## Attachments

- `amdgpu-devcoredump-2026-11-26_214511.txt` (recovered)
- `amdgpu-devcoredump-2026-11-27_114856.txt` (recovered)
- `amdgpu-devcoredump-2026-11-27_124930.txt` (first dump of the failed recovery)

Full logs and notes: https://github.com/meltingscales/framework-gpu-crashes

I used an AI assistant (Claude) to help read the logs and devcoredumps and to draft this report. The machine, the tests and the attached data are mine, and I checked the facts above against the logs.
