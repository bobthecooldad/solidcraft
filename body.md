Insert Part stopped short of what people find in other fastener libraries: several ISO sizes were missing, there were no lock nuts, circlips, keys or roller bearings, and a part that DIN, GB or JIS number differently could only be named by its ISO number.

- ISO 4762, 4014/4017, 4032 and 7089 parts now run from M1.6 to M64.
- New DIN 933 hex head screws and DIN 934 hex nuts, whose widths differ from ISO's at some sizes.
- A new **Standard** choice names a part by the same part's number in another standard (DIN 912, GB/T 70.1, JIS B 1176, AS 1420, IS 2269 and so on). Only standards confirmed to be the same part are listed. `parts.insert` takes it as `standard`.
- New types: lock, cap, square and wing nuts; hex flange bolts; low head and slotted screws; threaded rod; internal tooth washers; circlips and E-clips; parallel keys; spring and clevis pins; angular contact, cylindrical and tapered roller bearings.

A lock nut's nylon collar, a circlip's gap and a wing nut's wings are simplified shapes, and the new bearings are plain envelope rings.

Dimensions are as published by fasten.it and Westfield Fasteners, and from bd_warehouse (Apache-2.0). Names in every language were written for this change.

The **Standard** choice lists only what the chosen part is in: a hex bolt's part threaded numbers need a modeled thread on a long enough bolt.

From review, one point is left as it is: the few outline calculations for the new shapes stay in the engine beside the existing fastener outlines, not moved into solidcore.

Changes a default: no

Test change: the input key list of `parts.insert` gains `standard`, and the expected list of default sizes is reordered to match the families (the values are the same).

## Validation

- `cargo test -p solidcraft-engine` part tests: 522 passed in the library (`parts` filter and others), 67 in the integration binary, including one that builds every size of every new type as one body.
- `cargo test -p solidcraft-ui-egui --lib -- parts`: 163 passed.
- `cargo xtask lists`, `layers`, `ui-containers`, `assets`, `mesh-decisions`, `app-geometry` and `cargo clippy -p solidcraft-engine -p solidcraft-ui-egui --all-targets -- -D warnings`: clean.
- The full `cargo xtask ci` was not run.

## Screenshots

**Insert Part with the Standard choice**

![Insert Part with the Standard choice](https://raw.githubusercontent.com/bobthecooldad/solidcraft/c83ca62b4a5504904c4b0d373813c72781d4a73e/1-insert-part-standard.png)

**The standard list**

![The standard list](https://raw.githubusercontent.com/bobthecooldad/solidcraft/c83ca62b4a5504904c4b0d373813c72781d4a73e/2-standard-list.png)

**A screw inserted as DIN 912**

![A screw inserted as DIN 912](https://raw.githubusercontent.com/bobthecooldad/solidcraft/c83ca62b4a5504904c4b0d373813c72781d4a73e/3-inserted-as-din-912.png)

**The new types**

![The new types](https://raw.githubusercontent.com/bobthecooldad/solidcraft/c83ca62b4a5504904c4b0d373813c72781d4a73e/4-new-fastener-types.png)

**Insert Part in an 800x600 window**

![Insert Part in an 800x600 window](https://raw.githubusercontent.com/bobthecooldad/solidcraft/c83ca62b4a5504904c4b0d373813c72781d4a73e/5-small-window.png)
