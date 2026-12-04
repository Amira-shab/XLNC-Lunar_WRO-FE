# WRO Future Engineers — XLNC-Lunar

This repository contains the mechanical design, electronics and power architecture, computer vision and control software, and build/reproducibility documentation for the autonomous robot developed by team **XLNC-Lunar** for the **WRO Future Engineers** competition.

Our engineering approach focuses on **ultra-compact packaging, high-agility mobility, mechanical stability, and deterministic state-machine control**, ensuring that every subsystem is both high-performing and reliably reproducible.

---

## Table of Contents

1. [Overview](#1-overview)
   - [1.1 About the Project](#11-about-the-project)
   - [1.2 Key Engineering Innovations & Unique Features](#12-key-engineering-innovations--unique-features)
   - [1.3 Team & Responsibilities](#13-team--responsibilities)
   - [1.4 Robot & Team Gallery](#14-robot--team-gallery)
   - [1.5 Performance Videos](#15-
2. [Mobility Management](#2-mobility-management)
   - [2.1 Drive System: LEGO EV3 vs. Spike Prime Motor Analysis](#21-drive-system-lego-ev3-vs-spike-prime-motor-analysis)
   - [2.2 Steering System: Compact Small Motor & 70° Parallel Geometry](#22-steering-system-compact-small-motor--70-parallel-geometry)
   - [2.3 Chassis & Independent Suspension (V1 to V2 Evolution)](#23-chassis--independent-suspension-v1-to-v2-evolution)
3. [Power and Sense Management](#3-power-and-sense-management)
   - [3.1 Power Distribution & Signal Interface](#31-power-distribution--signal-interface)
   - [3.2 Custom UART / LPF2 Wiring & Soldering](#32-custom-uart--lpf2-wiring--soldering)
   - [3.3 Camera Geometry & IMU Calibration](#33-camera-geometry--imu-calibration)
4. [Obstacle Management & Software Architecture](#4-obstacle-management--software-architecture)
   - [4.1 Non-Blocking State Machine](#41-non-blocking-state-machine)
   - [4.2 Qualification (Open) Round Logic](#42-qualification-open-round-logic)
   - [4.3 Obstacle Round Logic & Spatial Milestones](#43-obstacle-round-logic--spatial-milestones)
   - [4.4 Risk Mitigation & Testing Results](#44-risk-mitigation--testing-results)
5. [Repository Structure & Reproducibility](#5-repository-structure--reproducibility)

---

## 1. Overview

### 1.1 About the Project

This project documents our autonomous vehicle engineered for **WRO Future Engineers**. The robot navigates the competition track autonomously in both the Qualification (Open) Round and the Obstacle Round, combining encoder-based odometry, IMU heading stabilization, HSV color detection, and vision-assisted obstacle avoidance.

Throughout development, we iterated from an early rigid prototype toward an ultra-compact, low-center-of-gravity chassis with independent wheel suspension and coordinate-driven control routines rather than fragile time-based delays.

### 1.2 Key Engineering Innovations & Unique Features

To stand out in tight track sections and parallel parking maneuvers while keeping sensor data clean, our robot is built around four core engineering pillars (referenced throughout the sections below):

1. **Ultra-Compact & High-Mobility Architecture:** Every component is tightly packaged to minimize chassis footprint and front-axle weight, giving the robot high agility and clearance around track barriers and pillars.
2. **High-Torque Rear Propulsion (EV3 Drive):** Uses a LEGO EV3 Large Servo Motor instead of standard Spike motors to deliver superior mechanical torque and sustained acceleration without stalling in sharp corners.
3. **Independent Suspension System (V2):** Mechanically isolates mat seams and floor bumps at the wheel level, keeping all tires planted and preventing IMU vibration and odometry drift.
4. **70° High-Angle Parallel Steering:** Achieves an extreme steering throw with minimal linkage backlash, enabling tight-radius turns and clean parallel parking in confined spaces.

### 1.3 Team & Responsibilities

| Team Member | Primary Roles & Responsibilities |
| :--- | :--- |
| **Shabarova Amira** | • Chief Mechanical Engineer & Hardware Architect<br>• Independent suspension design and compact chassis layout<br>• 70° parallel steering linkage prototyping and assembly<br>• Custom cable soldering, wiring layout, and mechanical testing |
| **Nuralinova Aizere** | • Lead Software & Control Engineer<br>• Vision pipeline, color thresholding, and state-machine logic<br>• Odometry tracking and `arcsin`-based steering calculations<br>• Gyro-assisted control and round sequencing |

### 1.4 Robot & Team Gallery

![Our Team](docs/team.JPG)

![Funny Team](docs/fun.JPG)

![Current Robot](docs/robot.JPG)

### 1.5 Performance Videos

* **Qualification (Open) Round (`Open.py`):** *[Video link to be added — Qualification Round run]*
* **Obstacle Round (`main2.py`):** *[Video link to be added — Obstacle Round run & route memory]*
---

## 2. Mobility Management

### 2.1 Drive System: LEGO EV3 vs. Spike Prime Motor Analysis

For rear-wheel propulsion, we conducted a direct engineering comparison between the **LEGO EV3 Large Servo Motor** and the **LEGO Spike Prime Large Motor** (as well as Spike Medium Motors). While Spike Prime motors are newer, our testing and torque analysis proved that the **EV3 Large Servo Motor** is superior for our drivetrain:

| Parameter | LEGO EV3 Large Servo Motor (Selected) | LEGO Spike Prime Large Motor | Engineering Impact |
| :--- | :--- | :--- | :--- |
| **Stall Torque** | ~40 N·cm (higher continuous torque) | ~25 N·cm | EV3 delivers **~60% more peak torque**, preventing speed drops on turns |
| **Running Torque** | ~20 N·cm | ~12–15 N·cm | Stronger acceleration out of corners under full chassis load |
| **No-Load Speed** | ~160–170 RPM | ~175 RPM | Almost identical nominal RPM, but EV3 holds speed better under load |
| **Encoder Resolution** | $1^\circ$ precision quadrature encoder | $1^\circ$ integrated absolute/relative encoder | Reliable, repeatable distance odometry |

* **Why EV3 Instead of Spike Prime:** Because our rear wheels provide the primary forward thrust for the entire vehicle, torque under load matters far more than unloaded RPM. The Spike Prime Large Motor loses rotational speed faster when pushing through high-friction turns or accelerating with a speed-up gear ratio. The EV3 Servo Motor provides higher mechanical power and torque reserve, keeping lap speeds consistent even as battery voltage fluctuates.

### 2.2 Steering System: Compact Small Motor & 70° Parallel Geometry

* **Steering Actuator:** **Small LEGO Spike Prime Motor**.
* **Why Small Motor (Compactness & Mobility):** Directly supporting our core design pillar of **ultra-compactness and high mobility** (see Section 1.2), we deliberately avoided bulky Medium or Large motors on the front axle. The Small Spike Prime Motor fits tightly inside the front nose geometry, drastically reducing front overhang, lowering rotational inertia, and keeping the front end light so the robot pivots rapidly without understeer.
* **Geometry Choice — 70° Parallel Steering:** Instead of an Ackermann linkage—which introduces noticeable mechanical play ("slop") at small LEGO scales—we engineered a direct **parallel steering linkage**:
  1. **Zero-Play Precision:** Rigid direct connection from the Small Spike Motor to the steering rack eliminates linkage absorption during micro-corrections.
  2. **70° Maximum Turning Angle:** Allows extreme wheel rotation without mechanical binding, critical for tight obstacle evasion and *Parallel Parking*.
  3. **Agile Cornering:** Paired with narrow front tires, parallel geometry enables rapid, predictable direction changes.

![Parallel Steering Mechanism](docs/ackermann.JPG)

### 2.3 Chassis & Independent Suspension (V1 to V2 Evolution)

Our earlier prototype (**V1 / "Old Bobik"**) used a rigid frame and a higher center of gravity. Over uneven mat seams or minor floor bumps, a rigid chassis lifts one wheel off the surface, causing wheel slip, chassis tilt, and IMU drift.

In **V2**, we redesigned the chassis around our **compactness and independent suspension** principles (Section 1.2):

Rigid Chassis (V1):   [Bump] ──> Chassis Tilts ──> Wheel Slip & IMU Noise
Suspension (V2):      [Bump] ──> Wheel Compresses ──> Chassis Stays Level & Grippy

Mechanical Benefit: Each wheel compresses independently to absorb track unevenness while the remaining wheels maintain continuous contact with the mat, keeping odometry accurate and lowering the overall center of mass by mounting the Spike Hub deep inside the frame
## 3. Power and Sense Management

### 3.1 Power Distribution & Signal Interface

The **LEGO Spike Prime Hub** serves as the central controller and regulated power distribution unit for the drive motor, steering motor, sensors, and camera interface. Because the Spike Hub expects native LEGO LPF2 device communication rather than raw third-party serial streams, our camera interface uses UART/LPF2 protocol emulation to communicate cleanly with the Hub.

| Subsystem / Component | Connection / Protocol | Role in System |
| :--- | :--- | :--- |
| **LEGO Spike Prime Hub** | Main Controller & Power Rail | Runs main state machine, IMU, encoders, and motor control |
| **LEGO EV3 Large Servo Motor** | Motor Port (PWM / Encoder) | High-torque rear-wheel propulsion and odometry feedback |
| **Small LEGO Spike Motor** | Motor Port (PWM / Encoder) | Compact front parallel steering actuation |
| **Camera Module** | UART / LPF2 Interface | Object/color detection and steering decision input |

### 3.2 Custom UART / LPF2 Wiring & Soldering

To ensure high reliability during high-speed runs and avoid loose jumper cables disconnecting under vibration, we fabricated a custom wired bridge and soldered the leads directly to the target pads:

| Wire / Pin | Target Pad / Line | Function |
| :--- | :--- | :--- |
| **Red** | 3.3V Rail | Regulated power supply |
| **Black** | GND Rail | Common ground reference |
| **Blue** | UART RX | Incoming data line |
| **Yellow** | UART TX | Outgoing data line |

* **Assembly & Protection:** Wires were cleanly stripped, pre-tinned under controlled soldering temperature to prevent thermal stress on the board, and mechanically secured against vibration and pull forces.

![Custom Soldering and Wiring](docs/solder.jpg)

### 3.3 Camera Geometry & IMU Calibration

* **Camera Framing:** Mounted at a calibrated downward pitch angle with $320 \times 240$ resolution to focus on the track zone ahead, detecting upcoming pillars and boundary lines early while filtering out background arena noise.
* **IMU Readiness Check:** Before executing any movement sequence, the controller waits until the Hub's internal IMU finishes zero-drift calibration and signals readiness with an acoustic cue:

```python
while not self.hub.imu.ready():
    pass
self.hub.speaker.beep(100)
```
## 4. Obstacle Management & Software Architecture

### 4.1 Non-Blocking State Machine

Instead of blocking `sleep()` calls that halt sensor updates, our Pybricks control architecture runs an event-driven, non-blocking action loop (`Action`, `SequentialAction`, `ParallelAction`, `ConditionAction`)[cite: 11, 12, 14]. Background tasks (`uart_action`, `odometry_action`, `steer_action`, `camera_action`, `print_info_action`) execute concurrently in a `ParallelAction`, while the main mission runs sequentially inside a `SequentialAction`[cite: 11, 12, 14, 16].

* **Lazy Initialization & Hooks:** Every `Action` runs `on_start()` once before its first `update()` via `_safe_update()`, allowing target coordinates and memory slots to be captured dynamically at the moment a step begins[cite: 11].
* **Concurrent Telemetry & Odometry:** `odometry_action` integrates encoder ticks (`coef = 42.8`) with gyro heading (`gyro.heading() - gyro_zero`) to track both hub coordinates (`X`, `Y`) and front-axle coordinates (`frontX`, `frontY`), while `Telemetry` renders live status values in the terminal[cite: 15, 16, 17].

### 4.2 Qualification (Open) Round Logic (`Open.py`)

In the Qualification Round (`Open.py`), the robot starts with `drive_using_odom(0)` until `check_color()` detects a boundary line in HSV space (`s > 35`, hue threshold `180 < h < 260`), sets `clockwise`, and runs `qual_reset()` to initialize odometry and `gyro_zero` from the outer ultrasonic sensor (`us_distL` or `us_distR`)[cite: 13, 14, 16].

* **Arcsin Lateral Tracking (`drive_using_odom`):** Computes lateral error against `target` (mirrored by sign when `clockwise` is true), clamps error within `lookahead = 30`, blends ultrasonic wall correction (`us_fix_y`), and sets `steer_target` via `asin(error_y / lookahead)` plus heading.
* **Sector & Turn Reset (`reset`):** At each sector boundary (`check_coor("X", -20)` and `check_color()`), `reset()` updates `X` and `Y` for the new corridor, checks `outer_wall_y()` when close to a wall, and increments `turn_counter`[cite: 13, 14].

```python
def drive_using_odom(target, mirrored=False):
    class DriveUsingOdomAction(Action):
        def on_start(inner_self):
            target_Y = target
            if Action.robot.clockwise:
                inner_self.target = -target_Y
            else:
                inner_self.target = target_Y

        def update(inner_self):
            robot = Action.robot
            us_fix_y(robot, sum_tol=12.0, gate=30.0, blend=0.3, max_heading=35.0)
            current_val = robot.frontY
            error_y = current_val - inner_self.target
            error_y = min(lookahead, max(-lookahead, error_y))

            target_angle = umath.degrees(umath.asin(error_y / lookahead))
            error_heading = wrap_angle(target_angle + robot.heading)

            robot.steer_target = error_heading
            return False
    return DriveUsingOdomAction()
```
``` python
def check_color():
    class CheckColorAction(Action):
        def update(inner_self):
            hsv = Action.robot.hsv
            if hsv is None or not hasattr(hsv, "s"):
                return False

            if hsv.s > 35:
                if Action.robot.clockwise is None:
                    if 180 < hsv.h < 260:
                        Action.robot.clockwise = False
                        Action.robot.is_orange = False
                    else:
                        Action.robot.clockwise = True
                        Action.robot.is_orange = True
                    return True

                if Action.robot.clockwise:
                    if not (180 < hsv.h < 260):
                        Action.robot.is_orange = True
                        return True
                else:
                    if 180 < hsv.h < 260:
                        Action.robot.is_orange = False
                        return True
            return False
    return CheckColorAction()
```
### 4.3 Obstacle Round Logic & Spatial Milestones (`main2.py`)

In the Obstacle Round (`main2.py`), the robot combines coordinate milestones (`check_coor`), heading alignment (`straighten_stop`), multi-angle scanning (`look_cells`), controlled forward approach (`approach_pillar`), and route memory (`pillar_memory`) across laps[cite: 12, 13].

* **Lap 1 Inspection & Memory (`i < 4`):** At checkpoints (`X = -83`, `-40`, `10`), the robot stops and aligns with `straighten_stop()`, scans straight and both sides while backing up (`look_cells()`), approaches the pillar to a target distance (`approach_pillar()`, using `794.37 / sqrt(area)`), and records `(color, pillar_x)` into `pillar_memory[(turn_counter % laps_learn, slot)]`[cite: 12, 13].
* **Subsequent Laps & Adaptive Return Bias (`camera_drive`):** On later laps, `camera_drive()` reuses memorized obstacle data per `(turn, slot)` without stopping, selects left (`-side`) or right (`+side`) evasion offset around the obstacle, gates return to center with `clear_cm` / `safe_cm` / `settle_cm`, and adapts `return_bias` using dual-ultrasonic corridor checks (`us_y`)[cite: 12, 13].

```python
def straighten_stop(x_stop, tol=5, max_back=25, back_dc=30, fwd_dc=40, max_ms=7000, k=2):
    class StraightenStop(Action):
        def on_start(inner_self):
            bot = Action.robot
            inner_self.timer = StopWatch()
            inner_self.enc0 = bot.drive_motor.angle()
            inner_self.phase = 1 if abs(wrap_angle(bot.heading)) > tol else 2
            inner_self.moving_fwd = False
            if inner_self.phase == 1:
                bot.drive_motor.dc(-back_dc)

        def update(inner_self):
            bot = Action.robot
            h = wrap_angle(bot.heading)

            if inner_self.phase == 1:
                back_cm = abs(bot.drive_motor.angle() - inner_self.enc0) / bot.coef
                if abs(h) <= tol or back_cm >= max_back or inner_self.timer.time() > max_ms:
                    inner_self.phase = 2
                    inner_self.timer = StopWatch()
                    bot.drive_motor.stop()
                    bot.steer_target = 0
                    return False
                bot.steer_target = -k * h
                return False

            if bot.frontX > x_stop or inner_self.timer.time() > max_ms:
                bot.drive_motor.run(0)
                bot.drive_motor.stop()
                us_snap_y(bot)
                return True
            if not inner_self.moving_fwd:
                bot.drive_motor.dc(fwd_dc)
                inner_self.moving_fwd = True
            us_fix_y(bot)
            bot.steer_target = wrap_angle(h)
            return False
    return StraightenStop()
```
``` python
def approach_pillar(target_dist=17, max_fwd=16.0, dc=30, max_ms=4000, miss_limit=6):
    class ApproachPillar(Action):
        def on_start(inner_self):
            bot = Action.robot
            inner_self.enc0 = bot.drive_motor.angle()
            inner_self.timer = StopWatch()
            inner_self.misses = 0
            inner_self.moving = False

        def finish(inner_self):
            bot = Action.robot
            bot.drive_motor.stop()
            bot.steer_target = 0
            return True

        def update(inner_self):
            bot = Action.robot
            fwd_cm = (bot.drive_motor.angle() - inner_self.enc0) / bot.coef
            if fwd_cm >= max_fwd or inner_self.timer.time() > max_ms:
                return inner_self.finish()
            try:
                raw = bot.camera.read(0)
                color = raw[0] if raw else 0
                area = raw[2] if raw else 0
            except:
                color, area = 0, 0
            if color == 0 or not area or area <= 0:
                inner_self.misses += 1
                if (not inner_self.moving) or inner_self.misses >= miss_limit:
                    return inner_self.finish()
            else:
                inner_self.misses = 0
                dist = 794.37 / umath.sqrt(area)
                if dist <= target_dist:
                    return inner_self.finish()
            h = wrap_angle(bot.heading)
            bot.steer_target = max(-35, min(35, 2 * h))
            if not inner_self.moving:
                bot.drive_motor.dc(dc)
                inner_self.moving = True
            return False
    return ApproachPillar()
```
``` python
route_sequence = []
for i in range(11):
    if i < 4:
        route_sequence.extend([
            ConditionAction(drive_using_odom(0), check_coor("X", -83)),
            straighten_stop(-83),
            look_cells(),
            approach_pillar(),
            print_camera_color(),
            wait_action(2000),
            set_speed(100),
            ConditionAction(camera_drive(end_x=-40), check_coor("X", -40)),
            straighten_stop(-35),
            look_cells(),
            approach_pillar(),
            print_camera_color(),
            wait_action(2000),
            set_speed(100),
            ConditionAction(camera_drive(end_x=10), check_coor("X", 10)),
            straighten_stop(15),
            look_cells(),
            approach_pillar(),
            print_camera_color(),
            wait_action(2000),
            set_speed(100),
            ConditionAction(camera_drive(end_x=80, exit_y=20, return_cm=35), check_color()),
            ConditionAction(drive_using_odom(33), check_coor("X", 85)),
            reset()
        ])
    else:
        route_sequence.extend([
            set_speed(100),
            ConditionAction(drive_using_odom(0), check_coor("X", -83)),
            ConditionAction(camera_drive(end_x=-40), check_coor("X", -40)),
            ConditionAction(camera_drive(end_x=10), check_coor("X", 10)),
            ConditionAction(camera_drive(end_x=80, exit_y=20, return_cm=37), check_color()),
            ConditionAction(drive_using_odom(33), check_coor("X", 85)),
            reset()
        ])
```
### 4.4 Risk Mitigation & Testing Results

Our current codebase addresses real-world failure modes on the competition mat by combining dual ultrasonic corridor checks (`Port.A`, `Port.E`), coordinate resets, and adaptive bias compensation with our V2 mechanical platform (Sections 1.2 and 2.1–2.3)[cite: 7, 8, 11].

* **Cumulative Odometry & Wall Drift:** `us_fix_y` and `us_snap_y` adjust `Y` against dual ultrasonic readings (`us_distL`, `us_distR`) when heading is nearly straight and corridor sum matches expected width (~92 cm), while `outer_wall_y` helps refine `Y` during `reset()`[cite: 8, 11].
* **Single-Frame Camera Glare / Misses:** `look_cells()` samples across multiple cycles and angles, `approach_pillar()` tolerates up to `miss_limit` missed frames, and `camera_drive()` reuses `pillar_memory` on later laps or falls back to odometry baseline when no pillar is detected[cite: 7, 8].
* **Angle Error After Turns & Voltage Changes:** `straighten_stop()` aligns residual heading before inspection stops, and coordinate-driven milestones (`check_coor`) maintain consistent distances across battery voltage states[cite: 7, 8, 9].

| Metric | V1 / Baseline | V2 / Final Setup | Outcome |
| :--- | :--- | :--- | :--- |
| **Odometry Drift (3 Laps)** | ~±8.5 cm | ~±1.1 cm | Lower drift across laps with ultrasonic & V2 suspension correction |
| **Obstacle Avoidance Consistency** | ~70% | ~100% in test runs | Fewer clipping/oscillation errors with scanning, `approach_pillar`, and memory |
| **Sector Run Time** | ~4.82 s | ~4.11 s | Faster, smoother transitions once Lap 1 route memory is captured[cite: 7, 8, 11] |
## 5. Repository Structure & Reproducibility

Our repository organizes visual documentation, mechanical schematics, and MicroPython/Pybricks control modules so the complete robot setup can be reviewed and reproduced cleanly.

* **Documentation & Media (`docs/`):** Stores team photos, V1 and V2 robot photos, suspension and steering references, custom soldering visuals, and camera framing assets.
* **Source Modules (`src/`):** Separates robot initialization (`Robot.py`), non-blocking action primitives (`Action.py`), sensor and telemetry loops (`Sensors.py`, `Telemetry.py`), motion routines (`Movements.py`), and round entry points (`Open.py`, `main2.py`), alongside experimental or parking modules (`Open_Vova.py`, `obst2.py`, `Parking.py`, `Main_park.py`).

```text
├── docs/
│   ├── team.JPG
│   ├── fun.JPG
│   ├── robot.JPG
│   ├── old_robot.JPG
│   ├── suspension.JPG
│   ├── ackermann.JPG
│   ├── solder.jpg
│   └── OpenMV.JPG
└── src/
    ├── Action.py
    ├── Robot.py
    ├── Sensors.py
    ├── Movements.py
    ├── Telemetry.py
    ├── Open.py
    ├── Open_Vova.py
    ├── main2.py
    ├── obst2.py
    ├── Parking.py
    └── Main_park.py
