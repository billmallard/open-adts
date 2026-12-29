# First build shopping list (draft)

Status: draft, 2026-12-13. One specific example part for each item in the first build of the design brief (section 11, option B valves). Prices are left out on purpose. These are starting points, not approved parts: check every datasheet and the "Check before ordering" column first.

Sources searched: McMaster-Carr, Alibaba, Clippard, Swagelok, Adafruit and DigiKey. Amazon was not searched.

## Pressure sources

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Vacuum pump (rotary vane, HVAC) | 1 | [VALUE VE115N single-stage](https://www.alibaba.com/product-detail/VALUE-VE115N-Single-Stage-Rotary-Vane_1601957541506.html) | Alibaba | Often already owned. Order the 110 V / 60 Hz version. Inlet is a 1/4" SAE flare, so it needs a flare-to-1/4 NPT adapter (not yet picked). |
| Alternative: oil-free vacuum pump | 0 | [Kamoer KLVP6 12 V brushless diaphragm](https://www.alibaba.com/product-detail/Kamoer-KLVP6-8L-min-12V-24V_1600917421169.html) | Alibaba | Optional, instead of the VE115N. No oil, so no mist trap. Confirm it pulls the reservoir to 15 kPa abs or lower. |
| Oil-mist trap | 1 | Not found yet | — | Gap: needs an exhaust mist eliminator matched to the pump's exhaust thread. Not needed with the oil-free pump. |
| Check valve, pump to vacuum reservoir | 1 | [McMaster 47245K111](https://www.mcmaster.com/47245K111/) | McMaster-Carr | Diaphragm check valve, 1/8" barbs, silicone, 0.5 psi cracking. Fine on the pump side. |
| Vacuum reservoir, 1 L | 1 | [Swagelok 304L-HDF4-1000](https://products.swagelok.com/en/c/sample-cylinders/p/304L-HDF4-1000) | Swagelok | 1000 cm³ double-ended stainless sample cylinder, 1/4 FNPT both ends. |
| 12 V diaphragm pressure pump | 1 | [370-motor micro diaphragm pump, 120 kPa](https://www.alibaba.com/product-detail/Micro-Diaphragm-Air-Pump-370-Motor_1601974957659.html) | Alibaba | Order the 12 V version. 120 kPa max is plenty for a 0.3-0.5 bar supply. |
| Regulator, 0-10 psi | 1 | [McMaster 6162K16](https://www.mcmaster.com/6162K16/) | McMaster-Carr | Choose the 0-10 psi range option. Check whether it is a relieving (bleeding) type: a constant bleed would drain a small pump and reservoir. |
| Reservoir gauges, vacuum and pressure | 2 | [McMaster 3941K112](https://www.mcmaster.com/3941K112/) | McMaster-Carr | 2-1/2" dial, 1/4 NPT, listed as 0-15 psi with an inHg vacuum scale. Confirm it reads vacuum. |
| Pressure reservoir, 0.5 L | 1 | [Swagelok 304L-HDF4-500](https://products.swagelok.com/en/c/sample-cylinders/p/304L-HDF4-500) | Swagelok | 500 cm³, 1/4 FNPT both ends. |

## Valves (option B)

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Fast on/off solenoid valves | 6 | [Clippard EV-2-12](https://www.clippard.com/part/EV-2-12) | Clippard | 2-way normally closed, 12 VDC, 0.67 W, 5-10 ms. **Vacuum-rated as standard:** Clippard's EV data sheet (TDS EV-01, rev. 011524) gives operating pressure "28\" Hg to 25, 50 or 100 psig" (28 inHg vacuum is about 6.5 kPa abs, below our 10-15 kPa vacuum reservoir), and the ordering code's blank pressure range is "Vac. to 105 psig". Leak rate 0.1 sccm (at rated pressure; less at our under-1-bar differentials). Check the port style against the drawing: the plain EV is in-line mounted, and an `O` in the part number adds a #10-32 female top port. Only the lead time ("call") is left to ask. |
| Needle-valve restrictors | 6 | [McMaster 7832K21](https://www.mcmaster.com/7832K21/) | McMaster-Carr | High-precision needle valve, 1/8 NPT, Cv 0.02, stainless needle. |
| Alternative fast valve | 0 | [Parker Precision Fluidics X-Valve](https://ph.parker.com/us/en/x-valve-miniature-pneumatic-solenoid-valve), 2-way NC, 12 VDC (e.g. 912-000007-019, 100 psi, 0.020" orifice) | Parker distributors | Under 20 ms, barbed or manifold ports. Parker's catalog lists pressure/vacuum differential models (0-6 and 0-30 psid), but no vacuum figure was found for the 100 psi part: confirm before ordering. Only needed if Clippard's lead time is too long. |
| Alternative, not recommended | 0 | Bürkert Type 6011 vacuum versions (e.g. 323648) | Tameson and others | Direct-acting 2/2 NC with 12 VDC vacuum versions, but discontinued by Bürkert on 2026-06-30 (successor Type 7011); only remaining stock. |
| Equalise valve, normally open | 1 | [Clippard EVO-3-12](https://www.clippard.com/part/EVO-3-12) | Clippard | 3-way universally ported, 12 VDC. Plumb as normally open and plug the third port. Cheaper option: Alibaba listing 1601803682282 (miniature 12 V normally open valve). |

## Safety

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Check valve, static to pitot (passive) | 1 | [Qosina 91052 high-flow check valve](https://www.qosina.com/high-flow-check-valve-tubing-port-inlet-tubing-port-outlet-91052) | Qosina | Listed at 0.029 psi cracking (about 2.0 hPa); silicone membrane, acrylic body. Tubing-port ends for 1/8" OD tubing (a socket, not a barb): plan an adapter or a bonded stub. Qosina's family page also says "as low as 0.29 psi": confirm 0.029 on the datasheet or with Qosina before ordering, and ask about reverse leakage at under 70 hPa back pressure. |
| Check valve, barbed alternative | 1 | [Qosina 91054](https://www.qosina.com/qosina-europe/checkvalves) or 91053 | Qosina | Same family, barbed: 91054 fits 3/16" ID tubing, listed at 0.055 psi (one listing says 0.029); 91053 fits 1/8" ID, 0.061 psi (about 4.2 hPa). Slightly above the 0.05 psi target, still far better than the 0.5 psi McMaster part. |
| Check valve, stopgap | 0 | [McMaster 47245K111](https://www.mcmaster.com/47245K111/) | McMaster-Carr | Only if nothing above can be had: 0.5 psi cracking is about 34 hPa. |
| Relief valve, static line | 1 | [McMaster 1093K21](https://www.mcmaster.com/1093K21/) | McMaster-Carr | Compact, 1/4 NPT, fixed 1 psi set (about 69 hPa). Static stands above the room only below the shop's own pressure altitude: by about 63 hPa at -1,000 ft in a 700 ft shop. Measure its real cracking point against the manometer. |
| Relief valve, pitot line to room (adjustable, set near 2 psi) | 1 | [Airtrol RVS-4104 series](https://airtrolinc.com/), 3.5 psi range, knob, P85 barbs. Part number RVS-4104-3.5-W/K-P85, worked out from Airtrol's catalog and **not confirmed by Airtrol** | McMaster-Carr, special order by quote (not in its catalog), or another Airtrol distributor. Airtrol does not sell direct | Comparator style relief valve for low flow, up to 3 L/min. P85 barbs fit 1/8" ID tubing (P80 fits 1/16"). Port 0 to the pitot line; ports 1 and 2 open to the room. Airtrol recommended it by phone on 2026-12-28 for this job: it works as a relief at 2 psi, seals with the inlet under vacuum, is fully open near 3 psi, closes gradually near 1.9 psi, and drifts less than 0.1 psi. Those figures are approximate and not on the data sheet, so bench-test the valve before use. Set it with the pitot-to-static relief capped off and the manometer shut off: 2 psi is about 1,406 mm of water, more than the manometer holds. Lock or mark the knob. **Not** McMaster 99045K11 (Airtrol RV-5300-3.5-W/K), the earlier pick: Airtrol says its thick diaphragm makes it less accurate at this pressure. |
| Alternative pitot relief, factory set | 0 | [Generant VRV-250B](https://www.generant.com/product/vent-relief-valve/), Viton, set at 2 psig | Generant distributors | 1/4 NPT brass, preset and tamper-proof, so not adjustable. Listed at ±5 % on the opening point from 2 psi up, reseating at 80 % (about 1.6 psi). Special order. The fallback if the Airtrol valve fails its bench test. |
| Relief valve, pitot to static (hard airspeed limit) | 1 | [Airtrol RVS-4104 series](https://airtrolinc.com/), 1.5 psi range, knob, P85 barbs. Part number RVS-4104-1.5-W/K-P85, worked out the same way and **not confirmed by Airtrol** | Same as the pitot relief above | Set at 1.1 psi (about 214 kt). Port 0 to the pitot line; **ports 1 and 2 both to the static line**, so that it opens on qc. The data sheet draws port 2 open to the room on this version, and joins ports 1 and 2 only on the vacuum version (RVSV-4104), so **prove this connection on the bench first.** With port 2 open to the room it would not limit airspeed. Also measure how far it must go past 1.1 psi to pass a stuck valve's flow: if it needs 1 psi more, as Airtrol described for the 2 psi setting, qc could reach about 2.1 psi (about 292 kt). Limit how far the pitot supply needle can open to prevent that. |
| Alternative pitot-to-static relief, factory set | 0 | [Generant VRVI-250B](https://www.globaltestsupply.com/product/generant-vrv-series-vent-relief-valve), in-line, Viton, set at 1 psig | Generant distributors | 1/4" brass, male inlet and female outlet, factory set and not adjustable. Inlet on the pitot line, outlet on the static line. Listed at ±10 % below 2 psi, so it opens between about 194 and 214 kt: measure it. To be sure of the full 200 kt, ask for 1.1 psi instead (about 203 to 224 kt). **Ask Generant before ordering:** does it open on inlet minus outlet pressure, and does it seal with both ports down to about 376 hPa abs? Special order, no returns. Don't use McMaster 4320T13 here: it looks in-line but vents to the air. |

## Plumbing

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Line manifolds (static, pitot) | 2 | [McMaster 5469K151](https://www.mcmaster.com/5469K151/) | McMaster-Carr | Anodized aluminium, six 1/8 NPT outlets, 1/4 NPT inlet. Max vacuum listed as "Not Rated": leak-check it. |
| Tubing, 1/4" OD x 1/8" ID | 1 | [Clippard URH1-0804-YLT-050](https://www.clippard.com/part/URH1-0804-YLT-050) | Clippard | Polyurethane, 50 ft. A second colour would separate static from pitot. |
| #10-32 to 1/8" barb, O-ring | 2 | [Clippard 11792-4-PKG](https://www.clippard.com/part/11792-4-PKG) | Clippard | Pack of 10, for the EV valves. |
| 1/8 NPT to 1/8" barb | 3 | [Clippard 2CP4-ENP-PKG](https://www.clippard.com/part/2CP4-ENP-PKG) | Clippard | Pack of 10, for manifold outlets and needle valves. Add thread sealant. |
| 1/4 NPT to 1/8" barb | 9 | [Clippard 4CQ4-ENP-PKG](https://www.clippard.com/part/4CQ4-ENP-PKG) | Clippard | Listed as a pack of 1. For reservoir ends, manifold inlets and relief valves. |

## Electronics

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Microcontroller | 1 | [Adafruit Feather RP2040 (4884)](https://www.adafruit.com/product/4884) | Adafruit | RP2040 class, USB serial built in. |
| Valve driver, 8 channels | 1 | [Adafruit ULN2803 (970)](https://www.adafruit.com/product/970) | Adafruit | Drives the 7 valves (about 56 mA each). Tie COM to +12 V for the flyback diodes. |
| Pump drivers | 2 | [Adafruit MOSFET Driver (5648)](https://www.adafruit.com/product/5648) | Adafruit | Pressure pump and a 12 V vacuum pump. |
| Power supply, 12 V 5 A | 1 | [Adafruit 352](https://www.adafruit.com/product/352) | Adafruit | Pumps and valves. |
| STEMMA QT cables | 3 | [Adafruit 4210](https://www.adafruit.com/product/4210) | Adafruit | For the I2C barometer boards. |

## Reference sensors

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Static barometer 1 | 1 | [Adafruit BMP390 (4816)](https://www.adafruit.com/product/4816) | Adafruit | Open MEMS board: mount it in a small sealed chamber on the static line with a sealed cable pass-through. |
| Static barometer 2 (different make) | 1 | [Adafruit DPS310 (4494)](https://www.adafruit.com/product/4494) | Adafruit | Same chamber, for the cross-check. |
| qc sensor, low range | 1 | [Sensirion SDP810-500PA](https://www.digikey.com/en/products/detail/sensirion-ag/SDP810-500PA/6605489) | DigiKey | ±500 Pa, I2C, barbs for 5.2 mm tube. Check allowed line pressure down to 30 kPa abs. |
| qc sensor, full range | 1 | [Honeywell HSCDRRN160MDSA3](https://www.digikey.com/en/products/result?keywords=HSCDRRN160MDSA3) | DigiKey | ±16 kPa, SPI, 3.3 V, ±0.25 % FS. Works, but with the 200 kt ceiling (66 hPa) the ±100 mbar part, HSCDRRN100MDSA3 if stocked, gives better low-speed accuracy (±0.25 hPa instead of ±0.4) with headroom. **Keep the ±160 mbar part for the first build:** it reads the pitot relief's 2 psi setting (138 hPa), and the ±100 mbar part can't. A 1 psid part tops out near 205 kt, too close. Barbs are 0.08" (1/16" ID tubing). |
| Tubing for sensor barbs, 1/8" OD x 1/16" ID | 1 | [Clippard URH1-0402-CLT-050](https://www.clippard.com/part/URH1-0402-CLT-050) | Clippard | 50 ft clear. |

## Water manometer

| Item | Qty | Example part | Vendor | Check before ordering |
| --- | --- | --- | --- | --- |
| Manometer tube, 1/4" ID | 1 | [McMaster 1487T2](https://www.mcmaster.com/1487T2/) | McMaster-Carr | PVC, 1/4" ID x 3/8" OD. Confirm it is clear. About 1.8 m for a 0.8 m U (200 kt is about 0.68 m of water). Scale and board still to pick. |

## Open items

- Pitot relief at 2 psi, checked against the sensors: in the worst case (pitot 2 psi above a sea-level room, static at 25,000 ft) the qc sensors see about 775 hPa. The Honeywell HSC data sheet gives 1,400 mbar overpressure for the ±100 and ±160 mbar parts, and distributors list 1 bar for the SDP810-500PA. Both barometers are on the static line, which keeps its 1 psi relief. Check each device under test the same way.
- A shut-off valve or overflow trap for the manometer (brief, section 7, item 3). Not picked yet.
- Bench-test both Airtrol relief valves before they protect anything: opening and closing points, port 2 on the static line, sealing at about 376 hPa abs, and the pressure at the flow of a stuck valve. Both were ordered on 2026-12-29. **Neither is tested yet.**
- **When the Airtrol valves arrive, check that both are the relief version (RVS-4104).** McMaster's quote lists the part numbers we gave it but describes both as pressure regulators. Airtrol also makes 4104 pressure regulators. A regulator holds its outlet pressure and will not relieve the line, so it can't do this job.
- A two-port digital manometer, 0 to 5 psi, for that test. Not picked yet.
- At 3 psi, where Airtrol says the pitot relief is fully open, the qc sensors would see about 844 hPa in the same worst case. That is still under both listed limits.
- A 1/4 FNPT to 1/8" barb, only if the Generant alternative is used for the pitot-to-static relief.
- Confirm the Qosina 91052 cracking pressure (0.029 psi) and its reverse leakage; run the leak-down check (brief section 7, item 5) with it fitted.
- An oil-mist trap for the VE115N, or the oil-free pump instead.
- A 1/4" SAE flare to 1/4 NPT adapter for the VE115N inlet.
- Clippard lead time for the EV-2-12 and EVO-3-12. Their vacuum rating is settled: both are EV series, rated from 28 inHg vacuum.
- Valve seat leakage (0.1 sccm each at rated pressure) feeds the leak-down check: three valves on about 200 mL of line at the rated-pressure figure would be up to about 1.5 hPa per minute; at our differentials it should be much less, so measure it in P0. The closed loop hides it; the leak-down check has to allow for it, or a manual shut-off valve between the valve block and the device under test has to isolate it.
- Whether the 6162K16 regulator bleeds constantly.
- A scale and board for the water manometer.
