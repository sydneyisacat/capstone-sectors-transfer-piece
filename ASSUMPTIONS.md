# What is measured and what is assumed

Every number in the models and drawings falls into one of two columns. Anything
in the second column is a value we chose, not a value we know. Before any of
this goes to a shop or into a report, the second column needs closing out.

## Known, with a source

| Value | Source |
|---|---|
| Vane 22 x 15 x 2.5 mm | Measured off our ruler photos. Read from images, so call it +/- 0.5 mm |
| Magazine envelope 340 x 84 x 94 mm | Measured directly from `Mag_Feeder.stp` |
| Magazine is designed in inches (0.25 in posts, 2.5 in uprights, 0.35 in features) | Same STEP file |
| Press is a TOX-FinePress on a C-frame | Read off the machine in the shop video |
| Column height scale, 0 to 11 cm with mm ticks | Read off the machine |
| Regulator is an AVENTICS, part 0821300771 | Read off the machine |
| Holder slot opens downward | Stated by the team |
| Vane goes in at about 10 deg, top toward the back of the press | Stated by the team |
| A plastic retainer in the holder snaps back and holds the vane | Stated by the team |
| Stab button is on the end of the handle, pressed deliberately | Stated by the team |
| Arm pull is a manual approach; air drives the powered travel | Stated by the team |

## Assumed, with no source yet

| Value used | What it affects | How to close it |
|---|---|---|
| **12 mm** vane engagement into the holder | Lift stroke, nest height, reach below holder, every overall dimension on the drawings | Measure how deep the vane actually sits in the holder |
| **14 mm** lift stroke (12 mm on concept 3) | Cam ramp angle, lift cylinder stroke | Falls out of the engagement depth above |
| **30 mm** reach below the holder face | Whether any of this fits at all | Falls out of the two above |
| **6 mm** powered stroke, and that the ram scale is in mm | How close the arm pull has to get before the button is pressed | Read the ram scale with a rule; confirm units |
| **~70 mm** band half-width / footprint | Shuttle stroke, where the nest parks, rail length | Measure the outer band |
| **~100 mm** clear height under the holder | Nothing now, since all three fit well under it, but it sets the head height | Read it off the column scale |
| **15.6 x 3.2 mm** holder slot | Nest width, magazine bore | Measure the slot, or get it from the VaneHolder STEP at finer resolution |
| **85 mm** shuttle stroke | Rail length, overall envelope | Falls out of the band footprint |
| Seating force | Ramp angle (concept 1), regulator setting (concept 2), cam load (concept 3) | Press a vane into the holder against a kitchen scale |
| Magazine modelled as a 30 x 24 x 80 block | Overall envelope on all three drawings | **Known wrong.** The real one is 340 mm long. Needs the mount orientation before it can be swapped in |
| All shaft, rail, carriage and hole sizes | Part cost and stiffness, nothing functional yet | Normal detail design |
| All materials in the parts lists | Cost, weight | Normal detail design |
| Third-angle projection on the drawings | How anyone reads the sheets | Confirm it is what the course and GE expect |

## Things not modelled at all

- The magazine escapement that releases exactly one vane per cycle
- The drive linkage that times the loader off the arm
- The guard, and how it shares the arm motion
- Any tolerance, fit or fastener callout

## Why this file exists

A published test of Claude generating CAD found that the files come out
dimensionally correct but that the model invents values when it is not given
them, and lists them afterwards. That matches what happened here. The geometry
is self-consistent and the drawings are faithful to the models. The question is
whether the inputs were right, and for the second table above they are not known
to be.
