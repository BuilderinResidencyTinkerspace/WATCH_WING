# WatchWing: Autonomous Fixed-Wing UAV for Perimeter Patrol Using Pixhawk, ArduPlane and a Foam Airframe

WatchWing is a small electric fixed-wing aircraft that we built from scratch to fly a fixed GPS route again and again, the way a security patrol walks a perimeter. The airframe is the Flite Test **Simple Scout** cut from 5 mm Depron, the brain is a **Pixhawk 2.4.8** running **ArduPlane**, the pilot link is a **FlySky FS-i6** with an **FS-iA10B** receiver, and the mission is planned in **Mission Planner**. A Raspberry Pi camera that would compare what the aircraft sees from one round to the next was designed and bench-tested, then dropped from the flight scope to keep the build achievable.

We (Adriel Jacob and Vishakh) built it over nine weeks in the Tinkerhack BIR programme at Tinkerspace, MEC. It was our first hardware build of this kind, and it did not end the way we planned: the electronics were bench-validated and the aircraft flew under manual control, but all three of its powered flights ended in crashes and the airframe is beyond repair, so the autonomous waypoint mission was configured but never flown. This README is the full write-up. It tells you how to build the same thing from nothing, and it includes every mistake we made so you can skip them.

> [!NOTE]
> **Status in one line:** airframe built, electronics bench-validated, three manual flights (all three ended in crashes), autonomous mission configured but not flown, airframe lost. Everything marked *(not flown)* below is designed and configured, not proven in the air.

<!-- PHOTO: finished airframe, top view with wings on -->
<!-- PHOTO: the team with the aircraft -->

## Table of Contents

- [What Is WatchWing?](#what-is-watchwing)
- [Why a Fixed-Wing for Patrol?](#why-a-fixed-wing-for-patrol)
- [System Overview](#system-overview)
- [How It Works: Step by Step](#how-it-works-step-by-step)
- [Components Required](#components-required)
- [Tools and Software](#tools-and-software)
- [Airframe: Flite Test Simple Scout](#airframe-flite-test-simple-scout)
- [Choosing the Foam: What Worked and What Did Not](#choosing-the-foam-what-worked-and-what-did-not)
- [Working Principles](#working-principles)
- [Wiring](#wiring)
- [Software Setup in Mission Planner](#software-setup-in-mission-planner)
- [Assembly Steps](#assembly-steps)
- [Mission Planning](#mission-planning)
- [Pre-Flight Checklist](#pre-flight-checklist)
- [Optional: Raspberry Pi Camera Module](#optional-raspberry-pi-camera-module)
- [Build Timeline](#build-timeline)
- [Flight Log and Final Result](#flight-log-and-final-result)
- [Challenges Faced](#challenges-faced)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)
- [FAQ](#faq)
- [Appendix: DIY Hot-Wire Foam Cutter](#appendix-diy-hot-wire-foam-cutter)
- [Repository and Credits](#repository-and-credits)
- [References](#references)

---

## What Is WatchWing?

Patrolling a perimeter is repetitive: same route, same checkpoints, same questions every round ("is anything different since last time?"). That is exactly the kind of job an autopilot is good at. WatchWing is our attempt at the flying half of that job.

The idea has three layers:

1. **An airframe that is cheap and easy to rebuild.** Foam, hot glue and a published plan, so a crash costs an afternoon, not a month.
2. **An autopilot that flies a GPS route.** ArduPlane on a Pixhawk handles stabilisation, navigation and failsafes. We only describe the route.
3. **A camera that compares rounds** *(designed, bench-tested, not flown)*. A Raspberry Pi with a camera takes a picture at each checkpoint and, in a later round, compares it with the earlier one to flag what changed.

What we actually finished and validated is layers 1 and 2 on the bench, plus manual flights. Layer 3 stayed on the bench, and this README says so wherever it matters.

**What you get from this write-up**

- A parts list, a wiring diagram and a channel-by-channel table you can follow without guessing.
- Every Mission Planner and ArduPlane setting we touched, with parameter names, verified against the ArduPilot source.
- The foam saga: what we tried, why each material failed, and the one that worked.
- A candid flight log and a troubleshooting table built from things that really went wrong.

## Why a Fixed-Wing for Patrol?

A multirotor can hover and stare, but a perimeter is a long, thin shape and what matters is covering it cheaply. A wing makes lift from forward speed instead of burning battery to hold weight up.

| | Fixed-wing (this build) | Multirotor |
|---|---|---|
| Energy use in cruise | Lower, the wing does the lifting | Higher, the motors carry all the weight |
| Ground covered per battery | More | Less |
| Hovering over a point | No (it circles instead) | Yes |
| Launch and landing | Hand launch, open field to land | Vertical, almost anywhere |
| Airframe cost and repair | Foam and glue, fast to repair | Frame, 4 motors and 4 ESCs |
| Fit for a patrol route | Natural: long straight legs | Works, but slower to cover the same distance |

One word of warning that matters for the rest of this document: in ArduPlane, **Loiter** means *circling* a point, not hovering. A fixed-wing cannot hover.

## System Overview

![System architecture](images/01_system_architecture.png)

*Figure 1: block diagram. Orange is the pilot link, green is sensing, blue is the flight controller, purple is actuation, red is power. The dashed Pi box was bench-tested only.*

The signal path is short. The pilot's FS-i6 talks to the FS-iA10B receiver over 2.4 GHz. The receiver hands all channels to the Pixhawk on a single **PPM** wire. The Pixhawk fuses its own IMU, barometer, GPS and compass into an attitude estimate, runs PID controllers, and drives four servos and one ESC. The laptop only connects by USB for setup, calibration and mission upload. **We fitted no telemetry radio**, so once the aircraft was in the air we could not see or change anything from the ground.

## How It Works: Step by Step

```
Step 1 ⇒ Power up      Battery plugs into the ESC. The ESC's BEC powers the servo rail and the Pixhawk.
Step 2 ⇒ Boot         Pixhawk starts DISARMED: servos respond, throttle output is blocked.
Step 3 ⇒ Pre-arm      Compass, accelerometer, GPS, RC link and safety switch are checked.
Step 4 ⇒ Arm          Rudder full right with throttle at minimum, or Mission Planner > Actions > Arm.
Step 5 ⇒ Launch       Hand launch in Manual or FBWA at full throttle.
Step 6 ⇒ Climb        Climb to a safe height under pilot control.
Step 7 ⇒ Hand over    Flip the mode switch to AUTO. The autopilot flies the stored waypoints.
Step 8 ⇒ Patrol       Waypoints repeat in a loop using DO_JUMP.                       (not flown)
Step 9 ⇒ Return       RTL brings the aircraft back to the launch point.               (not flown)
Step 10 ⇒ Land        Pilot takes over in FBWA and lands.
```

At any point the pilot can flip the mode switch back to FBWA or Manual. That override is the most important safety feature in the whole system, and it is also the thing we got wrong once (see [Flight Log and Final Result](#flight-log-and-final-result)).

## Components Required

| S.No | Component | Description | Qty |
|---|---|---|---|
| 1 | Pixhawk 2.4.8 flight controller | Clone of the Pixhawk 1. Runs ArduPlane V4.7.1. Mission Planner identifies it as Pixhawk1. | 1 |
| 2 | M10 GPS module with compass | Two cables: GPS (UART) and compass (I2C). The IST8310 magnetometer is inside the module. | 1 |
| 3 | FlySky FS-i6 transmitter | 6-channel radio. Its 3-position switch is our flight-mode selector. | 1 |
| 4 | FlySky FS-iA10B receiver | 10-channel receiver. Must be set to PPM output. (The 6-channel FS-iA6B also works.) | 1 |
| 5 | A2212 1400KV brushless motor | Outrunner. About 900 g of static thrust is the figure we planned with. We did not measure it. | 1 |
| 6 | SimonK 30A ESC | Has a built-in BEC that powers the servo rail. Check its BEC rating before adding more servos. | 1 |
| 7 | 3S LiPo battery, 3300 mAh | Plugs into the ESC only. Never to the Pixhawk. | 1 |
| 8 | Propeller | Match it to the motor and battery. Check a thrust table for the A2212 1400KV on 3S before you buy. | 1 |
| 9 | SG90 micro servos | 2 ailerons, 1 elevator, 1 rudder. | 4 |
| 10 | Pixhawk safety switch | The button that unlocks the outputs. Usually supplied with the board. | 1 |
| 11 | Genuine Depron sheet, 5 mm | The airframe. Do not substitute. See [Choosing the Foam](#choosing-the-foam-what-worked-and-what-did-not). | per plan |
| 12 | Carbon rod or bamboo skewer | Wing spar. | 1 |
| 13 | 3D-printed parts | Motor firewall and servo horns. STL files are in the repo: [firewall](<cad/rc-firewall (1).stl>) and [4 horns + 1 firewall print batch](cad/print_batch_4horns_1firewall.stl). | 1 set |
| 14 | Stiff bent wire | Pushrods from servo to control surface. | 4 |
| 15 | Hot glue gun and sticks | Foam assembly. | 1 |
| 16 | Zip ties, tape, double-sided tape | Hatch closure and battery retention. | as needed |
| 17 | Micro-USB cable | Pixhawk to laptop. Use a data cable, not a charge-only one. | 1 |
| 18 | Raspberry Pi Zero 2 W *(optional, bench only)* | Camera computer. Not part of the flown build. | 1 |
| 19 | Raspberry Pi Camera Module 3 *(optional, bench only)* | IMX708 sensor with autofocus. | 1 |
| 20 | Power module *(optional, we did not fit one)* | Gives Mission Planner battery voltage and current. Without it, Bat1 reads 0.00 V. | 1 |

## Tools and Software

| Tool | Use |
|---|---|
| Laptop (Windows) with Mission Planner | Firmware flashing, calibration, parameters, mission planning |
| Printer and tape | Printing the plan in tiles at 100% scale |
| Sharp hobby knife and steel ruler | Cutting Depron |
| LiPo balance charger | Charging the 3S pack safely |
| Multimeter | Checking continuity and voltages |
| 3D printer (or a print service) | Firewall and servo horns |
| RC flight simulator | Stick practice before you risk the airframe |

## Airframe: Flite Test Simple Scout

After several false starts we stopped trying to design our own wing and built the stock **Flite Test Simple Scout** exactly as published. Its numbers fit our motor and payload class well.

| Property | Value |
|---|---|
| Wingspan | 952 mm |
| Wing area | 20.9 dm² |
| Dry weight (plan) | 425.2 g |
| All-up weight (plan) | 535.8 g |
| Wing loading (plan) | 25.6 g/dm² |
| Centre of gravity | 62 mm (2.44 in) behind the wing leading edge |
| Recommended control throw | about 12° |
| Thrust-to-weight with our motor | about 1.68 : 1, using the 900 g thrust figure above |

> [!WARNING]
> These are the plan's published numbers, not ours. **Weigh your finished aircraft.** The Pixhawk, GPS and a 3300 mAh pack are heavier than a bare-bones Scout, so your real all-up weight and thrust-to-weight will differ from this table.

We also considered the **Simple Storch**, but its stock all-up weight (about 1005 g) and 1460 mm span put it in a heavier, bigger class than our motor and payload were sized for. The Scout was the right call.

**Plan and build video:** [Flite Test Simple Scout plan](https://www.flitetest.com/articles/ft-simple-scout) and [build article](https://flitetest.com/articles/ft-simple-scout-build). Print the plan at verified **100% scale** (check the calibration square before cutting anything). A tiled A4 print works; tape the tiles carefully.

<!-- PHOTO: Scout plan taped together on the Depron sheet -->

## Choosing the Foam: What Worked and What Did Not

Materials cost us more time than electronics, software and flying put together. "Foam board" is a dangerously vague phrase: the shop that sells you signage board and the shop that sells you hobby foam use the same words.

| Material | What happened | Verdict |
|---|---|---|
| **PVC foam board ("Sunboard")** | Our first wing set weighed 300 g at 1250 cm², about 0.24 g/cm², roughly 8× heavier per area than Depron at the same size. Projected wing loading was about 85 g/dm². | Rejected |
| **EPE foam** | Too soft and flexible, and glue bonded poorly. | Rejected |
| **Thermocol (EPS)** from a medical store | Light, but far too thick. Slicing it down with a hot wire and a balsa template scorched the template, the cuts came out jagged, and the improvised wire snapped. | Rejected |
| **Genuine Depron, 5 mm, pre-cut** | Cuts cleanly with a knife, no hot wire needed, and the Scout plan is designed around it. | **Used** |

**How to avoid our mistake**

- Ask for **Depron** or **RC / hobby-grade foam** by name. Plain "foam board" or "foam sheet" often returns PVC signage board.
- Look at the cut edge. A solid, dense cross-section is the wrong material; hobby foam is cellular.
- Weigh a sample before buying a full sheet. Depron is around 0.03 g/cm³; a few grams of difference per sheet adds up quickly on a 500 g aircraft.
- Depron was hard to source locally for us (supply disruption), so it took about a week to arrive. Order early.

If you have to cut expanded polystyrene, see the [hot-wire cutter appendix](#appendix-diy-hot-wire-foam-cutter).

## Working Principles

### ArduPlane and flight modes

ArduPlane is the fixed-wing build of the ArduPilot autopilot. It reads the IMU and GPS, estimates attitude and position, and runs PID loops that turn your stick or waypoint demands into servo and throttle commands. These are the modes we used or planned to use:

| Mode | What it does | Use |
|---|---|---|
| **Manual** | Your stick goes straight to the servos. No stabilisation. | Launch and emergency override for an experienced pilot |
| **FBWA** (Fly-By-Wire A) | Your stick commands a bank and pitch angle; the autopilot holds them and limits the maximum. | Recommended default for a new pilot, because it is far harder to stall or over-bank |
| **Loiter** | Circles a fixed GPS point at the radius set in `WP_LOITER_RAD`. | Holding position over an area |
| **Auto** | Follows the uploaded mission waypoints. | The patrol |
| **RTL** | Returns to the home point and loiters there. | End of mission and failsafe |

### PPM versus PWM

![PWM versus PPM](images/03_pwm_vs_ppm.png)

*Figure 2: how the pilot's sticks reach the autopilot. Timings are illustrative.*

**PWM** uses one wire per channel. Every 20 ms the wire goes high for 1.0 to 2.0 ms and the pulse width is the stick position. **PPM** puts every channel on one wire: the *time between consecutive pulses* is each channel's value, and a long gap at the end marks "a new frame starts now". The receiver does not wait for a fixed 20 ms timer; it detects the long sync gap. This is why a single signal wire into the Pixhawk's RC IN port is enough for a 10-channel receiver. Digital protocols (iBUS, SBUS) also work, but PPM is the simplest and what we used. We set the receiver's **Output mode to PPM** in the transmitter's RX Setup menu.

### Power path and the BEC

```text
3S LiPo ──► ESC (thick wires, direct) ──► Motor (3 thick wires)
              │
              └── BEC 5 V + GND ──► servo rail on the Pixhawk's MAIN OUT pins
                                     (this powers the servos and the Pixhawk's logic)
```

The battery never connects to the Pixhawk. The ESC's **BEC** (battery eliminator circuit) steps the pack down to 5 V and feeds the servo rail. Only the ESC's *signal* wire plugs into a MAIN OUT signal pin (our MAIN OUT 3). The + and − pins of all MAIN OUT connectors are one shared rail, so feed it from **one** source only. On a board without a power module, Mission Planner shows 0.00 V for the battery. That is expected.

### Arming

![Arming flow](images/05_arming_flow.png)

*Figure 3: the arming flow. Our single longest debugging session ended here.*

ArduPlane keeps the throttle output at its minimum while the vehicle is **disarmed** (`ARMING_REQUIRE = 1`). The control surfaces still move, so everything looks healthy right up until you push the throttle and nothing happens. We spent most of a week chasing channel maps, servo functions, wiring, receiver order and ESC calibration before we accepted that the motor was doing exactly what it was designed to do. The checks that block arming (compass, accelerometer, GPS, RC, safety switch) appear in the Messages tab of Mission Planner.

## Wiring

![Wiring diagram](images/02_wiring_diagram.png)

*Figure 4: full wiring diagram.*

### MAIN OUT channel assignment

| Pixhawk MAIN OUT | Connects to | `SERVOx_FUNCTION` | Notes |
|---|---|---|---|
| 1 | Left aileron servo | 4 (Aileron) | |
| 2 | Elevator servo | 19 (Elevator) | |
| 3 | ESC signal wire | 70 (Throttle) | Signal only; BEC feeds the rail separately |
| 4 | Rudder servo | 21 (Rudder) | |
| 5 | Right aileron servo | 4 (Aileron) | Set `SERVO5_REVERSED = 1` if the two surfaces move the same way |
| 6 to 8 | Unused | | + / − pins can take the BEC power lead |

> [!IMPORTANT]
> ArduPlane has **no "Aileron2" function.** Both aileron servos use function 4 (Aileron), and a servo's own trim and range are set per channel. If both ailerons move in the same direction when you roll, reverse one servo with the **Reverse** box on Servo Output. Always confirm by eye: roll right means the right aileron goes up and the left goes down.

### Receiver, GPS and compass, USB

| Connection | Goes to |
|---|---|
| FS-iA10B PPM output (single signal wire, plus power and ground) | Pixhawk **RC IN** |
| GPS cable of the M10 module | Pixhawk **GPS** port |
| Compass (I2C) cable of the M10 module | Pixhawk **I2C** port |
| Pixhawk micro-USB | Laptop |

Check your receiver's pin labels: the PPM output pin differs between models. In the FS-i6's menus set **System > RX Setup > Output mode** to **PPM** (menu names vary a little with firmware).

> [!TIP]
> Before the Pixhawk was involved, we bench-tested the receiver, ESC, motor and servos on their own. If something breaks later, you then know which half of the chain to blame.

## Software Setup in Mission Planner

Install Mission Planner, connect the Pixhawk by USB, choose its COM port (ours showed up as COM15) at 115200, and work through these steps in order.

**Step 1 ⇒ Flash ArduPlane.** `Setup > Install Firmware > Plane`. When asked for the board, pick the Pixhawk1 entry. Wait for "Upload Done". We flashed ArduPlane V4.7.1.

**Step 2 ⇒ Accelerometer calibration.** `Setup > Mandatory Hardware > Accel Calibration`. Place the board in the six prompted positions (level, left, right, nose-down, nose-up, upside down) and hold each one still.

**Step 3 ⇒ Compass calibration.** `Setup > Mandatory Hardware > Compass`. Our board reported three compasses: the external IST8310 in the GPS module (I2C), the Pixhawk's internal one (I2C), and an LSM303D (SPI). You can calibrate the internal one on the bench straight away. The **external** compass only calibrates meaningfully when the Pixhawk and GPS module are mounted together and rotated through all orientations as one rigid unit. Do it after mounting. An uncalibrated compass is a common reason for pre-arm failures.

**Step 4 ⇒ Radio.** Turn the transmitter on, bind the receiver (hold the receiver's bind key while powering it, then use **System > RX Bind** on the FS-i6), and set the receiver to PPM output. Then `Setup > Mandatory Hardware > Radio Calibration`: move every stick and switch through its full range and click Done. All the green bars must move, including channel 3.

**Step 5 ⇒ Servo outputs.** `Setup > Optional Hardware > Servo Output`. Assign the functions in the table above and confirm the live Position values change as you move the sticks.

**Step 6 ⇒ Flight modes.** `Setup > Mandatory Hardware > Flight Modes`. See the next subsection; this step has a trap.

**Step 7 ⇒ Board orientation** (only if the Pixhawk is not mounted flat and forward). See below.

**Step 8 ⇒ Arming and safety.** Leave `ARMING_REQUIRE = 1`. Rudder arming should be enabled (`ARMING_RUDDER = 1`). If the hardware safety switch misbehaves, `BRD_SAFETY_DEFLT = 0` starts the board with safety off (older firmware calls this `BRD_SAFETYENABLE`). Treat that as a bench workaround, not a flight setting.

**Step 9 ⇒ Save your parameters.** `Config > Full Parameter List > Save to file`. Do it after every working milestone. We lost time when another team reflashed our board for a quadcopter and we had no saved parameter file to restore.

### The flight-mode switch trap

![Flight mode switch](images/04_flight_mode_switch.png)

*Figure 5: ArduPlane splits the 1000 to 2000 µs range into six fixed slots.*

We mapped channel 5 to a 3-position switch (`FLTMODE_CH = 5`): Manual, FBWA, Loiter. The thresholds are fixed in the ArduPilot source (RC_Channel.cpp): below 1231 µs is slot 1, up to 1360 is slot 2, up to 1490 is slot 3, up to 1620 is slot 4, up to 1749 is slot 5, and 1750 and above is slot 6. A typical 3-position switch sends about 1000, 1500 and 2000 µs, which lands on slots **1, 4 and 6**, and 1500 µs sits only 9 µs above the slot 3/4 boundary. Fill both slots of each pair:

```text
FLTMODE_CH   5
FLTMODE1     0     # Manual
FLTMODE2     0     # Manual
FLTMODE3     5     # FBWA
FLTMODE4     5     # FBWA
FLTMODE5     12    # Loiter
FLTMODE6     12    # Loiter
```

Mode numbers: 0 Manual, 5 FBWA, 10 Auto, 11 RTL, 12 Loiter. Read your own switch's real PWM values on the Radio Calibration screen, then flip the switch and confirm the right slot highlights in Mission Planner. A mode-switch mix-up was involved in our last crash; this check takes 30 seconds.

### Board orientation for a side-mounted Pixhawk

Ours was mounted on a fuselage side wall. The needed rotation (Roll 90°, Yaw 180°) is not in the `AHRS_ORIENTATION` dropdown, so use a custom rotation:

```text
AHRS_ORIENTATION  Custom1
CUST_ROT_ENABLE   1
CUST_ROT1_ROLL    90
CUST_ROT1_PITCH   0
CUST_ROT1_YAW     180
```

Write the parameters, **reboot**, and check that the artificial horizon moves the right way when you tip the real aircraft (nose up should show nose up).

### ESC calibration

Mission Planner's one-click **Calibrate ESCs** button is built for ArduCopter and fails on ArduPlane with `Please ensure your version is AC3.3+`. The manual method is:

1. **Remove the propeller.**
2. Unplug the battery. Put the throttle stick at full.
3. Plug the battery in. The ESC beeps to confirm it saw maximum.
4. Pull the throttle stick fully down. The ESC beeps again to confirm minimum.
5. Unplug and reconnect the battery normally.

> [!WARNING]
> While the Pixhawk is disarmed, ArduPlane holds the ESC signal at minimum no matter where the stick is, so full throttle never reaches the ESC and this method silently does nothing. The cleanest fix is to calibrate with the **ESC plugged straight into the receiver's throttle channel** (receiver temporarily in PWM output mode, propeller off), exactly as in the ESC's instruction sheet, and only then move it to MAIN OUT 3. Afterwards, with the propeller still off and the board armed, check that minimum throttle is a silent motor and full throttle is a full-speed motor.

### Control surface throws (not finished)

The Scout's recommended throw is about 12°. Servo Output has separate Min, Trim and Max fields that set the *output* range, independent of the radio-calibration *input* range. The method is to move the surface to 12° by hand, note the PWM that produces it, and write that into `SERVOx_MIN` / `SERVOx_MAX`. We did not get to this step before the aircraft was lost, so our servos ran with default ranges. Do this one.

## Assembly Steps

<!-- PHOTO: wing and fuselage panels cut out and folded -->

**Step 1 ⇒ Print the plan** at 100% scale, check the calibration square, and tape the tiles.

**Step 2 ⇒ Trace and cut.** Trace the parts onto the 5 mm Depron and cut with a sharp knife against a steel ruler. Replace the blade often; a dull one tears foam.

**Step 3 ⇒ Build the airframe** following the Flite Test build article: wings, fuselage, tail, hot glue for the joints. Add a carbon rod or bamboo skewer spar along the wing for stiffness.

**Step 4 ⇒ Print and fit the firewall.** Print the firewall from [`cad/rc-firewall (1).stl`](<cad/rc-firewall (1).stl>) with **low infill**, glue it to the nose with the hot glue gun and mount the motor on it. Ours broke in our first crash, which was a good outcome: it absorbed energy that would otherwise have gone into the motor and fuselage, so a firewall that gives way is doing its job.

**Step 5 ⇒ Install servos** with printed horns and bent-wire pushrods. Bending the rods correctly was the hardest part of the mounting; the printed horns are what let the rod connect properly at both ends. Centre each servo before connecting the pushrod, and check each surface moves freely through its full throw without binding.

**Step 6 ⇒ Mount the electronics.** Place the Pixhawk (side wall in our case, hence the custom orientation), the receiver and the ESC. Place the battery last: slide it forward and back until the aircraft balances at the CG (62 mm behind the wing leading edge), then fix it with double-sided tape and a strap.

**Step 7 ⇒ Expose the GPS.** The GPS needs a clear view of the sky, with its patch antenna facing up. Do not bury it inside the fuselage; ours was left exposed through a gap rather than enclosed.

**Step 8 ⇒ Close the hatch.** On our build the wing passes through the fuselage, so the underside is the only way into the electronics bay. We closed it with tape and zip ties. Finish all wiring and tests before you seal it.

**Step 9 ⇒ Finish the compass calibration** now that the Pixhawk and GPS are fixed together (see Step 3 of the software setup).

**Step 10 ⇒ Bench-check everything** with the propeller off, then run the [pre-flight checklist](#pre-flight-checklist).

## Mission Planning

*(Configured, not flown.)* The mission is described in Mission Planner's **Plan** tab and uploaded to the Pixhawk over USB.

![Mission profile](images/06_mission_profile.png)

*Figure 6: the mission we designed. Hand launch and climb under pilot control, then AUTO flies a waypoint loop with DO_JUMP and finishes with RTL.*

1. Open `Plan`, and set the default altitude (we used **100 m relative**, meaning above the launch point, not above sea level).
2. Click on the map to drop waypoints around the patrol perimeter. Each appears in the table below the map; check that every row's altitude frame is *Relative*.
3. To repeat the loop, add a `DO_JUMP` command at the end that jumps back to waypoint 1 with a repeat count equal to the number of rounds you want.
4. End the mission with `RETURN_TO_LAUNCH`.
5. Click **Write** to upload, then **Read** to confirm the aircraft really holds the mission you drew.
6. `WP_RADIUS` is how close the aircraft must come to a waypoint to count it as reached. It was 90 m for us. ArduPlane's navigation turns early based on speed and turn sharpness, so a large radius is safe, but on a tight perimeter you will want to reduce it.

Because we had no telemetry radio, we planned to judge mission progress by eye. A telemetry radio is the first upgrade we would add (see [Future Improvements](#future-improvements)).

## Pre-Flight Checklist

| # | Check | How |
|---|---|---|
| 1 | Propeller off for all bench work | Obvious, but check again |
| 2 | Pre-arm clean | Messages tab in Mission Planner shows no errors |
| 3 | GPS 3D fix | Fix Type 3D, satellites count healthy, outdoors |
| 4 | Compass calibrated with everything mounted | Done after final mounting |
| 5 | Radio calibrated | All bars move; channel 3 included |
| 6 | **Control directions by eye** | Pull back: elevator up. Roll right: right aileron up, left down. Yaw right: rudder right. |
| 7 | **Mode switch rehearsed** | Flip through all three positions; confirm Manual, FBWA, Loiter highlight correctly |
| 8 | Throttle responds only when armed | Prop off, arm, check motor follows stick, disarm |
| 9 | CG at 62 mm behind the wing leading edge | Balance on your fingertips |
| 10 | Battery strapped, hatch closed, GPS exposed | Visual check |
| 11 | Site is clear | Open field, no trees, **no power lines**, no people downwind |
| 12 | Parameters saved to a file | Full Parameter List > Save |

Practise on an RC simulator first. We used PicaSim, which is free. It is not optional: we skipped it before our first flight and crashed straight away, then spent time on it before the second.

## Optional: Raspberry Pi Camera Module

*(Bench-tested only. Not on the flown aircraft.)* The original goal included a camera that captures an image at each checkpoint so later rounds can be compared. We tested the Pi side and then dropped it from the flight scope. The notes are here in case you take it further.

**Hardware.** Raspberry Pi Zero 2 W with Camera Module 3 (IMX708). We ran it headless: flash Raspberry Pi OS with the Imager (set Wi-Fi and SSH in the Imager's advanced options), SSH in, and develop with VS Code Remote-SSH. A phone hotspot makes a convenient network in the field.

**Check the camera.**

```bash
rpicam-hello --list-cameras     # confirms the sensor is detected
rpicam-still -o test.jpg        # single frame
```

**Capture with fixed exposure.** Auto-exposure picks a long shutter in dim light, and on an aircraft that means motion blur. Turn it off and fix a short exposure:

```python
from picamera2 import Picamera2
import time

picam2 = Picamera2()
picam2.configure(picam2.create_still_configuration(main={"size": (2304, 1296)}))
# AE off, 2 ms exposure (about 1/500 s), raise gain to compensate for the dark frame
picam2.set_controls({"AeEnable": False, "ExposureTime": 2000, "AnalogueGain": 4.0})
picam2.start()
time.sleep(1)                 # let the controls settle
picam2.capture_file("frame.jpg")
picam2.stop()
```

**Live preview (MJPEG over plain HTTP).** A small Flask app is enough for a bench preview; nothing about it is secure, so keep it on your own hotspot.

```python
import io, time
from flask import Flask, Response
from picamera2 import Picamera2

app = Flask(__name__)
cam = Picamera2()
cam.configure(cam.create_video_configuration(main={"size": (1280, 720)}))
cam.start()

def frames():
    while True:
        buf = io.BytesIO()
        cam.capture_file(buf, format="jpeg")
        yield b"--frame\r\nContent-Type: image/jpeg\r\n\r\n" + buf.getvalue() + b"\r\n"
        time.sleep(0.05)

@app.route("/")
def stream():
    return Response(frames(), mimetype="multipart/x-mixed-replace; boundary=frame")

app.run(host="0.0.0.0", port=8000, threaded=True)
```

**Design sketch: GPS-triggered capture.** To take a picture at each checkpoint, the Pi would read position from the Pixhawk over a serial MAVLink link and capture when it is within a set distance of a stored coordinate. This was a design, not something wired into our build. On the Pixhawk, a TELEM port would be set to MAVLink 2 (for TELEM2: `SERIAL2_PROTOCOL = 2`, `SERIAL2_BAUD = 57`), and on the Pi:

```python
from pymavlink import mavutil

link = mavutil.mavlink_connection("/dev/serial0", baud=57600)
link.wait_heartbeat()
while True:
    msg = link.recv_match(type="GLOBAL_POSITION_INT", blocking=True)
    lat, lon = msg.lat / 1e7, msg.lon / 1e7   # degrees
    # compare (lat, lon) with the stored checkpoint list, then call capture_file()
```

Both devices use 3.3 V logic on the telemetry port, but confirm that on your own board before connecting them.

## Build Timeline

| Weeks | What happened |
|---|---|
| 1 to 3 | First airframe attempt from PVC "Sunboard". On weighing, the wings were far too heavy per area; we found the material error and redid the sizing. |
| 4 | Material hunt: Sunboard and Styrofoam rejected, Thermocol adopted. Built a DIY hot-wire cutter and finished the CAD template for a Clark-Y wing profile. Depron was unavailable locally. |
| 5 | Medical-store Thermocol turned out too thick; resizing it with the hot wire failed (scorched template, jagged cuts, snapped wire). Ordered genuine Depron and started electronics in parallel. |
| 6 | Depron arrived. We switched to the stock Flite Test Simple Scout. The body was built in the middle of Onam, in whatever hours the festival left us. |
| 7 | Flashed ArduPlane on the Pixhawk, calibrated the accelerometer and compass, connected the GPS, set up PPM from the receiver, and lost a lot of time to a Mission Planner connection failure. |
| 8 | Servos and ESC wired to the Pixhawk. Throttle output looked dead for most of the week; the cause was arming, not wiring. |
| 9 | Mounted all the electronics and set up the custom board orientation. Our first flight attempt crashed at once because the elevator direction was reversed and we had skipped the simulator. |
| 10 | Practised on the PicaSim simulator, corrected the elevator, and flew again. Two more crashes (a panicked bank near a power line, then a Loiter and throttle mix-up into a power line) ended the airframe. Then we documented the build. |

## Flight Log and Final Result

**What was validated on the bench**

| Item | Result |
|---|---|
| ArduPlane V4.7.1 on Pixhawk 2.4.8 | Flashed, board connects reliably after a full reflash |
| Accelerometer calibration | Complete |
| GPS | 3D fix achieved |
| Radio link (FS-i6 to FS-iA10B to Pixhawk, PPM) | Working, all channels live |
| Control-surface servos | Respond to the sticks, armed or not |
| Motor and ESC | Respond to throttle once armed |
| Static thrust check on the finished airframe | Armed, gave a good amount of thrust (qualitative, we did not measure it) |
| Custom board orientation | Configured for a side-mounted Pixhawk |
| 3-position flight-mode switch | Mapped on channel 5 |

**Flights**

We made three powered flights, all under manual control, and each one ended in a crash. The full account, with video, is in the repo's week 9 and week 10 logs.

| # | What happened | Cause | Damage |
|---|---|---|---|
| 1 | We went straight to the first flight right after the thrust test, without simulating and without checking the control response. Pushing the stick down should raise the elevator; ours was reversed. The moment we moved the stick in flight the aircraft reacted the wrong way and crashed. | Reversed elevator, no pre-flight direction check | Broken propeller, small cracks in the body, broken firewall |
| 2 | After simulator practice and a corrected elevator, it flew. It then seemed headed straight for a power line, the pilot panicked and banked hard left, and the aircraft went straight down. | Panic input near a power line | Heavy damage; taped back together |
| 3 | We moved to a bigger, open field and flew in Manual first. The aircraft climbed higher than expected, and while switching to FBWA the switch went one position too far into **Loiter**. At about the same moment the throttle was pulled down. It went into a power line. | Mode-switch overshoot into Loiter plus a throttle cut (hard to separate in hindsight) | Beyond repair |

We have no telemetry and no recorded data, so for flight 3 we cannot say how much was the mode change and how much was the throttle.

<!-- PHOTO: damaged airframe after the final crash -->

**Not finished**

- The autonomous waypoint mission was never flown.
- External-compass calibration with the Pixhawk and GPS rigidly mounted together was not completed.
- The 12° control-surface throw calibration was not done.
- The Raspberry Pi camera was bench-tested only.
- The hardware safety switch never behaved correctly.

## Challenges Faced

| Challenge | What happened | How we handled it |
|---|---|---|
| Wrong foam | PVC signage board instead of Depron. | Weighed our own wing, found the 8× error, and switched materials. |
| No Depron locally | Supply disruption meant a week's wait. | Ordered it, and used the week to start electronics in parallel. |
| Hot-wire cutting | No nichrome wire locally; gear-cable wire sagged, kinked and then snapped. | Abandoned Thermocol, cut Depron with a knife instead. |
| Mission Planner connection failure | The board dropped into bootloader mode ("Legacy FMU"). | COM port and peripheral checks, then a full reflash. Root cause never pinned down. |
| Throttle output frozen | Every channel moved except the motor. | It was disarmed. Arming fixed it. |
| Compass confusion | Three compasses on one board, only one calibratable on the bench. | Calibrated the internal one first; external after mounting. |
| Board reflashed by another team | Another team used our Pixhawk for a quadcopter. | Reflashed ArduPlane. The external compass stopped being detected and servo outputs went odd. Save a parameter file. |
| Aileron setup | Believed ArduPlane had an "Aileron2" function; it does not. | Both channels use Aileron; reverse one servo. |
| Crashes | Reversed elevator, a panic bank near a power line, then a Loiter and throttle mix-up into a power line. | Practised on a simulator and fixed the elevator after crash 1. The airframe did not survive crash 3. See Lessons below. |

**Lessons learned**

- Material sourcing is the biggest hidden time sink in a foam aircraft build.
- "Servo works, motor does not" is almost always arming, not wiring.
- Do not trust one-click tools blindly. Mission Planner's ESC calibration is a copter tool.
- Practise on a simulator before you fly anything you cannot afford to lose, and check every control direction on the bench. A reversed elevator ended our first flight within seconds.
- Our first flight was rushed because the thrust test excited us. Slow down at exactly that moment.
- Learn the stabilised modes early. We found FBWA only in week 10, and it might have saved the earlier flights.
- Rehearse the mode switch until you can do it without looking, and make sure every slot in the mode table is deliberately assigned.
- Scout the flying site for power lines before launch, not after.
- A broken firewall in a crash is often a good sign: it absorbed the impact.

## Troubleshooting

| Problem | Likely cause | What to do |
|---|---|---|
| Servos move but the motor does not respond | Vehicle is disarmed | Clear pre-arm errors, then arm with rudder right or Mission Planner Actions. Check the Messages tab. |
| `Calibrate ESCs` fails with "Please ensure your version is AC3.3+" | The button is for ArduCopter | Use the manual method, ideally with the ESC on the receiver. See above. |
| `PreArm: Waiting for RC` or Radio failsafe | Receiver unbound, wrong output mode, or wrong port | Re-bind, set PPM output, check the lead goes to RC IN. |
| Mission Planner will not connect; board shows "Legacy FMU" | Board is in bootloader mode | Check the COM port and USB data cable, unplug other peripherals, reflash the firmware. |
| Battery shows 0.00 V | No power module fitted | Expected. Add a power module if you want voltage and current. |
| External compass not detected after a reflash | Parameters wiped or connector loose | Check the I2C cable, re-seat it, and recalibrate. Restore a saved parameter file. |
| `AHRS_ORIENTATION` has no Roll 90 / Yaw 180 entry | Preset list is limited | Use Custom1 with the `CUST_ROT1_*` values above. |
| Both ailerons move the same direction | Both servos mounted the same way | Reverse one servo on Servo Output. |
| Elevator moves in Servo Output but the others do not | We saw this after the board was reflashed for another team; we never pinned down the root cause | Re-check every `SERVOx_FUNCTION` and `RCMAP_*`, redo radio calibration, and restore your saved parameter file. |
| Elevator works backwards | Servo direction reversed. This ended our first flight. | Check by eye on the bench before each flight and use the Reverse box. |
| Hardware safety switch does nothing | Wiring or switch fault | Bench workaround: `BRD_SAFETY_DEFLT = 0`. Do not rely on that as a final solution. |
| Hot-wire cut comes out jagged | Wire is kinked or sagging | Re-tension and hand-straighten the wire; cut slowly. |

## Future Improvements

- **Telemetry radio** so the mission can be monitored and modes changed from the ground. Check the legal band for your country.
- **Power module** for battery voltage and current, plus battery failsafe settings.
- **Radio failsafe.** The default long-failsafe action in ArduPlane is to continue; set `FS_LONG_ACTN = 1` so the aircraft returns home on signal loss, and confirm `THR_FAILSAFE` is on.
- **Finish calibration:** external compass with everything mounted, and servo throws to 12°.
- **Rehearse in simulation.** Fly the mission in ArduPilot's SITL simulator before real hardware.
- **Measure thrust and weigh the finished aircraft** to replace the plan's numbers with ours.
- **Reinstate the camera** with GPS-triggered capture and round-to-round image comparison.
- **Keep the mode-switch mapping simple.** Maybe fewer modes, with arming on a switch rather than a stick gesture.

## FAQ

**Why a Pixhawk and not a smaller flight controller?**
We wanted autonomous waypoints, a mature failsafe system and a real ground-station workflow. ArduPlane gives all three.

**Why PPM and not iBUS or SBUS?**
One signal wire carries all channels, the receiver supports it, and it is the least fussy to configure. Digital buses also work.

**Why FBWA instead of Manual for flying?**
FBWA limits the bank and pitch the aircraft can reach, which makes tight panic corrections much less likely to stall it. We recommend it as the default for a first-time pilot.

**Can I use a different Pixhawk or a clone?**
A Pixhawk 2.4.8 clone worked for us, though flashing and connection were fiddly. Check your board is a supported target for your ArduPlane version.

**Why no telemetry radio?**
It was not in the build. The cost was real: no live view of the aircraft in flight, and no data to analyse after the crashes.

**Can I use the Simple Storch instead?**
It is a bigger, heavier class (about 1005 g stock). It would need a bigger motor and battery.

**Is this safe to fly?**
Foam aircraft are not toys. Fly in an open area away from people, trees and power lines, check the local rules for unmanned aircraft in your country before flying, and be particularly careful with autonomous flights.

## Appendix: DIY Hot-Wire Foam Cutter

You do not need this if you use Depron. We built it for the Thermocol detour, so here is what we measured.

- **Wire.** Nichrome was not available locally, so we used gear-cable steel wire. It worked briefly but sagged, kinked and eventually snapped. Use proper nichrome if you can get it.
- **Resistance.** The cutting wire measured **4.57 Ω**.
- **Power.** On a bench supply at **16 V** it drew about **3.5 A** (16 V / 4.57 Ω), around 56 W, which was enough to cut. Bench-test the heat before touching foam.
- **Tension.** Keep the wire taut across a bow or frame. A sagging wire gives curved, jagged cuts.
- **Template.** We made a Clark-Y airfoil template in CAD for hot-wire cutting ([`cad/clarky_template_5mm_selftap (1).stl`](<cad/clarky_template_5mm_selftap (1).stl>)); it was never used for the final airframe. A balsa guide scorches if the hot wire dwells on it; use a material that does not burn.
- **Fumes.** Melting polystyrene gives off fumes. Work with ventilation.

## Repository and Credits

**Repository:** [github.com/BuilderinResidencyTinkerspace/WATCH_WING](https://github.com/BuilderinResidencyTinkerspace/WATCH_WING)

| Folder | Contents |
|---|---|
| `docs/` | Weekly build logs (a MkDocs site, see `mkdocs.yml`), with photos and flight videos |
| `cad/` | STL files: motor firewall, servo horns and firewall print batch, Clark-Y hot-wire template |
| `code/` | Scripts (the Pi camera snippets in this README are a starting point) |
| `images/` | Diagrams used in this README |

**Team:** Adriel Jacob and Vishakh, with thanks to our mentor Shan chettan and the Tinkerhack BIR coordinators at Tinkerspace, MEC.

## References

- [Flite Test Simple Scout plan](https://www.flitetest.com/articles/ft-simple-scout) and [build article](https://flitetest.com/articles/ft-simple-scout-build)
- [ArduPlane documentation](https://ardupilot.org/plane/)
- [Mission Planner](https://ardupilot.org/planner/)
- [ArduPlane: Arming Plane](https://ardupilot.org/plane/docs/arming-your-plane.html)
- [ArduPilot: RC output function mapping](https://ardupilot.org/plane/docs/common-rcoutput-mapping.html)
- [ArduPilot: RC transmitter flight mode configuration](https://ardupilot.org/plane/docs/common-rc-transmitter-flight-mode-configuration.html)
- [ArduPilot source code](https://github.com/ArduPilot/ardupilot) (the flight-mode PWM thresholds are in `libraries/RC_Channel/RC_Channel.cpp`)
- [PicaSim flight simulator](https://picasim.com)
