# Accelerometer
## Principles, MEMS Technology, Gravity-Based Tilt Estimation & Robotics Applications

> An accelerometer is an inertial sensor that measures acceleration along one or more axes. In robotics, its measurements help determine how a system is moving, tilting, vibrating, or responding to external forces.

---

## 1. Introduction

An **accelerometer** is an electromechanical sensor designed to measure acceleration. Acceleration is the rate of change of velocity with respect to time.

\[
a=\frac{dv}{dt}
\]

It is commonly expressed in:

- **m/s²** — SI unit of acceleration
- **g** — acceleration relative to Earth's gravitational acceleration

One standard gravitational acceleration is approximately:

\[
1g = 9.80665\ \text{m/s}^2
\]

Accelerometers are widely used in smartphones, drones, robotic systems, automotive safety systems, wearable devices, navigation equipment, and industrial monitoring.

In a self-balancing robot, the accelerometer plays an important role in estimating the robot's inclination relative to the upright position. It helps the control system identify whether the chassis is tilting forward, backward, or sideways.

---

## 2. What Does an Accelerometer Actually Measure?

Although accelerometers are commonly described as devices that measure acceleration, their physical sensing mechanism detects the effect of acceleration on an internal proof mass.

This is closely related to **specific force**: the acceleration experienced relative to free fall.

An accelerometer can detect:

- Linear acceleration
- Deceleration
- Vibrations
- Shocks and impacts
- Changes in orientation relative to gravity
- Static inclination under suitable conditions

### Example: A stationary accelerometer

Imagine an accelerometer resting on a horizontal table.

Although the device is stationary and its velocity is zero, the accelerometer does not necessarily report zero on all axes.

It typically measures approximately:

\[
a_x=0,\qquad a_y=0,\qquad a_z=+1g
\]

assuming the sensor's Z-axis points upward and the sensor uses the convention in which the support force is sensed as positive.

The reason is that the table prevents the sensor from falling under gravity. The accelerometer detects the support force associated with this non-free-fall condition.

### Example: Free fall

If an accelerometer and its proof mass fall freely together under gravity, the sensor experiences approximately zero specific force.

Therefore, it may report approximately:

\[
a_x=0,\qquad a_y=0,\qquad a_z=0
\]

This is why an accelerometer in free fall can register near zero despite the object physically accelerating downward at approximately \(9.81\,\text{m/s}^2\) relative to the ground.

---

## 3. Working Principle of a MEMS Accelerometer

Most modern compact accelerometers are built using **MEMS — Micro-Electro-Mechanical Systems** technology.

MEMS combines extremely small mechanical structures with integrated electronics, fabricated using semiconductor manufacturing techniques.

Inside a MEMS accelerometer is a microscopic structure containing:

- A movable proof mass
- Suspension springs
- Fixed sensing electrodes
- Capacitive sensing structures
- Signal-conditioning electronics

### 3.1 Proof Mass

The proof mass is a small internal mass suspended within the sensor.

When the sensor undergoes acceleration, the proof mass experiences inertial effects and moves relative to the sensor's housing.

This movement is extremely small, often microscopic.

### 3.2 Suspension Springs

The proof mass is attached through microscopic springs.

These springs resist displacement and provide a restoring force that attempts to bring the mass back toward its equilibrium position.

The system can be approximated using the spring-mass relationship:

\[
F=-kx
\]

Where:

- \(F\) = restoring force
- \(k\) = spring stiffness
- \(x\) = displacement from equilibrium

The proof mass moves in response to acceleration, while the suspension structure resists the movement.

### 3.3 Capacitive Sensing

A common MEMS sensing technique is differential capacitive sensing.

The movable proof mass and fixed electrodes form capacitors. When the proof mass moves, the distances between the electrodes change, causing the capacitance to change.

The capacitance of a simplified parallel-plate capacitor is:

\[
C=\frac{\varepsilon A}{d}
\]

Where:

- \(C\) = capacitance
- \(\varepsilon\) = permittivity of the dielectric
- \(A\) = effective plate area
- \(d\) = separation between plates

When acceleration causes the proof mass to move:

- One capacitance may increase.
- Another capacitance may decrease.
- The differential capacitance changes.
- Internal electronics detect and process this change.
- The sensor converts it into a corresponding acceleration measurement.

### MEMS Sensing Process

```text
External Acceleration
        │
        ▼
 Inertial Force on
    Proof Mass
        │
        ▼
 Microscopic Mass
    Displacement
        │
        ▼
 Change in Capacitive
    Electrode Gaps
        │
        ▼
 Differential Capacitive
    Measurement
        │
        ▼
 Signal Conditioning
        │
        ▼
 Analog-to-Digital
     Conversion
        │
        ▼
 Digital Acceleration
       Output
```

The fundamental sensing mechanism is mechanical displacement converted into an electrical measurement.

---

## 4. Newtonian Mechanics Behind Accelerometers

The behavior of the proof mass can be described using Newton's Second Law:

\[
F=ma
\]

For a simplified spring-mass system subjected to acceleration:

\[
ma=-kx
\]

Therefore:

\[
x=-\frac{ma}{k}
\]

This shows that, under the simplified static model, the displacement of the proof mass is proportional to the acceleration applied to the system.

The sensor's electronic circuitry measures the displacement and converts it into a calibrated acceleration value.

Real MEMS accelerometers involve damping, electrical sensing, dynamic response, nonlinearities, and additional circuitry, so this equation is a simplified physical model rather than a complete sensor model.

---

## 5. Three-Axis Accelerometers

A three-axis accelerometer measures acceleration along three mutually perpendicular axes.

These axes are generally designated:

- X-axis
- Y-axis
- Z-axis

The sensor can therefore represent acceleration as a vector:

\[
\mathbf{a}=
\begin{bmatrix}
a_x\\
a_y\\
a_z
\end{bmatrix}
\]

Each axis independently measures the acceleration component along its sensing direction.

The combined vector provides information about the direction and magnitude of the acceleration experienced by the sensor.

### Why Three Axes Matter

A single-axis accelerometer can only measure acceleration along one direction.

A two-axis accelerometer can measure acceleration in a plane.

A three-axis accelerometer can capture acceleration in three-dimensional space, making it suitable for systems that can tilt or move in multiple directions.

For a self-balancing robot, the three-axis measurements allow the system to identify how gravity is distributed across the sensor axes as the robot changes orientation.

---

## 6. Understanding the Gravity Vector

Gravity is particularly important because its magnitude and direction provide a reference for estimating inclination.

Near Earth's surface, gravitational acceleration is approximately:

\[
g=9.81\ \text{m/s}^2
\]

When the accelerometer is stationary, the gravity-related measurement appears distributed across the sensor's axes according to its orientation.

### Upright Sensor Orientation

Assume:

- The sensor is stationary.
- Its Z-axis points vertically upward.
- Its X and Y axes lie horizontally.

The approximate readings are:

\[
a_x=0,\qquad a_y=0,\qquad a_z=1g
\]

### Sensor Tilted

When the sensor is tilted, gravity's projection changes across the axes.

For a simplified rotation about the X-axis:

\[
a_y=g\sin\theta
\]

\[
a_z=g\cos\theta
\]

The exact signs depend on sensor orientation and axis conventions.

The important principle is that the accelerometer detects the components of the gravity-related vector along its own axes.

---

## 7. Accelerometer-Based Tilt Estimation

An accelerometer can be used to estimate tilt when gravity is the dominant acceleration acting on the sensor.

This technique is commonly used in:

- Electronic inclinometers
- Smartphone screen rotation
- Robotics
- Camera stabilization
- Equipment orientation monitoring
- Industrial tilt detection

### 7.1 Roll

Roll describes rotation around the X-axis.

A commonly used three-axis calculation is:

\[
\phi=\operatorname{atan2}(a_y,a_z)
\]

Where:

- \(\phi\) = roll angle
- \(a_y\) = measured acceleration along Y
- \(a_z\) = measured acceleration along Z

### 7.2 Pitch

Pitch describes rotation around the Y-axis.

One commonly used convention is:

\[
\theta=
\operatorname{atan2}
\left(
-a_x,\sqrt{a_y^2+a_z^2}
\right)
\]

Where:

- \(\theta\) = pitch angle
- \(a_x,a_y,a_z\) = measured acceleration components

Different coordinate systems and sensor mounting orientations may produce different signs or axis assignments.

Therefore, the formula must match the sensor's actual coordinate system.

### 7.3 Example: Tilt of 30 Degrees

Assume the sensor is stationary and tilted by \(30^\circ\) around one axis.

The gravity components along the relevant axes are:

\[
a_y=g\sin(30^\circ)
\]

\[
a_z=g\cos(30^\circ)
\]

Using:

\[
\sin(30^\circ)=0.5
\]

\[
\cos(30^\circ)\approx0.866
\]

The approximate readings become:

\[
a_y=0.5g
\]

\[
a_z=0.866g
\]

In SI units:

\[
a_y\approx4.90\ \text{m/s}^2
\]

\[
a_z\approx8.50\ \text{m/s}^2
\]

The angle can then be recovered:

\[
\theta=
\operatorname{atan2}(0.5g,0.866g)
\]

\[
\theta\approx30^\circ
\]

This demonstrates how an accelerometer can estimate inclination using the distribution of gravity across its axes.

---

## 8. Acceleration Magnitude

The magnitude of the three-dimensional acceleration vector can be calculated as:

\[
|\mathbf{a}|=
\sqrt{a_x^2+a_y^2+a_z^2}
\]

When the sensor is stationary, the magnitude is approximately \(1g\), assuming the readings are gravity-dominated.

During movement, the magnitude may deviate from \(1g\) because additional acceleration is present.

For example:

- A stationary sensor: approximately \(1g\)
- A sensor experiencing strong additional acceleration: potentially greater than \(1g\)
- A sensor in free fall: approximately \(0g\) specific force

Acceleration magnitude is useful for detecting movement, impacts, and deviations from a gravity-dominated state, but it does not by itself identify the direction of motion.

---

## 9. Static Acceleration vs. Dynamic Acceleration

One of the most important limitations of accelerometer-based tilt estimation is the distinction between static and dynamic acceleration.

### Static Conditions

When the sensor is stationary or moving slowly enough that additional acceleration is negligible, gravity provides a reliable reference.

The accelerometer can estimate orientation by examining gravity's projections onto its axes.

### Dynamic Conditions

When the sensor accelerates, the accelerometer measures the combination of gravity-related specific force and motion-related acceleration.

The measured vector may no longer represent gravity alone.

For example, if a robot accelerates forward, the accelerometer may interpret some of that motion-related acceleration as a change in tilt.

This can create an incorrect inclination estimate.

### Why This Matters in a Self-Balancing Robot

A balancing robot is constantly moving its wheels to correct its position.

These corrections create linear acceleration.

Therefore, the accelerometer alone cannot always distinguish between:

- The robot actually tilting.
- The robot accelerating without tilting.
- The robot experiencing vibrations.
- The robot responding to wheel movement.

This is one of the reasons an accelerometer is commonly combined with a gyroscope.

---

## 10. Limitations of Accelerometers

Although accelerometers are useful, their measurements are affected by several practical factors.

### 10.1 Noise

Electrical and mechanical noise can cause fluctuations in measured acceleration.

These fluctuations may create small variations in calculated tilt angles.

### 10.2 Bias / Offset

A sensor may report a non-zero acceleration even when the true acceleration along an axis is zero.

This systematic error is known as bias or offset.

### 10.3 Scale-Factor Error

The sensor may produce readings that are slightly higher or lower than the actual acceleration.

This affects the accuracy of acceleration measurements and tilt estimation.

### 10.4 Vibration

Mechanical vibration can introduce rapid changes in acceleration.

In a robot, motor vibration can affect sensor measurements and make the estimated angle unstable.

### 10.5 Dynamic Acceleration

Accelerometers cannot inherently distinguish gravity from additional acceleration.

Motion can therefore corrupt gravity-based tilt calculations.

### 10.6 Axis Misalignment

If the sensor is not mounted correctly relative to the robot's chassis, its measurements may not align with the intended robot coordinate system.

This can cause incorrect tilt estimation or incorrect control responses.

---

## 11. Calibration

Calibration is the process of determining and correcting sensor measurement errors to improve accuracy.

A basic accelerometer calibration may involve estimating:

- Zero offset / bias
- Scale-factor errors
- Axis alignment
- Sensor orientation
- Measurement consistency

### Practical Calibration Procedure

1. Place the sensor on a stable, flat surface.
2. Keep the sensor stationary during measurement.
3. Collect multiple readings from all three axes.
4. Average the readings to reduce random noise.
5. Identify the expected gravity component based on the sensor orientation.
6. Estimate offsets and verify axis signs.
7. Repeat measurements in different orientations if performing a more complete calibration.

### Calibration in the Self-Balancing Robot

The robot requires a clearly defined upright reference position.

If the robot's physical upright position does not correspond to the expected sensor reference, the control system may continuously attempt to correct an incorrect angle.

Therefore, calibration is essential for establishing the correct reference orientation before balancing.

---

## 12. Sampling and Filtering

Accelerometer measurements are often collected repeatedly at a fixed sampling frequency.

The sampling frequency determines how many measurements are taken per second.

For example:

- 10 Hz → 10 samples per second
- 50 Hz → 50 samples per second
- 100 Hz → 100 samples per second
- 500 Hz → 500 samples per second

The sampling rate must be selected based on the dynamics of the system and the sensor's bandwidth.

### Low-Pass Filtering

A low-pass filter can reduce high-frequency noise and vibration.

A simple moving-average filter is:

\[
a_{\text{filtered}}[n]=
\frac{1}{N}
\sum_{i=0}^{N-1}a[n-i]
\]

Where:

- \(N\) = number of samples in the averaging window
- \(a[n]\) = current acceleration sample
- \(a_{\text{filtered}}[n]\) = filtered acceleration

Increasing the averaging window can reduce noise but also increase delay.

In a self-balancing robot, excessive filtering delay can be harmful because the robot must react quickly to changes in orientation.

---

## 13. Accelerometer vs. Gyroscope

An accelerometer measures acceleration, while a gyroscope measures angular velocity.

| Property | Accelerometer | Gyroscope |
|---|---|---|
| Measures | Linear acceleration / specific force | Angular velocity |
| Units | m/s² or g | °/s or rad/s |
| Detects gravity | Yes, under appropriate conditions | No |
| Tilt estimation | Gravity-based estimate | Integrating angular rate |
| Noise characteristics | Can be noisy during movement | Often smooth over short periods |
| Main limitation | Dynamic acceleration affects tilt estimate | Integration drift |
| Role in balancing | Provides gravity-based orientation reference | Tracks rapid rotational changes |

The two sensors complement each other, which is why the MPU6050 combines them into one motion-sensing module.

---

## 14. Role of the Accelerometer in a Self-Balancing Robot

The accelerometer contributes to the robot's understanding of its physical orientation.

The robot's control system needs to know whether the chassis is upright, tilting forward, tilting backward, or experiencing movement that may affect stability.

The accelerometer provides measurements that can be used to estimate inclination relative to gravity.

### Conceptual Balancing Sequence

```text
Robot Upright
      │
      ▼
Robot Begins Tilting
      │
      ▼
Gravity Components Change
Across Sensor Axes
      │
      ▼
Accelerometer Measurements
      │
      ▼
Tilt Estimation
      │
      ▼
Controller Determines
Corrective Response
      │
      ▼
Motor Movement
      │
      ▼
Robot Attempts to
Recover Upright Position
```

The accelerometer is not responsible for directly moving the robot.

It provides sensor data to the controller, which determines the required motor response.

---

## 15. Accelerometer in the MPU6050

The MPU6050 contains a three-axis accelerometer alongside a three-axis gyroscope.

Its accelerometer supports four selectable measurement ranges:

| Full-scale range | Sensitivity |
|---|---:|
| ±2 g | 16,384 LSB/g |
| ±4 g | 8,192 LSB/g |
| ±8 g | 4,096 LSB/g |
| ±16 g | 2,048 LSB/g |

**LSB/g** represents the number of digital output counts corresponding to one gravitational acceleration.

At the ±2 g range, the sensor provides greater resolution for smaller accelerations compared with the ±16 g range.

At a larger range, the sensor can measure larger accelerations before saturating, but the resolution per unit acceleration decreases.

### Converting Raw Data to Acceleration

At the ±2 g setting:

\[
a_{\text{g}}=\frac{\text{Raw Reading}}{16384}
\]

To convert the reading into SI units:

\[
a_{\text{SI}}=
\frac{\text{Raw Reading}}{16384}
\times9.80665
\]

For example, if the raw Z-axis reading is 16,384 at the ±2 g setting:

\[
a_z=\frac{16384}{16384}=1g
\]

\[
a_z\approx9.80665\ \text{m/s}^2
\]

This conversion allows the microcontroller to interpret the sensor's digital measurements in physical units.

---

## 16. Applications of Accelerometers

Accelerometers are used in a wide range of technologies.

### Robotics
- Tilt estimation
- Motion detection
- Dynamic stabilization
- Vibration monitoring
- Navigation systems

### Smartphones
- Screen orientation
- Step detection
- Motion gestures
- Fall detection

### Automotive Systems
- Crash detection
- Airbag systems
- Vehicle motion monitoring
- Stability-control systems

### Aerospace
- Inertial navigation
- Flight-control systems
- Structural vibration monitoring

### Industrial Systems
- Machinery vibration analysis
- Equipment condition monitoring
- Shock detection
- Orientation monitoring

---

## 17. Key Takeaways

- An accelerometer measures acceleration along one or more axes through an inertial sensing mechanism.
- Modern MEMS accelerometers use microscopic proof masses and sensing structures.
- Acceleration causes displacement of the proof mass, which is converted into an electrical measurement.
- Three-axis accelerometers measure acceleration along X, Y, and Z.
- Gravity provides a reference for estimating tilt when additional acceleration is sufficiently small.
- Accelerometer-based tilt estimation is affected by noise, vibration, bias, and dynamic motion.
- Calibration is essential for establishing reliable sensor measurements.
- In a self-balancing robot, the accelerometer helps estimate the chassis's orientation.
- Combining accelerometer data with gyroscope data can improve orientation estimation.

---

## References

1. Analog Devices — [Accelerometer and Gyroscopes Sensors: Operation, Sensing, and Applications](https://www.analog.com/en/resources/technical-articles/accelerometer-and-gyroscopes-sensors-operation-sensing-and-applications.html)
2. Analog Devices — [Using an Accelerometer for Inclination Sensing](https://www.analog.com/en/resources/app-notes/an-1057.html)
3. STMicroelectronics — [Tilt Measurement Using a Low-g 3-Axis Accelerometer](https://www.st.com/resource/en/application_note/an4509-tilt-measurement-using-a-lowg-3axis-accelerometer-stmicroelectronics.pdf)
4. NXP — [Tilt Sensing Using Linear Accelerometers](https://www.nxp.com/docs/en/application-note/AN3461.pdf)
5. University of Massachusetts Makerspace — [MPU-6050: How to Measure Tilt and Rotation](https://make.cs.umass.edu/uc/mpu6050.html)

---
