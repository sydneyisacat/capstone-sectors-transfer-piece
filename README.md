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

| | Carry | Lift | Reach below holder |
|---|---|---|---|
| **1 — Mechanical shuttle** | Linear rails, link off the arm | Cam groove in the rail | 54 mm |
| **2 — Air shuttle** | Linear rails, air cylinder | Short-stroke air cylinder | 54 mm |
| **3 — Swing nest** | Vertical-axis pivot, link off the arm | Cam at the station | 40 mm |

Concept 1 has the fewest parts and nothing to tune, but the operator feels the
insertion force through the ramp. Concept 2 puts that force on a regulator dial,
at the cost of plumbing and two pilot valves to sequence. Concept 3 has the
shallowest envelope because pivoting about a vertical axis costs no vertical
travel at all, but it sweeps a wide plan area that has to clear the band fixture
and the guard.

## What we still need

- **Insertion force.** Unmeasured. It sets the ramp angle in concept 1, the
  regulator setting in concept 2, and the cam load in concept 3. Pressing a vane
  into the holder against a kitchen scale gives us the number in five minutes.
  This is the single most useful thing any of us can do next.
- **Insertion travel.** The 48 mm lift in the animation is sized to clear the
  nest, not measured off the holder.
- **Clear height under the holder.** Defaulted to 100 mm, scaled off the
  assembly renders. Someone should put a rule on the machine.
- **Drive linkage.** Not synthesised. What is animated is the motion we need to
  produce, not a solved mechanism.

## Open questions for the team

- Does the guard linkage share the same arm motion? If so it should be designed
  alongside whichever concept we pick, since both take their timing from the
  same input.
- The GE tool is stamped STG 5 but our PDR deck says Stage 6 stators. Worth
  confirming before we commit to the nine-vane sector figure.
