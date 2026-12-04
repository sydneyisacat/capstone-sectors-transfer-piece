# Transfer Piece — vane loader concepts

EG-498 capstone, GE Sectors team. This repo holds the motion study for the
subsystem that moves a stator vane from the magazine into the airfoil holder
on the pneumatic press.

**Live page:** https://sydneyisacat.github.io/capstone-sectors-transfer-piece/

Open it, use the tabs to switch concepts, and drag the clear-height slider to
whatever we actually measure on the machine. Each concept reports whether it
still fits at that height.

## The two constraints that shape everything

1. **The vane slot in the holder opens downward.** A vane always has to come up
   from underneath. We cannot feed it in sideways.
2. **The holder travels all the way down to the outer band.** So anything we
   hang below the holder *inside the band footprint* gets crushed at the bottom
   of every stroke, no matter how much clear height we find. The stroke always
   equals the clear height.

Together these rule out any loader that lives under the holder or takes its
timing from touching the base. All three concepts here park fully outboard of
the band and reach in only while the arm is parked at the top.

## The three concepts

| | Carry | Lift | Reach | CAD |
|---|---|---|---|---|
| **1 — Mechanical shuttle** | Linear rails, link off the arm | Cam groove in the rail | 30 mm | [model](https://app.kernelcad.com/p/KSYYD_fU) |
| **2 — Air shuttle** | Linear rails, air cylinder | Short-stroke air cylinder | 30 mm | [model](https://app.kernelcad.com/p/qctN34n1) |
| **3 — Swing nest** | Vertical-axis pivot, link off the arm | Cam at the station | 30 mm | [model](https://app.kernelcad.com/p/zNcpNnyu) |

All three are sized to the real interface: a 22 x 15 x 2.5 mm vane engaged 12 mm
into the holder, carried in a nest, lifted 14 mm to seat. Each reaches 30 mm
below the holder face and only at the moment of transfer.

## What the machine is

A TOX-FinePress on a C-frame. Two graduated scales matter:

- **Column scale**, 0 to 11 cm with millimetre ticks. Head height is set and read
  deliberately over at least 110 mm, so the clear height under the holder is a
  number we choose, not one we inherit.
- **Ram scale**, 0 to about 6, setting the powered working stroke. Six
  millimetres is a standard TOX power stroke, but the units are not printed on
  the visible part of the scale. Worth confirming.

The cycle is: arm at top, loader seats a vane and parks clear; operator pulls the
arm down by hand as an approach only, stopping just above the band; operator
presses the stab button; air drives the last ~6 mm. The arm pull is manual, the
powered travel is air, and the trigger is a deliberate second action.

There are two regulators in the air chain, one on the wall and one on the press.
Concept 2 tees its own regulator in ahead of the press regulator so setting the
loader force cannot disturb the press force. Those are two different numbers.

Concept 1 has the fewest parts and nothing to tune, but the operator feels the
insertion force through the ramp. Concept 2 puts that force on a regulator dial,
at the cost of plumbing and two pilot valves to sequence. Concept 3 has the
shallowest envelope because pivoting about a vertical axis costs no vertical
travel at all, but it sweeps a wide plan area that has to clear the band fixture
and the guard.

## Assembly drawings

Third-angle, A1, **1:1**, millimetres, generated from the CAD models above.
Both PDF (for reading and plotting) and DXF (for opening in CAD).

| Concept | PDF | DXF | Parts |
|---|---|---|---|
| 1 — Mechanical shuttle | [pdf](drawings/EG498_Loader_1_Mechanical_Shuttle.pdf) | [dxf](drawings/EG498_Loader_1_Mechanical_Shuttle.dxf) | 14 |
| 2 — Air shuttle | [pdf](drawings/EG498_Loader_2_Air_Shuttle.pdf) | [dxf](drawings/EG498_Loader_2_Air_Shuttle.dxf) | 21 |
| 3 — Swing nest | [pdf](drawings/EG498_Loader_3_Swing_Nest.pdf) | [dxf](drawings/EG498_Loader_3_Swing_Nest.dxf) | 10 |

Front, top, left and isometric views with hidden lines dashed, overall
dimensions, a parts list with materials, and a title block. Concepts 1 and 3 are
ballooned to the parts list; concept 2 is not, because 21 balloons on one sheet
collide badly enough to be unreadable.

The DXF files are layered: VISIBLE, HIDDEN, TANGENT, DIM, TEXT, BALLOON, FRAME,
TITLEBLOCK, with hidden lines on a dashed linetype and units set to millimetres. They open natively in AutoCAD, Inventor, SolidWorks and Fusion. If
anyone specifically needs .dwg, open the .dxf and save-as from AutoCAD, or run
the free ODA File Converter. Nothing in our toolchain writes .dwg directly.

These are concept-level drawings: arrangement and envelope, not a toleranced
manufacturable definition. Nothing has been checked for fits, fastener sizes or
machining feasibility.

## What is measured and what is assumed

Every number in the models falls into one of those two buckets.
[ASSUMPTIONS.md](ASSUMPTIONS.md) lists them, with how to close out each
assumed one. Worth reading before anyone quotes a dimension off a drawing.

## What we still need

- **Seating force.** Unmeasured. It sets the ramp angle in concept 1, the
  regulator setting in concept 2, and the cam load in concept 3. Pressing a vane
  into the holder against a kitchen scale gives us the number in five minutes.
  This is the single most useful thing any of us can do next. Note it is *not*
  the press force: the press drives the vane into the band, our loader only
  pushes it up into the holder.
- **Engagement depth.** The 12 mm the vane sits into the holder is assumed, not
  measured off the holder.
- **Powered stroke units.** Confirm the ram scale reads millimetres.
- **Clear height.** Read it off the column scale and set it.
- **Drive linkage and magazine escapement.** Neither is synthesised. What is
  animated is the motion we need to produce, not a solved mechanism.

## Open questions for the team

- Does the guard linkage share the same arm motion? If so it should be designed
  alongside whichever concept we pick, since both take their timing from the
  same input.
- The GE tool is stamped STG 5 but our PDR deck says Stage 6 stators. Worth
  confirming before we commit to the nine-vane sector figure.
