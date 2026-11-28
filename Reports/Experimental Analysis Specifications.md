




# Experimental Analysis

## Introduction

&nbsp; &nbsp; &nbsp; &nbsp; The Electronic Acoustic Gathering and Logging Equipment (EAGLE) project was developed to improve the efficiency of acoustic data collection in stadiums and performance venues. The original design consisted of an autonomous drone capable of collecting and transmitting acoustic data while navigating predefined measurement locations. During development, the measurement strategy shifted toward landing at each location before collecting acoustic data. This approach is intended to eliminate propeller-generated noise during measurements by stopping the motors and to reduce the need for onboard digital filtering. Consequently, positional accuracy became a more important aspect of the final design.

&nbsp; &nbsp; &nbsp; &nbsp; A second design change affected navigation. During flight testing, the Holybro M8N GPS module (u-blox NEO-M8N) reported position changes of 2–6 m while the aircraft was stationary, which is far larger than the ±0.5 m waypoint requirement. The final configuration therefore navigates using a MicoAir MTF-01P sensor, which combines a downward optical-flow camera with a downward rangefinder. The ArduPilot EKF uses optical flow for horizontal velocity and the rangefinder as its primary height source. GPS is retained only as an independent speed check that commands a landing if the flow-based estimate disagrees with it. The MTF-01P replaced the Holybro H-Flow specified in the detailed design, and the flight controller is a Pixhawk 2.4.8 running ArduCopter 4.7.1. Flight tests were commanded from a laptop through custom Python scripts (pymavlink) over a Holybro SiK 915 MHz telemetry radio. The same commands, parameters and safety rules were then carried into the EAGLENest software on the handheld controller.

&nbsp; &nbsp; &nbsp; &nbsp; The experimental analysis consists of five experiments and two supporting evaluations, each traced to a requirement from the conceptual or detailed design:

- **E1 – Autonomous position accuracy:** landing error after commanded point-to-point flights, before and after recalibration of the optical-flow scale.
- **E2 – Position hold, optical flow versus GPS:** horizontal stability while hovering under each navigation source.
- **E3 – LiDAR obstacle detection:** directional correctness and detection performance of the RPLIDAR C1.
- **E4 – Frame vibration and durability:** onboard vibration levels across all logged flights and structural survival of repeated tip-overs.
- **E5 – Acoustic acquisition and propeller noise:** wireless audio acquisition into Smaart and characterization of propulsion noise.
- **Supporting evaluations:** flight endurance and a demonstration of the radio link-loss failsafe.

## Designing Experiments

### Requirements Traceability

| Requirement (source) | Experiment | Measured quantity | Acceptance criterion |
|---|---|---|---|
| Navigate to each predefined waypoint with ±0.5 m positional accuracy (Internal Components) | E1 | Radial landing error (ft, m); along-track scale error (%) | Radial error ≤ 0.5 m (1.64 ft). This waypoint tolerance is used as the reference until a landing-specific tolerance is approved. |
| Execute a predefined route without manual input during flight (Internal Components) | E1 | Completion of commanded route with no pilot input | All non-excluded trials complete autonomously |
| Maintain stable hover at each measurement location; support position hold without reliance on GPS (Internal Components) | E2 | Horizontal position deviation during hold (m): SD and RMS | Optical-flow hold within ±0.5 m; optical-flow position variance significantly lower than GPS (F-test, α = 0.05) |
| Continuous 360° scanning; directional obstacle response; detect obstacles within 6 m; maintain 3 m horizontal standoff (Internal Components) | E3 | Reported sector versus true direction; detection range (m); per-sector detection rate | Each sector reports obstacles in the correct direction; detection rate and range reported with confidence intervals; standoff assessed separately |
| Minimize vibration transmission; maintain stiffness for stable flight; support a minimum load of 2.3 kg; frame mass 400–500 g; demonstrate durability under repeated operation (Frame) | E4 | Vibration level (m/s²) on x, y, z; accelerometer clipping count; FEA stress, factor of safety and deflection; frame mass; structural damage after tip-overs | Vibration below 30 m/s² (ArduPilot guidance) on every flight; zero clipping; factor of safety ≥ 2 at the design load; frame mass 400–500 g; no structural failure |
| Deliver real-time audio to Smaart and characterize propulsion noise (Acoustic) | E5 | RTA spectra and chamber-reference band differences | Audio received during operation. Evaluate usable bandwidth, ±3 dB reference accuracy and repeatability, onboard filtering at ≥44.1 kHz, and ≤10 ms latency against the design criteria in E5. |
| At least 18 minutes of flight time (Power and Propulsion) | Supporting | Flight time and remaining charge | Estimated endurance ≥ 18 min |
| Safe landing or shutdown on communication failure (Conceptual Design) | Supporting | Flight controller response to loss of the telemetry link | Controller enters LAND and disarms without operator input |

**Industry advisor approval**

Dave Coyle, the team's industry advisor, approved the experimental criteria and test approach, including the use of the Yamaha QL1 for proof-of-concept testing if the onboard DSP could not be made operational.

### Statistical Methods

All results are reported as the mean ± sample standard deviation, with 95% confidence intervals (α = 0.05) unless otherwise stated. The following methods are used:

- **Confidence intervals for means:** Student's t-distribution, which is appropriate for the small sample sizes used here (n = 3 to 13 per group).
- **Before/after comparison (E1):** Welch's two-sample t-test, which does not assume equal variances between the two calibration conditions.
- **Scale error (E1):** Error grows with distance, so pooled means mix several commanded distances. Along-track error is therefore also modeled as proportional to commanded distance, $\Delta_{along} = k \cdot d$. The slope $k$ is fitted by least squares, and its 95% confidence interval gives the scale error of the navigation system for each calibration condition.
- **Variance comparison (E2):** An F-test on the ratio of the position variances measured under each navigation source.
- **Proportions (E1, E3):** Wilson score 95% intervals for success fractions, such as the fraction of landings within tolerance or the fraction of time a LiDAR sector detected a target. Wilson intervals remain valid at small n and at proportions near 0 or 1.

Trials were excluded only for a documented cause unrelated to the quantity being measured. Every exclusion is reported with its reason. Sample sizes are small, particularly the single 150 ft trial per condition and the two endurance flights. These limitations are stated with each result rather than hidden by pooling.

## Conducting Experiments, Analyzing Results and Drawing Conclusions

### Experiment 1 – Autonomous Position Accuracy

#### Purpose and Justification

This experiment measured how accurately the drone lands at a commanded location after an autonomous point-to-point flight with no pilot input. Under the revised measurement strategy, the drone lands at each measurement point before recording. Its landing position is therefore the measurement position, and the acoustic data is only useful if that position is known. The experiment addresses two Internal Components requirements: navigate to each waypoint with ±0.5 m accuracy, and execute a predefined route without manual input.

Horizontal navigation used the optical-flow velocity from the MTF-01P (I37), with the downward rangefinder as the height source. GPS (I49) was not used for steering, because its reported position wandered 2–6 m while the aircraft was stationary. GPS served only as an independent speed check: if GPS speed exceeded the commanded speed by more than 0.5 m/s, the script commanded a landing.

#### Detailed Procedure

The experiment was conducted on a grass football field, using the yard lines and hashmarks as reference markings.

1. Mark the start point and the target point on the field. Verify the separation with the measuring tape (I35).
2. Charge the battery (I15) to 25.2 V. Place the assembled aircraft (I44) on the start point with its heading aligned to the field, so that the commanded direction runs parallel to the yard lines. The aircraft carries the flight controller (I36), MTF-01P (I37) and GPS (I49), and is powered through I11 and I13 to the propulsion system (I10, I14, I34).
3. Connect the laptop (I38) to the flight controller through the SiK telemetry radio (I46). Run the flight script with the commanded distance, for example:
   `python hover_test.py --port COM6 --gps --flow-takeoff --target 2.0 --hover 2 --left-ft 15 --path-speed 0.6 --path-wait 2 --one-way --ceiling 3.0`
4. The script performs the following sequence without pilot input:
   1. Pre-flight checks: flow quality, a ground rangefinder reading of 0.03–0.4 m, the motor output map, and a valid GPS speed reference.
   2. Switch the EKF to the optical-flow source set, arm, and spin the propellers at ground idle for 3 s.
   3. Climb to 2.0 m and hold for 2 s.
   4. Translate left at constant heading at the commanded path speed.
   5. Hold over the target for 2 s, then land in place and disarm.
   
   The operator's only inputs are abort keys: L (land) and K (motor kill). Neither was used in any recorded trial.
5. After the drone disarms, measure the landing position relative to the target with I35. Record the along-track error x (positive to the right of the target) and the cross-track error y (positive forward), in feet. Measurements are taken to the center of the airframe.
6. Repeat three times each at 15, 30, 45 and 60 ft (5, 10, 15 and 20 yd), and once at 150 ft (50 yd). Each run's telemetry is saved automatically to a time-stamped CSV, including the EKF position estimate, the rangefinder and the GPS.
7. Recalibrate the optical-flow scale (see below), then repeat step 6 on a second day.

**Recalibration.** Before recalibration, the EKF position estimate in every telemetry log showed the drone reaching the commanded distance: the mean estimated displacement was 1.017 × commanded. The tape, however, showed the drone landing consistently past the target. The controller was therefore doing its job, and the error came from the optical-flow measurement, which under-read the true ground speed. The flow scale factors `FLOW_FXSCALER` and `FLOW_FYSCALER` were changed from −100 to +80. This changed the scale applied to the flow readings from 0.90 to 1.08, a 20% increase sized to the mean overshoot. Both values were read back from the flight controller to confirm the change.

**Test conditions.**

| Condition | Before recalibration | After recalibration |
|---|---|---|
| Date | 2026-11-22 | 2026-11-23 |
| Flight altitude | 2.0 m | 2.0 m |
| Commanded path speed | 0.6 m/s | 0.8 m/s |
| Flow scale (`FLOW_FXSCALER/FYSCALER`) | −100 (×0.90) | +80 (×1.08) |
| Endpoint | Landing point (land in place) | Landing point (land in place) |
| Wind | Not measured | Not measured |

#### Expected Results

The error was expected to be mainly a scale error, with along-track error growing in proportion to the commanded distance, because a mis-scaled velocity sensor integrates to a proportional position error. Cross-track error was expected to be small and centered on zero, because the path holds a fixed heading. Recalibration was expected to remove most of the along-track scale error, with the residual random error remaining.

#### Data Collection and Trials

Twenty-six trials were recorded, 13 under each calibration condition. Three trials per distance is the minimum that allows a sample standard deviation and a t-based confidence interval. Only one 150 ft trial per condition was tape-measured, so that distance has no repeatability estimate.

One additional flight on 2026-11-23 is excluded: a 30 ft path flown backward (run 16:10:39). At arming, the compass heading was about 170° away from the heading of the three preceding runs from the same spot. During the climb, the flight controller re-aligned its yaw by about 170°. The flow-based navigation then steered in the wrong direction, and the aircraft tipped over during landing. The failure came from a compass calibration fault, not from the flow scale being measured, so the trial does not belong to either data set. It is reported under Interpretation as a reliability finding.

The along-track and radial errors are calculated as:

$$
\Delta_{along} = -x \qquad e = \sqrt{x^2+y^2} \qquad \%\,\text{error}=\frac{e}{d_{commanded}}\times100
$$

All paths were commanded to the left, so a negative x (positive $\Delta_{along}$) is an overshoot past the target.

#### Actual Results

| Calibration | Commanded distance (ft) | Trial | x error (ft) | y error (ft) | Total error (ft) | Error (%) |
|---|---:|---:|---:|---:|---:|---:|
| Before | 15 | 1 | -3.750 | -1.330 | 3.98 | 26.53 |
| Before | 15 | 2 | -2.660 | -2.080 | 3.38 | 22.51 |
| Before | 15 | 3 | -2.660 | -1.000 | 2.84 | 18.95 |
| Before | 30 | 1 | -6.920 | -1.330 | 7.05 | 23.49 |
| Before | 30 | 2 | -5.080 | -1.250 | 5.23 | 17.44 |
| Before | 30 | 3 | -5.330 | -3.330 | 6.28 | 20.95 |
| Before | 45 | 1 | -9.000 | -2.330 | 9.30 | 20.66 |
| Before | 45 | 2 | -9.580 | -6.910 | 11.81 | 26.25 |
| Before | 45 | 3 | -8.920 | 3.920 | 9.74 | 21.65 |
| Before | 60 | 1 | -11.420 | 7.670 | 13.76 | 22.93 |
| Before | 60 | 2 | -12.580 | -2.420 | 12.81 | 21.35 |
| Before | 60 | 3 | -9.580 | 1.920 | 9.77 | 16.28 |
| Before | 150 | 1 | -21.000 | 3.160 | 21.24 | 14.16 |
| After | 15 | 1 | 0.333 | 0.250 | 0.42 | 2.78 |
| After | 15 | 2 | 0.166 | -1.600 | 1.61 | 10.72 |
| After | 15 | 3 | -0.580 | 1.080 | 1.23 | 8.17 |
| After | 30 | 1 | 1.160 | -4.625 | 4.77 | 15.89 |
| After | 30 | 2 | 2.880 | -2.540 | 3.84 | 12.80 |
| After | 30 | 3 | 2.000 | -0.666 | 2.11 | 7.03 |
| After | 45 | 1 | 4.580 | 0.333 | 4.59 | 10.20 |
| After | 45 | 2 | 4.910 | 2.080 | 5.33 | 11.85 |
| After | 45 | 3 | 1.450 | -0.250 | 1.47 | 3.27 |
| After | 60 | 1 | 2.500 | -5.750 | 6.27 | 10.45 |
| After | 60 | 2 | 2.410 | -0.330 | 2.43 | 4.05 |
| After | 60 | 3 | 0.833 | 3.083 | 3.19 | 5.32 |
| After | 150 | 1 | 12.000 | -2.833 | 12.33 | 8.22 |

*Table 1. Tape-measured landing errors for all 26 trials.*

| Distance (ft) | Trials per condition | Before mean (ft) | After mean (ft) | Before SD (ft) | After SD (ft) | Reduction (%) | Welch t-test p |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 15 | 3 | 3.40 | 1.08 | 0.57 | 0.61 | 68.1 | 0.009 |
| 30 | 3 | 6.19 | 3.57 | 0.91 | 1.35 | 42.3 | 0.058 |
| 45 | 3 | 10.28 | 3.80 | 1.34 | 2.05 | 63.0 | 0.014 |
| 60 | 3 | 12.11 | 3.97 | 2.08 | 2.03 | 67.2 | 0.008 |
| 150 | 1 | 21.24 | 12.33 | N/A | N/A | 41.9 | N/A |

*Table 2. Radial landing error by commanded distance.*

| Statistic (n = 13 per condition) | Before | After | Test |
|---|---:|---:|---|
| Mean radial error (ft), 95% CI | 9.01 (5.91 – 12.12) | 3.81 (1.93 – 5.69) | Welch t = 3.12, p = 0.005 |
| Mean radial error as % of distance | 21.0% | 8.5% | Welch t = 8.40, p < 0.001 |
| Mean along-track error as % of distance, 95% CI | +19.2% (+17.4 to +21.0) | −4.7% (−7.3 to −2.2) | Welch t = 16.7, p < 0.001 |
| Along-track scatter after removing the scale error, SD (ft) | 2.34 | 1.92 | — |
| Mean cross-track error (ft) | −0.41 (p = 0.70 vs 0) | −0.91 (p = 0.22 vs 0) | One-sample t-test |
| Cross-track SD (ft) | 3.72 | 2.53 | F = 0.46, p = 0.19 |
| Landings within 0.5 m (1.64 ft), Wilson 95% CI | 0 / 13 (0 – 23%) | 4 / 13 (13 – 58%) | — |
| EKF-estimated displacement ÷ commanded | 1.017 ± 0.055 | 0.991 ± 0.039 | — |

*Table 3. Summary statistics.*

![Along-track error versus commanded distance](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E1_along_track_error.png)
*Figure 1: Along-track landing error versus commanded distance. Each line is the mean percentage error of its condition applied across distance. Before recalibration, every trial overshot, and the error grew in proportion to distance. After recalibration, the error changed sign and fell to about 5%. The gray band is the ±0.5 m waypoint tolerance.*

![Landing positions relative to target](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E1_landing_scatter.png)
*Figure 2: Landing positions relative to the target, with the target at the origin. Before recalibration, the landings form a line along the direction of travel (scale error). After recalibration, they cluster near the target, with most landing slightly short.*

#### Interpretation and Conclusions

**The dominant error was a sensor scale error, and recalibration significantly reduced it.** Before recalibration, all 13 trials overshot. The overshoot was nearly the same fraction of distance at every length: a mean of 19.2%, with a 95% CI of 17.4–21.0%. A constant percentage is the signature of a mis-scaled velocity sensor. The flight logs confirm the diagnosis: the EKF estimated a displacement within 2% of the commanded distance, so the controller tracked its estimate correctly while the estimate itself was about 16% short. After the flow scale was increased, mean radial error fell from 9.01 ft to 3.81 ft (−58%, Welch p = 0.005). The reduction was significant at the 0.05 level at 15, 45 and 60 ft. At 30 ft it was marginal (p = 0.058), which is expected with n = 3 per group.

**The correction overshot slightly.** After recalibration, the drone landed short by a mean of 4.7% (95% CI 2.2–7.3%, which excludes zero). The two days imply true flow-scale factors of about 1.07 (0.90 × 1.192) and 1.03 (1.08 × 0.953). A value near 1.05 (`FLOW_FXSCALER/FYSCALER` ≈ +50) is the recommended next setting. The two estimates disagree because conditions changed between the days, which is a limitation of this experiment rather than a property of the sensor:
- The path speed rose from 0.6 to 0.8 m/s.
- The tests ran on different days, with different lighting and grass conditions.
- Wind was not measured.

Optical-flow accuracy is known to depend on surface texture, lighting and height, so the scale should be verified on each venue's floor type.

**Cross-track error showed no bias.** Mean cross-track error was not significantly different from zero under either condition (p = 0.70 and 0.22), which confirms that the fixed-heading path holds its line. Cross-track spread fell from SD 3.72 ft to 2.53 ft, but this change is not statistically significant (F-test p = 0.19).

**The ±0.5 m requirement is not yet met.** After recalibration, 4 of 13 landings (31%, 95% CI 13–58%) fell within 0.5 m. Even with a perfect scale factor, the random along-track scatter was SD 1.92 ft (0.59 m) and the cross-track SD was 2.53 ft (0.77 m). These are the system's repeatability limits under these conditions, and both are larger than the tolerance itself. Scale calibration alone cannot reach ±0.5 m. Meeting the requirement will need at least one of the following:
- a final correction step before landing, such as a re-measurement of position;
- an external reference at the measurement points;
- a looser landing tolerance agreed with the customer.

An acoustic measurement position is likely to tolerate more than 0.5 m, and that tolerance should be confirmed with the advisor and customer.

**Reliability.** All 26 recorded trials completed autonomously with no pilot input. One additional flight, the excluded backward run, failed because of a compass heading fault and ended in a tip-over on landing. The script has no check for the compass heading at arming, nor for a yaw re-alignment in flight. Both checks are recommended before further autonomous flights.

**Biases and limitations.**
- **Run order:** distances were flown in increasing order rather than randomized, so battery voltage and changing light are partially confounded with distance.
- **Measurement:** a single team member measured each landing with a tape.
- **Endpoint:** the endpoint is the landing point, so any drift during the final descent is included in the error. This is the correct definition for the land-then-measure workflow.
- **Sample size:** the 150 ft results are single trials and are excluded from the per-distance statistics.

Future testing should use the following:
- randomized run order;
- a recorded wind speed;
- at least three trials at the longest distance;
- an indoor test on a venue-like floor, which is where the system is intended to operate.

### Experiment 2 – Position Hold: Optical Flow versus GPS

#### Purpose and Justification

The drone must hold a stable position at each measurement location, and the Internal Components design requires that it do so without relying on GPS. This experiment quantifies why GPS was removed from steering. It compares how far the GPS-reported position moves with how far the optical-flow position estimate moves while the aircraft holds still. The comparison is made both on the ground, where the true motion is known to be zero, and in flight, where both sources are recorded at the same moments. Its results justify the navigation architecture used in E1 and in the final system.

#### Detailed Procedure

All tests were flown on an open grass field with at least 15 m of clearance, on 2026-11-19 and 2026-11-21. The equipment was the assembled aircraft (I44): flight controller (I36), MTF-01P optical-flow sensor and rangefinder (I37), Holybro M8N GPS (I49), battery (I15) and propulsion system (I10, I14, I34), commanded from the laptop (I38) over the SiK telemetry radio (I46).

1. **Stationary ground reference.** Place the aircraft on the ground with the motors disarmed. After the GPS reports a 3D fix (11–17 satellites, HDOP 0.7–1.3), log the GPS-reported position at 2 Hz until arming, which took 7–24 s. The aircraft is not moving, so every change in GPS position is measurement error. This was repeated before each of the nine flights.
2. **In-flight comparison.** Fly a position hold with the EKF navigating on optical flow:
   - **Holds A–C** (`hover_test.py --gps --flow-test`): take off on GPS, hold for 3 s, switch the EKF source set to optical flow, hold for 15–30 s, then land on flow. Hold heights were 0.5–0.7 m.
   - **Hold D** (`hover_test.py --gps --flow-takeoff --target 2.0 --hover 35`): navigate on optical flow from the ground, climb to 2 m, and hold for 35 s.
   
   GPS keeps reporting throughout, but it does not steer the aircraft.
3. Log at 2 Hz: the EKF local position (the flow-based estimate), the raw GPS latitude, longitude and ground speed, and the rangefinder height.
4. The analysis window starts 3 s after the switch to flow, or after the climb in Hold D, and ends 1 s before the landing command. This excludes the transient at the moment the EKF source switches.

#### Expected Results

GPS position error on a standard receiver is typically 1–3 m, and it wanders slowly. The flow-based estimate was expected to drift by only centimeters over a 30 s hold, because it integrates a velocity measurement taken from the ground directly below the aircraft.

#### Data Collection and Trials

- **Ground reference:** 9 stationary segments, totaling 116 s and 237 samples.
- **In flight:** 4 holds of 13–37 s, totaling 100 s and 196 samples.

Consecutive samples at 2 Hz are correlated, especially for GPS, whose error changes slowly. Treating every sample as independent would overstate significance. The variance F-tests therefore conservatively assume only one independent sample per 5 s of data. The four holds are also compared as four paired trials.

Position deviation is reported as the RMS horizontal distance from the window's mean position:

$$
\text{RMS} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}\left[(x_i-\bar{x})^2+(y_i-\bar{y})^2\right]}
$$

#### Actual Results

| Stationary segment (run) | Duration (s) | Satellites | GPS RMS (m) | GPS max excursion (m) |
|---|---:|---:|---:|---:|
| 2026-11-19 16:04:11 | 18 | 11 | 5.69 | 13.08 |
| 2026-11-19 16:07:06 | 17 | 17 | 0.22 | 0.45 |
| 2026-11-21 17:33:09 | 8 | 14 | 0.40 | 0.64 |
| 2026-11-21 17:42:46 | 12 | 15 | 1.00 | 1.71 |
| 2026-11-21 17:54:13 | 10 | 16 | 0.31 | 0.54 |
| 2026-11-21 17:58:53 | 7 | 17 | 0.06 | 0.10 |
| 2026-11-21 18:04:50 | 9 | 17 | 0.26 | 0.52 |
| 2026-11-21 18:12:10 | 11 | 16 | 1.39 | 2.57 |
| 2026-11-21 18:21:05 | 24 | 15 | 2.01 | 3.47 |

*Table 4. GPS-reported position change with the aircraft stationary on the ground (true motion = 0).*

| Hold (run) | Height (m) | Duration (s) | Flow RMS (m) | Flow max (m) | GPS RMS (m) | GPS max (m) | GPS drift, start to end (m) | Variance ratio F | p (conservative) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A (11-21 17:54:13) | 0.5 | 13 | 0.05 | 0.09 | 0.44 | 1.39 | 1.83 | 92 | 0.011 |
| B (11-21 17:58:53) | 0.7 | 22 | 0.08 | 0.32 | 1.77 | 3.29 | 5.82 | 493 | < 0.001 |
| C (11-21 18:04:50) | 0.7 | 28 | 0.04 | 0.16 | 0.80 | 1.33 | 2.20 | 462 | < 0.001 |
| D (11-21 18:12:10) | 1.9 | 37 | 0.06 | 0.24 | 1.25 | 3.22 | 4.23 | 405 | < 0.001 |

*Table 5. Simultaneous optical-flow and GPS position deviation during in-flight holds.*

![Optical flow versus GPS during a 37 s hold](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E2_flow_vs_gps_hold.png)
*Figure 3: Horizontal distance from the start of the hold during Hold D (2 m altitude, 37 s). The GPS-reported position moved 4.4 m. The optical-flow estimate that was steering the aircraft stayed within 0.3 m.*

| Statistic | Result |
|---|---|
| Stationary GPS segments with excursion > 0.5 m | 7 / 9 (78%, Wilson 95% CI 45–94%) |
| Median stationary GPS RMS | 0.40 m (range 0.06–5.69 m) |
| Holds with flow max deviation ≤ 0.5 m | 4 / 4 (Wilson 95% CI 51–100%) |
| GPS RMS ÷ flow RMS, geometric mean over 4 holds | 17.4× (95% CI 9.2–32.9×); paired t on log ratio t = 14.3, df = 3, p < 0.001 |

*Table 6. Summary statistics.*

#### Interpretation and Conclusions

**GPS cannot meet the ±0.5 m requirement, and optical flow can.** With the aircraft sitting still, the GPS-reported position moved more than 0.5 m in 7 of 9 segments. In the worst case, shortly after the first fix, it moved 13 m. In flight, the GPS-reported position spread 17 times as much as the optical-flow estimate (95% CI 9–33×). In every hold the difference in variance was significant at the 0.05 level, even under the conservative independence assumption. A GPS-steered hold would have chased this wander, and that matches the 2–3 m drift seen during the earlier GPS-only hover flights. The optical-flow estimate stayed within 0.32 m in all four holds and within 0.1 m RMS. Its accuracy over distance was independently checked with a tape in E1 (about 5% scale error after calibration).

**Limitations.**
- **No external position reference in flight.** The flow figure is the EKF's own estimate, so it is not independent ground truth. Three things support it: the operator saw no drift beyond about 0.5 m during these holds, the stationary ground segments show GPS wander of the same size with zero true motion, and E1 measured flow accuracy with a tape. A camera on a surveyed grid would provide independent truth in future testing.
- **Transients at the source switch** were excluded from the analysis window. Switching from GPS to flow in the air caused a velocity transient of about 0.5 m. Switching back caused the EKF position to jump to the wandered GPS fix, by up to 6.5 m, after which the aircraft flew toward it. For this reason the final system navigates on flow from the ground and never switches back to GPS in flight.
- **Conditions differed from a venue.** Testing was done outdoors over grass. Flow quality, on a 0–255 scale, fell from about 100 at 0.7 m to about 45 at 2 m. A smooth, low-texture or poorly lit venue floor could degrade it further, so indoor testing on a representative floor is required.
- **Assumes a flat floor.** The rangefinder height source assumes the ground under the aircraft is flat. Steps, risers or seating would appear as sudden height changes.

### Experiment 3 – LiDAR Obstacle Detection

#### Purpose and Justification

The Internal Components design calls for the RPLIDAR C1 to:
- scan 360° in the horizontal plane;
- report obstacles in the correct direction relative to the drone's heading;
- detect obstacles within at least 6 m;
- support a 3 m horizontal standoff from any detected obstacle.

In a venue, the obstacles are mainly people, equipment and structures at flight height. Before any automatic avoidance can be trusted, the system must show three things: the sensor reports the right direction, it sees far enough, and its data arrives reliably. This experiment tests those three properties and reports the current state of avoidance.

#### Detailed Procedure

The RPLIDAR C1 (I17) is mounted at the rear of the lower deck and connected to the TELEM2 port of the flight controller (I36), at 460800 baud. ArduPilot reports the closest return in each of eight 45° sectors (0 = front/microphone side, numbered clockwise) as DISTANCE_SENSOR messages, which reach the laptop (I38) over the SiK telemetry radio (I46).

1. **Bench check.** Connect the C1 to a PC through its USB adapter. Confirm healthy status and a stable point cloud before installing it on the aircraft.
2. **Port qualification.** On the flight controller, log the proximity stream with the aircraft stationary, first on the SERIAL4/5 port and then on TELEM2. Record any re-detections, "no data" events and the longest gap in the data.
3. **Direction verification (ground walk test).**
   1. Place the aircraft in open space with the motors disarmed.
   2. Run `setup_lidar.py check` to display the live sector readings.
   3. A team member walks slowly around the aircraft at about 0.5–2.5 m: front, then right, then back, then left.
   4. Record which sector reports the walker at each position.
   
   Repeat after every orientation-parameter change until every position appears in the correct sector.
4. **Airborne logging.** During every flight, `hover_test.py` logs every sector message at up to 4 Hz, along with the rangefinder height. Two kinds of flights were logged:
   - **2026-11-22, after dark (8:37–8:51 PM):** four 1 m hovers (50–84 s each) while a team member walked around the aircraft. One was log-only; three used the avoidance mode.
   - **2026-11-23 afternoon:** fourteen 2 m point-to-point path flights, with the LiDAR logging but not commanding.
5. **Analysis.** For each flight, compute the following over the airborne period (rangefinder height > 0.5 m):
   - the maximum valid distance reported;
   - which sectors ever reported;
   - **data availability**, defined as the fraction of airborne time during which the newest LiDAR message was less than 1.5 s old. This is the threshold at which the flight script treats the LiDAR as blind and lands.

#### Expected Results

- The C1's rated range is 12 m, so returns from large objects were expected out to nearly 12 m, and person-sized targets well beyond 6 m.
- One sector was expected to be blocked by the battery.
- Direction errors were possible, because the mounting orientation of the C1 relative to the flight controller had not been verified.
- Data availability was expected to be near 100%, as it was during the stationary checks on TELEM2.

#### Data Collection and Trials

- 18 airborne flights, totaling 12.3 min of logged flight.
- One port-qualification log per port: 70 s on TELEM2.
- One direction walk test after each orientation change; the final configuration was verified once.

The direction test is a single trial per configuration, so it gives a pass/fail check rather than a statistical estimate. The availability comparison uses each flight as one sample.

#### Actual Results

**Port qualification.** On SERIAL4/5, the C1 stream reset about every 17 s: roughly 3–4 s of steady readings, about 7 s of erratic values (0.2–11 m), about 5 s frozen, then a re-detection. Supply voltage stayed at 4.85–4.89 V throughout, which ruled out power as the cause. On TELEM2, a 70 s log of 4,164 messages had no re-detections and no "no data" events, and the longest gap was 0.8 s. TELEM2 was adopted.

**Direction verification.** The first in-flight avoidance test showed that the sector directions were wrong: the aircraft moved toward the person instead of away. Ground checks found two causes. The C1's 0° reference faced the rear of the aircraft, and because the C1 is mounted upside down, its scan direction is mirrored. Setting `PRX1_ORIENT = 1` (upside down) and `PRX1_YAW_CORR = 180` corrected both. The verification walk then gave the following result:

| Walker position | Expected sector | Sector that responded | Reading (m) | Result |
|---|---|---|---|---|
| Front (nose) | 0 – front | None (sector 0 held at 0.31 m, battery) | — | Blind sector |
| Right | 2 – right | 2 – right | 2.6 → 0.53 | Correct |
| Back | 4 – back | 3 → 4 → 5 (back-right, back, back-left) | 2.0 → 0.89 | Correct |
| Left | 6 – left | 6 – left | 1.97 → 0.49 | Correct |

*Table 7. Direction verification after the orientation correction (2026-11-23).*

**Detection range and coverage.**

| Measure | Result |
|---|---|
| Sectors that ever reported in flight | 7 of 8 in all 18 flights. The front sector is blocked by the battery: 315° of 360° coverage. |
| Maximum valid distance per flight | 8.4–12.0 m (median 11.6 m). 16 of 18 flights saw returns beyond 10 m. |
| Person (walking team member) detected at | 1.1–4.8 m in the log-only hover. The walker stayed within about 5 m, so 4.8 m is the farthest position tested, not the sensor's limit. |
| Frame parts visible in flight | None. Legs and battery are closer than the C1's minimum range of about 0.2 m. |

*Table 8. Detection coverage and range.*

**Data availability.**

![LiDAR data availability by flight](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E3_lidar_availability.png)
*Figure 4: Fraction of airborne time with fresh LiDAR data (newest message less than 1.5 s old), for each flight. Data was complete during the 11-22 hovers after dark and the early 11-23 flights. It fell to about half after the 16:10 tip-over, which also coincided with sunset.*

| Group | Flights | Mean availability | 95% CI | Longest gap |
|---|---:|---:|---:|---:|
| 11-22 hovers after dark | 4 | 100.0% | — | 0.9 s |
| 11-23 before tip-over (15:53–16:06) | 6 | 97.8% (SD 3.2) | 94.4–100% | 3.5 s |
| 11-23 after tip-over (16:17–16:32) | 8 | 48.8% (SD 9.8) | 40.6–56.9% | 19.4 s |

*Table 9. LiDAR data availability. Before vs. after tip-over: Welch t = 13.3, df ≈ 8.9, p < 0.001. On 11-23, availability decreased steadily with time of day: Spearman ρ = −0.77, p = 0.001.*

Over the same flights, the attitude, optical-flow and rangefinder messages arrived without interruption, with no gap longer than 1.0 s. The rangefinder uses the same DISTANCE_SENSOR message type as the LiDAR. The dropouts are therefore not a radio-link problem: the flight controller stopped receiving valid LiDAR data.

**Avoidance.**
- **Version 1** (moved the hover target away from the obstacle) was flown twice, with 3 m and 5 m radii. It moved in the wrong directions. Replaying the logged LiDAR data through the code showed the commanded motion was a median of 79–100° away from "directly away from the person". In 35–53% of the samples, it moved partly toward the person.
- **Version 2** (pushes the aircraft directly away from each detected obstacle, with limits on speed and acceleration) reduced the replayed error to a median of 0–1° and moved toward the person in 0–5% of samples. Its one flight test took place before the orientation correction, so it moved toward the person, exactly as the incorrect sector data told it to. That flight ended when the motor-kill key was pressed by accident at 0.8 m.
- Version 2 has not been re-flown with the corrected orientation.

#### Interpretation and Conclusions

**Direction: met after correction.** All three visible test directions reported in the correct sector after `PRX1_ORIENT 1` and `PRX1_YAW_CORR 180` were set. Finding this error was itself an important result. Before the correction, a working avoidance algorithm moved toward people, which shows why direction must be verified on the ground before any avoidance flight.

**360° coverage: partially met.** Coverage is 315° of 360°. The battery blocks the front sector, which is the microphone side and the drone's direction of travel. Until the LiDAR is raised above the battery or the battery is relocated, paths should be flown with the rear leading. The 8 × 45° sector output also limits direction to about ±22°.

**6 m detection: met by the sensor.** Valid returns reached 11.6 m in a typical flight, and people were detected at every position tested (1.1–4.8 m). A dedicated test with a person standing at 6, 8 and 10 m is still needed to confirm person detection beyond 6 m. The scan plane is at flight height, so at a 2 m hover a standing person's head may pass beneath it.

**Reliability: not met.** Data availability fell from 97.8% to 48.8% (p < 0.001), with gaps of up to 19 s, which would trigger the stale-data landing on every flight. Three possible causes overlap in time and cannot be separated with this data:
1. damage or a loosened connector from the 16:10 tip-over;
2. low sun shining directly into the horizontal scan plane near sunset;
3. a change of about 170° in takeoff heading after the tip-over.

The team saw no sign that the LiDAR connector was disturbed. The 11-22 flights with 100% availability were flown after dark, which is consistent with the sunlight explanation. The recommended next test isolates these causes. Check the connector and mount, then fly identical hovers at midday, at sunset and at night, at two headings, with at least three flights per condition.

**3 m standoff: not met.** Avoidance version 2 is correct in replay of real data but has not been demonstrated in flight with the corrected sector directions. In its final form, the EAGLENest controller software shows obstacle warnings to the operator (warning under 3 m, critical under 1.5 m, and an alert when the LiDAR stops reporting), but it does not move the aircraft automatically. That warning display has not yet been tested on the aircraft. Automatic avoidance is future work. It depends on resolving the data-availability problem first.

### Experiment 4 – Frame Vibration and Durability

#### Purpose and Justification

The Frame subsystem must minimize vibration transmitted to sensitive components, stay stiff enough for stable flight, and survive repeated operation. Vibration matters for two reasons:
- The flight controller's accelerometers feed the EKF. Excessive vibration corrupts the attitude and position estimates that E1 and E2 depend on.
- The microphone mounts to the same structure.

Durability matters because an autonomous drone operating in venues will eventually tip over or land hard. The frame specification also sets a minimum load of 2.3 kg and a frame mass of 400–500 g. This experiment evaluates the frame using four kinds of evidence: the vibration the flight controller measured on every logged flight, the record of every hard impact during testing, a finite-element stress analysis, and the frame mass from the CAD model.

#### Detailed Procedure

1. **Vibration logging.**
   1. On every flight, `hover_test.py` records the flight controller's VIBRATION message (I36) at 2 Hz. The message reports the vibration level on the X, Y and Z axes in m/s², plus cumulative accelerometer clipping counts for each IMU.
   2. For each flight, keep only samples where the aircraft was armed and the mean motor output was above 1350 µs. This keeps hover and flight and excludes ground idle.
   3. Compute the mean and peak level per axis, and the number of new clipping events.
2. **Comparison to criteria.** Compare all flights against ArduPilot's vibration guidance: below 30 m/s² is acceptable, and above 60 m/s² position and altitude hold problems are likely. Clipping should be zero.
3. **Impact log.** After every tip-over, flip or drop, inspect the frame (I44) for cracks, deformation, loose fasteners or arm misalignment. Record the event and any damage in the flight log.
4. **Structural simulation.** The simulation's purpose is to show how much structural margin the frame design has, and so how much material could be removed. It is not meant to certify the strength of the printed parts. To keep the comparison simple, it models every part as fully solid (100% infill). In Fusion 360, run a static stress study on the full frame assembly at twice the hover thrust, with the feet fixed. Record the maximum stress, minimum factor of safety and maximum displacement. An earlier run that fixed only the battery-holder bottom gave a minimum factor of safety of 0.544. That result was an artifact: it forced all 86 N through one part at the constraint edge, so it was discarded. The study was re-run with the realistic constraint at the feet.
5. **Mass.** Sum the component masses from the CAD model with physical materials assigned.

#### Expected Results

- Vibration was expected to fall well below 30 m/s² on all axes, with Z highest, as is typical for multirotors.
- Clipping was expected only at hard impacts.
- The frame was expected to survive low-height (≤ 2 m) tip-overs without structural damage, with propellers as the most likely part to break.
- At twice the hover thrust, the frame was expected to have a factor of safety above 2, because the plates and arms were sized for stiffness rather than strength.

#### Data Collection and Trials

Every logged flight from 2026-11-19 to 2026-11-23 that reached flight power was included: 54 flights, 35.4 min of flight. Three early flights on 2026-11-19 that flipped within about 1 s of lift-off did not log enough samples and are excluded from the vibration statistics. They are included in the impact log. The 2 Hz sampling records the flight controller's filtered vibration level, so short spikes between samples are not captured.

#### Actual Results

![Vibration levels across 54 flights](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E4_vibration.png)
*Figure 5: Peak vibration per flight (large marks) and mean vibration per flight (small marks) on each axis, for 54 flights. Every flight stayed below the 30 m/s² acceptable limit. The highest single reading was 21.1 m/s² on Z.*

| Axis | Mean of flight means (m/s²) | SD | 95% CI | Highest peak in any flight (m/s²) |
|---|---:|---:|---:|---:|
| X | 5.64 | 1.17 | 5.32 – 5.96 | 15.9 |
| Y | 7.10 | 0.65 | 6.93 – 7.28 | 13.4 |
| Z | 9.20 | 1.72 | 8.73 – 9.67 | 21.1 |

*Table 10. Vibration statistics, 54 flights.*

| Measure | Result |
|---|---|
| Flights with every reading below 30 m/s² | 54 / 54 (Wilson 95% CI 93–100%) |
| Flights with zero clipping | 51 / 54 (Wilson 95% CI 85–98%). The 3 flights with clipping include the landing tip-over of 2026-11-19 (37 counts, all at touchdown impact). The other two had 1 count each. |
| Per-flight Z peak, 99% upper prediction bound for a future flight | 21.4 m/s² (still below 30) |

*Table 11. Vibration acceptance.*

Vibration differed significantly between test days (one-way ANOVA on Z: F = 21.6, p < 0.001; the result agrees on X and Y, and under a Kruskal–Wallis test). The 2026-11-22 afternoon path flights at the football field averaged 11.3 m/s² on Z, compared with 8.2 m/s² on all other flights (Welch p < 0.001). That evening, with the same aircraft, the level returned to 8.5 m/s². The cause was not identified. Candidates are propeller wear or balance, or the path maneuvers flown that afternoon. The highest of these flights still peaked at 19.5 m/s².

| # | Date | Event | Height / speed | Frame damage |
|---:|---|---|---|---|
| 1 | 11-09 | Barrel roll at lift-off (motor-map error) | Lift-off | None; propellers broken |
| 2 | 11-19 | Tipped over at lift-off | Lift-off | None |
| 3 | 11-19 | Tipped over at lift-off | Lift-off | None |
| 4 | 11-19 | Flipped onto its back at lift-off | Lift-off | None |
| 5 | 11-19 | Tipped onto its side at touchdown | Landing | None; left propellers replaced |
| 6 | 11-22 | Motors killed in flight, free fall | ~0.8 m drop | None |
| 7 | 11-23 | Tip-over during landing after heading fault | ~0.85 m, up to 3.6 m/s horizontal | None |

*Table 12. Impact log.*

| Measure | Result |
|---|---|
| Frame failures in 7 impact events | 0 / 7. Wilson 95% upper bound on failure probability per event: 35%. |

**Structural simulation.** A Fusion 360 static stress study was run on the frame CAD model, with all parts treated as solid material. The goal was to measure the design margin, not to certify the printed parts.

| Setup item | Value |
|---|---|
| Materials | PETG-CF for the 8 printed frame parts (E = 3.0 GPa, yield 30 MPa, ν = 0.38, 1,300 kg/m³); TPU for the 4 landing legs; steel for the standoffs |
| Load | 86.4 N total upward thrust (21.6 N per motor), applied on the motor-screw faces of the 4 motor mounts. This is twice the hover thrust of a 4.4 kg aircraft (4.4 kg × 9.81 m/s² × 2). That mass is a deliberate upper bound: the flying aircraft is under 4 kg, so the load is more than twice its actual hover thrust. |
| Constraint | Bottoms of the 4 landing-gear feet fixed |
| Simplifications | Screws and nuts removed; parts joined with bonded contacts; standoffs kept as the load path between the plates; solid (100% infill) material |

*Table 13. FEA setup.*

| Result | Value | Criterion / comparison |
|---|---|---|
| Maximum von Mises stress | 36.5 MPa, in the steel standoffs | Steel yield ≥ 200 MPa |
| Maximum stress in printed PETG-CF parts | ≈ 5.3 MPa, in the arms ("wings") | PETG-CF yield 30 MPa |
| Minimum factor of safety (yield) | 5.67 | Fusion 360 rates ≥ 4.0 as over-designed |
| Maximum displacement | 1.8 mm (0.07 in) at the arm tips; about 0.9 mm of this is arm bending, the rest is leg flex | — |
| Load applied vs. 2.3 kg minimum load requirement | 86.4 N ≈ 8.8 kgf, 3.8 × the requirement | ≥ 2.3 kg |

*Table 14. FEA results.*

![FEA safety factor](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E4_FEA_safety_factor.png)
*Figure 6: Factor-of-safety plot at 86.4 N, more than twice the hover thrust. The minimum factor of safety is 5.67, and the whole frame is above Fusion's upper limit of 4.0.*

![FEA von Mises stress](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E4_FEA_von_mises.png)
*Figure 7: Von Mises stress (MPa). The 36.5 MPa peak is in the steel standoffs. The printed parts stay below about 5.3 MPa, so they appear uniformly blue on this scale.*

![FEA displacement](https://github.com/TnTech-ECE/S26_Team5_Acoustic-Measurement-Drone/blob/Rough_Draft_Project/Reports/Images/experimental/E4_FEA_displacement.png)
*Figure 8: Total displacement, with the legend in inches and the deformation exaggerated. The maximum of 0.07 in (1.8 mm) is at the arm tips. About half of it comes from the TPU legs flexing.*

**Frame mass.** The CAD model gives a frame mass of 1,387 g:

| Component group | Mass (g) |
|---|---:|
| Printed PETG-CF parts, modeled solid (top plate 267.8, front arm 244.3, back arm 243.3, bottom plate 196.6, battery holder 65.1, microphone band caps 16.0, wire management 6.9) | 1,040 |
| TPU landing legs (4 × 45) | 180 |
| Steel hardware (screws, nuts, standoffs) | ~167 |
| **Total** | **~1,387** |

*Table 15. Frame mass breakdown from CAD.*

The printed parts were made with 3 walls and 15% gyroid infill, so their real mass is lower than the solid-model value. However, the legs and hardware alone weigh about 347 g. To stay within the 500 g limit, the printed parts would therefore have to weigh no more than about 153 g, which is 15% of their solid mass. Three perimeter walls on every part rule that out. The frame does not meet the 400–500 g specification, whatever the exact printed weight.

#### Interpretation and Conclusions

**Vibration isolation: met with margin.** Every one of the 54 flights stayed below ArduPilot's 30 m/s² acceptable limit. The highest reading on any axis was 21.1 m/s², and the mean levels of 6–9 m/s² are less than a third of the limit. The 99% prediction bound for a future flight's Z peak is 21.4 m/s², so the margin is expected to hold. Clipping occurred only at a landing impact and in two single-count events, never as a sustained problem. This supports the EKF performance in E1 and E2, because the accelerometer data feeding position and attitude estimation was not corrupted by vibration. The cause of the elevated vibration on 11-22 should be investigated by checking propeller balance, because rising vibration is an early sign of propeller or motor-mount wear.

**Durability: met in testing.** The frame survived seven hard events with no structural damage, including flips onto its back, a free-fall drop of about 0.8 m, and a tip-over at about 3.6 m/s. Only propellers needed replacing. With seven trials, the 95% upper bound on the per-event failure probability is 35%. Zero failures is strong evidence of durability, but it does not prove the frame cannot fail. Continued logging of impacts over the remaining testing will tighten this bound.

**Strength and load: the design has a large margin.** At 86.4 N, which is more than twice the hover thrust and 3.8 times the 2.3 kg load requirement, the solid-material model gave a minimum factor of safety of 5.67. The printed parts reached only about 5.3 MPa against a 30 MPa yield, and the arm tips deflected 1.8 mm. The main finding is that the geometry is far stronger than its loads require. The printed parts carry roughly one-sixth of the material's yield stress even at this load. There is clearly room to remove material.

The built frame does not depend on this simulation to show it is strong enough. Its parts were printed with 3 walls and 15% gyroid infill, which is less stiff and less strong than the solid model, especially across layer lines. Even so, the printed frame carried every flight and survived seven hard impacts without damage. That flight and impact record is the direct evidence that the printed frame meets the load requirement. The simulation shows how much further the design could be lightened. Before material is removed, a lighter design should be re-simulated with properties adjusted for the infill, or checked by loading an arm tip with a known weight and measuring the deflection.

**Frame mass: not met.** The frame weighs well over the 400–500 g specification: 1,387 g as modeled, and over 500 g in reality even after accounting for infill. The simulation shows the reason. The frame is overbuilt for its loads, with a factor of safety above 5 and a peak stress about one-sixth of yield in the printed parts. Thinner plates, pocketed arms and lighter fasteners could remove several hundred grams while keeping the factor of safety above 2. This would also help flight endurance, because the extra frame mass is a large part of why the aircraft is heavier than the 2.2 kg target.

**Limitations.**
- The simulation was run once with one mesh. No mesh-convergence study or reaction-force check (which should sum to 86.4 N) was done. The TPU leg properties were placeholder values tuned to the leg mass. Real TPU is stiffer, so the leg-related results are conservative.
- The VIBRATION message is a filtered level sampled at 2 Hz. It does not resolve the frequency content, so it cannot separate propeller blade-pass vibration from frame resonance.
- Vibration was measured at the flight controller, not at the microphone mount. Microphone-side vibration should be checked in the acoustic analysis (E5).

### Experiment 5 – Acoustic Acquisition and Propeller Noise

#### Purpose and scope

The acoustic subsystem of the Autonomous Acoustic Measurement Drone is intended to deliver a usable measurement signal to Smaart while the drone operates in a venue. The experiments characterized isolated propulsion noise, measured the effect of console compensation on the PA signal, and compared compensated operating spectra with the chamber references.

The Conceptual Design specifies continuous transmission with operator-selected measurement captures in Smaart. The Detailed DSP Design specifies an onboard chain using an MM 1 microphone, Xvive P1 phantom supply, THAT1510 preamplifier, Teensy 4.1 with Audio Shield, THAT1646 balanced output driver, and Shure wireless link. An 80 Hz second-order Butterworth HPF was proposed for onboard use. The experimental compensation used the console. Bernie Friesel built and personally funded the complete onboard DSP prototype, including the IC circuitry. The prototype was damaged when the buck converter polarity was accidentally reversed during test setup. It was never attached to the drone for these tests. The team evaluated compensation with a Yamaha QL1 at the ground station.

#### Test setup and data collection

The isolation-chamber tests were conducted on November 9, 2026. The Yamaha QL1 tests were conducted on November 27, 2026. One JBL PRX loudspeaker played pink noise for the PA excitation runs.

**Console test chain:** beyerdynamic MM 1 → Shure SLXD3 → Shure SLXD4 → Yamaha QL1 → aux out → Focusrite Scarlett (4th Gen, two inputs) → Smaart.

The microphone stayed in the same mounting position on the drone for all tests. The original isolation-chamber captures bypassed the QL1. For the remaining captures, `Comp` indicates that the QL1's **400 Hz high-pass filter (HPF)** was enabled. PA pink noise was used only in captures labeled `Pink`.

Each of the seven unique captures has one tab-delimited Smaart RTA export with 8,192 frequency bins, spaced approximately 2.93 Hz apart, and columns for frequency in hertz, level in dB, and peak in dB. The exported grid extends to 24 kHz. The experiments used the broadband RTA view shown in the screenshots. Data-bin coverage and usable measurement bandwidth are evaluated separately. The dataset contains one saved capture per condition. Averaging settings and capture durations are undocumented.

For each frequency band, we combined the exported Smaart levels on a linear power scale and reported the difference between the test and reference captures in dB. Negative values indicate a lower level in the test capture.

#### E5.1 — Isolated propulsion noise

##### Purpose and justification

Characterize the noise of the drone at two nominal operating points and establish propulsion-noise reference spectra for later comparison. Reducing propulsion noise matters because it can mask the PA response an engineer is trying to measure.

##### Procedure

The reported test was conducted in an anechoic chamber, which reduces reflected sound. The drone was held by two team members while throttle was controlled through the ArduPilot computer interface. This describes the historical test only; it is not recommended as a repeatable safety procedure. Future powered tests should use a rated restraint fixture, propeller exclusion zone and approved emergency shutdown procedure.

The Shure transmitter supplied phantom power to the MM 1 in the chamber and console setups. The Xvive P1 listed in the design was unused.

1. Use the drone and propulsion system (I10, I14, I15, I34, I38), mounted MM 1 (I39), Shure wireless link (I41–I42), and Smaart acquisition setup (I43) in the isolation chamber with the QL1 bypassed.
2. Set the drone to the original nominal 50% and 80% conditions with PA pink noise off.
3. Save one RTA trace and text export per setting as `Hover_50%` and `Hover_80%`.

##### Expected and actual results

The engineering expectation was strong low-frequency propulsion content, with the spectrum changing between the two operating points.

![50% throttle in the isolation chamber](Images/experimental/Hover_50_Iso.png)

*Figure 9. Uncompensated propulsion-noise spectrum at nominal 50% throttle in the isolation chamber.*

![80% throttle in the isolation chamber](Images/experimental/Hover_80_Iso.png)

*Figure 10. Uncompensated propulsion-noise spectrum at nominal 80% throttle in the isolation chamber.*

Both chamber traces showed strong low-frequency energy, supporting further investigation of low-frequency compensation. The 80% screenshot shows a 5.0 dB annotation. Its meaning is unconfirmed, so calculations use the text export as recorded with no offset correction.

#### E5.2 — Motor-off pink noise with and without compensation

##### Purpose and justification

Measure how the 400 Hz HPF affects the wanted PA signal. The expected result was greater attenuation at low frequencies with smaller differences at higher frequencies.

##### Procedure

1. Use the mounted MM 1 (I39), Shure wireless link (I41–I42), Smaart (I43), Yamaha QL1, Focusrite Scarlett, and PA pink-noise source. The console is I50 and the Scarlett interface is I51. One JBL PRX loudspeaker (I52) provided PA excitation.
2. With the drone motors off, play pink noise through the PA. Bypass the QL1 HPF and save `Pink_Uncomp`.
3. Enable the QL1 HPF at 400 Hz while leaving the rest of the setup unchanged. Save `Pink_Comp`.
4. Compare the exported levels by frequency band using the method above.

##### Results

| Frequency band | Compensated minus uncompensated |
|---|---:|
| 20–63 Hz | −35.9 dB |
| 63–125 Hz | −26.3 dB |
| 125–250 Hz | −18.9 dB |
| 250–500 Hz | −9.1 dB |
| 500 Hz–1 kHz | −9.0 dB |
| 1–4 kHz | −6.7 dB |
| 4–10 kHz | −1.4 dB |

![Motor-off pink-noise spectra with the 400 Hz high-pass filter on and off](Images/experimental/Pink_comp_VS_Uncomp.png)

*Figure 11. Motor-off pink-noise spectra with and without the 400 Hz high-pass filter.*

##### Interpretation

The largest reductions occurred below 250 Hz, consistent with the expected trend. The compensated capture was also about 9 dB lower in the two bands spanning 250 Hz–1 kHz. This is a material change to the wanted signal inside both design bandwidths. With the motors off and the HPF as the only changed setting, this pair measures the effect of enabling compensation on the recorded PA signal. Flight SNR and propulsion-noise attenuation require separate evidence.

#### E5.3 — Compensated ground spin and takeoff

##### Purpose and justification

Observe the signal delivered to Smaart under operating conditions and compare propulsion-only operating spectra with the chamber references using a ±3 dB band-level threshold.

##### Procedure

1. Use the same microphone mount, Shure wireless link, QL1, Scarlett interface, and Smaart setup. Enable the 400 Hz HPF.
2. With PA pink noise off, save `Hover_Comp` while the drone is armed on the ground with propellers spinning at an estimated 50% throttle. Save `Take_Off_Comp` during takeoff at an estimated 80% throttle or higher.
3. Use the JBL PRX loudspeaker (I52) for PA pink-noise playback and save a separate compensated takeoff capture as `Comp_Pink_Take_Off`.
4. Compare ground spin with the nominal 50% chamber run and takeoff with the nominal 80% chamber run. Overlay the compensated takeoff with pink noise against the motor-off uncompensated pink-noise baseline as a separate comparison.

##### Expected results

The operating captures were expected to show measurable audio in Smaart, with lower low-frequency levels than the corresponding uncompensated chamber references. The takeoff capture with pink noise was expected to contain both PA and propulsion energy.

##### Actual results

| Frequency band | Ground spin minus 50% chamber | Takeoff minus 80% chamber |
|---|---:|---:|
| 20–63 Hz | −24.4 dB | −26.8 dB |
| 63–125 Hz | −11.3 dB | −12.2 dB |
| 125–250 Hz | −3.5 dB | **−0.3 dB** |
| 250–500 Hz | +3.1 dB | +5.2 dB |
| 500 Hz–1 kHz | +4.2 dB | +7.0 dB |
| 1–4 kHz | +6.0 dB | +9.8 dB |
| 4–10 kHz | +18.7 dB | +17.4 dB |
| 10–20 kHz | +14.0 dB | +19.8 dB |

![Compensated takeoff spectrum without PA pink noise](Images/experimental/Take_Off_Comp.png)

*Figure 12. Takeoff spectrum with the 400 Hz high-pass filter enabled and PA pink noise off.*



![Compensated takeoff with pink noise versus the uncompensated motor-off pink-noise baseline](Images/experimental/Comp_Pink_Take_off_VS_Pink_Uncomp.png)

*Figure 13. Compensated takeoff with PA pink noise compared with the uncompensated pink-noise baseline recorded with the motors off.*

##### Interpretation

Smaart recorded a spectrum in all three conditions. Both propulsion-only operating captures measured substantially lower than their chamber references below 125 Hz and higher in all reported bands above 250 Hz. Only the 125–250 Hz takeoff band fell within ±3 dB of its reference among the reported band comparisons.

The chamber runs bypassed the QL1, and the later throttle values were estimates. Takeoff also changes the drone's motion and acoustic surroundings relative to the chamber test. These comparisons quantify the difference between the recorded operating spectra and the propulsion-noise references. The differences include the effects of routing and operating conditions, so they cannot establish how much the HPF alone reduced propulsion noise.

The overlay of `Comp_Pink_Take_Off` and `Pink_Uncomp` compares a combined PA and propulsion spectrum with the motor-off PA baseline. Both drone operation and compensation changed. The data do not include a matched HPF-off takeoff capture with pink noise, so the overlay cannot quantify the HPF's effect on takeoff SNR.

#### Comparison with the design requirements

| Requirement | Source | Experimental status |
|---|---|---|
| Continuous real-time audio suitable for Smaart | Conceptual Design | Audio reached Smaart during ground spin and takeoff. Sustained continuity and dropouts were not quantified. |
| Usable frequency range of 20 Hz–20 kHz | Conceptual Design | The exports cover the band. Usable response across it remains unverified. |
| Usable frequency range of 100 Hz–10 kHz | Detailed DSP Design | The exports cover the band. The HPF changed the wanted signal within it, and usable response across the full band remains unverified. |
| Relative response within ±3 dB of a trusted reference | Detailed DSP Design | The chamber-reference comparison exceeded ±3 dB in most reported bands. The chamber captures provide propulsion-noise baselines. A controlled frequency-response comparison against a trusted reference system remains unverified. |
| Same-position repeatability within ±3 dB | Conceptual Design | The mic mount was held fixed. There was one saved capture per condition, so same-condition repeatability remains unverified. |
| Propulsion noise does not dominate the usable band | Conceptual Design | Isolated propulsion noise was characterized. The PA and propulsion contributions during takeoff remain unresolved. |
| Onboard real-time filtering before wireless transmission | Conceptual and Detailed DSP Designs | The Teensy was damaged before these compensated tests. Filtering was applied on the QL1 after wireless reception. Onboard performance remains unverified. |
| Sampling rate of at least 44.1 kHz | Conceptual and Detailed DSP Designs | The exported grid is consistent with 48 kHz Smaart acquisition. Onboard sampling performance remains unverified. |
| End-to-end latency of 10 ms or less | Detailed DSP Design | Latency was not measured in the supplied RTA captures. |

#### Limitations and next validation

The fixed microphone mount reduced one source of variation. Routing, operating environment, takeoff dynamics, and estimated throttle limit the chamber-to-operation comparison. The expected results above are engineering expectations reconstructed for the report. No dated pretest hypothesis or setup log was supplied for this section.

For validation, collect at least three independent matched filter-on and filter-off captures per operating condition to estimate run-to-run variation. Use the same routing, gain, PA excitation, and capture window. Record the actual operating point, averaging settings, and trial count. Use same-position Smaart transfer-function captures against a trusted reference to evaluate magnitude accuracy and usable bandwidth, repeated captures to assess ±3 dB repeatability, and a dedicated timing test to measure latency. Retest using the repaired or replacement onboard DSP chain to verify sampling and filtering before transmission.

#### Conclusion

We used the QL1 to keep testing after the onboard DSP prototype failed. Smaart captured audio during ground spin and takeoff. With the motors off, the 400 Hz high-pass filter cut the PA pink noise most below 250 Hz and also reduced it within the intended measurement band. Most operating levels differed from the chamber references by more than 3 dB. A comparison with a stationary reference microphone is still needed to verify measurement accuracy.

#### Supporting files

| Evidence | Original filenames |
|---|---|
| Chamber references | `Hover_50%.txt`, `Hover_80%.txt`, `Hover_50%_Iso.png`, `Hover_80%_Iso.png` |
| Motor-off pink-noise comparison | `Pink_Uncomp.txt`, `Pink_Comp.txt`, `Pink_Uncomp.png`, `Pink_Comp.png`, `Pink_comp_VS_Uncomp.png` |
| Operating captures | `Hover_Comp.txt`, `Take_Off_Comp.txt`, `Comp_Pink_Take_Off.txt` and corresponding PNGs |
| Takeoff vs. motor-off baseline overlay | `Comp_Pink_Take_off_VS_Pink_Uncomp.png` |

### Supporting Analysis – Flight Endurance

Flight endurance affects the number of acoustic measurement locations that can be reached before recharging. Two flights were timed using the assembled aircraft (I44), 6S 8000 mAh battery (I15), motors (I10), ESCs (I14), propellers (I34), power module (I11), and distribution board (I13). No voltage or current logs were collected, and the remaining charge percentages were approximate.

| Trial | Flight time (min:s) | Approximate remaining charge (%) | Estimated full-charge endurance (min) |
|---|---:|---:|---:|
| 1 | 12:12 | 55 | 27.11 |
| 2 | 11:13 | 61 | 28.76 |
| Mean of measured trials | 11:42.5 | 58 | 27.94 |

Assuming each flight began at 100% charge and the average discharge rate remained constant, the estimated endurance is calculated as:

$$
t_{estimated}=\frac{t_{flight}}{1-SOC_{remaining}/100}
$$

The mean estimated full-discharge endurance is 27.94 minutes, or approximately 22.35 minutes with an assumed 20% charge reserve. These estimates suggest that the original 18–20 minute endurance objective may be achievable, but neither recorded flight directly demonstrated that duration. The mean row is calculated from the two flights and is not a third independent trial. Battery charge indication, wind, payload and flight profile may affect the estimate. No propulsion failures were reported. The anticipated final mass is approximately 3 kg if onboard DSP is omitted; actual takeoff mass remains to be measured.

**Statistical confidence.** Two flights give a mean full-discharge endurance of 27.9 min (SD 1.17 min). With n = 2, the 95% t-interval is wide: 17.5 to 38.4 min, because the t multiplier for one degree of freedom is 12.71. With the 20% reserve applied, the interval is 14.0 to 30.7 min. The lower bound of the full-discharge interval falls just below the 18 min requirement. The data are therefore consistent with meeting the requirement, but they do not demonstrate it at 95% confidence.

The extrapolation also has limits:
- It assumes the remaining-charge percentage falls in proportion to flight time. Charge estimates based on pack voltage are not linear.
- The 18–20 min estimate in the design was made for a 2.2 kg aircraft, and the built aircraft is heavier.

A direct test is recommended: at least three hovers flown from a full charge down to the reserve, each timed. That would replace the extrapolation with measured values. Each added flight narrows the interval quickly. With three flights and the same spread, the t multiplier drops from 12.7 to 4.3.

### Supporting Analysis – Link-Loss Failsafe and Emergency Stop

The conceptual design requires a safe landing or shutdown if communication fails, and an emergency shutdown function. In the tested configuration, the laptop sends every command over the SiK telemetry radio (I46), and there is no separate RC receiver. Loss of that link is therefore the most likely communication failure.

**Configuration.** `FS_GCS_ENABLE = 5` (land when the ground-station link is lost), `FS_GCS_TIMEOUT = 5 s`, `FS_OPTIONS = 0`. Pressing the K key in the flight script sends a forced disarm, which stops the motors immediately in any flight mode.

**Procedure (2026-11-09, propellers removed).**
1. Arm the aircraft with the flight script running a hover sequence.
2. Disconnect the ground telemetry radio from the laptop while the aircraft is in its "hover" state.
3. Wait without operator input, then read the flight controller's final mode and arm state.

**Result.** After the timeout, the flight controller switched to LAND (mode 9) and then disarmed on its own, with no operator input. The flight script reported the lost link and exited cleanly.

| Function | Trials | Result |
|---|---:|---|
| Link loss → LAND → disarm (propellers off) | 1 | 1 / 1 correct (Wilson 95% CI 21–100%) |
| Emergency stop (K) | Bench test on 11-09; in-flight presses on 11-19 and 11-22 | The motors stopped on every recorded press, including one accidental press at 0.8 m |

*Table 16. Failsafe and emergency-stop results.*

**Interpretation.** The required behavior was shown once. One trial verifies the configuration but gives little statistical confidence: the lower bound of the interval is 21%. The test should be repeated at least twice more under the final configuration, which uses the EAGLENest controller and its own link. It should also be repeated with the propellers on, at low height, over a soft surface. The emergency stop worked every time it was used. The accidental in-flight press shows it needs protection against unintended activation, such as a double-press or a guarded button on the handheld controller.

## Summary of Experimental Results

| Requirement | Experiment | Key result (95% confidence where applicable) | Status |
|---|---|---|---|
| Waypoint accuracy ±0.5 m | E1 | Mean error 9.01 → 3.81 ft after recalibration (p = 0.005); 4 / 13 landings within 0.5 m (13–58%); scatter after scale correction ≈ 0.6–0.8 m SD | **Not met.** Improved significantly; needs final position correction or an approved landing tolerance |
| Predefined route without manual input | E1 | 26 / 26 recorded trials completed autonomously; 1 additional flight failed from a compass fault | **Met** for tested routes; compass checks recommended |
| Position hold without GPS | E2 | Flow hold within 0.32 m in 4 / 4 holds; GPS spread 17× larger (9–33×, p < 0.001) | **Met** (outdoors, grass) |
| 360° obstacle scanning, correct direction | E3 | Correct direction after orientation fix; 315° coverage (front blocked) | **Partially met** |
| Detect obstacles within 6 m | E3 | Returns to 11.6 m (median per flight); people detected 1.1–4.8 m | **Met by sensor**; person-at-distance test pending |
| LiDAR data reliability | E3 | 97.8% → 48.8% availability after tip-over and near sunset (p < 0.001) | **Not met.** Cause to be isolated |
| 3 m obstacle standoff | E3 | Avoidance correct in replay; not flown with corrected orientation; controller gives warnings only | **Not met** |
| Vibration isolation | E4 | 54 / 54 flights below 30 m/s² (93–100%); peak 21.1 m/s² | **Met** |
| Durability / minimum load 2.3 kg | E4 | 0 / 7 impacts damaged the frame; FEA factor of safety 5.67 at 86.4 N | **Met** |
| Frame mass 400–500 g | E4 | 1,387 g modeled; > 500 g printed | **Not met.** Large structural margin allows lightening |
| Audio acquisition into Smaart and DSP validation | E5 | Audio captured during ground spin and takeoff. The 400 Hz console HPF changed the wanted PA signal. Most chamber-reference band differences exceeded ±3 dB. | **Partially demonstrated.** Acquisition demonstrated for saved captures. Accuracy, repeatability, usable bandwidth, onboard DSP, and latency remain unverified. |
| Flight time ≥ 18 min | Supporting | 27.9 min extrapolated; 95% CI 17.5–38.4 min (n = 2) | **Promising, not demonstrated** |
| Safe landing on link loss; emergency stop | Supporting | Link loss → LAND → disarm (1 / 1); emergency stop worked on every press | **Met in a single test.** Repeat on final configuration |

*Table 17. Summary of results against the success criteria.*

EAGLE completed 26 recorded routes autonomously, with one additional flight interrupted by a compass fault. Optical flow held position more consistently than GPS (E2). After recalibration, mean landing error dropped from 9.01 ft to 3.81 ft, and 4 of 13 landings fell within 0.5 m of the target (E1). The remaining random scatter of about 0.6–0.8 m means that the ±0.5 m tolerance needs either a final correction step or a tolerance agreed with the customer for acoustic positions. The frame is stiff, low in vibration and very durable, but it is roughly three times its mass target. The FEA shows a large structural margin, so lightening the frame is the clearest path to more flight time.

The largest open risks are in obstacle handling. The LiDAR reports correct directions, but its data dropped to about half availability in the final session, and automatic avoidance has not been flown in its corrected form. Until these are resolved, the system should be operated with a human observer and the controller's obstacle warnings.

These experiments do not yet show that the complete system is more efficient than manual acoustic data collection. Further testing should compare the total time to collect valid measurements at the same locations using the drone and a human operator, including travel, landing, settling and measurement time, with at least three comparable routes per method. Motor-off acoustic measurements should also be compared against a stationary reference microphone. The custom handheld controller (EAGLENest) carries the commands, parameters and safety rules proven in these tests, but it has not yet flown the aircraft; all experiments used the laptop flight scripts. Indoor testing on a venue-representative floor is the next major step. The revised success criteria and changes from the conceptual design should be confirmed with the instructor/advisor.

## Documenting and Tracking Components

The following register is populated from the current purchasing BOM. All items are stored in the Capstone Lab, Brown Hall, except personal equipment as noted. Additional major equipment referenced by the experiments is listed separately with provisional IDs so that the team can account for borrowed, supplied and previously acquired equipment. Blank fields must be completed from actual purchase and inventory records. Costs are extended line costs, not unit costs. The LiDAR price is carried over from the BOM pending confirmation of the replacement purchase price.

| Item # | Description | Quantity | Vendor/Source | Storage Location (Lab Station / Box #) | Date Received | Condition (New/Used) | Notes (Experiment Used, Damaged, Returned) | Cost ($) |
|---|---|---:|---|---|---|---|---|---:|
| I01 | USB-C to Micro-B cable | 1 | Adafruit | Capstone Lab, Brown Hall | 10/23/2026 | | | 3.50 |
| I02 | Zero4U 4-port USB hub | 1 | UUGear | Capstone Lab, Brown Hall | 10/23/2026 | | | 9.95 |
| I03 | PETG-CF filament | 2 | ELEGOO | Capstone Lab, Brown Hall | 10/23/2026 | | | 37.98 |
| I04 | TPU flexible filament | 1 | OVERTURE | Capstone Lab, Brown Hall | 10/23/2026 | | | 22.99 |
| I05 | 5-inch HDMI touchscreen | 1 | XYGStudy | Capstone Lab, Brown Hall | 10/23/2026 | | | 49.99 |
| I06 | Double-sided perfboard | 1 | PATIKIL | Capstone Lab, Brown Hall | | | | 7.29 |
| I07 | Tactile pushbutton assortment | 1 | TWTADE | Capstone Lab, Brown Hall | 10/23/2026 | | | 8.99 |
| I08 | Heat shrink kit | 1 | Ginsco | Capstone Lab, Brown Hall | 10/23/2026 | | | 8.49 |
| I09 | M2/M3 standoff kit | 1 | FOSA Store | Capstone Lab, Brown Hall | 10/23/2026 | | | 12.99 |
| I10 | SunnySky V4008 380KV brushless motor | 4 | Buddy RC | Capstone Lab, Brown Hall | 10/23/2026 | | | 247.96 |
| I11 | PM02 V3 power module | 1 | Holybro | Capstone Lab, Brown Hall | 10/23/2026 | | | 24.99 |
| I12 | 1.25 mm connector kit | 1 | YUYING | Capstone Lab, Brown Hall | 10/23/2026 | | | 10.99 |
| I13 | 5A BEC distribution board | 1 | TFBEJUMILT | Capstone Lab, Brown Hall | 10/23/2026 | | | 45.89 |
| I14 | DYS 40A 2–6S brushless ESC | 4 | DYSRC | Capstone Lab, Brown Hall | 10/23/2026 | | | 85.60 |
| I15 | 6S 8000mAh battery | 1 | Tattu G | Capstone Lab, Brown Hall | 10/23/2026 | | | 161.99 |
| I16 | 5000mAh USB-C power bank | 1 | Nitecore | Capstone Lab, Brown Hall | 10/23/2026 | | | 39.95 |
| I17 | SLAMTEC RPLIDAR C1 2D LiDAR (Amazon ASIN B0CMTXV5RC) | 1 | Amazon; seller to confirm | Capstone Lab, Brown Hall | 10/23/2026 | | | 74.99 |
| I18 | SPDT toggle switch | 1 | E-Switch | Capstone Lab, Brown Hall | 10/23/2026 | | | 2.93 |
| I19 | 2-axis analog joystick | 2 | Adafruit | Capstone Lab, Brown Hall | 10/23/2026 | | | 11.90 |
| I20 | MCP3008 10-bit SPI ADC | 1 | Microchip Technology | Capstone Lab, Brown Hall | 10/23/2026 | | | 3.12 |
| I21 | Panel-mount USB-C cable | 1 | Adafruit | Capstone Lab, Brown Hall | 10/23/2026 | | | 4.95 |
| I22 | USB-A to Micro-B cable | 1 | CVILUX USA | Capstone Lab, Brown Hall | 10/23/2026 | | | 1.18 |
| I23 | M2.5 × 10 mm screws | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 6.13 |
| I24 | M2.5 × 12 mm screws | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 6.13 |
| I25 | M2.5 nylon locknuts | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 8.62 |
| I26 | M4 × 20 mm screws | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 6.88 |
| I27 | M4 nylon locknuts | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 4.92 |
| I28 | Stainless hex standoff | 8 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 36.96 |
| I29 | 8-32 × 9/16 in screws | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 3.55 |
| I30 | 8-32 nylon locknuts | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 3.90 |
| I31 | 8-32 × 11/16 in screws | 1 |  | Capstone Lab, Brown Hall | 10/23/2026 | | | 12.53 |
| I32 | Micro USB OTG cable | 1 | Tech Cabin | Capstone Lab, Brown Hall | 10/23/2026 | | | 17.69 |
| I33 | 8A UBEC 5V/6V | 1 | HENGE | Capstone Lab, Brown Hall | | | | 15.46 |
| I34 | 13×5 propellers, MR (CCW) / MRP (CW) | | | Capstone Lab, Brown Hall | 10/23/2026 | | E1–E4. Broken in the 11-09 flip; chipped set replaced 11-17; left pair replaced after the 11-19 landing tip-over. Verify count on hand | |
| I35 | Measuring tape | | | Capstone Lab, Brown Hall | 10/23/2026 | | Verify acquisition and condition | |
| I36 | Pixhawk 2.4.8 flight controller (clone), ArduCopter 4.7.1. Replaces the Pixhawk 6C Mini in the design | 1 | | Capstone Lab, Brown Hall | 10/23/2026 | Used | E1–E4, failsafe. Micro-USB port broken (11-21); use telemetry or SD card | |
| I37 | MicoAir MTF-01P optical flow + rangefinder. Replaces the Holybro H-Flow in the design | 1 | MicoAir | Capstone Lab, Brown Hall | 10/23/2026 | | E1, E2 | |
| I38 | Laptop with pymavlink flight scripts (hover_test.py) and Mission Planner | 1 | Team member | Personal equipment (team member) | 10/23/2026 | Used | E1–E4, failsafe. Personal equipment | |
| I39 | beyerdynamic MM 1 microphone | 1 | Audio program | | | | E5. Program-owned. | |
| I40 | Xvive P1 phantom power supply |  | Acquisition to confirm | | | | Planned in design. Unused in E5. | |
| I41 | Shure SLXD3 transmitter | 1 | Audio program | | | | E5. Supplied mic phantom power. Program-owned. | |
| I42 | Shure SLXD4 receiver | 1 | Audio program | | | | E5. Program-owned. | |
| I43 | Smaart subscription and analysis station | 1 | Audio program (subscription) | | | | E5. Program-owned subscription. Computer ownership to confirm. | |
| I44 | Assembled custom frame/aircraft | | | Capstone Lab, Brown Hall | 10/23/2026 | | Verify acquisition and condition | |
| I45 | Raspberry Pi Zero 2 WH | 1 | Sean Ike | Capstone Lab, Brown Hall | 10/23/2026 | | Good condition, personally owned | |
| I46 | Holybro SiK telemetry radio kit | 1 | Sean Ike | Capstone Lab, Brown Hall | 10/23/2026 | | Good condition, personally owned | |
| I47 | Teensy 4.1 and Audio Shield | 1 set | Bernie Friesel | | | | DSP prototype damaged during setup after buck converter polarity reversal. Personally funded and retained by Bernie. Shield condition to confirm. | |
| I48 | Onboard DSP analog circuitry and ICs | 1 assembly | Bernie Friesel | | | | Built and personally funded by Bernie. Retained by Bernie. Output driver part and component condition to confirm. | |
| I49 | Holybro M8N GPS module (u-blox NEO-M8N) | 1 | Holybro | Capstone Lab, Brown Hall | 10/23/2026 | | E1, E2 (speed check and comparison only) | |
| I50 | Yamaha QL1 console | 1 | Audio program | | | | E5. Program-owned. | |
| I51 | Focusrite Scarlett audio interface (4th Gen, two inputs) | 1 | Audio program | | | | E5. Program-owned. | |
| I52 | JBL PRX loudspeaker | 1 | | | | | E5. Pink-noise playback. Exact model and ownership to confirm. | |

**Recorded purchasing BOM total:** $1,001.38. Additional equipment costs and any replacement price adjustment are not included.

### Experiment Usage and Condition Tracking

| Experiment | Inventory items | Condition changes / damage | Return or storage status |
|---|---|---|---|
| E1 – Position accuracy | I10, I11, I13–I15, I34–I38, I44, I46, I49 | Propellers per I34 notes. Excluded 11-23 tip-over: no frame damage | |
| E2 – Position hold | I10, I11, I13–I15, I34, I36–I38, I44, I46, I49 | None | |
| E3 – LiDAR | I17, I36, I38, I44, I46 | LiDAR data availability degraded after 11-23 tip-over; connector and mount to inspect | |
| E4 – Frame | I03, I04, I10, I14, I34, I36, I44 | 7 impacts, no frame damage; propellers per I34 | |
| E5 – Acoustic acquisition and propulsion noise | I10, I14, I15, I34, I38–I39, I41–I43, I50–I52. | Onboard prototype (I47–I48) damaged during test setup and bypassed for E5. | Personally funded DSP prototype retained by Bernie. Audio equipment remains Audio program property. |
| Supporting endurance flights | I10, I11, I13–I15, I34, I44 | No propulsion failures reported; physical condition to confirm | |
| Supporting failsafe test | I10, I14, I15, I36, I38, I46 (propellers removed) | None | |

### Final Inventory Check

- [ ] Confirm every purchased, borrowed and assigned component is listed.
- [ ] Confirm received dates, storage locations, costs and quantities.
- [ ] Record damaged, consumed, modified and returned items.
- [ ] Reconcile physical inventory and clean laboratory stations.
- [ ] Confirm final inventory with instructor/advisor.

**Final inventory verification date:**

**Verified by:**



## Statement of Contributions

**Elliot Lovins**

- **Experiment design:** Contributed to identifying the critical requirements for the flight platform and to designing the position-accuracy, position-hold, LiDAR, frame, and link-loss experiments, including their procedures, acceptance criteria, and statistical methods.
- **Drone build and integration:** Designed the frame in Fusion 360, 3D printed the frame parts, and assembled the aircraft. Wired and configured the flight controller, propulsion electronics, and telemetry radio. Handled placement, mounting, and wiring of the optical-flow/rangefinder, LiDAR, and GPS sensors, and their configuration in ArduPilot.
- **Software:** Developed the Python flight-test scripts used to command the autonomous test flights and record their telemetry logs, along with the sensor setup and calibration tools. Contributed to the EAGLENest controller software.
- **Experiment execution:** Operated the aircraft and flight software during flight testing. Recorded the onboard telemetry logs used alongside the team's manually measured results. Performed the optical-flow recalibration and the LiDAR configuration and direction checks.
- **Data analysis:** Analyzed the flight telemetry logs, contributed statistical analysis of the experimental results, ran the Fusion 360 frame stress study, and generated figures.
- **Reporting:** Contributed to writing and revising the experimental analysis report and updating the flight-hardware entries of the component inventory.

**Bernie Friesel**

- **Build and integration:** I built and funded the onboard DSP prototype, including the microphone preamplifier, Teensy 4.1 and Audio Shield, and balanced output circuitry. After the prototype was damaged during test setup, I configured the Yamaha QL1 and Focusrite Scarlett to capture audio from the drone-mounted microphone in Smaart.
- **Experiment design and execution:** I led the acoustic testing, including the 50% and 80% isolation-chamber runs, the motor-off pink-noise comparison with the 400 Hz high-pass filter on and off, and the compensated ground-spin and takeoff tests. I also helped design and run the position-accuracy experiment.
- **Data analysis:** I analyzed the exported Smaart spectra to compare compensated ground spin and takeoff against the chamber references. I also compared the motor-off pink-noise captures to quantify how much the filter changed the PA signal we wanted to measure.
- **Reporting:** I wrote and revised the acoustic experimental analysis, documented the change from onboard DSP to console-based testing, and compared the measurements with the original design requirements. I also updated the component inventory to record the prototype damage and distinguish personally funded parts from Audio Program equipment.

**Jackson Phillips**

- **Build and integration:** Assisted in the construction and integration of the power and propulsion subsystem and gathered weight data for the individual drone components.
- **Experiment design:** Assisted in conducting the positional accuracy experiments by measuring the drone's displacement from its intended position using a measuring tape. Conducted flight endurance testing and recorded flight times and remaining battery percentages.
- **Data analysis:** Organized and analyzed the positional accuracy data, calculated improvements following recalibration, and generated graphs and tables to illustrate the experimental results. Analyzed flight time data to estimate overall flight endurance.
- **Reporting:** Contributed to writing and revising the experimental analysis report, including the positional accuracy results, flight endurance analysis, and graphical representations of the collected data.

**Mashoud Moussa Modi**

- **Frame design and development:** Developed the original H-frame design concept for the drone, considering structural stability, weight distribution, component placement, and durability. Assisted in modeling and refining the frame in Fusion 360 to accommodate the drone's internal components and propulsion system.
- **Build and integration:** Assisted in the 3D printing and fabrication of the drone frame using carbon fiber-reinforced PETG, helping bring the original design concept into a functional physical prototype.
- **Experiment design and execution:** Assisted in conducting the autonomous positional accuracy experiments by measuring the displacement between the drone's actual landing position and its intended target using a measuring tape, both before and after optical-flow recalibration.
- **Frame vibration and durability (Experiment 4):** Conducted the experimental evaluation of the frame's vibration, structural strength, stiffness, and durability. Evaluated vibration levels across flight tests, structural performance following impacts, finite element analysis (FEA) results, and frame mass against the original design requirements.
- **Data analysis:** Analyzed the frame's experimental performance, identified areas for improvement, and evaluated opportunities to reduce frame weight while maintaining sufficient structural strength and durability.
- **Reporting:** Contributed to writing and revising the experimental analysis report, with primary responsibility for Experiment 4 – Frame Vibration and Durability, including the experimental procedures, results, interpretation, limitations, and recommendations for future improvements.

**Sean Ike**

- **Controller design and development:** Designed and built the EAGLENest handheld drone controller, integrating the Raspberry Pi, touchscreen display, joysticks, telemetry radio, power system, and supporting electronics into a functional controller subsystem.
- **Software:** Developed the EAGLENest controller software to provide operator controls, telemetry and flight-status monitoring, and safety functions. Incorporated the flight commands, parameters, and safety rules established during the team's testing into the controller software.
- **Experiment execution:** Assisted with the setup and execution of most of the team's experiments, including testing conducted independently of the handheld controller. Supported hands-on flight testing, observations, and collection of experimental measurements alongside other team members.
- **Integration and testing:** Helped integrate the controller subsystem with the drone's telemetry and control architecture and supported evaluation of the overall system during experimental development.
- **Data analysis:** Compared the drone’s response and performance with the flight commands used during testing, including takeoff, movement, hovering, landing, and safety functions. Evaluated how the observed results informed the controller software and its telemetry monitoring.
- **Reporting:** Revised sections of the experimental analysis describing flight commands, telemetry communication, and controller-related hardware and software. Updated component references and clarified how the flight-test procedures and results related to the EAGLENest controller.
