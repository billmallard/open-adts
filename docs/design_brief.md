# open-adts design brief: an open, computer-controlled pitot-static test set

Status: draft for review, 2026-12-13. Licence: Apache-2.0 (see `LICENSE`). Nothing here has been built yet. Figures marked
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
- Airspeed from 0 to 200 kt calibrated: qc from 0 to about 66 hPa (0.96 psi).
- **Why 200 kt (Bill, 2026-12-13).** Choosing parts from real listings showed that 200 kt is
  where ordinary stock parts stop working. The common fixed relief valves step from 1 psi
  (69 hPa, about 204 kt) straight to 7.5 psi, and the common full-range sensors are 1 psid.
  Calibrated airspeed is what the pitot line simulates, so 200 kt covers indicated airspeed at
  any altitude, which is the never-exceed speed of most light aircraft and homebuilts.
  250 kt stays a later option: a relief valve set at 1.6-2 psi, a wider full-range sensor, and
  a taller manometer. Nothing else in the design changes.
- **Relief limit: 200 kt is not available at every altitude with a 1 psi relief (2026-12-23).**
  A relief valve opens on pressure above the room, not on qc. The pitot line stands above the room
  by qc plus whatever static is above the room. So a 1 psi valve allows 200 kt only when the
  simulated altitude is at or above the shop's own pressure altitude, with about 70 ft to spare.
  Below that, the highest airspeed drops. Computed from the section 2 equations, with the valve
  opening at exactly 1 psi:

  | Shop's pressure altitude | Simulated altitude | Relief needed for 200 kt | Highest airspeed with 1 psi |
  |---|---|---|---|
  | 0 ft | 0 ft | 0.96 psi (66 hPa) | 204 kt |
  | 0 ft | -1,000 ft | 1.50 psi (103 hPa) | 139 kt |
  | 700 ft | 0 ft | 1.33 psi (92 hPa) | 163 kt |
  | 700 ft | -1,000 ft | 1.87 psi (129 hPa) | 63 kt |
  | 1,500 ft | 0 ft | 1.74 psi (120 hPa) | 97 kt |

  The weather moves the shop's pressure altitude, so these shift from day to day.

  **Decision (Bill, 2026-12-23): the first build uses an adjustable pitot relief, set near 2 psi.**
  At 2 psi the pitot line reaches 200 kt down to -1,000 ft from a shop up to about 900 ft. From a
  1,500 ft shop it reaches 200 kt at sea level, and about 169 kt at -1,000 ft. The static relief
  stays at 1 psi. A 2 psi relief does not cap airspeed, so a third relief valve, from the pitot
  line into the static line, does that (section 7, item 3).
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
 A relief valve from PITOT to STATIC opens if qc passes about 1.1 psi: the hard airspeed limit.
 Relief valves from both lines to the room. Both lines vent slowly to room on abort.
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
- Airspeed at or near field elevation needs Pt above room, by up to about 66 hPa (1.0 psi) at
  200 kt. Static above room happens only when simulating a higher pressure than the room has:
  a high-pressure day, or a field lower than yours. Then the two add up on the pitot line, and
  the relief valve can open below 200 kt (see the relief limit in section 3).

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

### 5.3 Electronic pressure controllers: what to look for

An electronic pressure controller (EPC) is one box with a pressure sensor, valves and a control
loop inside, taking setpoints over serial. It can stand in for one of our DIY loops. Units turn up
surplus from lab and semiconductor equipment, and new ones are made by many manufacturers,
including many in China. The host software treats an EPC as one loop: it sends setpoints, reads
the unit's own pressure, and adds an outer loop on our reference sensor wherever the unit's own
accuracy falls short.

The test set needs **two controllers**: one for static and one for pitot. This section is the
specification to search against.

#### Why dual-valve matters

The lines are **closed, dead-ended volumes**: tubing, a manifold and the devices under test, with
no air flowing through them. Controlling the pressure in a closed volume means being able to both
add air and remove it.

- **A dual-valve controller** has an inlet valve that adds air from a supply and an exhaust valve
  that removes it to a lower pressure. In a sealed volume it holds the setpoint with no flow at
  all, and moves it in either direction. **This is the type to look for.**
- **A single-valve controller** only adds air (or only removes it). To move the other way it
  needs a deliberate leak, called a bleed. The bleed wastes supply, adds noise, and makes the
  pressure drift whenever the controller stops. It works as a stopgap, not as the design.

In this test set the exhaust side vents to the **vacuum reservoir**, not to room air, because most
setpoints sit below room pressure. **The exhaust side must therefore be rated for vacuum.** Many
industrial units assume that exhaust means venting to the atmosphere.

#### Static controller requirements

| Requirement | Value | Why |
|---|---|---|
| Measurement type | **absolute** (psia, kPa abs, mbar abs, mmHg abs) | altitude needs absolute pressure; a gauge unit measures against a room pressure that changes with the weather |
| Valve configuration | **dual-valve**: inlet and exhaust, for a closed volume | section above |
| Full scale | **about 110-120 kPa abs** (16-17 psia, 1100-1200 mbar abs, 825-900 mmHg abs) | covers -1,000 ft (105 kPa) with margin; accuracy is a percentage of full scale, so a larger range costs accuracy |
| Lowest controllable setpoint | **37.6 kPa abs or lower** (25,000 ft); 30 kPa (30,000 ft) preferred | the altitude target |
| Accuracy | **+/-0.1 % of full scale preferred** (about +/-0.11 hPa, 3 ft near sea level); +/-0.25 % acceptable with our outer loop | the +/-0.3 hPa target in section 3 |
| Stability while holding | +/-0.02 % of full scale or better | a steady altimeter |
| Repeatability | +/-0.08 % of full scale or better | repeatable profiles matter more than absolute accuracy |
| Valve size and flow | **small**: a maximum flow of about 0.5-2 standard L/min is plenty | flows here are a few hundredths of a standard L/min (section 4); a large valve makes control coarse |
| Inlet supply | room air or the low-pressure reservoir, up to about 0.5 bar gauge | the "up" source |
| Exhaust | **to vacuum**, rated for vacuum down to at least 10 kPa abs | the "down" source |
| Ramp control | settable ramp rate (pressure per second) preferred | vertical-speed profiles; our firmware can ramp setpoints otherwise |
| Settling | within 1 s into 50-1,000 mL after a small step | profile tracking |
| Interface | **RS-232, RS-485 or USB**, with a **documented** protocol (ASCII commands or Modbus RTU); reads back actual pressure at 10 Hz or faster | scripting and logging; analog-only (0-10 V, 4-20 mA) works only with our own reference sensor in the loop |
| Remote sense port | preferred | measure at the device manifold, not at the controller |
| Medium | clean, dry air; non-corrosive gas service is fine | |
| Power | 12 or 24 V DC | bench supply |
| Behaviour on power loss | documented (valves closed, or failing open to one side) | our normally-open equalise valve covers safety, but the behaviour has to be known |

#### Pitot controller requirements

The pitot controller holds **pitot minus static** (impact pressure, qc), so it has to measure
against the static line, not against room air.

| Requirement | Value | Why |
|---|---|---|
| Measurement type | **differential (psid, kPa d)**, with a low-side reference port plumbed to the static line | airspeed is Pt - Ps, measured directly |
| Acceptable alternative | **gauge, with an accessible reference port** that can be plumbed to the static line | a gauge unit vented inside the case to room works only at field elevation |
| Line pressure (common mode) | **both ports must work at 30-110 kPa abs**: the whole measurement sits below room pressure at altitude | many differential sensors and controllers specify a maximum or minimum line pressure; this is the requirement most often missed |
| Valve configuration | **dual-valve**, inlet and exhaust | closed volume |
| Full scale | **about 7.5-12.5 kPa differential** (1.1-1.8 psid, 75-125 mbar, 30-50 inH2O, 75-125 cmH2O) | 200 kt is 6.6 kPa; headroom above that lets the controller hold the top point, and a larger range costs low-speed accuracy |
| Accuracy | +/-0.1 % of full scale preferred (about +/-0.1 hPa on 10 kPa: 0.8 kt at 40 kt, 0.2 kt at 160 kt) | our low-range reference provides the outer loop below 60 kt |
| Behaviour at zero | holds 0 differential without driving negative | Pt must never fall below Ps; the passive check valve is the backstop, not the plan |
| Inlet supply | the low-pressure reservoir (about 0.3-0.5 bar gauge) | Pt above room at field elevation |
| Exhaust | **to vacuum**, rated for vacuum | Pt below room at altitude |
| Valve size, interface, remote sense, power | as for the static controller | |

#### Kinds of controller and how they fit

| Kind | Fit | Notes |
|---|---|---|
| Dual-valve electronic pressure controller, absolute or differential, small valve | **good** | the target; check line pressure and vacuum exhaust |
| Single-valve electronic pressure controller | **stopgap** | needs a bleed restrictor; fine for phase 1 pitot testing at field elevation |
| Automatic pressure controller or calibrator, the core of a commercial test set or calibration bench | **very good, usually expensive** | sometimes surplus at reasonable prices; check range and interface |
| Electro-pneumatic proportional regulator (the "ITV" or "VPPM" class) | **poor on its own** | typically +/-0.5-1 % of full scale and vents to the atmosphere; usable only inside our outer loop, and its hold stability is limited |
| Mass flow controller | **no** | controls flow, not pressure |

#### Search terms

English: dual valve pressure controller; electronic pressure controller closed volume;
precision absolute pressure controller 0-120 kPa; differential pressure controller 0-10 kPa;
vacuum pressure controller RS485; automatic pressure controller calibrator.

Chinese: 双阀压力控制器 (dual-valve pressure controller); 电子压力控制器 (electronic pressure
controller); 高精度压力控制器 (high-accuracy pressure controller); 绝压 (absolute),
差压 / 微差压 (differential / low differential), 表压 (gauge); 真空压力控制器 (vacuum pressure
controller); 全自动压力控制器 (automatic pressure controller); 闭环 (closed loop);
精度 0.1%FS (accuracy 0.1 % of full scale); RS485 Modbus.

#### Questions to put to a seller

1. Is it dual-valve (inlet and exhaust)? Can the exhaust be connected to a vacuum source?
2. Absolute, gauge or differential? If gauge or differential, can the reference port be connected
   to a line below atmospheric pressure, and what line pressure range is allowed?
3. Full scale and accuracy, as a percentage of full scale or of reading? Stability and
   repeatability?
4. The maximum flow, or the valve orifice size?
5. The interface and protocol: is the command set documented, and in English?
6. What happens on power loss?
7. A calibration certificate, and its date?

### 5.4 Worked example: a surplus Alicat PC3

Surplus Alicat PC-family controllers are common. **The unit that prompted this brief is an
Alicat "PC3-1PSIG-D-I-PCV10/5P" at US$224.** Decoded from Alicat's public documents, with what we could not confirm marked as such:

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

**Against section 5.3's requirements**, it fails two of them: it is single-valve and gauge.

**Recommendation:** one unit at that price is worth buying as the phase 1 pitot actuator and as
a comparison instrument. A second identical unit adds little, because the static side needs an
absolute, vacuum-capable, dual-valve unit, which is a different model. The open design must not
depend on a surplus part anyone else may fail to find.

### 5.5 Why not the syringe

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
| qc, full range | piezoresistive digital differential sensors (All Sensors DLVR/DLHR, Honeywell TruStability +/-100 mbar class) | covers 0-200 kt with headroom; a 1 psid part tops out near 205 kt, too close | percent-of-full-scale error dominates at low speed |

**Recommended first build:**
- **Static:** two different MEMS barometers on the static line, calibrated (section 6.2), with
  disagreement between them annunciated. Upgrade to an industrial barometer when one is found.
- **Pitot:** a low-range sensor and a full-range differential sensor, blended by range.
- **Both:** log the sensor temperature on every reading and compensate for it.

### 6.2 Calibration chain

- **Differential, against a water U-tube manometer.** This is a primary standard: the reading
  follows from physics (column height, water density, gravity), and nothing in it drifts.
  1 hPa is about 10.2 mm of water, so the whole 0-200 kt range is about 0.68 m of water and a
  0.8 m tube on the wall covers it. Read it to 0.5 mm and correct for water temperature. That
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
3. **Three relief valves.** Each one is set below the lowest proof pressure it has to protect among
   the connected devices. Each device profile states its limits, and the host refuses to start when
   the relief settings do not cover them.

   | Relief valve | Set near | Opens on | What it limits |
   |---|---|---|---|
   | Static line to room | 1 psi (69 hPa) | Ps above the room | static pressure above the room |
   | Pitot line to room, adjustable | 2 psi (138 hPa) | Pt above the room | pitot pressure above the room |
   | Pitot line into static line, adjustable | 1.1 psi (76 hPa) | qc = Pt - Ps | **airspeed, about 214 kt at every altitude** |

   - **Why the third one (Bill, 2026-12-23).** The pitot relief to the room does not cap airspeed.
     Set near 2 psi it opens at about 285 kt at the shop's own altitude, and higher still above it.
     Without the third valve, firmware alone would hold the 200 kt ceiling.
   - **It must open on the difference between its two ports.** A valve that vents to the air, or
     one whose spring side is open to the room, does not measure qc and will not do this job.
     The Airtrol RVS-4104 picked for the first build has a separate reference port, port 2. It has
     to go to the static line, not to the room. That is our reading of the data sheet, so prove it
     on the bench.
   - **Opening is not the same as fully open.** Airtrol describes its valve set at 2 psi as fully
     open near 3 psi. If the third valve also needs about 1 psi more, a stuck supply valve could
     push qc to about 2.1 psi (about 292 kt). Limit how far the pitot supply needle can open, and
     measure the result.
   - **The firmware ceiling** is the lowest of: 200 kt; the pitot-to-static valve's measured opening
     point less 2 hPa, compared with qc; and the pitot relief's measured opening point less 2 hPa,
     compared with Pt minus room pressure.
   - **Valves open within a tolerance.** At +/-10%, a valve set at 1.1 psi opens anywhere from about
     203 to 224 kt, and it may seep just below that. Find each valve's real opening point before
     use. For the third valve, open static to the room and raise the pitot line slowly, with the
     manometer shut off: 1.1 psi is about 773 mm of water, more than it holds.
   - **To set the 2 psi relief**, first cap the pitot-to-static valve's branch, or it opens first.
     Shut the manometer off too: it holds about 740 mm of water, and 2 psi is about 1,406 mm.
   - **The manometer still needs a shut-off valve or an overflow trap.** The third valve does
     not protect it: at 1.1 psi (about 773 mm) the water is already past the 740 mm it holds, and
     can be pushed into the static line.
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
- **Commercial-controller adapters**, starting with the Alicat serial protocol and Modbus RTU, so
  any controller that meets section 5.3 uses the same host software.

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
| Equalise valve (normally open), check valve, three relief valves | 60-120 |
| Microcontroller, valve drivers, power supply | 30-60 |
| Reference sensors, first build: two MEMS barometers and two differential sensors | 40-120 |
| Water manometer (tube, scale, board) | 15-30 |
| **First build total** | **about 250-750** |
| Optional: used industrial barometer as the static reference | varies; often a few hundred |
| Optional: surplus Alicat unit as the pitot actuator (section 5.4) | about 224, as seen |
| Optional: two dual-valve electronic pressure controllers meeting section 5.3, in place of the DIY loops | unknown; the subject of the current market search |
| Optional: rental or loan of a certified barometer for transfer calibration | varies |

## 12. Open questions

1. **Licence: settled.** Everything in the project (documents, firmware, software and hardware
   design files) is Apache-2.0. Anyone may use, change, sell or build on it, including in closed
   derivative products. Apache-2.0 was chosen over MIT because it is just as permissive and adds
   an explicit patent grant, which protects builders.
2. **Static reference for the first build:** start with MEMS sensors and transfer calibration, or
   find a used industrial barometer first.
3. **Option A or option B valves** for the first prototype. The brief recommends B.
4. **The surplus Alicat unit:** confirm its full model string, full scale, inlet pressure and
   whether its reference port is accessible, before buying more than one.
5. **The project's name.** "open-adts" is a working name.
6. **The relief valves: to prove on the bench.** The first build has a pitot-to-static relief as the
   hard airspeed limit (section 7, item 3). On 2026-12-28 Airtrol recommended its RVS-4104 valve
   for both pitot reliefs, and said it seals under vacuum and works between two lines at 1.1 psi.
   Still to prove on the bench: that it opens on qc with port 2 on the static line, how far past
   its setting it must go to pass a stuck valve's flow, and that it seals at about 376 hPa abs.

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
