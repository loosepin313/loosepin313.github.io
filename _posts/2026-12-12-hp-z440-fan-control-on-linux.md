---
title: HP Z440 Fan Control on Linux
date: 2026-12-12 21:00:00 +0000
categories: [linux, hardware]
---

The HP Z440 is a great used workstation: X99 platform, four PCIe slots, cheap on the second-hand market. One problem. The BIOS fan curves run loud, and on Linux there was no easy way to take control. Windows users had a tool for this — [HP-Z440-Fan-Control](https://github.com/mihaisg/HP-Z440-Fan-Control) — but it needs a flagged kernel driver just to reach the hardware.

Linux already has that access built in. A root process can read and write x86 I/O ports through `/dev/port`, and no kernel module is needed. So I ported the protocol to a small Rust CLI called `z440fan` and tested it on a real Z440. This post covers the hardware, the port, and the test results.

## The hardware

The fans are not driven by the CPU fan header directly. A Nuvoton **NPCD379H** Super I/O chip manages them. It exposes a 16-page window of I/O ports:

| What | Where |
| --- | --- |
| Port window | `0x0800` to `0x08FE` |
| Page selector | `0x08FF` (`0x00` = Page 0, `0x01` = Page 1) |

Page 0 holds the read-only sensors. Page 1 holds the writable PWM registers:

| Channel | PWM register | Tachometer | 100% ceiling |
| --- | --- | --- | --- |
| CPU cooler | `0x98` | `0x72` | `0x80` |
| Rear exhaust | `0x9C` | `0x6A` | `0x80` |
| Front PCIe | `0x9D` | `0x6E` | `0x80` |
| Memory fans (shared) | `0x9A` | `0x64` / `0x66` | `0xCC` |

Two details matter for safe writes:

1. **A coupling mask at `0xA9`.** Bits 0 and 1 link the rear fan to the CPU and front fans. HP BIOS keeps this at `0x03`. Software control means writing `0x00` to unlink them, then writing each PWM register yourself.
2. **A host write lock at Page 0, register `0x04`.** Bit 0 must be cleared before Page 1 writes and set again to commit. Skip this and the writes silently do nothing.

The full write sequence, per speed change:

```
1. select Page 0, read 0x04 (host write control)
2. write ctrl & 0xFE to 0x04        (unlock Page 1)
3. select Page 1
4. write 0x00 to 0xA9               (unlink channels)
5. write the PWM bytes to 0x98/0x9A/0x9C/0x9D
6. select Page 0, write ctrl | 0x01 to 0x04   (commit + relock)
```

`z440fan` runs every transaction under an `flock` lock file, so a monitoring process and the curve daemon can coexist without corrupting the page selection.

## The CLI

The tool is one Rust binary with a single dependency (`libc`, for signals and file locking). Build and install:

```bash
cargo build --release
sudo install -m 0755 target/release/z440fan /usr/local/bin/
```

Commands:

```bash
# What the EC sees right now
sudo z440fan status
sudo z440fan status --json

# Live telemetry display
sudo z440fan monitor -i 2

# Fixed duties (5-100%)
sudo z440fan manual cpu=60 rear=80 front=60

# Panic mode: everything at 100%
sudo z440fan full

# Temperature-driven curve daemon
sudo z440fan curve --points 38:15,55:32,70:62,82:100 --mem auto

# Hand the fans back to HP BIOS control
sudo z440fan auto
```

The `status` output on my test machine:

```
HP Z440 Fan Control — status
  board:    HP Z440 Workstation
  control:  BIOS auto (coupling mask 0x03)
  CPU temp: 55 °C
  ambient:  38 °C

  fan        rpm       pwm   duty
  cpu       1096      0x25    20%
  rear      3610      0x23    18%
  front     2278      0x25    20%
  mem 1        —      0x2C    17%
  mem 2        —      0x2C    17%
```

Those idle PWM values (`0x25`, `0x23`, `0x25`, `0x2C`) match the factory BIOS floors documented by the Windows tool exactly. That was the first sign the port was correct.

## Curve mode

The interesting mode is `curve`. It polls the CPU temperature and drives all channels along a piecewise-linear curve, with the same safety behavior as the Windows app:

- **2 °C hysteresis.** Fans increase immediately and decrease only after a 2 °C drop. No oscillation around a threshold.
- **Monotonic duties.** A dip in the curve table can never slow a fan down.
- **Emergency override.** CPU at 85 °C or above forces 100% until 81 °C.
- **Sensor-fault failsafe.** Three consecutive invalid CPU reads floor the duty at 60%.
- **Wake recovery.** If the EC re-couples the fans after sleep or hibernate, the daemon re-applies the curve.
- **Clean exit.** Ctrl-C, SIGTERM, or a panic restore the BIOS coupling mask and the factory idle floors.

A systemd unit is included. `ExecStop` runs `z440fan auto`, so `systemctl stop` also restores BIOS control:

```ini
[Service]
ExecStart=/usr/local/bin/z440fan curve --points 38:15,55:32,70:62,82:100 --mem auto
ExecStop=/usr/local/bin/z440fan auto
Restart=on-failure
```

## Test results

I tested on a real Z440 (Rocky Linux 10.3, kernel 6.12):

| Test | Result |
| --- | --- |
| Telemetry reads | All temps, tachometers and PWM registers sane |
| `manual cpu=60 rear=80 front=60` | Coupling released, CPU fan 1096 → 2457 RPM |
| `auto` | BIOS control and factory floors restored |
| `curve` daemon | Correct interpolation, hysteresis ramp-down, clean SIGTERM restore |
| `full` | All channels to their ceilings |

Two findings worth noting:

1. **The memory fans were not installed** on this board. The tachometers read 0, but the shared PWM register exists and works if you add them later.
2. **The rear tachometer looks static.** It read about 3,600 RPM at both 18% and 80% duty, while the front fan responded correctly. Either the rear fan is a constant-speed blower, or the tach pair reads something else on this board revision. The PWM write itself is verified, so this is a readback quirk, not a control failure.

One caveat applies to any tool of this kind. If the daemon is `SIGKILL`ed or the machine loses power, the fans stay at the last commanded speed. Run `z440fan auto` or reboot to restore BIOS control. The Windows tool solves this with a watchdog process. The Linux version does not have one yet.

## Try it

The tool refuses to run on a non-Z440 board. It checks the DMI product name, unless you pass `--force`. Start with `status` to confirm the telemetry reads sensibly, then try `manual` before trusting the curve daemon. The README documents the register map and protocol. If you have a Z640 or Z840, the write sequence is the same idea with different offsets.