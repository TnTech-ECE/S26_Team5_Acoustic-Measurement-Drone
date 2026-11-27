# Experimental Analysis

## Introduction

&nbsp; &nbsp; &nbsp; &nbsp; The Electronic Acoustic Gathering and Logging Equipment (EAGLE) project was developed to improve the efficiency of acoustic data collection in stadiums and performance venues. The original design consisted of an autonomous drone capable of collecting and transmitting acoustic data while navigating predefined measurement locations. During development, the measurement strategy shifted toward landing at each location before collecting acoustic data. This approach is intended to eliminate propeller-generated noise during measurements by stopping the motors and to reduce the need for onboard digital filtering. Consequently, positional accuracy became a more important aspect of the final design.

The experimental analysis evaluates autonomous positioning, acoustic acquisition, power and propulsion, obstacle avoidance, and controller integration. The results are compared with the original conceptual design and the revised project objective. Results that were not measured are identified separately from experimental findings.

## Designing Experiments

| Experiment | Critical requirement | Evaluation method |
|---|---|---|
| E1 – Position accuracy | Repeatable autonomous travel to measurement locations | Two-dimensional endpoint error before and after recalibration |
| E2 – Acoustic acquisition | Wireless audio acquisition and characterization of propeller noise | Smaart frequency-domain measurements at 50% and 80% throttle |
| E3 – Flight endurance | Minimum 18 minutes; target approximately 20 minutes | Recorded flight duration and approximate remaining battery charge |
| E4 – Internal components | Autonomous navigation and obstacle avoidance | Qualitative integration observations |
| E5 – Controller | Manual/autonomous control and communication | Integration status; aircraft tests pending |
| E6 – Measurement efficiency | Reduce time required to gather spatial acoustic data | Proposed comparison with manual collection; not conducted |

The conceptual design also specifies a waypoint accuracy of ±0.5 m, although the landing-specific accuracy objective was established later with the theoretical customer. The original waypoint metric is retained as a reference, not represented as an approved landing tolerance.

**Instructor/advisor approval:** [Team to document approval, date, and revised acceptance criteria.]

## Conducting Experiments, Analyzing Results and Drawing Conclusions

### Experiment 1 – Autonomous Position Accuracy

#### Purpose and Justification

The purpose of this experiment was to determine the ability of the drone to travel a specified horizontal distance without manual flight input. Accurate positioning is particularly important under the revised measurement strategy because acoustic measurements must be associated with known locations. GPS was not used as the primary positioning method because it did not provide the accuracy required by the application. Optical flow and LiDAR were used in the tested configuration.

#### Detailed Procedure

The experiment was conducted on a football field using existing hashmarks and yard markers as reference points. The following procedure describes the reported method; unrecorded settings are identified for completion.

1. Establish a starting position and intended stopping position using field markings and a measuring tape (I35).
2. Prepare the aircraft using the propulsion assembly (I10, I14, I15, I34), power electronics (I11, I13), Pixhawk flight controller (I36), optical flow sensor (I37), and LiDAR (I17).
3. Enter the commanded horizontal distance through the computer-based flight software (I38). Record the initial calibration settings and test conditions.
4. Command autonomous travel to the intended position. No manual travel input was used during the trials.
5. Measure the final left/right and forward/backward displacement relative to the intended stopping position using I35. Record both measurements in feet.
6. Repeat three independent trials at 15, 30, 45 and 60 ft and perform one independent 150 ft one-way trial.
7. Recalibrate the positioning system and repeat the same series of distances and trial counts.

**Recalibration procedure and settings:** [Team member to describe exactly what was changed.]

**Flight altitude, speed, landing/hover endpoint definition, dates and weather:** [Team to complete.]

#### Expected Results

Recalibration was expected to reduce systematic position error and improve repeatability. Longer travel distances were expected to provide additional information about accumulated positioning error.

#### Data Collection and Trials

A total of 26 independent trials were recorded, 13 before and 13 after recalibration. Three repetitions at each shorter distance provide a preliminary assessment of repeatability. Only one trial per calibration condition was performed at 150 ft, so repeatability at that distance cannot be determined.

Positive x represents rightward deviation and positive y represents forward deviation. Negative values represent leftward and backward deviation. All commands were to the left, so a negative x error indicates overshoot. The 150 ft trial was a one-way test, not a return-to-start test.

The magnitude of endpoint error is calculated using:

$$
e = \sqrt{(\Delta x)^2+(\Delta y)^2}
$$

$$
\%\text{ Error}=\frac{e}{d_{commanded}}\times100
$$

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

| Distance (ft) | Trials per condition | Before mean (ft) | After mean (ft) | Before SD (ft) | After SD (ft) | Reduction (%) |
|---:|---:|---:|---:|---:|---:|---:|
| 15 | 3 | 3.40 | 1.08 | 0.57 | 0.61 | 68.12 |
| 30 | 3 | 6.19 | 3.57 | 0.91 | 1.35 | 42.27 |
| 45 | 3 | 10.28 | 3.80 | 1.34 | 2.05 | 63.06 |
| 60 | 3 | 12.11 | 3.97 | 2.08 | 2.03 | 67.26 |
| 150 | 1 | 21.24 | 12.33 | N/A | N/A | 41.94 |

![Positional accuracy scatter plot](experimental_assets/position_accuracy.png)

*Figure 1. Recorded endpoint deviations relative to the respective intended stopping positions.*

#### Interpretation and Conclusions

When all individual trials are weighted equally, mean error decreased from 9.01 ft to 3.81 ft, a reduction of 57.68%. The sample standard deviation across all errors decreased from 5.13 ft to 3.11 ft; these pooled values include multiple commanded distances and therefore do not isolate repeatability at any single distance. Before recalibration, every trial overshot in the commanded direction. Following recalibration, most trials undershot, indicating that systematic error remains. The 150 ft endpoint error decreased from 21.24 ft to 12.33 ft. Four of the 13 post-recalibration trials were within the original 0.5 m waypoint reference when interpreted as a radial error limit. The revised landing accuracy requirement has not yet been quantified.

Wind, optical flow sensitivity to surface texture and lighting, calibration changes, tape alignment and inconsistent endpoint definition can influence the results. Future testing should document wind speed, maintain consistent altitude and heading, repeat the longer-distance trials, test additional directions, and evaluate final landing position independently of in-flight position estimates. The experiment demonstrates improvement but does not establish complete positional accuracy or a validated landing workflow.

### Experiment 2 – Acoustic Acquisition and Propeller Noise

#### Purpose and Justification

The purpose was to characterize noise generated by the propulsion system and determine whether acoustic data could be acquired and transmitted to Smaart. Propeller noise is a significant limitation when trying to measure the acoustic response of a venue while airborne.

#### Detailed Procedure

The reported test was conducted in an anechoic chamber, which reduces reflected sound. The drone was held by two team members while throttle was controlled through the ArduPilot computer interface. This describes the historical test only; it is not recommended as a repeatable safety procedure. Future powered tests should use a rated restraint fixture, propeller exclusion zone and approved emergency shutdown procedure.

1. Install the front-mounted omnidirectional measurement microphone (I39) and connect the phantom power and wireless audio path (I40–I42).
2. Connect the ground station running Smaart (I43) and configure the aircraft flight software (I38).
3. Operate the propulsion system (I10, I14, I15, I34) at a commanded 50% throttle and capture the frequency-domain response in Smaart.
4. Repeat at 80% throttle using the same microphone arrangement.
5. Compare the resulting spectra and identify frequency regions containing substantial propulsion noise.

**Microphone gain, analyzer settings, recording duration, fixture details and test date:** [Team to complete.]

#### Expected Results

The propulsion system was expected to introduce substantial low-frequency noise, with the spectral response varying with throttle. The wireless link was expected to deliver a signal that could be analyzed by Smaart.

#### Data Collection and Trials

The collected data consisted of frequency (Hz) and displayed level (dB) at two throttle settings. The provided Smaart plot is the available record. The number of independent repeated acquisitions, averaging settings and absolute level reference were not recorded in the supplied results; statistical repeatability and absolute SPL cannot be established.

#### Actual Results

![Measured acoustic response](experimental_assets/acoustic_measurements.png)

*Figure 2. Supplied Smaart acoustic measurements at the tested throttle settings.*

The team successfully transmitted unfiltered acoustic data and generated frequency-domain plots at 50% and 80% throttle. The spectra show substantial low-frequency propulsion noise. A second-order Butterworth high-pass filter with an 80 Hz cutoff was proposed, but it was never implemented onboard. Its theoretical response is not a measured compensation result.

#### Interpretation and Conclusions

The audio acquisition and wireless transmission objectives were demonstrated under the chamber test conditions. The original onboard filtering objective was not completed. A high-pass filter could also attenuate useful low-frequency venue content, so removal of propeller noise cannot be inferred from the proposed response. The revised approach is to land and stop the motors before collecting data, with additional filtering through an external audio console as a future objective. This revised workflow has not yet been validated against a stationary reference microphone. Holding the aircraft may have altered vibration and loading compared with free flight; chamber results should not be treated as representative of every venue or flight condition.

### Experiment 3 – Power and Propulsion Endurance

#### Purpose and Justification

The purpose was to evaluate battery endurance and determine whether the propulsion subsystem can support the original minimum 18-minute flight requirement and the approximate 20-minute target. Flight endurance affects the number of acoustic measurement locations that can be reached without stopping to recharge.

#### Detailed Procedure

1. Prepare the 6S 8000 mAh battery (I15), four 380 KV motors (I10), four 40 A ESCs (I14), propellers (I34), power module (I11), distribution board (I13) and assembled aircraft (I44).
2. Record initial state of charge and aircraft mass before flight where available.
3. Operate the aircraft and record the elapsed flight duration using the available timing method.
4. End the flight and record the approximate remaining battery percentage.
5. Repeat under comparable conditions. Inspect propulsion components for damage or abnormal operation after flight.

**Initial charge, timing method, flight profile, payload configuration and test dates:** [Team to complete. Initial charge was not documented in the supplied data.]

#### Expected Results

The propulsion system was expected to support stable flight without component failures. Based on the conceptual design, the minimum intended endurance was 18 minutes with a target near 20 minutes under optimized conditions.

#### Actual Results

| Trial | Recorded flight time (min:s) | Approx. remaining charge (%) | Estimated used charge if starting at 100% (%) | Linear full-charge equivalent (min) |
|---|---:|---:|---:|---:|
| 1 – measured | 12:12 | 55 | 45 | 27.11 |
| 2 – measured | 11:13 | 61 | 39 | 28.76 |
| Mean of two measured trials | 11:42.5 | 58 | 42 | 27.94* |
| Illustrative third point – not tested | 11:43 | 58 | 42 | 27.90 |

*Mean of individual full-charge equivalents. The illustrative third point is the rounded mean of the two observed flights, not an independent experiment, and is excluded from all experimental statistics.*

No voltage, current, energy or power-consumption logs were collected. The remaining charge values are approximate. No propulsion component failures were reported. The anticipated final aircraft mass is approximately 3 kg if onboard DSP is omitted; this is an estimate, not a measured test mass.

#### Interpretation and Conclusions

Assuming fully charged starting batteries and a constant average charge consumption rate, an equivalent flight duration can be estimated using:

$$
 t_{estimated}=\frac{t_{flight}}{(100-SOC_{remaining})/100}
$$

The average full-discharge equivalent is approximately 27.9 minutes. This value is theoretical and should not be interpreted as a safe operating flight duration. Retaining a 20% charge reserve gives an illustrative estimate of approximately 22.4 minutes; a 20% reserve is an analytical assumption, not a verified battery cutoff. The actual recorded flights were shorter than 18 minutes and ended with substantial indicated charge remaining, so the endurance requirement appears feasible but has not been directly demonstrated. Battery percentage may not vary linearly with time, and changes in wind, throttle, battery condition and payload can influence endurance.

The final estimated mass exceeds the original near-2.2 kg design target. Further testing should measure actual takeoff mass, record starting and ending charge, log current and voltage, and conduct at least three independent endurance trials to a conservative predefined landing threshold. The propulsion system operated without reported failures, but thermal margins and electrical efficiency were not quantified.

### Experiment 4 – Internal Components and Obstacle Avoidance

#### Purpose and Justification

The purpose was to evaluate integration of the flight controller, optical flow sensor and LiDAR for autonomous travel and obstacle avoidance without reliance on GPS.

#### Procedure and Expected Results

The aircraft was configured using the computer-based flight software (I38), Pixhawk (I36), optical flow sensor (I37) and LiDAR (I17). Commanded travel was evaluated through Experiment 1. Obstacle avoidance functionality was observed during development. The conceptual design called for obstacle detection at a minimum range of 6 m and a minimum horizontal clearance of 3 m. A quantitative test protocol should use a controlled test area, marked distances, a suitable obstacle and repeated approaches at predefined speeds and headings, with an independent safety observer.

#### Actual Results and Conclusions

The team reported that the aircraft could be configured to fly to specified positions autonomously and that LiDAR obstacle avoidance operated well in qualitative observations. No quantitative obstacle distance, detection-rate or response-time data were supplied, and the number of obstacle tests is unknown. Therefore, the original numerical clearance and range criteria are unverified. The replacement LiDAR is recorded in the inventory using the supplied Amazon listing identifier. The final model label and interface should be confirmed by the team; the purchase listing could not be independently verified. Environmental mapping and complete autonomous multi-location landing missions were not demonstrated by the supplied results.

### Experiment 5 – Custom Controller Integration

#### Purpose and Justification

The custom controller was intended to provide a portable operator interface for manual commands, supervisory mode selection and telemetry.

#### Procedure and Expected Results

A future integration test should connect the Raspberry Pi (I45), touchscreen (I05), joystick inputs (I19), MCP3008 (I20), mode switch (I18), USB hub (I02), power bank (I16) and radio link (I46). Verify input readings with propellers removed, establish communication with the flight controller, verify mode selection and telemetry, and then conduct controlled aircraft testing after bench validation. The same computer-developed software is intended to support controller operation.

#### Actual Results and Conclusions

The custom controller had not been connected to the aircraft at the time of reporting. No controller-specific flight, range, latency, touchscreen integration or mode-switching measurements were provided. Computer-based autonomous control was demonstrated, but that does not establish operation of the handheld controller. Controller integration remains an incomplete objective.

### Experiment 6 – Acoustic Data Collection Efficiency

#### Purpose and Justification

The revised project objective is to collect acoustic data more efficiently than manual microphone relocation. Landing before measurement is intended to reduce propulsion noise without requiring onboard DSP.

#### Proposed Procedure

1. Define a common set of measurement locations and a consistent acoustic measurement duration.
2. Use the drone (I44) and audio acquisition equipment (I39–I43) to travel, land, stop the motors and collect measurements at each location.
3. Repeat the same measurement route manually using the same microphone and analysis equipment where practicable.
4. Record total elapsed time, valid measurements, setup time, repositioning time, landing error and any repeated measurements. Use at least three comparable routes per method and alternate the order to reduce practice and environmental biases.

#### Expected Results and Actual Results

The drone is expected to reduce manual relocation effort, but landing, settling and repositioning may offset travel-time savings. No direct time comparison with manual collection was performed, and no completed landing-based measurement sequence was documented. Consequently, improved overall efficiency remains an objective rather than a demonstrated result.

## Summary of Experimental Results

| Success criterion | Evaluation | Status |
|---|---|---|
| Autonomous commanded travel | 26 independent travel trials | Demonstrated for tested routes |
| Position accuracy | 57.68% reduction in pooled mean error; residual deviations remain | Partially met; landing tolerance pending |
| Wireless acoustic acquisition | Unfiltered Smaart plots obtained | Demonstrated under tested conditions |
| Onboard digital filtering | Proposed filter never implemented | Not met; revised approach planned |
| Flight endurance ≥18 min | Two flights of 12:12 and 11:13; extrapolated reserve-limited endurance ~22.4 min | Promising, not directly verified |
| Aircraft mass near 2.2 kg | Final configuration estimated near 3 kg | Estimated above target |
| Obstacle clearance and detection range | Qualitative obstacle avoidance only | Partially demonstrated; quantitative criteria unverified |
| Handheld controller integration | Not connected to aircraft | Not met at reporting date |
| Improved measurement efficiency | No manual-versus-drone comparison | Not verified |

The project demonstrated autonomous travel, improved endpoint accuracy following recalibration, wireless acoustic acquisition and functional propulsion. The primary remaining limitations are positional accuracy under varying environmental conditions, integration of the handheld controller, validation of landing-based acoustic measurements and demonstration of efficiency relative to manual collection. The transition away from onboard DSP should be finalized before updating the system requirements and validating the final configuration.

## Documenting and Tracking Components

The following register is populated from the current purchasing BOM. Additional major equipment referenced by the experiments is listed separately with provisional IDs so that the team can account for borrowed, supplied and previously acquired equipment. Blank fields must be completed from actual purchase and inventory records. Costs are extended line costs, not unit costs. The LiDAR price is carried over from the BOM pending confirmation of the replacement purchase price.

| Item # | Description | Quantity | Vendor/Source | Order # / ID | Storage Location (Lab Station / Box #) | Date Acquired | Condition (New/Used) | Notes (Experiment Used, Damaged, Returned) | Cost ($) |
|---|---|---:|---|---|---|---|---|---|---:|
| I01 | USB-C to Micro-B cable | 1 | Adafruit |  | | | | | 3.50 |
| I02 | Zero4U 4-port USB hub | 1 | UUGear |  | | | | | 9.95 |
| I03 | PETG-CF filament | 2 | ELEGOO |  | | | | | 37.98 |
| I04 | TPU flexible filament | 1 | OVERTURE |  | | | | | 22.99 |
| I05 | 5-inch HDMI touchscreen | 1 | XYGStudy |  | | | | | 49.99 |
| I06 | Double-sided perfboard | 1 | PATIKIL |  | | | | | 7.29 |
| I07 | Tactile pushbutton assortment | 1 | TWTADE |  | | | | | 8.99 |
| I08 | Heat shrink kit | 1 | Ginsco |  | | | | | 8.49 |
| I09 | M2/M3 standoff kit | 1 | FOSA Store |  | | | | | 12.99 |
| I10 | 380KV brushless motor | 4 | Buddy RC |  | | | | | 247.96 |
| I11 | PM02 V3 power module | 1 | Holybro |  | | | | | 24.99 |
| I12 | 1.25 mm connector kit | 1 | YUYING |  | | | | | 10.99 |
| I13 | 5A BEC distribution board | 1 | TFBEJUMILT |  | | | | | 45.89 |
| I14 | 40A 2–6S brushless ESC | 4 | DYSRC |  | | | | | 85.60 |
| I15 | 6S 8000mAh battery | 1 | Tattu G |  | | | | | 161.99 |
| I16 | 5000mAh USB-C power bank | 1 | Nitecore |  | | | | | 39.95 |
| I17 | Replacement 360° LiDAR (BOM previously lists RPLIDAR C1) | 1 | Amazon; seller to confirm | ASIN B0CMTXV5RC | | | | | 74.99 |
| I18 | SPDT toggle switch | 1 | E-Switch |  | | | | | 2.93 |
| I19 | 2-axis analog joystick | 2 | Adafruit |  | | | | | 11.90 |
| I20 | MCP3008 10-bit SPI ADC | 1 | Microchip Technology |  | | | | | 3.12 |
| I21 | Panel-mount USB-C cable | 1 | Adafruit |  | | | | | 4.95 |
| I22 | USB-A to Micro-B cable | 1 | CVILUX USA |  | | | | | 1.18 |
| I23 | M2.5 × 10 mm screws | 1 |  |  | | | | | 6.13 |
| I24 | M2.5 × 12 mm screws | 1 |  |  | | | | | 6.13 |
| I25 | M2.5 nylon locknuts | 1 |  |  | | | | | 8.62 |
| I26 | M4 × 20 mm screws | 1 |  |  | | | | | 6.88 |
| I27 | M4 nylon locknuts | 1 |  |  | | | | | 4.92 |
| I28 | Stainless hex standoff | 8 |  |  | | | | | 36.96 |
| I29 | 8-32 × 9/16 in screws | 1 |  |  | | | | | 3.55 |
| I30 | 8-32 nylon locknuts | 1 |  |  | | | | | 3.90 |
| I31 | 8-32 × 11/16 in screws | 1 |  |  | | | | | 12.53 |
| I32 | Micro USB OTG cable | 1 | Tech Cabin |  | | | | | 17.69 |
| I33 | 8A UBEC 5V/6V | 1 | HENGE |  | | | | | 15.46 |
| I34 | Propellers | | | | | | | Verify acquisition and condition | |
| I35 | Measuring tape | | | | | | | Verify acquisition and condition | |
| I36 | Pixhawk 6C Mini | | | | | | | Verify acquisition and condition | |
| I37 | Optical flow sensor | | | | | | | Verify acquisition and condition | |
| I38 | Computer with ArduPilot flight software | | | | | | | Verify acquisition and condition | |
| I39 | Beyerdynamic MM 1 microphone | | | | | | | Verify acquisition and condition | |
| I40 | Xvive P1 phantom power supply | | | | | | | Verify acquisition and condition | |
| I41 | Shure wireless transmitter | | | | | | | Verify acquisition and condition | |
| I42 | Shure wireless receiver | | | | | | | Verify acquisition and condition | |
| I43 | Ground station with Smaart | | | | | | | Verify acquisition and condition | |
| I44 | Assembled custom frame/aircraft | | | | | | | Verify acquisition and condition | |
| I45 | Raspberry Pi Zero 2 WH | | | | | | | Verify acquisition and condition | |
| I46 | Holybro SiK telemetry radio kit | | | | | | | Verify acquisition and condition | |
| I47 | Teensy 4.1 and Audio Shield (design equipment; status to confirm) | | | | | | | Verify acquisition and condition | |
| I48 | THAT1510/THAT1646 circuitry (design equipment; status to confirm) | | | | | | | Verify acquisition and condition | |

**Recorded purchasing BOM total:** $1,001.38. Additional equipment costs and any replacement price adjustment are not included.

### Experiment Usage and Condition Tracking

| Experiment | Inventory items | Condition changes / damage | Return or storage status |
|---|---|---|---|
| E1 | I10, I11, I13–I15, I17, I34–I38 | | |
| E2 | I10, I14, I15, I34, I38–I43 | | |
| E3 | I10, I11, I13–I15, I34, I44 | No propulsion failures reported; physical condition to confirm | |
| E4 | I17, I36–I38 | | |
| E5 | Not yet tested on aircraft | | |
| E6 | Not conducted | | |

### Final Inventory Check

- [ ] Confirm every purchased, borrowed and assigned component is listed.
- [ ] Confirm order IDs, dates, storage locations, costs and quantities.
- [ ] Record damaged, consumed, modified and returned items.
- [ ] Reconcile physical inventory and clean laboratory stations.
- [ ] Confirm final inventory with instructor/advisor.



## Statement of Contributions

Each team member must contribute meaningfully to the experimental analysis and document their contributions clearly in this section. Contributions should be recorded individually, and one team member may not document contributions on behalf of another. Each team member must clearly outline their involvement in experiment design, execution, data analysis, and reporting. By submitting this report, the team collectively certifies the accuracy and completeness of each member's stated contributions.
