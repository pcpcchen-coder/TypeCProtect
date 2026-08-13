# TypeCProtect

A passive **tamper-resistant USB Type-C protector** designed to block pencil tips, graphite, paper clips, wires, screwdrivers, and other narrow foreign objects while still allowing a normal USB-C plug to insert automatically.

## Primary safety goal

TypeCProtect is not primarily a dust cover.

The main problem is preventing a child from pushing a narrow conductive or semi-conductive object into a USB-C charging port and reaching the receptacle tongue / contacts.

Therefore the mechanism must obey this rule:

> **A single-point push must stay locked. Only the correct USB-C plug geometry acting at multiple separated points may unlock the shutter.**

This changes the design substantially from a simple spring door.

## Preferred concept: dual-key mechanical AND interlock + split shutter

The current preferred architecture has two stages.

```text
Front view — CLOSED / LOCKED

       left sensing key                    right sensing key
              ▼                                  ▼
       ┌──────┬────────────────────────────┬──────┐
       │  K1  │      LOCKED SHUTTER        │  K2  │
       │      │============================│      │
       └──────┴────────────────────────────┴──────┘

A pencil touching the center, K1 only, or K2 only cannot open it.
```

### Stage 1 — verify plug geometry

The wide metal shell of a valid USB-C plug reaches two separated side keys substantially simultaneously.

```text
             USB-C plug shell
        ┌────────────────────────┐
        │                        │
        └────────────────────────┘
           ↓                  ↓
          K1                  K2
```

Mechanical logic:

```text
K1  K2  shutter permission
0   0   LOCKED
1   0   LOCKED
0   1   LOCKED
1   1   UNLOCKED
```

K1 retracts one pawl; K2 retracts a second independent pawl. The shutter cannot move unless both pawls are clear.

### Stage 2 — open the barrier

After the interlock is released, further plug travel pushes a top/bottom split shutter open.

When the cable is removed:

1. the shutter closes under spring force;
2. the side keys return;
3. both pawls re-lock.

## Why this is safer than a simple automatic flap

A normal spring flap or center V-cam opens whenever *anything* pushes it. That is unsuitable for the child-safety objective because a pencil tip can become the actuator.

TypeCProtect instead tries to recognize the **mechanical geometry of the USB-C plug shell** before allowing the barrier to move.

The security decision is based on separated simultaneous actuation, not on how hard the object is pushed.

## Design requirements

1. **Normally closed and mechanically locked.**
2. **Single-point foreign-object force must not open the shutter.**
3. **K1-only and K2-only actuation must remain locked.**
4. **Sequential probing must not leave the protector latched open.**
5. **A valid USB-C plug must open it automatically with no button.**
6. **USB-C reversible orientation must work identically.**
7. **The receptacle tongue must never be used as an actuator.**
8. **The plug must still reach normal full seating depth.**
9. **A jam must fail blocked rather than exposing the port.**
10. **No loose spring or wear debris may fall into the receptacle.**

## Retrofit form factor

The likely add-on product is a thin bezel/cartridge around the existing USB-C port rather than a flat cover stuck directly in front of it.

```text
Side view

      USB-C cable head
        ┌──────────┐
        │          │
        └───┬──┬───┘
            │  │
     ┌──────┴──┴─────────┐
     │ alignment tunnel  │
     │ K1            K2  │  geometry sensing
     │ [dual interlock]  │
     │ [split shutter]   │  physical barrier
=====┴===================┴===== device surface
            │  │
        USB-C receptacle
```

The shutter plane must remain very close to the original receptacle face, or the protector must provide enough recess for the cable head so normal insertion depth is preserved.

## First PoC

Do **not** start by making a tiny production-looking part.

### PoC A — 5× transparent safety mechanism

Build:

- K1 / K2 sensing keys;
- two independent pawls;
- representative shutter carriage;
- springs.

Acceptance:

- center push → locked;
- K1 only → locked;
- K2 only → locked;
- K1 + K2 together → unlock;
- release either key before opening → re-lock.

### PoC B — foreign-object attack test

Test with:

- sharpened pencil;
- mechanical pencil / lead holder;
- paper clip;
- 1 mm rod;
- 2 mm rod;
- small screwdriver;
- toothpick;
- real USB-C plugs.

Probe from center, sides, angles, twisting, and sequentially.

### PoC C — 1:1 USB-C prototype

Test both connector orientations and at least five real cable plug geometries. Verify full seating depth, insertion force, re-lock behavior, and no contact with the electrical tongue.

## Repository structure

- [`docs/mechanism-design.md`](docs/mechanism-design.md) — threat model, dual-key interlock, shutter kinematics, fail-safe rules, and PoC sequence.
- [`docs/poc-test-plan.md`](docs/poc-test-plan.md) — general prototype and reliability test plan; to be expanded around tamper testing.

## Engineering inspiration / prior art

Tamper-resistant mains receptacles already use related safety logic: shutters remain blocked under one-sided foreign-object insertion and open only when the intended plug geometry actuates multiple features. TypeCProtect adapts the engineering principle to the very different geometry and packaging constraints of USB-C.

This repository is an engineering-development record, not evidence of patentability or freedom to operate.

References:

- USB-IF, USB Type-C Cable and Connector Specification Release 2.5 (2026-04-08): https://www.usb.org/document-library/usb-type-cr-cable-and-connector-specification-release-25
- Example tamper-resistant receptacle: https://patents.google.com/patent/US9502807B2/en
- Example interlocked shutter architecture: https://patents.google.com/patent/US8974239B2/en

## Current decision

**Proceed with a passive two-stage mechanism: dual separated geometry-sensing keys → two independent mechanical locks → top/bottom split shutter.**

The first success criterion is not dust sealing or appearance. It is this:

> A real USB-C plug opens normally, while a pencil and other narrow foreign objects cannot create a path to the receptacle contacts.