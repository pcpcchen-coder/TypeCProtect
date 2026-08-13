# TypeCProtect — Mechanism Design

## 1. Problem statement

Create a protective shutter mounted in front of a USB Type-C receptacle. The user should interact exactly as with a normal Type-C port:

- push the cable plug in → protector opens automatically;
- pull the cable plug out → protector closes automatically.

The mechanism should be passive and mechanically fail-safe.

## 2. Primary design constraints

### 2.1 Preserve insertion depth

This is the most important constraint for a retrofit product.

A protector cannot behave like a simple spacer plate in front of the original port. Any added front thickness that prevents the plug from reaching its normal final position may produce intermittent power/data contact or no connection at all.

For retrofit designs, use one of these approaches:

1. place the shutter plane as close as practical to the original device face; or
2. use a recessed entry cavity large enough for the cable connector head / overmold to enter the protector body.

The second option is preferred for early prototypes because it gives more room for rails and springs.

### 2.2 Do not use the electrical tongue as an actuator

The actuator must be driven by the external metal plug shell / leading geometry only. The USB-C tongue and contacts must not absorb shutter-opening force.

### 2.3 Bidirectional orientation

USB-C is reversible. The mechanism must work identically when the plug is flipped 180°.

### 2.4 Low added force

Opening force should be a small fraction of the normal connector insertion feel. The mechanism should not encourage the user to push harder when misaligned.

### 2.5 Contamination behavior

Dust protection is useful only if the mechanism does not create a new failure mode. Rails should not trap grit where it can jam the shutter, and wear debris should not migrate into the receptacle.

---

## 3. Mechanism candidates

## A. Top/bottom split translational shutters — PREFERRED

Two thin plates meet at the horizontal centerline of the opening. The upper plate translates upward; the lower plate translates downward.

```text
Cross-section through centerline

CLOSED

 cable side                                  receptacle
     →
        upper shutter
          ________
         /        |
--------/---------|--------------------------------
       /  center  |
       \   V cam  |
--------\---------|--------------------------------
         \________|
        lower shutter

INSERTION

       plug nose → pushes both ramps

                 ↑ upper shutter
            ┌─────────────┐
 plug  ─────┤             ├────→ receptacle
            └─────────────┘
                 ↓ lower shutter
```

### Kinematics

Each inner shutter edge contains a shallow ramp. The advancing plug nose pushes the two ramps apart.

Axial plug travel `x` creates shutter travel `y` approximately as:

`y = x · tan(theta)`

where `theta` is the cam ramp angle relative to the insertion axis.

For an initial PoC, start around **25–35°** and tune experimentally.

A smaller angle:

- reduces opening force;
- requires more axial travel before the opening is fully clear.

A larger angle:

- opens faster;
- raises axial insertion force and contact stress.

### Return mechanism

Preferred order for prototypes:

1. separate thin stainless leaf spring per shutter;
2. micro compression spring;
3. molded polymer flexure only after fatigue behavior is understood.

### Advantages

- shortest required travel because the Type-C opening is relatively short vertically;
- symmetric actuation;
- compact side-to-side package;
- easy to observe in a transparent PoC;
- can be implemented as a self-contained cartridge.

### Risks

- one shutter may move before the other;
- fine dust may increase sliding friction;
- exposed cam lip may scratch plated plug shells if the material/finish is poor;
- thin shutter can buckle if rails are loose.

### Optional synchronization

Do **not** add synchronization to v0.1 unless testing proves it is necessary.

If needed later, possible methods include:

- two opposite racks linked by a micro pinion;
- crossed flexure link;
- common floating cam block.

Every synchronization mechanism increases thickness and particle sensitivity.

---

## B. Left/right split sliding shutters

Same principle as A, but the doors travel sideways.

### Advantage

- can work where vertical space is unavailable.

### Disadvantage

- requires much more travel because the Type-C opening is wide;
- wider protector body;
- larger springs / rail length.

**Decision:** keep as fallback only.

---

## C. Single vertical sliding shutter

One plate covers the full aperture and moves upward when a plug drives a cam surface.

### Advantages

- fewer moving parts;
- simpler assembly.

### Disadvantages

- asymmetric reaction force on the plug;
- larger single-stroke travel;
- more likely to bias the plug toward one side of the receptacle.

**Decision:** useful as a manufacturing simplification study after the dual-shutter PoC.

---

## D. Spring-loaded inward flap

A hinged door rotates inward when pushed by the plug.

### Advantages

- extremely simple;
- low part count.

### Disadvantages

- consumes space behind the faceplate;
- risks interfering with the receptacle / plug shell;
- difficult to retrofit on shallow devices;
- may rub the connector during the entire insertion cycle.

**Decision:** reject for primary design.

---

## E. Elastomer slit / membrane

A silicone or TPU membrane has a slit that opens around the plug.

### Advantages

- excellent dust barrier;
- almost no mechanical part count;
- potentially good splash resistance.

### Disadvantages

- friction against the plug;
- membrane can fold into the receptacle;
- long-term tearing / permanent set;
- more difficult to guarantee clean USB-C insertion behavior.

**Decision:** consider later as a secondary sealing layer, not the main v0.1 mechanism.

---

## 4. Preferred v0.1 architecture

Use a **removable shutter cartridge** mounted around a sacrificial USB-C extension receptacle.

```text
Exploded concept

┌───────────────────────────────────────────────┐
│ A. outer funnel / face frame                  │
├───────────────────────────────────────────────┤
│ B. upper shutter + upper return leaf spring   │
│ C. lower shutter + lower return leaf spring   │
├───────────────────────────────────────────────┤
│ D. rail / spacer plate                        │
├───────────────────────────────────────────────┤
│ E. USB-C receptacle carrier                   │
└───────────────────────────────────────────────┘
```

### Suggested initial dimensions to parameterize

Do not freeze dimensions from this document. Measure actual target hardware first.

Create the CAD using named parameters such as:

```text
port_opening_width
port_opening_height
plug_shell_clearance_x
plug_shell_clearance_y
shutter_thickness
shutter_overlap
shutter_travel
rail_clearance
cam_angle
cam_entry_radius
spring_preload
frame_depth
funnel_width
funnel_height
funnel_depth
receptacle_face_offset
```

This is important because the same mechanism may later be fitted to phones, laptops, embedded equipment, industrial controllers, or exposed charging ports.

---

## 5. Cam geometry

### Center V

The closed shutters should form a symmetric V-shaped entry feature.

The V must:

- be centered on the receptacle;
- accept a slightly misaligned plug;
- have rounded transitions rather than sharp edges;
- transfer force into the external metal shell of the plug;
- disappear completely outside the aperture before final seating.

### Recommended first experiment

Print or machine interchangeable cam inserts with:

- 20°
- 25°
- 30°
- 35°
- 40°

Then measure:

- added insertion force;
- axial travel needed for full opening;
- tendency to jam;
- tendency to scratch the plug shell.

Do not optimize by CAD intuition only. This mechanism is dominated by friction, tolerance, surface finish, and spring preload.

---

## 6. Rail design

For the first full-scale prototype, use simple captive slots rather than sophisticated miniature bearings.

Preferred stack:

```text
front plate
   │
   │  0.25–0.40 mm shutter
   ▼
┌───────┐
│ ────  │  shallow captive guide
└───────┘
```

Rail design rules:

- leave an escape path for dust;
- avoid grease near the connector;
- use dry low-friction materials where possible;
- prevent the shutter from rotating or cocking in the guide;
- make the cartridge openable during prototype development.

---

## 7. Spring design

The spring only needs to overcome:

- shutter friction;
- gravity in any orientation;
- minor contamination;
- sealing/wiper drag.

Too much spring force is counterproductive because the plug must overcome it during every insertion.

Start with the lightest spring that closes reliably, then increase preload until the shutter survives orientation and contamination tests.

A thin stainless leaf spring is preferred because:

- it can fit outside the aperture;
- no loose coil can escape into the connector;
- preload can be tuned by geometry;
- it can be replaced during PoC iteration.

---

## 8. Retrofit housing concept

A generic retrofit accessory should look more like a **small socket surround** than a flat sticker.

```text
Side view

      cable head / overmold
          ┌─────────┐
          │         │
          └──┬───┬──┘
             │USB│
      ┌──────┘   └──────┐
      │  entry funnel   │   protector housing
      │    [shutter]    │
======┴=================┴====== original device surface
             │   │
             │USB│
          receptacle
```

The front opening should be intentionally larger than the metal USB-C shell so that the cable head can enter the protector body. The shutter sits near the back of the cavity, close to the original receptacle plane.

A device-specific version can be much thinner because the mechanical design can be integrated into the enclosure from the start.

---

## 9. Dust sealing strategy

v0.1 target: **dust / lint reduction**, not waterproof certification.

Possible later improvements:

- overlap/labyrinth feature at the two shutter edges;
- soft perimeter wiper behind the shutters;
- hydrophobic membrane in unused side cavities;
- drain path at the lowest point;
- anti-static shutter material.

Water ingress protection requires a separate sealing program and should not be inferred from successful dust testing.

---

## 10. Failure modes and mitigations

| Failure mode | Effect | Mitigation |
|---|---|---|
| One shutter jams | plug tilts / cannot insert | low preload, generous lead-in, debris escape channel |
| Both shutters jam closed | user pushes harder | design cam to reject plug before tongue contact; visible failure |
| Shutter returns slowly | port left partly exposed | lower rail friction; stronger spring only after friction review |
| Plug shell gets scratched | cosmetic / corrosion concern | POM contact insert, polished radius, remove sharp stamped edges |
| Wear debris enters port | electrical reliability issue | avoid abrasive sliding pair; add debris ledge / escape channel |
| Protector too thick | incomplete USB-C seating | recessed funnel and direct insertion-depth measurement |
| Cable head too large | cannot fully seat | test multiple cable overmold geometries |
| Cable inserted at angle | shutter side-load | broad chamfer, anti-cocking rails, jam-release geometry |
| Spring breaks | door may stay open | captive spring design; spring cannot enter receptacle |
| Adhesive mount shifts | misalignment | mechanical datum around port; later use snap/screw/device-specific shell |

---

## 11. Design-for-manufacture path

### Prototype

- SLA/resin or MJF nylon body
- laser-cut POM shutter
- hand-formed SUS301 leaf spring
- screws or snap cover so the mechanism can be opened

### Engineering sample

- injection-molded POM/PA shutter
- stamped stainless spring
- molded rails
- snap-fit cartridge

### Production candidate

Potentially reduce the mechanism to:

- 1 frame
- 2 shutters
- 2 springs, or 1 shared formed spring
- 1 retaining cover

Targeting minimum part count should happen only after the kinematics are proven.

---

## 12. Prior-art caution

The broad concept of an automatically opening/closing connector dust cover already exists in patent literature. Examples include USB automatic doors and other two-cover spring-return connectors. Therefore:

- do not claim novelty from the generic idea alone;
- keep an engineering notebook of any distinct kinematic improvements;
- perform patent/FTO review before commercialization;
- potentially differentiating areas may include retrofit insertion-depth preservation, specific micro-cam geometry, anti-jam behavior, sealing stack, or manufacturable low-profile packaging — but none should be assumed patentable without searching.

References:

- USB Type-C Cable and Connector Specification Release 2.5: https://www.usb.org/document-library/usb-type-cr-cable-and-connector-specification-release-25
- US20120028484, Automatic Sliding Door: https://patents.justia.com/patent/20120028484
- CN110752469B: https://patents.google.com/patent/CN110752469B/zh
- CN1808784A, electrical connector having shutter: https://patents.google.com/patent/CN1808784A/en

---

## 13. Decision log

### 2026-08-13 — Initial concept

Selected **top/bottom split translational shutters with passive spring return** as the primary PoC architecture.

Reasons:

1. minimum shutter travel;
2. symmetric for reversible USB-C;
3. no motor/electronics;
4. lends itself to a replaceable cartridge;
5. allows a retrofit housing with recessed cable-head entry.

The first prototype must prioritize insertion-depth compatibility and jam behavior over waterproofing or cosmetic size.
