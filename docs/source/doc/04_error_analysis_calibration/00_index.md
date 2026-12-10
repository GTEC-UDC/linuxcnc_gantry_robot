(sec:error_analysis_calibration)=

# Error Analysis and Calibration

The gantry robot system includes a calibration solution that leverages an existing [OptiTrack](https://optitrack.com/) motion capture system to measure and compensate for systematic positioning errors caused by minor structural deviations in the robot. This calibration system enables the gantry robot to achieve sub-centimeter precision across its entire work envelope.

:::{important}
It is assumed that the gantry data is the position measured by the encoders of the gantry robot (the encoder position) and the OptiTrack data is the actual position of the gantry robot.
:::

The error analysis and calibration system consists of several scripts to process and analyze the data collected from both the gantry robot and the OptiTrack motion capture system:

1. **Raw Data Visualization**: `plot_movement_gantry.py` and `plot_movement_optitrack.py` scripts to visualize the raw gantry and OptiTrack data before calibration.

2. **Calibration**: `run_calibration.py` is the script that processes the raw data, performing the following steps:
   - **Alignment**: Temporal and spatial transformation of the OptiTrack data to the gantry coordinate system, using translation, rotation, and time shift transformations.
   - **Correction**: Polynomial transformation applied to the gantry data to correct intrinsic errors of the gantry robot.

3. **Analysis**: Various scripts for plotting and analyzing the gantry and OptiTrack data, which can be executed after the calibration is complete:
   - `check_params.py`: Check the calibration parameters.
   - `check_inverse_kinematics.py`: Check the convergence of the inverse kinematics solver over the workspace.
   - `print_calibxyzkins_config.py`: Print the HAL configuration for the `calibxyzkins` module.
   - `plot_movement.py`: Visualize the gantry and OptiTrack path.
   - `plot_errors.py`: Plot positioning errors over time.
   - `plot_kinematics.py`: Plot the position, velocity and acceleration of the gantry and of the platform over time, and print their maximum values.
   - `plot_errors_scatter.py`: Plot positioning errors scatter plots.
   - `plot_errors_probability.py`: Plot positioning errors probability distributions.
   - `print_errors_summary.py`: Print a statistical summary of the positioning errors.
   - `print_rejected_samples.py`: Print the samples rejected from the correction fit and the markers reconstructed in them.
   - `plot_marker_errors.py`: Plot the OptiTrack marker residuals and the centroid error.
   - `plot_calibration_2d.py` and `plot_calibration_3d.py`: Plot the correction transformation.
   - `compare_correction_models.py`: Compare correction models with different terms.
   - `check_vibration.py`: Check the effect of an oscillation of the platform on the positioning residual, by computing it with and without a low-pass filter.

4. **Clock drift**: Scripts to estimate the clock drift between the gantry and OptiTrack in the calibration measurement:
   - `estimate_calibration_clock_drift.py`: Estimate the time offset and the clock drift.
   - `check_clock_drift_impact.py`: Check the effect of a clock drift on the calibration.

   If the LinuxCNC and Optitrack PCs clocks are synchronised with the same NTP server the clock drift should be close to 0.

5. **Validation with the RoboLoc-G dataset**: Scripts to generate results using the [RoboLoc-G dataset](https://doi.org/10.5281/zenodo.24752871):
   - `validate_dataset.py`: Compare the OptiTrack and gantry positions of the dataset, before and after the correction.
   - `plot_dataset_errors.py`: Plot the error between OptiTrack and the gantry over time for each take.
   - `estimate_dataset_clock_drift.py`: Estimate the clock drift between the gantry and OptiTrack in the dataset.

After the calibration is performed, the calibration parameters can be used to correct the gantry position data with the `calibxyzkins` module of LinuxCNC included in this project (see {ref}`sec:calibxyzkins_module`).

:::{toctree}
:maxdepth: 2
:caption: Table of Contents

01_installation.md
02_calibration.md
03_usage.md
:::
