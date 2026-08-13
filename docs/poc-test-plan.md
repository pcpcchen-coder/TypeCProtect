# TypeCProtect — PoC Build & Test Plan

## 1. PoC objective

The first proof of concept is successful only if it proves the core mechanical interaction:

1. a normal USB Type-C plug opens the protector automatically;
2. the plug can still reach full normal seating depth;
3. the shutters close automatically after removal;
4. the protector does not contact or load the USB-C electrical tongue.

Do not optimize cosmetics or waterproofing before these four points are proven.

---

## 2. Recommended test hardware

Do **not** begin on a valuable phone or laptop.

Use:

- 1–2 inexpensive USB-C female extension / breakout connectors;
- at least 5 different Type-C cables with visibly different connector-head sizes;
- calipers;
- small force gauge if available;
- macro camera / phone slow-motion video;
- 3D printer or resin-print service;
- thin POM sheet or equivalent shutter material;
- thin stainless leaf-spring stock.

---

## 3. Step 0 — Measure real hardware

Record for every cable:

- metal plug shell width;
- metal plug shell height;
- exposed metal shell length;
- overmold/head width;
- overmold/head height;
- distance from metal plug tip to overmold front face;
- corner radius / chamfer behavior relevant to the cam.

Record for the receptacle:

- opening width/height;
- face recess;
- surrounding flat area;
- connector shell position relative to the front surface;
- normal seated position of each cable.

Store measurements in a future `measurements/` table or CAD parameter file.

### Acceptance

- minimum 5 cable samples measured;
- one worst-case large overmold identified;
- one shortest exposed plug-shell sample identified.

---

## 4. Step 1 — 3× or 5× kinematic prototype

Build an oversized transparent or open-frame model.

Purpose:

- validate top/bottom shutter motion;
- validate center V-cam action;
- see whether one shutter cocks in its rail;
- tune spring placement;
- intentionally inject debris to observe jam behavior.

Make cam inserts replaceable.

Recommended angles:

- 20°
- 25°
- 30°
- 35°
- 40°

### Acceptance

- 100 consecutive manual open/close cycles without rail derailment;
- shutters return closed in vertical, horizontal, and upside-down orientations;
- intentionally holding one shutter does not cause the simulated plug to drive into a fragile central feature.

---

## 5. Step 2 — 1:1 open-frame cartridge

Build a non-cosmetic full-scale unit around a sacrificial USB-C receptacle.

Recommended v0.1 stack:

- removable front retainer;
- two 0.25–0.40 mm shutters;
- one leaf spring per shutter;
- simple straight captive channels;
- no elastomer seal yet;
- oversized external frame for easy debugging.

### Test sequence

For each of the 5 cable samples:

1. insert slowly 10 times;
2. insert normally 50 times;
3. flip the USB-C plug orientation and repeat;
4. remove and confirm full self-close every time;
5. inspect the plug shell for new scratches;
6. inspect the receptacle tongue under magnification.

### Acceptance

- 100% successful automatic opening;
- 100% successful self-close in clean condition;
- no visible contact between shutter and electrical tongue;
- no obvious new plug-shell scoring;
- no shutter derailment.

---

## 6. Step 3 — Verify insertion depth

This test is mandatory before any retrofit design is considered usable.

### Baseline

For each cable, measure or photograph the fully seated position in the bare receptacle.

### Protector installed

Repeat with TypeCProtect installed.

Compare:

- final plug position;
- mechanical retention feel;
- power negotiation / charging stability if connected to a safe test setup;
- data stability for a simple repeated transfer test.

### Acceptance

- the protector must not visibly prevent normal seating;
- no intermittent disconnect when the cable is lightly moved within normal usage;
- no cable sample that works in the bare receptacle should fail because the protector frame blocks the connector head.

If this fails, **redesign the funnel/depth geometry before touching spring force or shutter tuning**.

---

## 7. Step 4 — Added insertion force

Use a force gauge if available.

Measure:

- bare receptacle peak insertion force;
- protected receptacle peak insertion force;
- force profile during the initial shutter-opening phase.

The absolute target should eventually be set against applicable connector requirements and real product UX. For early development, the engineering goal is simply:

> Added shutter force should be clearly smaller than the normal force required to seat the connector, and should never create a misleading hard stop.

Compare cam-angle samples and spring preload.

### Acceptance for v0.1

- no sharp force spike at first shutter contact;
- normal one-hand cable insertion remains comfortable;
- misaligned insertion does not encourage excessive force.

---

## 8. Step 5 — Misalignment / abuse test

Test deliberately imperfect insertions:

- +/− lateral offset;
- +/− vertical offset;
- small pitch angle;
- small yaw angle;
- very slow insertion;
- fast insertion;
- cable rotated 180°.

### Observe

- does one shutter jam?
- does a shutter edge enter the receptacle?
- does the plug get steered toward the tongue?
- can the user back out safely?

### Acceptance

Any failed insertion should fail safely: the user can remove the plug without damage, and the shutter returns closed or remains visibly recoverable.

---

## 9. Step 6 — Contamination test

Use controlled non-conductive test debris first.

Examples:

- household lint;
- fine paper dust;
- synthetic textile fibers.

Avoid conductive powder in early testing.

Test contamination at:

- center seam;
- upper rail;
- lower rail;
- spring cavity;
- funnel.

### Acceptance

- minor lint does not permanently block self-close;
- debris has an escape route rather than being pushed toward the receptacle;
- mechanism can be cleaned without destroying the prototype.

---

## 10. Step 7 — Cycle durability

Progressive targets:

### Prototype A

- 1,000 cycles

### Prototype B

- 5,000 cycles

### Engineering sample

- 10,000+ cycles or a target derived from the intended host product life.

Inspect every interval for:

- spring set/fatigue;
- shutter edge wear;
- rail polishing/galling;
- plastic dust generation;
- increasing closure time;
- increasing insertion force.

---

## 11. Metrics to log

Create a CSV later with fields similar to:

```text
prototype_id
cable_id
cam_angle_deg
spring_id
spring_preload
shutter_material
shutter_thickness_mm
rail_clearance_mm
cycle_count
open_success
close_success
peak_insertion_force_n
added_force_n
seating_ok
scratch_rating
jam_mode
notes
```

This allows mechanical iteration to become data-driven instead of subjective.

---

## 12. Go / no-go gates

### Gate A — Kinematics

GO if:

- both shutters open from plug insertion;
- self-close is reliable;
- no fragile connector feature is used as the actuator.

### Gate B — USB compatibility

GO if:

- all test cables seat normally;
- both plug orientations work;
- no intermittent connection appears.

### Gate C — Reliability

GO if:

- mechanism survives contamination and cycle tests;
- wear debris is acceptable;
- jams fail safely.

### Gate D — Miniaturization

Only after A–C pass, reduce thickness and external dimensions.

---

## 13. Next CAD deliverable

The next concrete engineering deliverable should be a parametric CAD model with these configurations:

1. `oversized_3x_demo`
2. `usb_c_1to1_open_frame`
3. `usb_c_1to1_retrofit_funnel`

Each configuration should expose:

- aperture dimensions;
- shutter travel;
- cam angle;
- rail clearance;
- spring position;
- protector depth;
- receptacle-face offset.

The first useful physical prototype is **not** the smallest one. It is the one that makes every failure mode visible and easy to modify.
