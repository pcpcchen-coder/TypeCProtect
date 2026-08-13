# TypeCProtect

A passive, self-closing protective shutter for USB Type-C receptacles.

## Goal

Design a protective cover for a USB Type-C receptacle that:

- stays closed when no cable is connected;
- opens automatically from the mechanical insertion force of a Type-C plug;
- closes automatically when the plug is removed;
- requires no motor, sensor, battery, firmware, or electrical connection;
- minimizes dust / lint ingress;
- does not materially interfere with normal USB Type-C insertion, retention, or electrical contact.

> **Important:** The main engineering constraint is insertion depth. A retrofit protector must not simply add a thick plate in front of an existing receptacle. The shutter plane should be kept very close to the original device surface, or the outer frame must provide a recessed/funnel cavity that allows the cable plug body to enter far enough for the metal Type-C plug to reach its normal seating depth.

## Preferred concept: Symmetric split vertical sliding shutter

The current preferred concept uses two thin shutters that move **up and down** in the plane of the device face.

```text
Front view — CLOSED                  Front view — OPEN

   ┌─────────────────┐                 ┌─────────────────┐
   │   upper shutter │  ↑ spring       │                 │
   │───────╲ ╱───────│                 │     USB-C       │
   │───────╱ ╲───────│                 │     opening     │
   │   lower shutter │  ↓ spring       │                 │
   └─────────────────┘                 └─────────────────┘

          plug →
          pushes the central cam ramps
          upper shutter moves up
          lower shutter moves down
```

Each shutter has a shallow cam/ramp at the center seam. When the Type-C plug nose enters, its axial force is converted into vertical shutter motion. When the plug is removed, two small springs push the shutters back toward the center.

### Why vertical split?

A Type-C opening is much wider than it is tall. Splitting the door top/bottom therefore requires much less shutter travel than a left/right arrangement, reducing package size and spring travel.

## Mechanical stack

```text
Cable side                                                Device side

 USB-C plug
     │
     ▼
┌────────────┐   ┌───────────────┐   ┌──────────────┐   ┌───────────────┐
│ entry      │ → │ thin shutters │ → │ guide frame  │ → │ USB-C         │
│ funnel     │   │ + cam ramps   │   │ / spring     │   │ receptacle    │
└────────────┘   └───────────────┘   └──────────────┘   └───────────────┘
```

For a retrofit accessory, the entry opening should be large enough for common cable overmold / connector heads to enter the protector body. This avoids sacrificing the normal Type-C plug seating depth.

## Suggested v0.1 construction

| Part | Initial recommendation |
|---|---|
| Main frame | SLA resin / MJF nylon for prototype |
| Shutters | 0.25–0.40 mm POM, PA, or thin stamped stainless with low-friction coating |
| Return spring | SUS301 leaf spring or micro compression spring |
| Guide | captive straight rail/channel, parallel to device face |
| Cam ramp | symmetric center V, start around 25–35° and tune experimentally |
| Dust interface | optional TPU/silicone perimeter wiper; do not claim water sealing in v0.1 |
| Retention | integrated housing, screws, snap features, or thin adhesive frame depending on target device |

The ramp angle, spring preload, and shutter material should be tuned together. The target is a positive self-close action without adding noticeable plug insertion force.

## Design requirements

1. **Normally closed** — shutters return to the center without user action.
2. **Plug-actuated only** — no external button is required.
3. **Reversible plug compatible** — operation must be symmetric for either Type-C orientation.
4. **No contact with electrical tongue** — the shutter must be fully displaced before the plug reaches the receptacle tongue/contact region.
5. **No metal debris risk** — sliding wear particles must not fall into the connector.
6. **Jam tolerant** — if one shutter is blocked by dust, the plug should not be forced into a damaging angle.
7. **Serviceable prototype** — v0.1 should be openable for cleaning and spring replacement.
8. **Insertion-depth safe** — protector geometry must preserve reliable full plug seating.

## Repository structure

- [`docs/mechanism-design.md`](docs/mechanism-design.md) — mechanism options, preferred architecture, dimensions to parameterize, failure modes, and design decisions.
- [`docs/poc-test-plan.md`](docs/poc-test-plan.md) — PoC build sequence and engineering acceptance tests.

## Development phases

### Phase 0 — Geometry capture

- Measure at least 5 real Type-C cables / plugs.
- Measure the target device receptacle recess and surrounding surface.
- Create a parametric CAD envelope before designing the shutter.

### Phase 1 — Oversized functional model

Build a 3× or 5× scale transparent model to validate the cam action, spring return, and jam behavior.

### Phase 2 — 1:1 PoC

Build a real-size cartridge around a sacrificial USB-C extension receptacle. Do not start with a phone or laptop.

### Phase 3 — Retrofit shell

Design the recessed/funnel frame around a specific target product and verify that multiple cable-head geometries still seat fully.

### Phase 4 — Reliability

Cycle test, contamination test, wear test, misaligned insertion, one-shutter jam, and drop/impact evaluation.

## Prior art / IP note

Automatic connector doors are not a new general concept. Earlier patent literature describes USB doors that open from plug insertion and close under spring force, and other connector designs use movable dust covers. This repository should therefore be treated as an **engineering-development record**, not as evidence that the current mechanism is patentable or free to operate.

Before commercialization or patent filing, perform a proper prior-art and freedom-to-operate review focused on the exact kinematics, shutter geometry, retrofit mounting method, and sealing structure.

References:

- USB-IF, USB Type-C Cable and Connector Specification Release 2.5 (2026-04-08): https://www.usb.org/document-library/usb-type-cr-cable-and-connector-specification-release-25
- US patent application 20120028484, "Automatic Sliding Door" (USB automatic cover): https://patents.justia.com/patent/20120028484
- CN110752469B, connector with automatic opening/resetting dust cover: https://patents.google.com/patent/CN110752469B/zh

## Current decision

**Proceed with a passive top/bottom split sliding shutter for the first PoC.**

Do not optimize for waterproofing yet. First prove these three behaviors:

1. a normal Type-C plug opens the shutters without a separate action;
2. the plug reaches full normal seating depth;
3. both shutters close reliably after removal.
