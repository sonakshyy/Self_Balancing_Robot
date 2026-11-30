# Self-Balancing Robot
<p align="center">
  <b>Exploring robotics through physics, sensors, embedded systems, and feedback control.</b>
</p>

---

## Overview

A self-balancing robot is a two-wheeled robotic system that continuously adjusts its motion to maintain an upright position. Unlike conventional wheeled robots, it is inherently unstable and requires constant sensing, computation, and corrective movement to remain balanced.

This project explores the engineering principles behind a self-balancing robot, from the physical mechanics of an inverted pendulum to inertial sensing, sensor fusion, and feedback control.

Built as a hands-on robotics project, it serves as an exploration of how physics, electronics, and control theory come together to create a dynamically stable system.

---

## The Robot

The prototype consists of a two-wheeled mechanical structure with onboard electronics and inertial sensing.

Its fundamental operation relies on detecting changes in orientation, processing sensor measurements, and generating corrective motor movements to counteract falling.

<p align="center">
  <img src="assets/images/prototype.jpeg" alt="Physical robot prototype" width="500"/>
</p>

---

## How It Works

A self-balancing robot behaves like an inverted pendulum. Its centre of mass lies above its wheel axis, making the upright position naturally unstable.

When the robot tilts, gravity produces a torque that encourages further falling. The robot counters this by moving its wheels in the direction required to bring its base beneath its centre of mass.

The process is continuous:

**Sense → Estimate → Calculate → Correct → Repeat**

1. **Sensing:** The inertial measurement unit detects acceleration and angular velocity.
2. **Orientation estimation:** Sensor measurements are used to estimate the robot's tilt.
3. **Error calculation:** The estimated orientation is compared with the desired upright position.
4. **Control:** A control algorithm determines the corrective response.
5. **Actuation:** The motors move the wheels to counteract the tilt.
6. **Feedback:** The sensors measure the resulting motion and the process repeats.

---

## Engineering Concepts

This project explores the following concepts in robotics and control engineering:

| Concept | Description |
|---|---|
| Inverted Pendulum | Understanding the instability of balancing a mass above a pivot |
| Newtonian Mechanics | Forces, acceleration, torque, and motion |
| Accelerometer | Measuring acceleration and estimating orientation using gravity |
| Gyroscope | Measuring angular velocity and tracking rotational motion |
| IMU | Combining accelerometer and gyroscope measurements |
| Sensor Fusion | Combining noisy measurements and integrating sensor data |
| Feedback Control | Continuously correcting deviations from a target state |
| PID Control | Proportional, integral, and derivative control |
| DC Motors | Converting electrical signals into mechanical motion |
| PWM | Controlling motor output using pulse-width modulation |
| Embedded Systems | Interfacing sensors, processing data, and controlling hardware |

---

## Technical Documentation

Detailed documentation exploring the physics and components behind the robot.

### Sensors

- [Accelerometer — Measuring Acceleration & Orientation](docs/accelerometer.md)  
  Explore MEMS sensing, proof mass mechanics, acceleration, gravity, tilt estimation, limitations, and calibration.

- [Gyroscope — Measuring Rotational Motion](docs/gyroscope.md)  
  Understand angular velocity, the Coriolis effect, MEMS gyroscope mechanics, integration, drift, and noise.

- [MPU6050 — The Inertial Measurement Unit](docs/MPU6050.md)  
  Explore the six-axis IMU architecture, internal components, registers, I²C communication, sensor fusion, and its role in robotics.

### Physics & Control

- [Working Principle of a Self-Balancing Robot](docs/working_principle.md)  
  Understand the inverted pendulum, gravitational torque, sensing, orientation estimation, feedback, motor correction, and the complete balancing loop.

- [Physics & Control Systems](docs/physics_and_control.md)  
  Explore the mathematical foundations of balancing, control theory, dynamic behaviour, and corrective mechanisms.

---

## Prototype Documentation

A look into the physical prototype and its assembly.

**Assembly footage:** [View Robot Assembly](assets/videos/robot%20assembly.mp4)

---

## Project Structure

```text
Self_Balancing_Robot/
│
├── README.md
│
├── assets/
│   ├── images/
│   │   └── prototype.jpeg
│   │
│   └── videos/
│       └── robot assembly.mp4
│
├── docs/
│   ├── MPU6050.md
│   ├── accelerometer.md
│   ├── gyroscope.md
│   ├── physics_and_control.md
│   └── working_principle.md
│
└── visualizer/
    └── (Interactive physics visualizer — planned)
```

---

## Interactive Physics Laboratory — Coming Soon

An interactive frontend experience designed to visually explain the physics and engineering behind the robot.

Planned visualizations include:

- An interactive inverted pendulum demonstrating instability and gravitational torque.
- A 3-axis accelerometer visualization showing how gravity changes with sensor orientation.
- An animated MEMS gyroscope explaining angular velocity and the Coriolis effect.
- Sensor fusion experiments comparing accelerometer noise and gyroscope drift.
- Interactive PID control experiments showing how controller parameters affect system response.
- Motor correction visualizations demonstrating how wheel movement stabilizes the robot.
- A complete visual representation of the feedback control loop.

The goal is to turn theoretical robotics concepts into interactive experiments that can be explored directly in a browser.

---

## Project Status

- [x] Physical prototype assembled
- [x] Initial project documentation
- [x] Accelerometer fundamentals
- [x] Gyroscope fundamentals
- [x] MPU6050 architecture
- [x] Working principle documentation
- [x] Physics and control documentation
- [ ] Interactive physics visualizer
- [ ] Detailed component-level visual simulations
- [ ] Further experimentation and development

---

## Learning Objectives

This project aims to develop a deeper understanding of:

- How inherently unstable systems can be stabilized.
- How inertial sensors measure physical motion.
- The limitations of individual sensors.
- How sensor fusion improves orientation estimation.
- How feedback control responds to disturbances.
- How theoretical mechanics translates into practical robotics.
- How embedded hardware interacts with real-time physical systems.

---

## Acknowledgements

Built as a hands-on learning and experimentation project through robotics, electronics, and engineering exploration.

Thanks to MakerSpace for guiding me with this project, it was super fun!
physics robotics visualizer for this project is on the way :)

---

<p align="center">
  <i>Understanding the physics. Exploring the control. Making machines balance.</i>
</p>
