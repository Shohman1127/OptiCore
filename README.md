# OptiCore

A lightweight performance optimizer for **Paper 1.21.11**. It runs quietly in the background and trims the things that cause server lag.

**Author:** Shohman

## Install
1. Download [`OptiCore.jar`](https://github.com/Shohman1127/OptiCore/raw/main/OptiCore.jar).
2. Put the jar in your server's `plugins/` folder.
3. Restart the server.

It is also installed automatically by **OptiBoost**.

## What it does
On a timer you control, OptiCore cleans up per chunk:
- Dropped items (oldest beyond the cap are removed first)
- Loose XP orbs
- Arrows and tridents stuck in the world past a set age
- Hostile mobs (mob farms and grinders)
- Passive animals (breeding overcrowding)
- Falling blocks and primed TNT (sand spam, TNT cannons)

When your 1-minute TPS drops below a set threshold, it runs one extra sweep straight away.

It never removes anything that is named, leashed, ridden, tamed or persistent, or any type on your protected list, so player builds, pets and farms stay safe.

## Configuration
Everything is adjustable in `config.yml`: the interval, every per-chunk cap, the low-TPS threshold, and the list of entity types that are never removed. Set any cap to `-1` to turn that pass off.

## Requirements
- Paper (or a fork) 1.21.11
- Java 21
