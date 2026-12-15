---
title: HP Z440 Fan Control: Driving Each Fan From Its Own GPU
date: 2026-12-15 15:00:00 +0000
categories: [linux, hardware, gpu]
---

In my [last post](/2026-12-12/hp-z440-fan-control-on-linux/) I ported the HP Z440 fan protocol to Linux and drove every fan from the CPU temperature. The tool grew a lot since then. The headline change: each fan can now follow the GPU it cools. That matters for a box with passively cooled cards, where the CPU temperature says nothing about the GPU temperature. This post covers per-fan temperature sources, per-fan config modes, the `fan_scan` probe, and a ceiling bug I had to fix.

Code: [hp-fan-control](https://github.com/loosepin313/hp-fan-control)

## Why one curve was not enough

The first version drove every fan from one CPU curve. That works on a normal desktop. My box runs two passively cooled MI50s, and each card has its own chassis fan. The CPU temperature barely correlates with the cards. Under an inference load the MI50 junctions climb past 80 °C while the CPU stays cool. A CPU curve keeps the fans quiet while the GPUs cook.

## Per-fan config

The tool now reads a config file. Each line configures one fan:

```text
fan_<name>:<mode>,<min_rpm>,<max_rpm>[,<min_pwm>,<max_pwm>][,<temp_source>]
```

- `name` is one of `cpu`, `rear`, `front`, `mem0`, `mem1`.
- `mode` is one of `curve`, `bios`, `manual`, `off`.
- `temp_source` says where a curve fan reads its temperature.

A real config for my two-card box:

```text
fan_front: curve, 1604, 7326, gpu:0000:04:00.0
fan_rear:  curve, 643, 3683, gpu:0000:07:00.0
fan_cpu:   bios, 502, 3901
```

The front fan follows the card at `04:00.0`. The rear fan follows the card at `07:00.0`. The CPU fan stays on BIOS control.

## Finding the GPU sensors

The tool discovers GPU sensors by hwmon name and PCI address. It finds the hwmon device named `amdgpu` at the PCI address you name. It never uses the unstable `hwmonN` index. The kernel reassigns those between boots.

Use the `junction` sensor. It is the die hotspot and it climbs first. The `edge` sensor reads cooler and lags. The source spec takes an optional PCI address and label:

```text
gpu                          # hottest amdgpu junction across all cards
gpu:0000:04:00.0             # the card at that PCI address, junction sensor
gpu:0000:04:00.0:mem         # with an explicit label: edge, junction, or mem
sysfs:/path/to/tempN_input   # any hwmon temperature file, in millidegrees
```

## fan_scan measures the fans

The RPM numbers in the config are not guesses. `fan_scan` measures them. It sweeps each fan PWM from `0x00` to `0xFF` and reads the tachometer at every step. It records the top speed, the lowest speed the fan sustains, and the fan's real PWM span. The PWM span is the range of PWM bytes the fan actually uses. Then it writes the results back into the config file.

```bash
sudo z440fan fan_scan                      # scan all fans
sudo z440fan fan_scan --fans front         # scan one fan
sudo z440fan fan_scan --step 0x20 --settle 4   # coarser, slower sweep
```

The scan restores BIOS control when it exits. It aborts if the CPU passes 80 °C. A longer `--settle` gives more accurate top speeds, because a fan needs time to reach full speed.

## The 0x80 ceiling bug

This bug made me rework the whole scaling path. The original code treated `0x80` as the 100% ceiling, and my last post repeated that. The hardware disagrees. The true ceiling is `0xFE`. So the old "100%" drove the fans to barely half their PWM range. They never reached their real top speed.

After the fix, the front fan swings from 1626 RPM at the 5% floor up to about 7556 RPM at the true ceiling. That is a lot of extra headroom for a fan I thought was already at its limit.

## Safety

A few safety behaviors are worth noting. Each temperature source has its own emergency latch. The default trips at 95 °C and releases 4 °C below. If any source latches, or the CPU reaches 85 °C, every fan goes to 100%. A source that stops reporting floors that fan's curve at 60% after three bad reads. The daemon also reloads the config file when it changes, so edits apply without a restart.

## Try it

The tool is now a single config-driven daemon. It can follow the CPU, a specific GPU, or any hwmon temperature file. It measures its own fan ranges with `fan_scan`. And it restores BIOS control on a clean exit. If you have a Z440 with passively cooled cards, the per-fan GPU sources are the feature that makes it worth running. Start with `status` to confirm the sensors read sensibly, then run `fan_scan`, then wire each fan to the card it cools.