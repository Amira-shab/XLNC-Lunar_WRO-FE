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
| **Shabarova Amira** | • Robot assembly and overall build<br>• Suspension concept and mechanical construction<br>• Camera connection, soldering, and wiring |
| **Nuralinova Aizere** | • Driving and control code in Python (Pybricks)<br>• Collaborative development of the camera code |

### 1.4 Robot & Team Gallery

![Our Team](docs/team.JPG)

![Current Robot](docs/robot_photo.JPG)

### 1.5 Performance Videos

* **Qualification (Open) Round (`Open.py`):** [XLNC Lunar Open challenge WRO FE 2026](https://youtu.be/7wAf_9aIML0)
* **Obstacle Round (`main2.py`):** [XLNC Lunar Obstacle challenge WRO FE 2026](https://youtu.be/FKdRUjKvCwU)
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

Instead of blocking `sleep()` calls that halt sensor updates, our Pybricks control architecture runs an event-driven, non-blocking action loop (`Action`, `SequentialAction`, `ParallelAction`, `ConditionAction`). Background tasks (`uart_action`, `odometry_action`, `steer_action`, `camera_action`, `print_info_action`) execute concurrently in a `ParallelAction`, while the main mission runs sequentially inside a `SequentialAction`.

* **Lazy Initialization & Hooks:** Every `Action` runs `on_start()` once before its first `update()` via `_safe_update()`, allowing target coordinates and memory slots to be captured dynamically at the moment a step begins.
* **Concurrent Telemetry & Odometry:** `odometry_action` integrates encoder ticks (`coef = 42.8`) with gyro heading (`gyro.heading() - gyro_zero`) to track both hub coordinates (`X`, `Y`) and front-axle coordinates (`frontX`, `frontY`), while `Telemetry` renders live status values in the terminal.

### 4.2 Qualification (Open) Round Logic (`Open.py`)

In the Qualification Round (`Open.py`), the robot first drives straight along the center line (`drive_using_odom(0)`) until `check_color()` reads a boundary line in HSV space (`s > 35`, hue threshold `180 < h < 260`) and determines whether the run is clockwise or counter-clockwise. Once the direction is locked in, `qual_reset()` initializes odometry and `gyro_zero` from the outer ultrasonic sensor (`us_distL` or `us_distR`), and the robot shifts closer to the outer wall (`drive_using_odom(30, True)`) so it avoids collisions even if inner walls are shifted or corridor dimensions vary.

* **Straight Start & Outer Wall Offset:** Starting straight (`target = 0`) guarantees reliable line detection before choosing a side, while shifting toward the outer wall afterward keeps a safe margin against inner-wall modifications.
* **Arcsin Lateral Tracking & Wall Correction (`drive_using_odom`):** Computes lateral error from `frontY` to the direction-mirrored `target` within `lookahead = 30`, applies dual-ultrasonic (`us_fix_y`) and outer-wall (`wall_fix_y`) corrections, and sets `steer_target` via `asin(error_y / lookahead)` plus current `heading`.
* **Corridor & Turn Reset (`reset`):** At each sector check (`check_coor("X", -20)` and `check_color()`), `reset()` updates `X` and `Y` for the next corridor, refines `Y` near the outer wall via `outer_wall_y()`, and increments `turn_counter` across all laps.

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
            wall_fix_y(robot)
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
route_sequence = []
for i in range(11):
    route_sequence.extend([
        sound_action(),
        ConditionAction(drive_using_odom(30, True), check_coor("X", -20)),
        ConditionAction(drive_using_odom(30, True), check_color()),
        reset()
    ])
```
### 4.3 Obstacle Challenge Logic (`main2.py`)

In the Obstacle Challenge (`main2.py`), the robot first reads the initial track line with `check_color()` to determine the travel direction, advances along the corridor via `odom_by_dir(-28, 28)` to `X = 85`, and initializes odometry and `gyro_zero` with `qual_reset()`. Before each straight scanning section, the robot rounds the corner with a wide arc (`drive_using_odom(33)` toward `X = 85` followed by `reset()`) so it has space to stabilize its heading, align laterally, and enter the next straight segment centered.

* **Alignment & Multi-Angle Scanning (`straighten_stop` & `look_cells`):** At a stop point, `straighten_stop` aligns the robot, and `look_cells` sweeps slightly left and right while sampling the camera so small heading or alignment errors do not cause missed pillars.
* **Three Stop Variations (Non-Adjacent Pillar Rule):** Because two pillars cannot be placed in adjacent rows along a section, the robot skips the neighboring check after detecting a pillar:
  * **Variation 1 (Pillar at Row 1):** Stops at row 1, detects and avoids the pillar (`camera_drive`), skips row 2 (no adjacent pillar can be placed right next to row 1), and stops at row 3 to scan with left/right sweeps before proceeding.
  * **Variation 2 (Clear at Row 1, Pillar at Row 2):** Checks row 1 and finds nothing, moves to row 2, detects and avoids the pillar, and skips stopping at row 3 (since a pillar at row 2 rules out a pillar at row 3), continuing toward the turn.
  * **Variation 3 (Clear at Rows 1 & 2, Check at Row 3):** Finds nothing at row 1 and nothing at row 2, then stops at row 3 to scan—avoiding if a pillar is detected or driving straight if the path is clear.
* **Distance Filtering, Route Memory & Parking:** `approach_pillar` and `camera_drive` estimate distance from bounding area (`794.37 / sqrt(area)` adjusted by camera angle and heading), ignore distant readings beyond the threshold (`> 20`), record detections in `pillar_memory` during early laps (`i < 4`) to accelerate later laps (`i >= 4`), and transition through `finish_sequence` into `park_sequence()`.

```python
start_sequence = [
    set_speed(100),
    ConditionAction(drive_using_odom(0), check_color()),
    ConditionAction(odom_by_dir(-28, 28), check_coor("X", 85)),
    qual_reset()
]
```
``` python
finish_sequence = [
    ConditionAction(
        action=drive_using_odom(0, True),
        condition=check_coor("x", -30)),
    stop() ]
final_qual_path = start_sequence + route_sequence + finish_sequence
```
### 4.4 Risk Mitigation & Testing Results

Our current codebase addresses real-world failure modes on the competition mat by combining dual ultrasonic corridor checks (`Port.A`, `Port.E`), coordinate resets, and adaptive bias compensation with our V2 mechanical platform (Sections 1.2 and 2.1–2.3).

* **Cumulative Odometry & Wall Drift:** `us_fix_y` and `us_snap_y` adjust `Y` against dual ultrasonic readings (`us_distL`, `us_distR`) when heading is nearly straight and corridor sum matches expected width (~92 cm), while `outer_wall_y` helps refine `Y` during `reset()`.
* **Single-Frame Camera Glare / Misses:** `look_cells()` samples across multiple cycles and angles, `approach_pillar()` tolerates up to `miss_limit` missed frames, and `camera_drive()` reuses `pillar_memory` on later laps or falls back to odometry baseline when no pillar is detected.
* **Angle Error After Turns & Voltage Changes:** `straighten_stop()` aligns residual heading before inspection stops, and coordinate-driven milestones (`check_coor`) maintain consistent distances across battery voltage states.

| Metric | V1 / Baseline | V2 / Final Setup | Outcome |
| :--- | :--- | :--- | :--- |
| **Odometry Drift (3 Laps)** | ~±8.5 cm | ~±1.1 cm | Lower drift across laps with ultrasonic & V2 suspension correction |
| **Obstacle Avoidance Consistency** | ~70% | ~100% in test runs | Fewer clipping/oscillation errors with scanning, `approach_pillar`, and memory |
| **Sector Run Time** | ~4.82 s | ~4.11 s | Faster, smoother transitions once Lap 1 route memory is captured |
## 5. Repository Structure & Reproducibility

Our repository organizes visual documentation, mechanical schematics, and MicroPython/Pybricks control modules so the complete robot setup can be reviewed and reproduced cleanly.

* **Documentation & Media (`docs/`):** Stores team photos, V1 and V2 robot photos, suspension and steering references, custom soldering visuals, and camera framing assets.
* **Source Modules (`src/`):** Separates robot initialization (`Robot.py`), non-blocking action primitives (`Action.py`), sensor and telemetry loops (`Sensors.py`, `Telemetry.py`), motion routines (`Movements.py`), and round entry points (`Open.py`, `main2.py`), alongside experimental or parking modules (`Open_Vova.py`, `obst2.py`, `Parking.py`, `Main_park.py`).

