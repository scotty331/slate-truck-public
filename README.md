# Slate Truck for BeamNG.drive

An original, standalone BeamNG.drive vehicle mod recreating the factory **Blank Slate**
electric pickup truck (2027 Slate Truck): two seats, standard-range 65 kWh LFP battery
(63 kWh usable), single rear motor RWD, unpainted Slate Gray composite panels, 17-inch
steel wheels, MacPherson front and De Dion rear suspension.

This is an unofficial, non-commercial fan/owner project. It is not affiliated with,
sponsored by or endorsed by Slate Auto or BeamNG GmbH.

**Current release:** `v1.0.1 Beta` maintenance refresh — see [GitHub Releases](https://github.com/scotty331/slate-truck-public/releases/tag/v1.0.1-beta) and [CHANGELOG.md](CHANGELOG.md).

---

## Download and install

**Release page:** [GitHub Releases — v1.0.1 Beta](https://github.com/scotty331/slate-truck-public/releases/tag/v1.0.1-beta)

**Release file:** [`slate_truck_scotty331.zip`](slate_truck_scotty331.zip) - the filename
includes the author suffix to keep BeamNG mod filenames unique, as required by BeamNG's
modding guidelines. The runtime files inside are built from the `v1.0.1`
master archive.

| Property | Value |
| --- | --- |
| Size | 4,449,003 bytes |
| SHA-256 | `441a6e2edbea47a01da56bd40804203fecb06c2cb00e245f31b565612f1a6848` |
| Contents | 42 files under `vehicles/slate_truck/` |
| Requires | BeamNG.drive **0.41.0.0.332972** (verified build) |

The mod does not modify BeamNG game files and needs no Python, Blender or other tools
to play.

1. Close BeamNG.drive.
2. In the BeamNG launcher choose **Manage User Folder → Open in Explorer**.
3. Open the `mods` folder inside that user folder.
4. Move aside or remove any older `slate_truck_v*.zip` so only one Slate ZIP is
   present. Do not extract the ZIP and do not rename it.
5. Copy `slate_truck_scotty331.zip` into `mods/`.
6. Start BeamNG.drive, open **Freeroam**, select **Slate Truck** in the vehicle
   selector, spawn it, and switch the camera to **Driver**.

**Uninstall:** close the game and delete or move `slate_truck_scotty331.zip` out of
`mods/`. No game files are changed by the mod.

If the truck does not appear, close the game, check that only one Slate ZIP is in
`mods/`, and start the game again. An older Slate ZIP left alongside this one is the
usual cause of an outdated vehicle appearing.

---

## First drive

The truck starts in **P** with the electronic parking brake applied.

- Steering, throttle and brake use BeamNG's normal vehicle controls.
- Use the gear selector actions (`shiftUp` / `shiftDown`, keyboard-assigned or the
  right stalk / wheel paddles) to move between **P, R, N, D**.
- Release the parking brake with the `parkingbrake` action, or simply apply throttle
  in **D**; the electronic parking brake releases automatically.
- Lifting off the throttle in **D** brings the truck to a stop with one-pedal
  regenerative braking and holds it.
- Lights, indicators, hazards and horn use their normal BeamNG actions.
- Doors, hood, tailgate and charge-port cover can be opened with the interaction
  cursor, or through the actions `slate_door_L`, `slate_door_R`, `slate_hood`,
  `slate_tailgate`, `slate_charge`, `slate_wipers` and `slate_wash` under
  **Options → Controls**.
- Window cranks and HVAC dials are visual controls and can also be bound under
  **Options → Controls** if desired.

### VR and racing wheel

The mod adds no custom VR, force-feedback or input code; it uses BeamNG's native
OpenXR, DirectInput wheel and FFB systems.

- **VR:** use a working OpenXR runtime, select **Direct3D12** or **Vulkan** in BeamNG
  (not Direct3D11), bind **Enable headset** and **Center headset** under
  **Options → Controls**, spawn in **Driver** view, then enable the headset. Start on
  a simple map at low speed.
- **Logitech wheel:** let BeamNG select its built-in Logitech profile, set the wheel
  range to **900°** in G HUB, bind `shiftUp`/`shiftDown` to the paddles or buttons for
  **P/R/N/D**, and use `parkingbrake` for the electronic parking brake.

Physical VR, wheel, pedal and force-feedback testing with the owner's hardware is
still pending; the checks completed so far cover the software-side path only.

---

## What is included

- Factory Blank Slate two-seat pickup proportions and detailed exterior body
- Standard-range 65 kWh gross / 63 kWh usable battery
- Single rear motor, rear-wheel drive: 135 kW / 264 Nm (model targets)
- Slate Gray composite exterior panels, 17 x 7 inch steel wheels with 245/65R17 tires
- MacPherson front suspension, five-link De Dion rear suspension, road car steering
- Blended regenerative braking, four-wheel disc brakes and ABS
- Detailed cabin with three-spoke steering wheel, live driver display, rotary HVAC
  controls, pedals, seats and mirrors
- Functional lighting, indicators, hazards, brake/reverse lamps, horn, wipers and
  movable doors, hood, tailgate and charge-port cover
- Original, procedurally generated textures, meshes and synthesized sounds
- Soft-body deformation and collision structure

### Known limitations

- Passenger-side mirror view is narrower and lower-detail than the driver mirror.
- Seats and seat belts are static; windows do not roll down; window cranks and HVAC
  dials animate as visual props; the charge-port cover is visual only.
- Sounds are original synthesized placeholders; audio balance has not yet had a full
  owner listening check.
- Collision and deformation are estimated game behavior, not Slate crashworthiness
  data.
- The range display is a simple state-of-charge-based estimate.
- Some vehicle dimensions and tuning values are engineering approximations derived
  from public specifications, reports and photo study; they are not Slate Auto
  engineering data.
- Physical VR comfort/performance, force-feedback feel, secondary-machine VR
  performance and a 60-minute mixed-route playtest are still pending owner
  acceptance.

---

## Status and verification

Version `v1.0.1` is a maintenance refresh of the `v1.0.0` Beta package. Vehicle physics,
controls, materials, textures, audio and gameplay behavior are unchanged from the
validated `v1.0.0` runtime; the deterministic ZIP is rebuilt for this release.

Completed verification on the verified BeamNG build:

- 9 vehicle parts load; 476 nodes, 1,003 beams, 1,836.14 kg model mass
- Driving regression: 71/71 checks, including acceleration, top speed, regenerative
  braking, 100 km/h braking stability and a 10-minute continuous drive
- Exterior regression: 34/34 checks; interior regression: 16/16 checks
- Collision/control suites and final physics validation: 25/25 checks
- Software-side VR/wheel/pedal/FFB compatibility: 23/23 checks
- Explicit ABS flag and braking-stability check: 14/14 checks
- 97 automated unit tests and static asset/provenance checks pass

Typical measurements from the verification runs: 0–60 mph median about 8.0 s,
opposite-direction sustained top speed about 89.2 mph, and a 100 km/h stop in about
3.1 s over roughly 47 m in game.

**Not yet verified:** physical OpenXR headset session, physical Logitech wheel/FFB
and pedal feel, secondary-machine VR performance, and the 60-minute owner playtest.
See [CHANGELOG.md](CHANGELOG.md) for the full release history and
[CREDITS.md](CREDITS.md) for asset origins.

---

## Screenshots

All screenshots and renders depict this project's own mod. In-game captures show
BeamNG.drive's stock maps and interface for context only.

### Studio renders

![Studio render, front three-quarter view](screenshots/01_studio_front_three_quarter.png)

*Front three-quarter studio render of the finished exterior.*

![Studio render, rear three-quarter view](screenshots/02_studio_rear_three_quarter.png)

*Rear three-quarter studio render showing the bed, tailgate and rear lamps.*

### In-game

![In-game front three-quarter view on West Coast USA](screenshots/03_ingame_front_three_quarter.jpg)

*In-game front three-quarter view on the stock West Coast USA map.*

![In-game rear three-quarter view on West Coast USA](screenshots/04_ingame_rear_three_quarter.jpg)

*In-game rear three-quarter view showing the bed, glazing and rear lamps.*

![In-game driver view on West Coast USA](screenshots/05_ingame_driver_view.jpg)

*In-game driver view showing the cabin, steering wheel and live display.*

### Verification boards

![Interior instruments and states board](screenshots/06_interior_instruments.jpg)

*Interior display states: parked, reverse, left signal, driving and night lighting.*

![Exterior lamp states board](screenshots/07_lamp_states.jpg)

*Exterior lamp states: off, running, high beam, turn signals, hazard, brake and reverse.*

---

## Credits and licensing

- **[CREDITS.md](CREDITS.md)** — project origin, asset provenance and acknowledgements.
- **[CHANGELOG.md](CHANGELOG.md)** — version history.
- **[LICENSE.md](LICENSE.md)** — copyright © 2026 scotty331; free personal-use permission
  subject to third-party terms; no open-source license adopted.
- **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)** — BeamNG, Slate Auto and other
  third-party trademark notices.

No BeamNG.drive game files and no Slate Auto press imagery, manuals or other
third-party media are included in the mod ZIP or this repository. BeamNG.drive is a
product of BeamNG GmbH. Slate, Slate Truck and Blank Slate are marks of Slate Auto.
