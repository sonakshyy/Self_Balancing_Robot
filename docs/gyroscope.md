# Gyroscope
## Angular Velocity, Coriolis Effect, MEMS Sensing & Rotational Motion

> A gyroscope measures how quickly an object rotates around an axis. In robotics, it provides real-time information about rotational motion, allowing systems to detect changes in orientation and respond to instability.

---

## 1. Introduction

A **gyroscope** is a sensor used to measure angular velocity, also known as rotational rate, about one or more axes.

Unlike an accelerometer, which measures linear acceleration or specific force, a gyroscope measures the rate at which an object rotates.

Angular velocity describes the rate of change of angular displacement with respect to time:

\[
\omega=\frac{d\theta}{dt}
\]

Where:

- \(\omega\) = angular velocity
- \(\theta\) = angular displacement
- \(t\) = time

Gyroscope measurements are commonly expressed in:

- **Degrees per second (°/s or dps)**
- **Radians per second (rad/s)**

The relationship between these units is:

\[
180^\circ=\pi\text{ radians}
\]

Therefore:

\[
1^\circ/\text{s}=\frac{\pi}{180}\text{ rad/s}
\]

Gyroscopes are used in robotics, drones, smartphones, navigation systems, aircraft, gaming controllers, camera stabilization, and inertial measurement systems.

In a self-balancing robot, the gyroscope helps detect how quickly the robot is rotating as it tilts forward or backward. This is especially useful because the robot must respond to rotational movement before it falls too far from its upright position.

---

## 2. What Does a Gyroscope Actually Measure?

A gyroscope measures angular velocity around a specific axis.

For a three-axis gyroscope, the measurements are represented as:

\[
\boldsymbol{\omega}=
\begin{bmatrix}
\omega_x\\
\omega_y\\
\omega_z
\end{bmatrix}
\]

Where:

- \(\omega_x\) = rotational rate around the X-axis
- \(\omega_y\) = rotational rate around the Y-axis
- \(\omega_z\) = rotational rate around the Z-axis

### Example: Stationary Sensor

If the sensor is completely stationary, ideally:

\[
\omega_x=0,\qquad
\omega_y=0,\qquad
\omega_z=0
\]

In practice, a real gyroscope may produce small non-zero readings due to sensor bias, noise, and other imperfections.

### Example: Rotating Sensor

If the sensor rotates around its X-axis at \(90^\circ/\text{s}\), the gyroscope ideally measures:

\[
\omega_x=90^\circ/\text{s}
\]

The remaining axes ideally measure zero, assuming no simultaneous rotation around those axes.

The magnitude of the angular velocity vector is:

\[
|\boldsymbol{\omega}|=
\sqrt{\omega_x^2+\omega_y^2+\omega_z^2}
\]

This represents the magnitude of the rotational rate in three-dimensional space.

---

## 3. Angular Velocity vs. Angular Acceleration

These two concepts are often confused.

### Angular Velocity

Angular velocity measures how quickly angular position changes.

\[
\omega=\frac{d\theta}{dt}
\]

### Angular Acceleration

Angular acceleration measures how quickly angular velocity changes.

\[
\alpha=\frac{d\omega}{dt}
\]

The gyroscope directly measures angular velocity, **not angular acceleration**.

Angular acceleration can be estimated by calculating the change in angular velocity over time:

\[
\alpha\approx\frac{\omega_2-\omega_1}{\Delta t}
\]

Where:

- \(\omega_1\) = initial angular velocity
- \(\omega_2\) = final angular velocity
- \(\Delta t\) = time interval

---

## 4. The Physics Behind a Gyroscope

Traditional gyroscopes often use spinning rotors and the conservation of angular momentum.

However, modern miniature electronic gyroscopes, such as those found in smartphones and the MPU6050, generally use **MEMS (Micro-Electro-Mechanical Systems) vibratory gyroscope technology**.

Instead of a large rotating wheel, a MEMS gyroscope uses microscopic structures that vibrate.

When the sensor rotates while these structures are vibrating, the Coriolis effect causes a secondary motion. This motion can be detected and converted into an electrical signal proportional to angular velocity.

The fundamental principle is:

**Vibrating mass + angular rotation → Coriolis-induced motion → electrical measurement → angular velocity**

---

## 5. The Coriolis Effect

The Coriolis effect is the apparent deflection of moving objects observed within a rotating reference frame.

In a MEMS gyroscope, a small internal mass is intentionally kept in motion. When the sensor rotates, the moving mass experiences Coriolis acceleration perpendicular to both its motion and the angular rotation.

The Coriolis acceleration is represented by:

\[
\mathbf{a}_c=-2\boldsymbol{\Omega}\times\mathbf{v}
\]

The sign depends on the reference-frame convention.

Where:

- \(\mathbf{a}_c\) = Coriolis acceleration
- \(\boldsymbol{\Omega}\) = angular velocity vector
- \(\mathbf{v}\) = velocity of the moving mass within the rotating frame
- \(\times\) = vector cross product

The corresponding Coriolis force is:

\[
\mathbf{F}_c=m\mathbf{a}_c
\]

Therefore, the magnitude of the Coriolis force is:

\[
F_c=2m\Omega v\sin\gamma
\]

Where:

- \(m\) = mass of the vibrating element
- \(\Omega\) = angular velocity magnitude
- \(v\) = vibration velocity magnitude
- \(\gamma\) = angle between the velocity and angular velocity vectors

For perpendicular vectors:

\[
F_c=2m\Omega v
\]

This force produces a displacement in the gyroscope's sensing direction.

The sensor detects this displacement and converts it into a measurement of angular velocity.

---

## 6. MEMS Gyroscope Working Principle

MEMS gyroscopes are microscopic electromechanical devices manufactured using semiconductor fabrication techniques.

A typical vibratory MEMS gyroscope contains:

- A vibrating proof mass
- Drive-mode mechanical structures
- Sense-mode mechanical structures
- Suspension springs
- Capacitive sensing electrodes
- Electronic signal-conditioning circuitry

### 6.1 Drive Mode

The internal mass is intentionally driven into oscillation along a specific direction.

This oscillation is maintained by the sensor's internal electronics.

The vibrating mass has a known motion and velocity.

### 6.2 Angular Rotation

When the sensor rotates around its sensing axis, the vibrating mass experiences Coriolis acceleration.

This acceleration causes motion in a direction perpendicular to the original vibration.

### 6.3 Sense Mode

The gyroscope detects the secondary displacement caused by Coriolis acceleration.

The displacement is related to the angular velocity applied to the sensor.

### 6.4 Capacitive Detection

The movement of the internal mass changes the capacitance between the moving structure and fixed electrodes.

These capacitance changes are measured by the internal circuitry.

### 6.5 Signal Processing

The internal electronics:

1. Detect the capacitance variation.
2. Amplify the electrical signal.
3. Demodulate the sensed response.
4. Filter the signal.
5. Convert it into a digital angular velocity measurement.

The resulting digital output represents the rate of rotation around the sensing axis.

### MEMS Gyroscope Process

```text
       INTERNAL MASS
       Vibrates Continuously
               │
               ▼
       SENSOR ROTATION
               │
               ▼
      CORIOLIS ACCELERATION
               │
               ▼
       Secondary Motion
       of Vibrating Mass
               │
               ▼
      Capacitive Displacement
          Measurement
               │
               ▼
      Signal Amplification
        & Demodulation
               │
               ▼
        Digital Output
               │
               ▼
      Angular Velocity
        Measurement
```

---

## 7. Three-Axis Gyroscope

A three-axis gyroscope contains sensing structures that measure rotational movement around three perpendicular axes.

### X-axis Rotation

Rotation around the X-axis is commonly associated with roll, depending on the coordinate convention.

### Y-axis Rotation

Rotation around the Y-axis is commonly associated with pitch.

### Z-axis Rotation

Rotation around the Z-axis is commonly associated with yaw.

These terms depend on how the sensor is mounted and how the coordinate system is defined.

A three-axis gyroscope allows a device to track rotational movement in three-dimensional space.

For the self-balancing robot, the most relevant rotational axis is the one corresponding to forward and backward tilt. The exact sensor axis depends on how the MPU6050 is mounted on the chassis.

---

## 8. Angular Velocity and Angle Estimation

A gyroscope measures angular velocity, not the absolute angle.

To estimate angular displacement, the angular velocity must be integrated over time.

### Continuous Integration

\[
\theta(t)=\theta_0+\int_{0}^{t}\omega(\tau)\,d\tau
\]

Where:

- \(\theta(t)\) = estimated angle at time \(t\)
- \(\theta_0\) = initial angle
- \(\omega(\tau)\) = angular velocity over time

### Discrete Integration

In a microcontroller, sensor measurements are sampled at discrete time intervals.

A simple numerical integration method is:

\[
\theta_k=\theta_{k-1}+\omega_k\Delta t
\]

Where:

- \(\theta_k\) = current estimated angle
- \(\theta_{k-1}\) = previous estimated angle
- \(\omega_k\) = current angular velocity
- \(\Delta t\) = elapsed time between measurements

### Example

Suppose a gyroscope measures a constant angular velocity of:

\[
\omega=30^\circ/\text{s}
\]

for two seconds.

The estimated angular displacement is:

\[
\theta=\omega t
\]

\[
\theta=30\times2
\]

\[
\boxed{\theta=60^\circ}
\]

The sensor does not directly report \(60^\circ\). It reports the rotational rate, and the system calculates the angle by integrating the measurements over time.

---

## 9. Gyroscope Drift

One of the most important limitations of gyroscopes is **drift**.

A gyroscope may produce a small non-zero angular velocity even when the sensor is completely stationary.

This error is called gyroscope bias or zero-rate offset.

When the angular velocity is integrated to calculate angle, the bias accumulates over time.

### Mathematical Explanation

Suppose the measured angular velocity is:

\[
\omega_{\text{measured}}=
\omega_{\text{true}}+b
\]

Where:

- \(\omega_{\text{true}}\) = actual angular velocity
- \(b\) = gyroscope bias

The estimated angle becomes:

\[
\theta_{\text{estimated}}=
\int(\omega_{\text{true}}+b)\,dt
\]

Therefore:

\[
\theta_{\text{estimated}}=
\theta_{\text{true}}+bt
\]

The error increases with time.

### Example

Suppose a stationary gyroscope has a bias of:

\[
b=0.5^\circ/\text{s}
\]

After one minute:

\[
\text{Angle error}=0.5\times60
\]

\[
\boxed{30^\circ}
\]

The gyroscope may incorrectly estimate that the sensor rotated by \(30^\circ\), even though it remained stationary.

This phenomenon is called **drift caused by integration of bias**.

---

## 10. Gyroscope Noise and Other Limitations

### 10.1 Bias

A constant or slowly changing offset can cause accumulated angle error.

### 10.2 Noise

Random fluctuations in angular velocity measurements can introduce uncertainty into the estimated angle.

### 10.3 Drift

Integration causes small measurement errors to accumulate over time.

### 10.4 Temperature Sensitivity

Sensor bias and other parameters may vary with temperature.

### 10.5 Mechanical Vibration

Vibration can interfere with the sensor's internal vibrating structures and affect measurements.

### 10.6 Limited Measurement Range

If angular velocity exceeds the configured full-scale range, the measurement may saturate or clip.

### 10.7 Axis Misalignment

Incorrect sensor placement or coordinate interpretation may cause rotational measurements to be assigned to the wrong axis.

---

## 11. Gyroscope Calibration

Calibration helps reduce errors in angular velocity measurements.

A basic zero-rate calibration can be performed as follows:

1. Place the sensor on a stable surface.
2. Keep it completely stationary.
3. Allow the sensor to stabilize.
4. Collect multiple readings from all three gyroscope axes.
5. Calculate the average reading of each axis.
6. Treat these average values as estimated bias.
7. Subtract the estimated bias from future measurements.

### Bias Estimation

For \(N\) stationary samples:

\[
b=\frac{1}{N}\sum_{i=1}^{N}\omega_i
\]

The corrected angular velocity is:

\[
\omega_{\text{corrected}}=
\omega_{\text{measured}}-b
\]

This reduces the effects of zero-rate offset.

Calibration does not eliminate every error. Noise, temperature variation, scale-factor error, and time-dependent drift may remain.

---

## 12. Gyroscope Filtering

Gyroscope data can be filtered to reduce noise.

A simple low-pass filter can be represented as:

\[
y_k=\alpha y_{k-1}+(1-\alpha)x_k
\]

Where:

- \(x_k\) = current sensor reading
- \(y_k\) = filtered output
- \(\alpha\) = smoothing coefficient

A larger \(\alpha\) generally produces smoother output but slower response.

A smaller \(\alpha\) generally provides faster response but less smoothing.

Filtering must be carefully selected for balancing robots because excessive delay can affect the controller's ability to respond to rapid tilting.

---

## 13. Role of the Gyroscope in a Self-Balancing Robot

The self-balancing robot is a dynamically unstable system.

Even a small angular displacement can cause the robot to begin falling if no corrective action occurs.

The gyroscope detects the rate at which the robot rotates.

This allows the controller to distinguish between:

- A robot that is tilted but not rotating rapidly.
- A robot that is actively falling.
- A robot rotating rapidly toward or away from its upright position.
- A robot undergoing a sudden disturbance.

### Example: Forward Fall

When the robot begins tilting forward:

1. Its angular velocity around the relevant axis changes.
2. The gyroscope detects the rotational rate.
3. The sensor sends angular velocity measurements to the controller.
4. The controller calculates the corrective motor response.
5. The wheels move to counteract the falling motion.
6. The robot attempts to recover equilibrium.

The gyroscope therefore contributes to the robot's ability to respond dynamically rather than relying only on a tilt estimate.

---

## 14. Accelerometer vs. Gyroscope — Why Both Are Necessary

The two sensors provide complementary information.

### Accelerometer

Provides a gravity-based orientation reference under suitable conditions.

It is useful for estimating the robot's tilt but may be affected by movement and vibration.

### Gyroscope

Provides angular velocity and responds well to rapid rotational changes.

However, integrating its measurements to estimate angle causes drift over time.

### Sensor Fusion

Combining the two allows the system to use the strengths of both sensors.

A gyroscope can provide smooth short-term rotational tracking, while the accelerometer can help correct long-term orientation drift.

This is commonly implemented using:

- Complementary filters
- Kalman filters
- Extended Kalman filters

The exact method depends on system complexity and requirements.

---

## 15. Complementary Filter Concept

A complementary filter combines accelerometer-derived angle and gyroscope-derived angle.

A simplified equation is:

\[
\theta=
\alpha(\theta_{\text{gyro}})
+(1-\alpha)(\theta_{\text{accel}})
\]

Where:

- \(\theta_{\text{gyro}}\) = angle estimated using gyroscope integration
- \(\theta_{\text{accel}}\) = angle estimated using accelerometer measurements
- \(\alpha\) = filter coefficient between 0 and 1

The gyroscope is given greater weight for short-term changes because it captures rotational motion smoothly.

The accelerometer is given weight to correct long-term drift because gravity provides a reference for inclination.

The result is a more stable orientation estimate than either sensor can provide independently.

---

## 16. Gyroscope in the MPU6050

The MPU6050 integrates a three-axis MEMS gyroscope.

Its gyroscope supports four selectable measurement ranges:

| Full-scale range | Sensitivity |
|---|---:|
| ±250 °/s | 131 LSB/(°/s) |
| ±500 °/s | 65.5 LSB/(°/s) |
| ±1000 °/s | 32.8 LSB/(°/s) |
| ±2000 °/s | 16.4 LSB/(°/s) |

### Understanding Sensitivity

Sensitivity describes how many digital output counts correspond to a unit of angular velocity.

At a ±250 °/s range:

\[
131\ \text{LSB}/(^\circ/\text{s})
\]

This means an angular velocity of approximately \(1^\circ/\text{s}\) corresponds to approximately 131 digital counts.

At a wider measurement range, the number of digital counts per degree per second decreases.

### Converting Raw Gyroscope Data

At the ±250 °/s setting:

\[
\omega=
\frac{\text{Raw Reading}}{131}
\]

The result is expressed in degrees per second.

### Example

Suppose the raw X-axis gyroscope measurement is 6,550 at the ±250 °/s setting.

\[
\omega_x=\frac{6550}{131}
\]

\[
\boxed{\omega_x=50^\circ/\text{s}}
\]

The sensor is measuring a rotational rate of approximately \(50^\circ/\text{s}\) around its X-axis.

---

## 17. Applications of Gyroscopes

### Robotics

- Orientation tracking
- Dynamic stabilization
- Balance control
- Rotational motion detection

### Drones

- Flight stabilization
- Attitude control
- Detecting roll, pitch, and yaw rates

### Smartphones

- Motion tracking
- Gaming
- Rotation detection
- Camera stabilization

### Aerospace

- Attitude estimation
- Inertial navigation
- Aircraft stabilization

### Automotive Systems

- Vehicle rotation detection
- Electronic stability control
- Navigation and motion sensing

### Cameras

- Optical/electronic stabilization systems
- Detecting camera rotation
- Reducing motion blur

---

## 18. Key Takeaways

- A gyroscope measures angular velocity, not angular acceleration or absolute angle.
- Angular velocity is the rate of change of angular displacement.
- Modern MEMS gyroscopes use vibrating structures and the Coriolis effect.
- Sensor rotation causes Coriolis-induced motion in the internal vibrating mass.
- This motion is detected using sensing structures, often capacitive.
- Gyroscope measurements must be integrated over time to estimate angular displacement.
- Integration causes errors to accumulate, resulting in drift.
- Calibration helps reduce bias.
- In a self-balancing robot, the gyroscope detects rotational movement and helps the control system respond to falling motion.
- Combining gyroscope and accelerometer measurements improves orientation estimation.

---

## References

1. InvenSense — [MPU-6000/MPU-6050 Product Specification](https://hw101.tbs1.de/mpu6050/doc/mpu6050.pdf)
2. Analog Devices — [MEMS Gyroscope Technology & Coriolis Effect](https://www.analog.com/en/resources/analog-dialogue/articles/imems-angular-rate-sensing-gyroscope.html)
3. Analog Devices — [Accelerometer and Gyroscopes Sensors: Operation, Sensing, and Applications](https://www.analog.com/en/resources/technical-articles/accelerometer-and-gyroscopes-sensors-operation-sensing-and-applications.html)
4. NITI Aayog / Atal Innovation Mission — [ATL Drone Module](https://www.aim.gov.in/pdf/ATL_Drone_Module.pdf)
5. Sensors Journal — [Gyroscope Technology and Applications: A Review in the Industrial Perspective](https://pmc.ncbi.nlm.nih.gov/articles/PMC5677445/)
6. University of Lund — [Angular Motion Sensors and MPU6050](https://mechanics.ju.se/Mechatronics/I2CSensors.html)

---
