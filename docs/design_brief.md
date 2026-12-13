# open-adts design brief: an open, computer-controlled pitot-static test set

Status: draft for review, 2026-12-13. Nothing here has been built yet. Figures marked
"estimate" or "typical" are there to rank options, not to buy from. Check the datasheet before
ordering any part.

## 1. The gap

Air data is an aircraft's altitude, airspeed and vertical speed, all calculated from two pressures.
Testing that calculation properly means putting known pressures on the real sensors, holding them
steady, and moving them through a flight profile under computer control.

The tool that does this is an air data test set (ADTS). Commercial units are traceable,
ramp-hardened and priced for repair stations: used ones start around US$5,000, and new ones cost
about as much as a car. Builders of experimental avionics, open-source EFIS projects, drone and
flight-controller developers, and schools are left with three options:

- a hand pump and a manometer;
- a syringe and a guess;
- testing in flight.

We looked for an open design and did not find one. A GitHub search for "pitot static" turns up:

- **pressure readers.** DIY "ramp testers" that read two sensors and draw dials, but generate no
  pressure.
- **teaching simulators** of pitot-static failures.
- **a 2016 article** from basicairdata.eu describing a hand-operated piston and a five-valve
  manifold. It is open loop, has no published electronics, and covers about 3,000 m and 50 m/s.

Nothing found controls both lines in closed loop, and nothing is both open and repeatable.

**Goal of this project:** an open hardware and software test set. A builder can assemble it for a
few hundred dollars. It puts repeatable, scripted, logged pressures on pitot-static sensors,
accurate enough to say whether altitude and airspeed are computed correctly across a profile.

**Non-goals:**
- **Not for certificated maintenance.** The altimeter and transponder checks that 14 CFR 91.411
  and 91.413 require on certificated aircraft call for certified equipment and a qualified
  facility. This tool is for development, bench regression and builder confidence.
- **Never connected to an aircraft's installed pitot-static system.** It is a bench instrument.
  A version for installed systems would need its own safety case, and nobody has written one.
- Not a traceable calibration standard. It can be checked against one, as section 6 shows.

## 2. How air data works, in one page

Two pressures carry everything:

- **Static pressure (Ps)** is the pressure of the still air around the aircraft. It falls as the
  aircraft climbs, and **altitude is calculated from Ps.**
- **Total pressure (Pt)**, from the pitot tube, is static pressure plus the pressure of the air
  rammed into the tube. That extra is impact pressure, **qc = Pt - Ps**, and **airspeed is
  calculated from qc.**

**Vertical speed** is the rate of change of Ps, so a test set has to control how fast pressure
changes as well as where it settles.

The International Standard Atmosphere (ISA) links pressure to altitude. Computed here from the ISA
equations:

| Pressure altitude | Ps (hPa) | Feet per hPa at that altitude |
|---|---|---|
| -1,000 ft | 1050.4 | 26.5 |
| 0 ft | 1013.25 | 27.3 |
| 5,000 ft | 843.1 | 31.7 |
| 10,000 ft | 696.8 | 37.0 |
| 18,000 ft | 506.0 | 47.9 |
| 25,000 ft | 376.0 | 60.9 |

The relation between impact pressure and calibrated airspeed is the subsonic compressible one:

    qc = P0 * ((1 + 0.2 * (V / a0)^2)^3.5 - 1)

where P0 = 1013.25 hPa and a0 = 340.29 m/s. Computed from it:

| Calibrated airspeed | qc (hPa) | Knots per hPa at that speed |
|---|---|---|
| 20 kt | 0.65 | 15.4 |
| 40 kt | 2.60 | 7.7 |
| 60 kt | 5.85 | 5.1 |
| 100 kt | 16.30 | 3.05 |
| 160 kt | 42.11 | 1.87 |
| 200 kt | 66.34 | 1.47 |
| 250 kt | 104.98 | 1.15 |

Three facts shape the design:

1. **Low airspeed is the hard part.** At 40 kt, one knot is about 0.13 hPa, roughly 1.3 mm of
   water. Precision of the differential pressure matters most at the slow end.
2. **Altitude needs absolute accuracy.** About 27 ft per hPa near sea level means an absolute
   error of 0.5 hPa is already about 14 ft. The certification tolerance for altimeter scale error
   is about +/-20 ft near sea level and widens with altitude (14 CFR 43 Appendix E, Table I; read
   the current eCFR text for the higher rows).
3. **In a real aircraft, Pt is never below Ps.** Driving it below can damage mechanical airspeed
   indicators. The design has to prevent that physically, not only in software.

## 3. Requirements

**Ranges, first version:**
- Altitude from -1,000 ft to 25,000 ft pressure altitude: Ps from about 1050 hPa down to 376 hPa.
  18,000 ft is the floor of what counts as useful, and 25,000 ft is the target.
- Airspeed from 0 to 250 kt calibrated: qc from 0 to about 105 hPa.
- Vertical speed from 0 to +/-6,000 ft/min, rate-limited per device under test. Near sea level
  2,000 ft/min is about 1.2 hPa/s, and 6,000 ft/min is about 3.7 hPa/s.

**Accuracy targets, at the reference sensor:**

| Quantity | Target | What that means |
|---|---|---|
| Ps, absolute | +/-0.3 hPa | about +/-8 ft near sea level and +/-14 ft at 18,000 ft: inside the Part 43 tolerance with margin |
| qc below 10 hPa | +/-0.05 hPa | about +/-0.4 kt at 40 kt |
| qc above 10 hPa | +/-0.25 % of reading | about +/-0.2 kt at 160 kt |
| Holding a point | better than +/-0.05 hPa peak to peak | a steady needle and a steady digital readout |
| Following a profile | lag under 1 s; error under 2x the hold band at constant rate | vertical speed indicators and trend vectors can be judged |

**Repeatability matters more than absolute accuracy.** Running the same profile twice has to give
the same pressures to within the hold band. That is what makes regression testing of software
possible.

**Interfaces:**
- USB serial with a documented line protocol (section 8).
- Every reference reading timestamped and logged.
- Scriptable from a host: hold a point, fly a profile file, or follow a live truth source such as
  a simulator.

**Safety:** see section 7. These are requirements, not features.

## 4. Architecture

Two independent closed loops, each a pair of valves trimming a sealed line against a reference
sensor:

```
                      +--------------- equalise valve (normally OPEN) ---------------+
                      |                                                               |
 vacuum pump --[check]--> [VACUUM RESERVOIR] --+                                     |
                                               |-- valve SV- --+                     |
                                               |               |                     |
                                               |          [ STATIC LINE ] ---+--> Ps ports of the devices under test
                                               |               |             |
 room air or low-pressure supply --------------+-- valve SV+ --+        Ps reference (absolute)
                                                                                     |
 pressure pump --[check]--> [PRESSURE RESERVOIR, about 0.5 bar g, regulated]         |
                                               |                                     |
                                               +-- valve PV+ --+                     |
                                                               |                     |
 vacuum reservoir ------------------------------- valve PV- --+                     |
                                                               |                     |
                                                          [ PITOT LINE ] ----+--> Pt ports of the devices under test
                                                                             |
                                                        qc reference (differential, Pt - Ps)

 Passive protection: a check valve from STATIC to PITOT opens if Pt falls below Ps.
 Relief valves on both lines. Both lines vent slowly to room on abort.
```

**How a loop works.** The controller reads the reference many times a second and compares it with
the target:
- line too high: open the valve toward vacuum slightly;
- line too low: open the valve toward the supply slightly.

The valves open partway, or pulse through a fixed restrictor (section 5.2), so the line moves
smoothly. A charged reservoir supplies both directions, so pump pulsation never reaches the line,
and the controller holds a point indefinitely. It also makes up for small leaks without running
out of stroke. **That is why this replaces the syringe:** a syringe has a fixed stroke, runs open
loop between adjustments, and has a sliding seal that leaks.

**Control airspeed as a differential, not as two absolutes.** The static loop holds Ps against
an absolute reference. The pitot loop holds qc = Pt - Ps against a differential reference, and
feeds forward the static loop's rate. When static is pumped down for a climb, the pitot line
follows it automatically and the device sees a steady airspeed, not a spurious burst.

**Why a pressure supply is needed.** The room sits at about 1013 hPa, give or take the weather
and the field elevation:
- Simulating altitude above the field needs only pressure below room. 18,000 ft and 160 kt puts
  Pt at about 548 hPa, still far below room, so vacuum handles all of it.
- Airspeed at or near field elevation needs Pt above room, by up to about 105 hPa (1.5 psi) at
  250 kt. Static above room happens only when simulating a higher pressure than the room has:
  a high-pressure day, or a field lower than yours.

A small diaphragm pump, a regulator and a reservoir at about 0.5 bar gauge cover this. A shop
compressor is not needed.

**Flows are tiny.** Climbing a 200 mL sealed volume (sensors, tubing and a small manifold) at
2,000 ft/min near sea level needs about 0.015 standard litres per minute. A mechanical altimeter
case adds volume, and 1 L at the same rate is still only about 0.07 SLPM. The valves and
restrictors therefore need small orifices. Large orifices make the loop twitchy.

## 5. Choices, with recommendations

### 5.1 Pressure sources

- **Vacuum:** an electric vacuum pump into a reservoir of about 1-2 L through a check valve. The
  pump runs only to recharge the reservoir, so its noise and pulsation stay out of the measurement.
  An HVAC-style rotary-vane pump reaches far deeper vacuum than needed and works fine here. Give it
  an oil-mist trap, and never let its oil reach the lines.
- **Pressure:** a small 12 V diaphragm pump, a regulator set to about 0.3-0.5 bar gauge, and a
  reservoir of about 0.5 L.
- **Room air** is the free "up" source for the static line whenever the line is below room.

### 5.2 Valves: proportional, or pulsed solenoid plus restrictor

- **Option A: proportional valves.** Surplus proportional solenoid valves (Parker/Pneutronics
  VSO, Clippard EV-P and Burkert 287x classes) are often cheap. Choose the smallest orifice
  available, check that it is rated for vacuum, and drive the coil with a PWM current driver.
  The control is smooth, but the parts vary, and coil heating shifts the opening point.
- **Option B: fast on/off solenoid valves, each feeding a needle-valve restrictor.** The controller
  pulses them, like PWM for air. These parts are cheap and easy to source. Choosing the
  restrictor sets the maximum rate, and that choice is also a safety feature. The trade-off is
  some pressure ripple, which the line volume smooths out.

**Recommendation:** design the controller and firmware to drive either kind. Build the first
prototype with option B because it is easier to source, and evaluate option A as an upgrade.

### 5.3 Commercial controllers as the actuator (the Alicat path)

Surplus electronic pressure controllers from lab and semiconductor equipment can turn up very
cheaply. Alicat's PC family is common. Each unit contains its own sensor, valve and control loop,
and takes commands over serial. The project should support them as an alternative actuator:

- **Our firmware treats a commercial unit as one loop.** It sends setpoints over the unit's serial
  protocol, reads the unit's own pressure, and adds an outer loop on our reference wherever the
  unit's accuracy falls short.

**Worked example: the surplus unit that prompted this, an Alicat "PC3-1PSIG-D-I-PCV10/5P" at
US$224.** Decoded from Alicat's public documents, with what we could not confirm marked as such:

- **PC3** is a **single-valve** controller with a **remote sense port**, so it can measure at the
  device manifold rather than at the controller. A single-valve unit only adds air. To lower
  pressure in a sealed line it needs a deliberate bleed downstream, such as a fixed restrictor to
  room. Alicat's dead-ended-volume products are the two-valve **PCD** and **PCD3** series.
- **1PSIG** means a **gauge** range: pressure relative to the room. The display in the listing
  reads "PC-125CMH2O", and 125 cmH2O is about 1.78 psi, not 1 psi. Its true full scale should be
  read from the full model string on the unit before relying on either number.
- **/5P** probably names the inlet supply pressure, about 5 psi. That is not confirmed. Either
  way, the unit needs a regulated positive supply on its inlet.
- **Accuracy:** Alicat quotes +/-0.25 % of full scale as standard for these ranges. On about
  122.6 hPa that is about +/-0.31 hPa: roughly +/-2.4 kt at 40 kt, +/-0.9 kt at 100 kt and
  +/-0.6 kt at 160 kt. The unit's last calibration date is 2020, so the figure applies only once
  we have checked it ourselves (section 6).

What it can do, then:
- **It is a good pitot-side actuator for field-elevation airspeed testing.** That covers takeoff
  roll, pattern speeds and approach, with static open to the room. It is also a known-good
  comparison while the DIY loop is being developed.
- **It cannot do altitude.** It is gauge, it only covers positive pressure, and its full scale is
  far too small.
- **It cannot do airspeed at altitude** unless its gauge reference port can be plumbed to the
  static line instead of the room. Whether that works depends on whether the unit's reference
  side is accessible, and that must be checked on the unit itself.

**Recommendation:** one unit at that price is worth buying as the phase 1 pitot actuator and as
a comparison instrument. A second identical unit adds little, because the static side needs an
absolute, vacuum-capable range, which is a different model. The open design must not depend on a
surplus part anyone else may fail to find.

### 5.4 Why not the syringe

A stepper-driven syringe has the following problems:
- its stroke is finite, while halving the pressure of a sealed volume needs a stroke equal to that
  whole volume;
- its seal is sliding, so it leaks and its friction varies;
- most designs run open loop between corrections.

It can still serve as a manual trim or a classroom demonstrator. It is not the primary actuator.

## 6. Where precision comes from: references and calibration

**The reference sensors set the accuracy, not the valves.** A crude actuator inside a good loop
still lands on target, because the loop keeps correcting until the reference reads the setpoint.
The money and care go into the references and into how they are checked.

### 6.1 Reference sensor candidates

Specifications here are typical classes from the parts' datasheets as we understand them. Confirm
against current datasheets before choosing.

| Role | Candidates | Strength | Weakness |
|---|---|---|---|
| Ps, budget | Bosch BMP390, Infineon DPS310, TE MS5611 class MEMS barometers | resolution and short-term repeatability of hundredths of a hPa; a few dollars | absolute offset of roughly 0.5-1.5 hPa and slow drift: calibrate, then use two and cross-check |
| Ps, good | industrial digital barometers (Vaisala PTB class), often found used | absolute accuracy of a few tenths of a hPa, long-term stability, sometimes still under certificate | price, so used units are the realistic route |
| Ps, best | quartz resonant transducers (Paroscientific class) | primary-lab stability | price and rarity |
| qc, low range | thermal-flow differential sensors (Sensirion SDP8xx 500 Pa class) | very fine at the slow end, good from 0 to about 60 kt | small range, so pair with a wider sensor |
| qc, full range | piezoresistive digital differential sensors (All Sensors DLVR/DLHR, Honeywell TruStability 1 psid class) | covers 0-250 kt | percent-of-full-scale error dominates at low speed |

**Recommended first build:**
- **Static:** two different MEMS barometers on the static line, calibrated (section 6.2), with
  disagreement between them annunciated. Upgrade to an industrial barometer when one is found.
- **Pitot:** a low-range sensor and a full-range differential sensor, blended by range.
- **Both:** log the sensor temperature on every reading and compensate for it.

### 6.2 Calibration chain

- **Differential, against a water U-tube manometer.** This is a primary standard: the reading
  follows from physics (column height, water density, gravity), and nothing in it drifts.
  1 hPa is about 10.2 mm of water, so the whole 0-250 kt range is about 1.07 m of water and a
  1.2 m tube on the wall covers it. Read it to 0.5 mm and correct for water temperature. That
  gives about +/-0.05 hPa, which meets the low-speed target. Calibrate the differential sensors at
  10-20 points, and store the fit in the device's calibration record.
- **Absolute, by transfer from a calibrated barometer.** Borrow, rent or buy a barometer with a
  current certificate. Place it on the static manifold beside the references, and record five to
  ten points from room pressure down to the lowest target, holding each one long enough to settle.
  Store the fit.
- **Sanity check, not calibration:** a nearby airport's reported pressure, corrected to your
  elevation. It catches a gross error. It is not good enough to calibrate against.
- **Re-check interval:** compare the two static references before every run, and recalibrate
  whenever they disagree by more than half the accuracy target. Repeat the water manometer check
  at least yearly.

The calibration record is a plain file with the device serial, date, points, fit and residuals.
The host software refuses to run a "measured" profile when the record has expired, and says why.

## 7. Safety interlocks

The device under test may be a delicate mechanical instrument, or a sensor with a low proof
pressure. These interlocks protect it and are not optional:

1. **The equalise valve between pitot and static is normally open.** It opens with no power, so a
   power loss, a reset or a firmware fault equalises the lines.
2. **A passive check valve from static to pitot** stops Pt falling below Ps even if every valve
   and all the software fail.
3. **Relief valves on both lines**, set below the lowest proof pressure among the connected
   devices. Each device profile states its limits, and the host refuses to start when the relief
   setting does not cover them.
4. **Rate limits in firmware** for each line, from the device profile, plus the physical limit
   set by the restrictor sizes in option B.
5. **A leak-down check before every run.** The firmware seals both lines at a test point, measures
   the decay, and refuses to run above a threshold. The same test estimates the line volume, which
   tunes the loop gains.
6. **A watchdog.** Without host heartbeats, the firmware holds its last point and then vents
   slowly to room at a safe rate.
7. **Abort** always means a controlled return to room at a safe rate. It never means slamming a
   valve open.
8. **Never connected to an installed aircraft system** (section 1). The build guide and the
   labels on the unit say so.

## 8. Software

- **Controller firmware** on a small microcontroller (RP2040, Teensy or STM32 class). It runs the
  loops at 100-500 Hz, enforces the interlocks, and talks over USB serial.
- **A line protocol**, plain text and documented, so any language can drive it. A sketch:
  - `SET ALT <ft> IAS <kt>` and `SET PS <hPa> QC <hPa>` set targets;
  - `RATE VS <ft/min>` and `RATE QC <hPa/s>` set limits;
  - `HOLD`, `VENT` and `ABORT`;
  - `STREAM ON <Hz>` makes the controller send timestamped lines of Ps, qc, both setpoints, valve
    duty, temperatures and interlock state.
- **A host library and command-line tool** in Python:
  - connect, run the leak-down check, and load the device profile and calibration record;
  - fly a profile file (CSV of time, altitude, airspeed) or follow a live truth source;
  - write a log that keeps the reference readings and setpoints on one clock.
- **Truth-source adapters:**
  - a synthetic profile generator;
  - a simulator (X-Plane, via its UDP output);
  - a rig runner, for a lane test bench that compares redundant avionics against the stimulus.
- **A commercial-controller adapter** that speaks the Alicat serial protocol, so section 5.3's
  path uses the same host software.

Pass/fail stays with the test that uses the stimulus, for example "did the EFIS show 10,000 ft
within 20 ft". The test set reports what it applied and how well it held. It never judges the
device.

## 9. How we will know it works

These checks gate each phase:

1. **Hold stability:** hold 10 points across the range for 5 minutes each. The peak-to-peak
   variation is within the hold target.
2. **Water manometer agreement:** 10 differential points, each within +/-0.05 hPa below 10 hPa and
   +/-0.25 % of reading above.
3. **Transfer-standard agreement:** 5 static points, each within +/-0.3 hPa of the calibrated
   barometer.
4. **Repeatability:** the same 20-minute profile run five times. The pressures at each timestamp
   agree within the hold band.
5. **Profile tracking:** a climb at 2,000 ft/min to 18,000 ft and back, with constant airspeed.
   Lag and error are within target, and qc does not spike during the climb.
6. **Interlocks:** each one is exercised deliberately with a sensor and a gauge connected. Pulling
   power equalises the lines, killing the host vents to room, and a forced Pt below Ps is caught
   by the check valve.

## 10. Phases

| Phase | What | Gate |
|---|---|---|
| P0 | Bench plumbing, reservoirs, pumps, manual valves; the water manometer built; reference sensors read and logged; no closed loop | the references read and agree; the leak-down works by hand |
| P1 | Closed-loop pitot at field elevation (static open to room), DIY or Alicat actuator | checks 1 and 2 on the pitot side |
| P2 | Closed-loop static; absolute references calibrated | checks 1 and 3 |
| P3 | Both loops together with differential pitot control and feedforward; profiles and the host library | checks 4 and 5 |
| P4 | All interlocks; device profiles; calibration records enforced | check 6 |
| P5 | A build guide, BOM and wiring that someone else can follow | an outside builder reproduces it |
| Later | Blockage and leak scenarios: valves for a blocked pitot, a blocked static, alternate static and a leak on one device | each scenario recorded against the devices' responses |

## 11. Bill of materials, estimate

Estimates from general market knowledge, not quotes. They are good enough to size the project.

| Item | Estimate (US$) |
|---|---|
| Vacuum pump (often already owned), check valve, oil trap | 0-150 |
| 12 V diaphragm pressure pump, regulator, gauge | 30-70 |
| Two reservoirs, manifolds, fittings, tubing | 40-90 |
| Valves, option B: six fast solenoid valves and needle restrictors | 60-150 |
| Equalise valve (normally open), check valve, two relief valves | 30-80 |
| Microcontroller, valve drivers, power supply | 30-60 |
| Reference sensors, first build: two MEMS barometers and two differential sensors | 40-120 |
| Water manometer (tube, scale, board) | 15-30 |
| **First build total** | **about 250-750** |
| Optional: used industrial barometer as the static reference | varies; often a few hundred |
| Optional: surplus Alicat unit as the pitot actuator (section 5.3) | about 224, as seen |
| Optional: rental or loan of a certified barometer for transfer calibration | varies |

## 12. Open questions

1. **Licences.** The suggestion is that firmware and host software follow the AeroCommons
   pattern for interfaces (Apache-2.0), hardware design files use CERN-OHL (permissive or strongly
   reciprocal, to be chosen), and documents use CC BY 4.0. Only the documents licence is applied
   so far.
2. **Static reference for the first build:** start with MEMS sensors and transfer calibration, or
   find a used industrial barometer first.
3. **Option A or option B valves** for the first prototype. The brief recommends B.
4. **The surplus Alicat unit:** confirm its full model string, full scale, inlet pressure and
   whether its reference port is accessible, before buying more than one.
5. **The project's name.** "open-adts" is a working name.

## 13. Sources

- ISA and compressible-flow figures: computed from the standard equations given in section 2.
- 14 CFR 43 Appendix E (altimeter system test and inspection):
  https://www.law.cornell.edu/cfr/text/14/part-43/appendix-E
- Alicat PC and PC3 series sales sheet: https://documents.alicat.com/sales_sheets/PC-PC3-Series-Sales-Sheet.pdf
- Alicat PC series specifications: https://documents.alicat.com/specifications/DOC-SPECS-PC.pdf
- Alicat dual-valve (PCD) controllers: https://alicat.com/?p=40818
- basicairdata.eu, Pitot-Static Probe Calibrator:
  https://basicairdata.eu/knowledge-center/calibration/pitot-static-probe-calibrator/
- GitHub repositories surveyed on 2026-12-13: OliverPSZ/PitotStatic_Tester (reader only, no
  licence), NickL9/Digital-PitotStatic (reader and logger), BasicAirData/StaticPitotCalibrator
  (empty), plus teaching simulators.
