# Self-Balancing Robot
## Working Principle — Inverted Pendulum, IMU, Sensor Fusion & Closed-Loop Control

> **The robot isn't standing still to stay upright. It is continuously correcting itself to avoid falling.** Every tiny tilt triggers a chain of sensing, computation, and wheel movement that attempts to bring its centre of mass back over its base.

---

## 1. Introduction

A self-balancing robot is a mobile robotic system designed to maintain its upright position using continuous sensor feedback and corrective motor movement.

A typical two-wheeled self-balancing robot consists of:

- A mechanical chassis
- Two wheels
- Two motors
- A motor driver
- A microcontroller
- An inertial measurement unit (IMU), such as the MPU6050
- A battery and power system

Unlike a conventional four-wheeled robot, a two-wheeled balancing robot does not have a naturally stable upright configuration.

It must constantly measure its orientation, estimate how far it is from the desired position, calculate a correction, and move its wheels accordingly.

The entire system operates as a **closed-loop feedback control system**.

---

## 2. The Inverted Pendulum — The Physics Behind the Robot

The fundamental mechanical model of a self-balancing robot is an **inverted pendulum**.

A normal pendulum hangs below its pivot. Gravity naturally pulls it toward its lowest-energy position.

An inverted pendulum has its centre of mass above its pivot point. Gravity tends to move it away from the upright position.

### Normal Pendulum vs. Inverted Pendulum

```text
        NORMAL PENDULUM               INVERTED PENDULUM

             ●                              ●
             |                              |
             |                              |
             |                              |
             |                              |
            / \                            / \
           /   \                          /   \
          PIVOT                            PIVOT

      Naturally stable                Naturally unstable
```

In a normal pendulum, a small displacement creates a restoring tendency toward equilibrium.

In an inverted pendulum, a small displacement creates a tendency to fall farther away from equilibrium unless corrective action is applied.

The self-balancing robot solves this instability by moving its wheels beneath the body.

---

## 3. Why Does the Robot Fall?

Consider the robot standing upright.

Its centre of mass is positioned above the wheel axle. When the body tilts slightly, gravity creates a torque that tends to increase the tilt.

The gravitational torque can be represented approximately as:

\[
\tau_g=mgL\sin\theta
\]

Where:

- \(\tau_g\) = gravitational torque
- \(m\) = robot mass
- \(g\) = gravitational acceleration
- \(L\) = distance between the pivot and centre of mass
- \(\theta\) = angular displacement from upright

When the robot is perfectly upright:

\[
\theta=0
\]

Therefore:

\[
\tau_g=0
\]

However, this does not mean upright equilibrium is naturally stable.

If the robot is tilted slightly:

\[
\theta\neq0
\]

Gravity creates a torque that tends to increase the deviation.

This is why the robot cannot simply be placed upright and expected to remain there.

---

## 4. The Secret: Move the Base Under the Centre of Mass

The robot does not correct its balance by moving its upper body independently.

Instead, it moves its wheels.

Imagine holding a broom upright on your palm.

If the broom begins falling forward, you move your hand forward to keep it underneath the broom.

If it begins falling backward, you move your hand backward.

The robot performs a similar action using its wheels.

### Forward Tilt

When the robot leans forward, the wheels move forward to reposition the base beneath the falling centre of mass.

### Backward Tilt

When the robot leans backward, the wheels move backward to reposition the base.

This movement creates the corrective acceleration needed to reduce the body's angular deviation.

The robot is essentially chasing its own falling point.

---

## 5. Mechanical Structure of the Robot

The mechanical design directly influences the robot's balancing behavior.

### 5.1 Chassis

The chassis supports the electronics, motors, battery, sensor, and other components.

It must be rigid enough to prevent unwanted movement or vibration.

### 5.2 Wheels

The wheels provide the contact between the robot and the ground.

Their movement changes the position of the robot's base and enables balancing corrections.

### 5.3 Motors

The motors provide torque to rotate the wheels.

The controller determines how much torque or drive command is needed based on the robot's estimated state.

### 5.4 Centre of Gravity

The centre of gravity is the point at which the robot's mass can be considered concentrated for gravitational analysis.

Its position affects the robot's dynamics and response.

A higher centre of mass generally makes the robot fall more slowly for a given small angular displacement, which can provide more time for correction, but it also changes the mechanical demands and stability characteristics.

The battery placement, chassis geometry, and component distribution therefore influence the robot's balancing behavior.

### 5.5 Sensor Mounting

The MPU6050 must be mounted securely.

If the sensor moves independently of the chassis, the measurements may not accurately represent the robot's actual tilt.

Sensor alignment also determines which axis corresponds to the balancing motion.

---

## 6. The MPU6050 — The Robot's Inner Ear

The MPU6050 acts as the robot's inertial measurement unit.

It combines:

- A three-axis accelerometer
- A three-axis gyroscope

Together, these provide information about the robot's acceleration and rotational motion.

### Accelerometer

The accelerometer provides acceleration measurements along X, Y, and Z.

When the robot is stationary or experiencing relatively small dynamic acceleration, the gravity vector can be used to estimate its inclination.

It helps determine:

> "Which direction is vertical relative to my current orientation?"

### Gyroscope

The gyroscope measures angular velocity around X, Y, and Z.

It helps determine:

> "How quickly am I rotating, and am I falling faster?"

The gyroscope is especially useful for detecting rapid changes in tilt.

Neither sensor is perfect on its own, which is why sensor fusion is important.

---

## 7. Step One — Detecting the Tilt

When the robot tilts, the MPU6050's measurements change.

Suppose the robot begins leaning forward.

The accelerometer detects a change in gravity's projection across its axes.

The gyroscope detects rotational movement around the relevant axis.

The microcontroller reads these measurements and uses them to estimate the robot's inclination.

### Example

The desired upright angle is:

\[
\theta_{\text{target}}=0^\circ
\]

Suppose the estimated robot angle becomes:

\[
\theta_{\text{measured}}=+8^\circ
\]

The robot is now approximately eight degrees away from its reference position.

The controller must calculate how to correct this deviation.

The sign convention depends on sensor mounting and software configuration.

---

## 8. Step Two — Sensor Fusion

The accelerometer and gyroscope have different strengths.

| Accelerometer | Gyroscope |
|---|---|
| Uses gravity as a reference | Measures angular velocity |
| Can estimate tilt | Tracks rapid rotational changes |
| Sensitive to movement and vibration | Accumulated angle drifts over time |
| Useful for long-term correction | Useful for short-term motion tracking |

A complementary filter combines their measurements.

### Gyroscope-Based Angle Estimate

The gyroscope measures angular velocity.

The angle is estimated through integration:

\[
\theta_{\text{gyro}}=
\theta_{t-1}+\omega\Delta t
\]

### Accelerometer-Based Angle Estimate

A tilt angle can be calculated from acceleration components.

For a suitable axis convention:

\[
\theta_{\text{acc}}=
\operatorname{atan2}(a_x,a_z)
\]

The precise formula and signs depend on how the sensor is mounted.

### Complementary Filter

The estimates can be combined:

\[
\boxed{
\theta_t=
\alpha(\theta_{t-1}+\omega_t\Delta t)
+(1-\alpha)\theta_{\text{acc}}
}
\]

Where:

- \(\theta_t\) = estimated tilt
- \(\omega_t\) = gyroscope angular velocity
- \(\Delta t\) = sampling interval
- \(\alpha\) = filter coefficient

The gyroscope provides fast tracking, while the accelerometer helps correct long-term drift.

### Sensor Fusion Flow

```text
       ACCELEROMETER
       ─────────────
       Gravity-Based
       Tilt Estimate
             │
             ▼
        ┌───────────┐
        │           │
        │ COMPLEMENTARY
        │   FILTER  │
        │           │
        └───────────┘
             ▲
             │
       GYROSCOPE
       ─────────
       Angular Rate
       Integration
             │
             ▼
       FUSED TILT ANGLE
```

The output is a more reliable estimate of the robot's inclination.

---

## 9. Step Three — Calculate the Error

The robot needs a target angle.

For a basic self-balancing robot, the target is approximately the upright position.

\[
\theta_{\text{target}}=0^\circ
\]

The controller compares the target with the measured angle.

The error is:

\[
e(t)=\theta_{\text{target}}-\theta_{\text{measured}}
\]

For example:

\[
e(t)=0^\circ-8^\circ
\]

\[
e(t)=-8^\circ
\]

The controller uses this error to determine the direction and magnitude of corrective action.

The sign of the error and resulting motor direction depend on the coordinate system, motor wiring, and controller convention.

---

## 10. Step Four — PID Control

A common control algorithm used in self-balancing robots is the PID controller.

PID stands for:

- **P — Proportional**
- **I — Integral**
- **D — Derivative**

It calculates a control output based on the current error, accumulated error, and rate of change of error.

The general equation is:

\[
u(t)=K_pe(t)+K_i\int e(t)\,dt+K_d\frac{de(t)}{dt}
\]

Where:

- \(u(t)\) = controller output
- \(e(t)\) = balance error
- \(K_p\) = proportional gain
- \(K_i\) = integral gain
- \(K_d\) = derivative gain

The controller converts the error into a corrective motor command.

### 10.1 Proportional Term — P

The proportional term responds to the current tilt error.

\[
P=K_pe(t)
\]

A larger tilt generally produces a larger corrective command.

If the robot tilts significantly, the proportional term increases the motor response.

### 10.2 Integral Term — I

The integral term accumulates error over time.

\[
I=K_i\int e(t)\,dt
\]

It helps correct persistent errors.

For example, if the robot consistently leans slightly because of uneven weight distribution, the integral term may help compensate.

However, excessive integral action can cause instability or integral windup.

### 10.3 Derivative Term — D

The derivative term responds to the rate at which the error changes.

\[
D=K_d\frac{de(t)}{dt}
\]

It helps damp oscillations and reduce overshoot.

Gyroscope angular velocity is often used as a practical estimate of the rate of change of tilt, depending on the controller's implementation.

### PID Controller

```text
            ANGLE ERROR
                 │
       ┌─────────┼─────────┐
       │         │         │
       ▼         ▼         ▼
       P         I         D
  Proportional Integral Derivative
       │         │         │
       └─────────┼─────────┘
                 │
                 ▼
          CONTROL OUTPUT
                 │
                 ▼
          MOTOR COMMAND
```

The PID controller's job is to calculate how the motors should respond to the measured deviation from the balance point.

The exact algorithm used in your original robot is not confirmed because we don't have its source code.

---

## 11. Step Five — Motor Driver

The microcontroller cannot directly supply the current required by DC motors.

A motor driver acts as an interface between the controller's low-power signals and the motors' higher-current requirements.

A typical dual H-bridge motor driver allows the microcontroller to control:

- Motor direction
- Motor speed
- Motor braking, depending on the driver
- PWM-based power control

The controller produces a command that the motor driver converts into electrical control of the motors.

### Direction

The direction of motor rotation determines whether the wheels move forward or backward.

### Speed

The motor speed can be controlled through Pulse Width Modulation (PWM).

PWM changes the proportion of time that the motor receives an active voltage signal.

The duty cycle is:

\[
D=\frac{T_{\text{ON}}}{T}\times100\%
\]

Where:

- \(T_{\text{ON}}\) = active signal duration
- \(T\) = total signal period

A higher duty cycle generally provides greater average voltage to the motor, subject to the motor driver and power supply.

---

## 12. Step Six — Corrective Wheel Movement

Now the system acts.

### Robot Tilts Forward

```text
       ROBOT LEANS FORWARD

               /
              /
             /
            ●  Centre of Mass
           /
          /
      ────O────
       WHEELS

       Corrective Action:
       Move wheels forward
```

The controller commands the wheels to move in the direction needed to catch the body's falling motion.

### Robot Tilts Backward

```text
       ROBOT LEANS BACKWARD

          \
           \
            \
             ● Centre of Mass
              \
               \
          ────O────
            WHEELS

       Corrective Action:
       Move wheels backward
```

The wheels reposition the base beneath the centre of mass.

The robot attempts to reduce the angular deviation and return toward the upright reference position.

The actual motor direction must be configured correctly. Reversing the motor direction or control sign can cause the robot to accelerate its fall instead of correcting it.

---

## 13. The Complete Feedback Loop

The balancing process is continuous.

The robot does not sense once, correct once, and stop.

It repeatedly measures its state and updates its motor commands.

### Complete System

```mermaid
flowchart TD
    A["Robot Body Tilts"] --> B["MPU6050"]
    B --> C["Accelerometer Data"]
    B --> D["Gyroscope Data"]
    C --> E["Sensor Fusion"]
    D --> E
    E --> F["Estimated Tilt Angle"]
    F --> G["Compare with 0° Setpoint"]
    G --> H["Calculate Error"]
    H --> I["PID Controller"]
    I --> J["Motor Driver"]
    J --> K["Left & Right Motors"]
    K --> L["Wheel Movement"]
    L --> M["Corrective Body Motion"]
    M --> A
```

### The cycle

1. The robot tilts.
2. The MPU6050 measures motion.
3. The microcontroller reads the sensor data.
4. Sensor fusion estimates the tilt.
5. The controller calculates the error.
6. The PID controller calculates a correction.
7. The motor driver receives the command.
8. The motors move the wheels.
9. The robot's body motion changes.
10. The sensor measures the new state.
11. The loop repeats.

This is the fundamental principle of **closed-loop control**.

---

## 14. Why the Loop Must Be Fast

The robot is dynamically unstable.

If the controller takes too long to measure the tilt, calculate a correction, and move the wheels, the robot may fall before the corrective action takes effect.

The control loop therefore needs:

- Fast sensor sampling
- Consistent timing
- Reliable angle estimation
- Low processing delay
- Responsive motors
- Proper controller tuning

A controller that reacts too slowly may fail to recover.

A controller that reacts too aggressively may oscillate around the balance point.

The goal is to maintain a response that is both fast and stable.

---

## 15. Dynamic Equilibrium

A self-balancing robot does not necessarily remain perfectly motionless.

Its wheels may continuously move slightly forward and backward as the controller corrects small disturbances.

The robot maintains balance through **dynamic equilibrium**.

This means the robot is continuously adjusting its motion to keep the body near the desired upright state.

The balance point is not maintained through passive stability.

It is maintained through active control.

### Static Balance vs. Dynamic Balance

| Static balance | Dynamic balance |
|---|---|
| Maintained without continuous corrective action | Requires continuous corrective action |
| Stable equilibrium naturally restores the object | System actively corrects deviations |
| Example: a box resting on a wide base | Example: a two-wheeled self-balancing robot |

The robot is therefore a dynamic system that must continuously manage its instability.

---

## 16. Important Physical Precautions

Mechanical construction affects sensor accuracy and control performance.

### Secure Components

All components must be firmly fixed.

Loose electronics can shift the centre of mass or introduce additional vibration.

### Sensor Calibration

The IMU must be calibrated correctly before operation.

The robot's upright position should correspond to the intended reference orientation.

### Wheel Alignment

The wheels must be properly aligned and balanced.

Misalignment can cause unwanted movement, wobbling, and asymmetric corrections.

### Centre of Gravity

The battery and heavy components should be positioned carefully.

A low centre of gravity can affect the robot's mechanical behavior, while the overall centre-of-mass location also influences the inverted-pendulum dynamics and control response.

### Wire Management

Loose wires must be secured.

Wires that pull, tangle, or interfere with wheel movement can destabilize the robot.

### Structural Rigidity

The chassis should remain rigid enough that the sensor accurately tracks the body's motion.

Excessive flexing or vibration can affect the measurements and balancing response.

---

## 17. Common Failure Modes

| Symptom | Possible Explanation |
|---|---|
| Falls immediately | Incorrect motor direction, sensor axis/sign, calibration, or control logic |
| Oscillates rapidly | Excessive controller gain, noisy readings, or mechanical vibration |
| Slowly drifts in one direction | Bias, incorrect balance reference, asymmetry, or persistent control error |
| Does not react quickly | Slow control loop, filtering delay, insufficient motor response |
| Wheels spin but robot falls | Incorrect corrective direction, poor angle estimate, inadequate torque |
| Balance changes after repositioning battery | Centre of mass and dynamics changed |
| Sensor readings are inconsistent | Loose mounting, wiring, noise, or calibration issue |
| Robot balances briefly but then falls | Insufficient tuning, disturbances, timing, power, or motor limitations |

Troubleshooting requires examining the entire sensing-control-actuation chain rather than assuming that every fall is a PID problem.

---

## 18. The Entire Robot in One Diagram

```text
                 ┌──────────────────────┐
                 │    ROBOT TILTS       │
                 │  Forward / Backward  │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      MPU6050         │
                 │  Accelerometer +     │
                 │     Gyroscope        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │    MICROCONTROLLER   │
                 │  Sensor Processing  │
                 │  Tilt Estimation    │
                 │  Error Calculation │
                 │  PID Controller    │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │     MOTOR DRIVER     │
                 │  Direction + PWM    │
                 └──────────┬───────────┘
                            │
                  ┌─────────┴─────────┐
                  ▼                   ▼
           ┌────────────┐      ┌────────────┐
           │ LEFT MOTOR │      │ RIGHT MOTOR│
           └──────┬─────┘      └──────┬─────┘
                  │                   │
                  ▼                   ▼
           ┌──────────────────────────────┐
           │           WHEELS            │
           │    Corrective Movement      │
           └──────────────┬───────────────┘
                          │
                          ▼
                 ┌──────────────────────┐
                 │   ROBOT RECOVERS     │
                 │  Toward Upright      │
                 └──────────┬───────────┘
                            │
                            └─────── FEEDBACK ────────►
```

---

## 19. Conclusion

A self-balancing robot is a practical demonstration of the interaction between mechanics, electronics, sensing, mathematics, and control theory.

Its body behaves like an inverted pendulum, an inherently unstable mechanical system.

The MPU6050 provides the motion measurements required to estimate orientation.

The accelerometer provides a gravity-based reference, while the gyroscope measures rotational velocity.

Sensor fusion combines these measurements into a more reliable estimate of tilt.

The controller compares the estimated tilt with the upright reference and calculates a corrective action.

The motor driver converts the control command into electrical signals that drive the wheels.

The wheels move the base beneath the robot's centre of mass, counteracting the tendency to fall.

This process repeats continuously, allowing the robot to maintain dynamic balance.

### The Core Idea

**Sense → Estimate → Calculate → Act → Correct → Repeat**

A self-balancing robot is not balanced because it has perfect mechanics.

It is balanced because it continuously senses its instability and actively corrects it.

---

## References & Further Reading

1. [Design of Two-Wheeled Self-Balancing Robot Based on Sensor Fusion Algorithm — International Journal of Advanced Robotics Systems](https://www.jstage.jst.go.jp/article/ijat/8/2/8_216/_article/-char/en)
2. [Self-Balancing Robot — Cornell University ECE](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2015/dc686_nn233_hz263/final_project_webpage_v2/dc686_nn233_hz263/)
3. [Self-Balancing Robot: PID and Sensor Fusion — Engineering Reference](https://mechatronics.engineering.nyu.edu/pdf/sbr.pdf)
4. [MPU6050 — Product Specification](https://eeshop.unl.edu/pdf/MPU-6050_DataSheet_V3%204-1.pdf)
5. [Two-Wheeled Self-Balancing Robot — Physics and Control](https://github.com/hamz0640/Two-Wheeled-Self-Balancing-Robot/)

---