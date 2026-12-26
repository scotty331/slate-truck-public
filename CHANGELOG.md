# Changelog

All notable releases of the Slate Truck mod for BeamNG.drive. Dates are ISO 8601
(YYYY-MM-DD). This project is an unofficial fan/owner recreation; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## v1.0.1 Beta — Maintenance refresh (2026-12-26)

- Refreshed deterministic `slate_truck_scotty331.zip`: 42 entries,
  4,449,003 bytes, SHA-256
  `441a6e2edbea47a01da56bd40804203fecb06c2cb00e245f31b565612f1a6848`.
- Same repository URL, asset filename, installation layout and vehicle feature set as
  `v1.0.0 Beta`. Vehicle physics, controls, materials, textures, audio and gameplay
  behavior are unchanged from the validated `v1.0.0` package.
- Existing driving, exterior, interior, collision, physics-validation and software-side
  compatibility evidence remains the validation baseline; 97 automated unit tests and
  static asset/provenance/package checks pass on the refreshed build.
- Physical VR headset, racing-wheel/FFB/pedal feel, secondary-machine VR performance
  and the 60-minute owner playtest remain pending owner hardware/session.

## v1.0.0 Beta — Initial public pre-release (2026-12-26)

- Deterministic `slate_truck_scotty331.zip`: 42 entries, 4,202,910 bytes, SHA-256
  `9e14673e5a80ba851df6d84417ad07813a8a0cf631359d467bd35ee6b4a2f064`.
- Public distribution filename uses the required unique author suffix
  (`scotty331`); it is a byte-identical rename of the preserved private master
  `slate_truck_v1.0.0.zip`.
- Runtime physics and all assets are unchanged from the validated v0.7.0/v0.6.0
  runtime; the package content is byte-identical.
- Software-side native VR, wheel, pedal and FFB compatibility verified 23/23:
  OpenXR loader/actions and Logitech profiles present in BeamNG 0.41; no custom
  VR/FFB/input hooks added by the mod; native driver camera at 1.337 m above pad;
  native steering, throttle and brake inputs drive the truck; native FFB config
  exposed.
- Explicit ABS verification 14/14 with numeric flags: ABS active during a ~100 km/h
  full brake stop, braking distance 43.72 m from first sample, average 8.92 m/s²,
  lateral drift 0.165 m, heading change 0.044°, flags clear after release, zero
  damage or instability.
- Final visual and functional review of the release smoke captures found
  no missing textures or material defect requiring a runtime change.
- Specialized software-side checks only: physical VR, racing-wheel/FFB/pedal feel,
  secondary-machine VR performance and the 60-minute owner playtest remain pending
  owner hardware/session.

## v0.7.0 — Final physics validation milestone (2026-12-25/26)

- Physics validation suite 25/25 passed with no runtime change; package content is
  byte-identical to v0.6.0.
- Measured wheel loads: front/rear 50.70% / 49.30%, total 18,010.8 N (1,835.9 kg
  equivalent).
- Turning circle 11.57 m left / 11.58 m right; steering response steady yaw rate
  0.272–0.273 rad/s; moderate cornering and slalom stable with no ESC/TCS
  intervention, damage or instability.
- Suspension load-step and uneven-surface runs settled cleanly; reused powertrain
  evidence remains valid because the runtime is unchanged: 0–60 mph median 8.016 s,
  top speed 89.1925 mph, one-pedal regen stop 12.57 s (+0.137 kWh), 60 mph energy
  278.2 Wh/mi, 10-minute endurance 7,777.3 m with zero damage.
- Physical wheel/FFB/VR and secondary-machine tests remained outside scope and
  pending.

## v0.6.0 — Systems, controls and progressive collision (2026-12-25/26)

- Added progressive contact/deformation structure, breakable hinge pins and links,
  movable doors, hood and tailgate, wiper operation, native interaction points and
  original synthesized audio (horn, drive, regen, indicator tick, relay, chime).
- Verified exterior 34/34, settled interior 16/16 and driving 71/71 checks.
- Rear toe calibration updated for the stiffened, redistributed body, reducing
  straight-line drift to 0.207 m over 200 m without ESC/TCS involvement.
- 0–60 mph median 8.015 s; sustained top speed 89.1925 mph; 100.49 km/h brake stop
  3.108 s / 46.67 m / 8.98 m/s² with ABS active; 10-minute endurance 7,777.3 m,
  zero damage or instability and zero mod log warnings/errors.

## v0.5.0 — Cabin, controls and live display (2026-12-25)

- Added the detailed editable cabin: 455 mesh objects, 40,340 additional triangles,
  24 finishes and a new texture tile.
- Added steering wheel, driver display with live speed, gear, state of charge and
  range, dashboard, seats, pedals, rotary HVAC controls, window cranks and native
  mirror IDs.
- Interior runtime 15/15 checks; driving regression 71/71; exterior regression 34/34;
  mirrors respond to traffic; scale and fit checks passed against the model targets.
- Seats and belts fixed; window cranks and HVAC dials are visual props; range display
  is a simple state-of-charge estimate.

## v0.4.1 — Exterior refinement (2026-12-25)

- Clear premultiplied glass, reference-amber front indicators and side markers,
  matte Slate Gray composite finish, and 16 native SPOTLIGHT emitters (low/high beam,
  front/rear turn, markers, tail, brake, reverse) with 12-channel glow map.
- In-game verification 34/34; driving regression 65/65 focused checks; zero mod log
  errors. Geometry and mechanical files remained unchanged.

## v0.4.0 — Detailed exterior integration (2026-12-25)

- Integrated the detailed exterior: 10 geometries, 44,180 triangles, 52 material
  entries, 12 BC5U/BC4U texture maps and an original 32×32 white emissive mask.
- Bound exterior flexbodies to the stable 15-node cab group to prevent placeholder
  helper nodes from deforming the detailed skin; no mechanical files changed.
- In-game verification 20/20 (spawn, selectors, lighting states, steering, driving,
  dimensions); driving regression 71/71; 0–60 mph median 8.038 s, top speed
  89.185 mph, 100 km/h stop 3.308 s / 48.52 m.

## v0.3.0 — Powertrain, battery, brakes, regen and driver aids (2026-12-25)

- Added rear motor, open differential (12.44:1), halfshafts, 65 kWh gross / 63 kWh
  usable battery with 2 kWh reserve floor, realistic P/R/N/D gearbox, EPB, blended
  regenerative braking, ABS, TCS/ESC and original controller Lua.
- Corrected reference-frame sensor nodes so vehicle axes and ABS/ESC sensors work
  correctly; added symmetric aero drag triangles and rear alignment trims.
- Acceptance suite 71/71 checks: 264 Nm / 135 kW motor table, 0–60 mph median
  8.035 s, opposite-direction top speed 89.18 mph, 47.75 m stop from 100 km/h and
  10-minute endurance with zero damage or instability.

## v0.2.0 — Physics skeleton (2026-12-24)

- Multi-part JBeam structure: chassis/cab/bed, battery, MacPherson front suspension,
  De Dion rear suspension, wheels/tires, steering rack and brakes.
- In-game checks for wheelbase, track, wheel centres, tire size, steering lock,
  turning circle and reset/respawn behavior; placeholder visuals only.

## v0.1.0 — First installable scaffold (2026-12-24)

- Initial installable BeamNG vehicle mod: generator, JBeam parts, `.pc` and
  `info.json`, preview render, and the original 1,408-triangle placeholder mesh
  and materials.
- First successful in-game spawn and selectable vehicle entry.
