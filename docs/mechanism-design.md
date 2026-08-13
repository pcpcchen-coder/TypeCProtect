# TypeCProtect — Tamper-Resistant Mechanism Design

## 1. Safety goal

TypeCProtect is not primarily a dust cover. Its main purpose is to prevent a child from inserting a pencil tip, graphite, paper clip, screwdriver, wire, or other narrow foreign object into a USB Type-C receptacle while still allowing a normal USB-C plug to be inserted normally.

The mechanism therefore MUST NOT open merely because something pushes on the shutter.

The key design rule is:

> **Single-point force must keep the port locked. A valid USB-C plug must mechanically present the correct geometry at multiple separated points before the shutter is allowed to move.**

This is analogous in principle to tamper-resistant mains receptacles, where shutters remain blocked if force is applied to only one opening and unlock only under the correct simultaneous plug geometry.

---

## 2. Threat model

The product should resist casual child tampering with objects such as:

- sharpened wooden pencil / graphite tip;
- mechanical-pencil lead;
- paper clip;
- small screwdriver;
- nail / pin / wire;
- toy parts;
- other narrow conductive or semi-conductive objects.

The initial design is intended to prevent accidental or curious insertion, not to defeat a determined adult with custom tools.

### Critical implication

The previous concept — a center V-cam that opens whenever any object pushes on it — is **rejected as the primary safety mechanism**. A pencil tip could actuate such a cam.

---

## 3. Preferred architecture: two-stage dual-key interlocked shutter

The preferred design uses three distinct mechanical functions:

1. **Geometry sensing:** two separated side keys detect the width/position of a USB-C plug shell.
2. **Interlock:** both keys must be depressed substantially simultaneously before the shutter is released.
3. **Opening:** only after release does further plug travel push the split shutters open.

The external object never directly gets an unrestricted path to the USB-C contacts.

### Front concept

```text
CLOSED / LOCKED

       left key                              right key
          ▼                                     ▼
     ┌────┬───────────────────────────────┬────┐
     │ K1 │          SHUTTER              │ K2 │
     │    │===============================│    │
     └────┴───────────────────────────────┴────┘

                 USB-C receptacle behind
```

A narrow object touching only the middle shutter, only K1, or only K2 cannot release both locks.

### Valid USB-C insertion

```text
Stage 1 — geometry verification

        USB-C metal plug shell
        ┌─────────────────────┐
        │                     │
        └─────────────────────┘
          ↓                 ↓
         K1                 K2

Both side keys are pressed together by the wide plug shell.

Stage 2 — unlock

        K1 -> retracts left pawl
        K2 -> retracts right pawl

Only when BOTH pawls are clear can the shutter carriage move.

Stage 3 — open

Further plug travel contacts a shallow cam on the already-unlocked shutter pair:

                 ↑ upper shutter
        USB-C  ───────────────→ receptacle
                 ↓ lower shutter

Stage 4 — withdrawal

Return springs close the shutters first. After the shutters reach the fully closed position, K1/K2 return and both pawls re-lock.
```

---

## 4. Why two independent locks are important

Do not implement the two side keys as a simple OR mechanism.

Desired logic is mechanical AND:

```text
K1  K2  Result
0   0   LOCKED
1   0   LOCKED
0   1   LOCKED
1   1   UNLOCKED
```

A pencil tip or screwdriver can easily create a large local force. The design must therefore rely on **spatially separated simultaneous actuation**, not force magnitude.

### Recommended interlock implementation for PoC

Use two independent pawls that physically block shutter travel.

- K1 retracts only the left pawl.
- K2 retracts only the right pawl.
- The shutter has two stop shoulders.
- If either pawl remains engaged, the shutter cannot begin opening.

This is easier to inspect and validate than relying on friction or intentional binding alone.

---

## 5. Anti-pencil geometry

### 5.1 Side-key placement

Place K1 and K2 near the lateral ends of the Type-C plug-shell envelope, not near the center.

The separation should be maximized while remaining inside the region reliably contacted by compliant USB-C plug shells.

Do not freeze dimensions from drawings alone. Measure multiple real cables and use the official USB Type-C mechanical envelope as the design reference.

### 5.2 Recess the keys

The keys should sit behind a short entry vestibule / tunnel.

Benefits:

- a pencil tip entering near the center cannot sweep sideways easily to actuate both keys;
- angled objects are rejected by the outer guide geometry;
- the plug is partially aligned before unlocking starts.

### 5.3 No exposed opening cam while locked

The shutter opening ramp should not be capable of moving while either pawl is engaged.

A child pressing hard on the center should feel a rigid stop rather than gradually forcing the door aside.

### 5.4 Two-stage axial travel

Use two distinct travel regions:

```text
0 → A mm     plug alignment + K1/K2 actuation
A → B mm     interlock clears
B → C mm     shutter opening
C → final    normal USB-C engagement
```

Exact values are TBD by measured connector geometry.

The safety principle is more important than the exact dimensions: **the plug should already occupy and shield most of the entrance before the shutter can expose the receptacle interior.**

---

## 6. Preferred shutter motion after unlock

Keep the top/bottom split translational shutter from the earlier concept, but use it only as the second-stage opening mechanism.

Reasons:

- short travel because USB-C is much wider than it is tall;
- symmetric for reversible USB-C;
- can be spring-returned;
- compact cartridge architecture.

The critical change is that the center cam is no longer the security decision element. It operates only after the dual-key interlock has already verified plug geometry.

---

## 7. Alternative concept: floating Type-C-shaped verification ring

A potentially lower-part-count alternative is a thin floating ring shaped around the USB-C plug-shell perimeter.

```text
Front

       ┌───────────────────────┐
       │   floating key ring   │
       │   ┌───────────────┐   │
       │   │    shutter    │   │
       │   └───────────────┘   │
       └───────────────────────┘
```

The ring is guided axially at multiple points.

- A real plug presses the ring approximately evenly and allows axial motion.
- A pencil presses locally, tilting the ring; guides/stops prevent sufficient travel to unlock the shutter.

This is elegant but less deterministic than two explicit pawls, so it should be evaluated as v0.2 after the dual-key PoC.

---

## 8. Designs to reject for the child-safety objective

### Simple spring flap

Rejected: any narrow object can push it inward.

### Simple center V sliding door

Rejected as a security mechanism: a pencil tip can push the ramp.

### Force-threshold-only design

Rejected: a child can push surprisingly hard, and a sharp object concentrates force.

### Electrical or conductive-object detection as primary protection

Rejected for v0.x: adds electronics, power-state dependencies, failure modes, and does not provide a physical barrier when electronics fail.

### Magnetically triggered door

Rejected: cable plugs are not guaranteed to provide a controlled magnetic signature, and foreign magnets could defeat it.

---

## 9. Retrofit packaging

For an add-on product, the mechanism should be a thin bezel/cartridge surrounding the existing Type-C receptacle.

```text
Side view

      cable head
      ┌──────────┐
      │          │
      └───┬──┬───┘
          │  │ USB-C shell
   ┌──────┴──┴────────┐
   │ alignment tunnel │
   │ K1          K2   │  geometry-sensing layer
   │ [dual interlock] │
   │ [split shutter]  │  barrier layer
===┴==================┴=== device surface
          │  │
        receptacle
```

The cartridge must preserve normal plug seating depth. A thick flat spacer in front of the port is not acceptable.

For the first safety PoC, use a sacrificial USB-C extension/breakout receptacle with a custom surrounding frame rather than mounting directly to a phone or laptop.

---

## 10. Fail-safe rules

1. **Default state = locked and closed.**
2. Spring failure should prefer closed/blocked, or at minimum must not drop loose metal into the receptacle.
3. One key stuck pressed must not unlock the system.
4. One pawl stuck retracted must still leave the second pawl blocking the shutter.
5. Unequal K1/K2 actuation must not expose a partial opening large enough for a pencil lead to reach the receptacle tongue.
6. Shutter opening force must be carried by the plug's external shell, never by the receptacle tongue.
7. A jam should reject insertion rather than encourage the plug/object to be forced toward the electrical contacts.
8. Withdrawal must close the barrier before the interlock returns to the ready state.

---

## 11. New PoC sequence

### PoC A — 5× transparent mechanism

Build only:

- two side keys;
- two pawls;
- one representative shutter carriage;
- return springs.

Test the mechanical truth table manually.

Acceptance:

- center push: no motion;
- K1 only: no shutter motion;
- K2 only: no shutter motion;
- K1 + K2 together: unlock;
- release either key before opening: re-lock.

### PoC B — foreign-object attack rig

Test at minimum:

- sharpened pencil;
- mechanical pencil lead holder;
- paper clip;
- 1 mm rod;
- 2 mm rod;
- small flat screwdriver;
- toothpick;
- USB-C plug.

Try center, side, top, bottom, angled, twisting, and sequential probing.

### PoC C — 1:1 USB-C cartridge

Verify:

- both plug orientations;
- at least 5 cable manufacturers / connector-head geometries;
- full normal seating depth;
- added insertion force;
- no shell scratching;
- no contact with receptacle tongue;
- automatic re-close and re-lock.

### PoC D — abuse / durability

- 1,000 initial cycles;
- dust/lint contamination;
- one-key jammed condition;
- one-pawl jammed condition;
- off-axis insertion;
- repeated pencil probing.

---

## 12. Primary acceptance criteria

A prototype is not successful merely because a USB-C plug works.

It must satisfy both sides:

### Valid plug

- USB-C plug unlocks and opens automatically.
- Works in both reversible orientations.
- Plug reaches normal final seating position.
- Added insertion force remains reasonable.

### Invalid object

- A single narrow object cannot unlock the shutter.
- Sequential pressing of K1 then K2 must not leave the mechanism latched-open.
- Pressing the center shutter directly cannot bypass the pawls.
- Partial opening must not create a path to the receptacle tongue/contacts.

---

## 13. Prior-art / standards note

Tamper-resistant mains receptacles already use the principle that access remains blocked under one-sided foreign-object insertion and becomes available only under simultaneous correct plug actuation. That principle is useful engineering inspiration, but the exact USB-C implementation, geometry, kinematics, packaging, and claims require separate prior-art and freedom-to-operate analysis.

USB Type-C implementation dimensions should be checked against the latest official USB-IF Cable and Connector Specification rather than inferred from a small cable sample set alone.

References:

- USB-IF, USB Type-C Cable and Connector Specification Release 2.5 (2026-04-08): https://www.usb.org/document-library/usb-type-cr-cable-and-connector-specification-release-25
- Example tamper-resistant receptacle architecture: https://patents.google.com/patent/US9502807B2/en
- Example interlocked shutter architecture: https://patents.google.com/patent/US8974239B2/en

---

## 14. Decision log

### 2026-08-13 — Safety requirement clarified

Primary use case changed from dust protection to **child tamper resistance against pencil / narrow-object insertion**.

Decision:

**Replace the simple plug-pushed V-cam concept with a two-stage dual-key mechanical AND interlock.**

The top/bottom split shutter remains useful only as the opening barrier after successful plug-geometry verification.

The next prototype must prove rejection of foreign objects before any miniaturization or cosmetic optimization.