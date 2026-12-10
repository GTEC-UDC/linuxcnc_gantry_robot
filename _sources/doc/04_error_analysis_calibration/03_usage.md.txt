(sec:usage)=

# Usage

:::{important}
Remember that the calibration process assumes that the gantry data is the encoder position of the gantry robot and the OptiTrack data is the actual position of the gantry robot. The scripts that evaluate the calibration results align the OptiTrack data and correct the gantry data with the calibration parameters.
:::

:::{note}
The error analysis and calibration scripts are located in the `calibration/src/` directory of the repository. The commands shown below are run from this directory.
:::

We will use the measurement `2025-04-09` (located in the `calibration/measurements/2025-04-09/` directory of the repository) to explain the code functionality. By default the error analysis and calibration scripts use the files of this measurement (`take_gantry.csv`, `take_optitrack.csv`, `config.json`, and `calibration.json`). The only exception is the `run_calibration.py` script, which writes the calibration file. By default, it looks for the files in the working directory (see the Run the calibration section below).

The default paths of the measurement files used by the scripts are defined in `defaults.py`. To use the files of another measurement, specify them by command line arguments (run a script with `--help` to see its arguments).

## Raw Gantry and OptiTrack Path Visualization

The raw gantry and OptiTrack data can be visualized using the `plot_movement_gantry.py` and `plot_movement_optitrack.py` scripts, respectively. For example, to visualize the OptiTrack data, run:

```bash
python plot_movement_optitrack.py
```

It will open a window with the OptiTrack data visualization. {numref}`fig:plot_movement_optitrack` below shows the OptiTrack data visualization.

:::{figure} images/plot_movement_optitrack.png
:width: 600px
:name: fig:plot_movement_optitrack

OptiTrack data visualization showing the 3D trajectory of the gantry robot as measured by the motion capture system.
:::

You can use the keyboard to control the playback of the data. The available controls are shown when the script is executed:

```text
Animation Controls:
------------------
Space: Play/Pause
PageUp/PageDown: Increase/Decrease playback speed
Shift + PageUp/PageDown: Increase/Decrease playback speed by 5x
m/n: Step forward/backward 1 frame
M/N: Step forward/backward 60 frames
Ctrl+m/Ctrl+n: Step forward/backward 600 frames
i/o: Jump to start/end
```

## Calibration Configuration

Before running the calibration script, you need to create a JSON configuration file, by default named `config.json`. The configuration file defines the calibration parameters, data processing options, and analysis settings. The configuration format follows the structure defined in the `CalibrationConfig` class in `data.py`, allowing you to customize:

- Alignment parameters
- Correction parameters
- Frame skipping ranges for excluding poor tracking data

The contents of the configuration file used for the `2025-04-09` measurement are the following:

```json
{
  "alignment": {
    "init_time_offset": 50,
    "minimize_options": {
      "method": "brent",
      "tolerance": 1e-9,
      "display": true
    }
  },
  "correction": {
    "enabled": true,
    "degree": [3, 3, 1],
    "reject_samples": {
      "enabled": true,
      "sigma": 5.0,
      "margin_s": 0.25,
      "iterations": 2
    },
    "skip_samples": {
      "enabled": true,
      "ranges": [
        [0, 3500]
      ]
    }
  }
}
```

Some important considerations:

- The `init_time_offset` field of the `alignment` section is the initial value, in seconds, of the time shift between OptiTrack and the gantry. If not specified, 0 is used.

  :::{important}
  The initial time offset may need to be set manually to a value close to the real time shift for the optimization to converge to the optimal value, otherwise it may result in a local minimum.
  :::

- The `degree` parameter of the `correction` section is the highest power of the x, y, and z coordinates in the correction transformation (see the Correction step in {ref}`sec:calibration_process`). If not specified, `[2, 2, 1]` is used. The same degree is used to reject samples.

- The `reject_samples` section of the `correction` discards the samples in which OptiTrack did not track the rigid body properly, whose recorded position is therefore wrong. They are found through the residual of the correction model: the model is fitted, and every sample whose 3D residual exceeds `sigma` robust standard deviations from the median is rejected, together with the `margin_s` seconds on either side of it, which covers the ramps at the edges of a dropout. The fit is then repeated, `iterations` times in total.

  The spread is measured with the [median absolute deviation](https://en.wikipedia.org/wiki/Median_absolute_deviation) rather than with the standard deviation, because the standard deviation is itself inflated by the very samples we are looking for, which raises the threshold until they pass it. The MAD is scaled by 1.4826 so that it matches the standard deviation for Gaussian data and `sigma` keeps its usual meaning.

- The `skip_samples` section of the `correction` is a list of sample ranges to exclude by hand, given as tuples with the first and last index of each range. It is superseded by `reject_samples` and disabled by default, and remains for captures that need a specific interval out.

- Samples removed by either mechanism are dropped from the returned data as well, so the statistics and the figures are computed over the same samples as the fit.

(sec:run_calibration)=

## Run the Calibration

To execute the calibration execute the `run_calibration.py` script from the measurement directory:

```bash
cd ../measurements/2025-04-09/
python ../../src/run_calibration.py
```

By default, `run_calibration.py` reads the data and configuration files from the working directory and saves the alignment and correction parameters in a `calibration.json` file in the working directory. If the calibration file already exists, the script asks for confirmation before running the calibration again.

The calibration file holds the alignment parameters and the correction parameters. The former are the time shift `time_offset`, in seconds, the `rotation` angles about the x, y and z axes, in radians, and the `translation`, in millimeters. The latter are the vector `c` and the list `A` of the matrices of the correction transformation, one per power, so the degree of the transformation is the number of matrices.

The contents of the calibration file used for the `2025-04-09` measurement are the following:

```json
{
  "alignment": {
    "time_offset": 48.527457312184524,
    "rotation": [
      0.01617582728235245,
      0.0018425559361148203,
      -1.6280108535881137
    ],
    "translation": [
      2456.3507296139383,
      2436.378890992471,
      -2447.225815271697
    ]
  },
  "correction": {
    "c": [
      8.468704125578851,
      2.2214509447214588,
      3.838349231714749
    ],
    "A": [
      [
        [
          1.0045314403332957,
          0.0006060828366739646,
          0.011902603690562468
        ],
        [
          -0.004710142900705389,
          1.001237521946603,
          0.0039015666802358017
        ],
        [
          0.0014726401230069788,
          -0.005976848978327256,
          1.0001358908033262
        ]
      ],
      [
        [
          -2.2856715591980916e-6,
          4.970609252627938e-7,
          0.0
        ],
        [
          1.3732387582801378e-6,
          6.381111925065698e-7,
          0.0
        ],
        [
          -9.169289307488535e-7,
          1.460611529997568e-6,
          0.0
        ]
      ],
      [
        [
          3.088439507172301e-10,
          -1.7269061732805576e-10,
          0.0
        ],
        [
          -1.3106977166940963e-10,
          -9.461375016614813e-11,
          0.0
        ],
        [
          1.4053891906949058e-10,
          -5.941468087431179e-11,
          0.0
        ]
      ]
    ]
  }
}
```

## Run the Parameters Validation

The `check_params.py` script is used to validate the calibration parameters. As explained in the Parameters Validation section, it performs a Jacobian invertibility test and a bounds test.

To run the validation execute the `check_params.py` script:

```bash
python check_params.py
```

The script accepts the following parameters to customize the joints and axes bounds:

- `--axis-min`: The minimum value of the X, Y, and Z axes.
- `--axis-max`: The maximum value of the X, Y, and Z axes.
- `--joints-min`: The minimum value of the X, Y, and Z joints.
- `--joints-max`: The maximum value of the X, Y, and Z joints.

## LinuxCNC Configuration for the `calibxyzkins` module

The `calibxyzkins` module included in this project can be used to calibrate the gantry robot with the correction parameters obtained from the calibration process (see {ref}`sec:calibxyzkins_module`). To use the module, its HAL parameters must be set properly. These parameters can be generated using the `print_calibxyzkins_config.py` script:

```bash
python print_calibxyzkins_config.py
```

The script outputs the HAL parameters of the calibration matrices $\mathbf{A}_1$ to $\mathbf{A}_n$ and of the vector $\mathbf{c}$, with $n$ the degree of the correction model. For the calibration file of the `2025-04-09` measurement, of degree three, it outputs the following HAL configuration:

```hal
# Load the calibxyzkins module with degree=3

# Calibration matrix A1
setp calibxyzkins.calib-a1.xx 1.00453144
setp calibxyzkins.calib-a1.xy 0.0006060828367
setp calibxyzkins.calib-a1.xz 0.01190260369
setp calibxyzkins.calib-a1.yx -0.004710142901
setp calibxyzkins.calib-a1.yy 1.001237522
setp calibxyzkins.calib-a1.yz 0.00390156668
setp calibxyzkins.calib-a1.zx 0.001472640123
setp calibxyzkins.calib-a1.zy -0.005976848978
setp calibxyzkins.calib-a1.zz 1.000135891

# Calibration matrix A2
setp calibxyzkins.calib-a2.xx -2.285671559e-06
setp calibxyzkins.calib-a2.xy 4.970609253e-07
setp calibxyzkins.calib-a2.xz 0
setp calibxyzkins.calib-a2.yx 1.373238758e-06
setp calibxyzkins.calib-a2.yy 6.381111925e-07
setp calibxyzkins.calib-a2.yz 0
setp calibxyzkins.calib-a2.zx -9.169289307e-07
setp calibxyzkins.calib-a2.zy 1.46061153e-06
setp calibxyzkins.calib-a2.zz 0

# Calibration matrix A3
setp calibxyzkins.calib-a3.xx 3.088439507e-10
setp calibxyzkins.calib-a3.xy -1.726906173e-10
setp calibxyzkins.calib-a3.xz 0
setp calibxyzkins.calib-a3.yx -1.310697717e-10
setp calibxyzkins.calib-a3.yy -9.461375017e-11
setp calibxyzkins.calib-a3.yz 0
setp calibxyzkins.calib-a3.zx 1.405389191e-10
setp calibxyzkins.calib-a3.zy -5.941468087e-11
setp calibxyzkins.calib-a3.zz 0

# Calibration vector c
setp calibxyzkins.calib-c.x 8.468704126
setp calibxyzkins.calib-c.y 2.221450945
setp calibxyzkins.calib-c.z 3.838349232
```

## Corrected Gantry and OptiTrack Path Visualization

The corrected gantry path and the aligned OptiTrack path can be visualized using the `plot_movement.py` script:

```bash
python plot_movement.py
```

:::{note}
The script accepts the `--no-correct` flag to show the gantry position without applying the correction transformation.
:::

{numref}`fig:plot_movement` below shows the corrected gantry and OptiTrack path visualization.

:::{figure} images/plot_movement.png
:width: 600px
:name: fig:plot_movement

Corrected gantry and aligned OptiTrack path visualization. The errors between the aligned OptiTrack trajectory and the gantry trajectory, with and without the correction, are also shown.
:::

As in the case of the raw data visualization scripts, you can use the keyboard to control the playback of the data.

## Plot Positioning Errors Over Time

The positioning errors between gantry and OptiTrack data over time can be plotted using the `plot_errors.py` script:

```bash
python plot_errors.py
```

The script accepts the option `--time-unit` to specify the unit of the x-axis, which can be `s` (seconds) or `samples`. The default is `s` (seconds). The `samples` option can be used to check the ranges of samples with poor tracking quality, which can then be skipped by setting them in the `skip_samples` ranges of the configuration file.

The script also accepts the `--no-correct` flag to show the gantry position without applying the correction transformation.

{numref}`fig:plot_errors_no_correct` below shows the positioning errors over time with the `--no-correct` flag, i.e., without applying the correction transformation to the gantry position.

:::{figure} images/plot_errors_no_correct.png
:width: 600px
:name: fig:plot_errors_no_correct

Positioning errors over time before the calibration correction, showing systematic deviations between gantry and OptiTrack measurements.
:::

{numref}`fig:plot_errors` below shows the positioning errors over time when applying the correction transformation to the gantry position.

:::{figure} images/plot_errors.png
:width: 600px
:name: fig:plot_errors

Positioning errors over time after the calibration correction.
:::

(sec:plot_errors_scatter)=

## Plot Positioning Errors Scatter

Positioning errors scatter plots between gantry and OptiTrack data can be plotted using the `plot_errors_scatter.py` script:

```bash
python plot_errors_scatter.py
```

The script also accepts the `--no-correct` flag to show the gantry position without applying the correction transformation.

{numref}`fig:plot_errors_scatter_no_correct` below shows the positioning errors scatter plots with the `--no-correct` flag, i.e., without applying the correction transformation to the gantry position.

:::{figure} images/plot_errors_scatter_no_correct.png
:width: 600px
:name: fig:plot_errors_scatter_no_correct

Positioning errors scatter plots before the calibration correction, revealing systematic patterns in positioning deviations across the workspace.
:::

{numref}`fig:plot_errors_scatter` below shows the positioning errors scatter plots when applying the correction transformation to the gantry position.

:::{figure} images/plot_errors_scatter.png
:width: 600px
:name: fig:plot_errors_scatter

Positioning errors scatter plots after the calibration correction.
:::

## Plot Positioning Errors Probability Distributions

The positioning errors probability distribution can be plotted using the `plot_errors_probability.py` script:

```bash
python plot_errors_probability.py
```

By default the script plots the probability distribution of the positioning errors for the x, y, and z axes. {numref}`fig:plot_errors_probability` below shows the obtained probability distributions.

:::{figure} images/plot_errors_probability.png
:width: 600px
:name: fig:plot_errors_probability

Positioning errors probability distributions, before and after the calibration correction, for each axis and for the absolute error.
:::

The script accepts the `--cumulative` flag to plot the cumulative distribution function of the positioning errors. {numref}`fig:plot_errors_probability_cumulative` below shows the cumulative distribution function of the positioning errors for the x, y, and z axes.

:::{figure} images/plot_errors_probability_cumulative.png
:width: 600px
:name: fig:plot_errors_probability_cumulative

Cumulative distribution function of positioning errors.
:::
