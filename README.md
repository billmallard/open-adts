# open-adts

An open, computer-controlled pitot-static test set: repeatable, scripted static and pitot
pressures for bench-testing altitude, airspeed and vertical speed, built for a few hundred
dollars instead of the thousands a commercial air data test set costs.

**Status: design.** Nothing is built yet. Start with the
[design brief](docs/design_brief.md): the gap, the physics, the architecture, the safety
interlocks, the calibration plan and the phases.

## What it is for

- Developing and regression-testing air data software (EFIS, flight controllers, air data
  computers) against real sensors.
- Builder confidence: checking that an experimental installation's sensors and calculations agree
  with known pressures before flight.
- Teaching how pitot-static systems behave, including blockages and leaks.

## What it is not

- Not equipment for the certificated altimeter and transponder checks (14 CFR 91.411 and 91.413).
- Never to be connected to an aircraft's installed pitot-static system.
- Not a traceable calibration standard. It is checked against one, and the design brief says how.

## Part of AeroCommons

open-adts is a standalone project in the AeroCommons open avionics effort, alongside pyEfis and
fix-gateway. It is usable on its own with any air data system.

## Licence

Apache-2.0, for everything: documents, firmware, software and hardware design files (see
`LICENSE`). Use it, change it, build it, sell it, or build closed products on it. The licence asks
only that you keep its notice. It also grants a patent licence, so nobody who contributes can later
sue builders over their contribution.
