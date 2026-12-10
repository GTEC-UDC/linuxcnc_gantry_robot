# Data and Calibration

(sec:data_format)=

## Data Format

The calibration system requires data from both the gantry robot and the OptiTrack motion capture system in specific CSV formats.

### Gantry Data (CSV)

The gantry data is a CSV file with the following columns:

- `time` - Unix time (seconds since 1970-01-01 00:00:00 UTC) as a floating-point number.
- `x`, `y`, `z` - Position coordinates in mm as floating-point numbers.

### OptiTrack Data (CSV)

The OptiTrack data is the CSV exported from the OptiTrack Motive software. The format follows this structure:

- **Line 1**: Header with metadata (format version, take name, capture frame rate, export frame rate, start time, total frames, rotation type, length units, coordinate space, etc.)
- **Line 2**: Blank line
- **Line 3**: Object types for each column (e.g., "Rigid Body", "Rigid Body Marker", "Marker")
- **Line 4**: Object names for each column (e.g., "Grua", "Grua:Marker1", "Active 1", "Unlabeled 1007")
- **Line 5**: Unique object IDs (hexadecimal identifiers for each marker/object)
- **Line 6**: Data types for each column ("Rotation" or "Position")
- **Line 7**: Column headers ("Frame", "Time (Seconds)", "X", "Y", "Z", "W" for quaternion rotation, then "X", "Y", "Z" for position coordinates)
- **Line 8 onwards**: Data rows containing:
  - Frame number (integer)
  - Time in seconds (floating-point)
  - Rotation and/or position coordinates.

:::{note}
Missing or untracked data points appear as empty cells in the CSV.
:::

(sec:calibration_process)=

## Calibration Process

The calibration process performs two steps: **alignment** and **correction**.

### Alignment

First, the OptiTrack data is transformed to the coordinate system of the gantry, to account for differences in coordinate systems and timing. This alignment process involves finding the following parameters:

- **Translation**: Shifts in X, Y, and Z axes
- **Rotation**: Rotations around X, Y, and Z axes.
- **Time Shift**: Temporal alignment to account for timing differences.

The alignment parameters minimize the mean squared error between the gantry and the aligned OptiTrack positions. For a given time shift, the rotation and the translation that minimize this error are found in closed form with the [Kabsch algorithm](https://en.wikipedia.org/wiki/Kabsch_algorithm). The time shift is found using numerical optimization with the `scipy.optimize.minimize_scalar` function (Brent method by default).

### Correction

Analysis of scatter plots of the positioning errors (see {numref}`sec:plot_errors_scatter`) reveals clear patterns in positioning errors:

- **Y-axis position affects errors in all axes**
- **X-axis position affects errors in the Y-axis**
- **Z-axis position affects errors in X and Y axes**

These systematic deviations can be modeled with a coordinate transformation of the gantry positions, which gives an approximation of the actual position of the gantry robot. For this we consider a polynomial transformation of degree $n$ without cross terms:

$$
\begin{bmatrix}
x' \\ y' \\ z'
\end{bmatrix} =
\mathbf{c} + \sum_{k=1}^{n} \mathbf{A}_k
\begin{bmatrix}
x^k \\ y^k \\ z^k
\end{bmatrix}
$$

where $x, y, z$ are the gantry position coordinates (the encoder position of the gantry robot), $x', y', z'$ are the corrected position coordinates (the actual position of the gantry robot plus a residual error), and $\mathbf{c}$ and $\mathbf{A}_1, \dots, \mathbf{A}_n$ are the $3 \times 1$ vector and the $3 \times 3$ matrices that need to be optimized.

This transformation consists of:

1. Vector $\mathbf{c}$: Constant offset.
2. Matrix $\mathbf{A}_1$: Linear transformation that handles scaling, rotation, and shear.
3. Matrices $\mathbf{A}_2, \dots, \mathbf{A}_n$: Higher-order terms that correct non-linear distortions.

The highest power of each coordinate is set with the `degree` setting, which holds one value per coordinate, in the order $x, y, z$. The degree $n$ of the transformation is the largest of the three, and the column of $\mathbf{A}_k$ of a coordinate whose highest power is below $k$ is zero. The default is `[2, 2, 1]`, i.e., a second-order transformation in $x$ and $y$ that is linear in $z$:

$$
\begin{bmatrix}
x' \\ y' \\ z'
\end{bmatrix} =
\mathbf{c} +
\underbrace{
\begin{bmatrix}
a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33}
\end{bmatrix}
}_{\normalsize \mathbf{A}_1}
\begin{bmatrix}
x \\ y \\ z
\end{bmatrix} +
\underbrace{
\begin{bmatrix}
b_{11} & b_{12} & 0 \\ b_{21} & b_{22} & 0 \\ b_{31} & b_{32} & 0
\end{bmatrix}
}_{\normalsize \mathbf{A}_2}
\begin{bmatrix}
x^2 \\ y^2 \\ z^2
\end{bmatrix}
$$

:::{note}
The powers of $z$ above the first are left out by default because in our measurements the Z-axis only shows a linear distortion.
:::

The correction parameters are found by minimizing the mean squared error between the corrected gantry positions and the aligned OptiTrack positions. Because the transformation is linear in $\mathbf{c}$ and $\mathbf{A}_k$, the minimum is found by linear least squares with `numpy.linalg.lstsq`.

## Parameters Validation

The `calibxyzkins` module of LinuxCNC included in this project uses the Newton-Raphson algorithm to solve the inverse kinematics problem: given desired axes positions $x', y', z'$, it finds the corresponding joint positions $x, y, z$ that satisfy the transformation equation:

$$\mathbf{f}(x, y, z) = \mathbf{c} + \sum_{k=1}^{n} \mathbf{A}_k \begin{bmatrix} x^k \\ y^k \\ z^k \end{bmatrix} = \begin{bmatrix} x' \\ y' \\ z' \end{bmatrix}$$

:::{note}
The `calibxyzkins` module implements the transformation for degrees 1 to 5, set with its `degree` parameter (see {ref}`sec:calibxyzkins_module`). The `check_params.py` script accepts any degree.
:::

To ensure the calibration parameters are valid we include the `check_params.py` script, which performs the following validation tests:

### Jacobian Invertibility Test

The Newton-Raphson method requires computing the Jacobian matrix of the transformation function:

$$\mathbf{J} = \frac{\partial \mathbf{f}}{\partial [x, y, z]} = \sum_{k=1}^{n} k \cdot \mathbf{A}_k \cdot \text{diag}(x, y, z)^{k-1}$$

The Jacobian matrix must be invertible throughout the robot's workspace. This is tested using an approach based on the Neumann series.

The Neumann series states that $(\mathbf{I} - \mathbf{T})$ is invertible if $\lVert \mathbf{T} \rVert < 1$, where $\mathbf{I}$ is the identity matrix and $\lVert \cdot \rVert$ denotes a matrix norm.

For a matrix of the form $\mathbf{X} + \mathbf{Y} = \mathbf{X}(\mathbf{I} - (-\mathbf{X}^{-1}\mathbf{Y}))$, the matrix has an inverse if $\lVert -\mathbf{X}^{-1}\mathbf{Y} \rVert < 1$.

Applying this to our Jacobian:

- $\mathbf{X} = \mathbf{A}_1$
- $\mathbf{Y} = \sum_{k=2}^{n} k \cdot \mathbf{A}_k \cdot \text{diag}(x, y, z)^{k-1}$

Therefore, the Jacobian $\mathbf{J}$ is invertible if $\mathbf{A}_1$ is invertible and $\lVert \mathbf{A}_1^{-1} \mathbf{Y} \rVert < 1$ for every $x, y, z$ in the joint space bounds.

The entry in row $i$ and column $j$ of $\mathbf{A}_1^{-1} \mathbf{Y}$ depends only on the coordinate of column $j$, so its absolute value is at most $\sum_{k=2}^{n} k \cdot |[\mathbf{A}_1^{-1} \mathbf{A}_k]_{ij}| \cdot \hat{x}_j^{k-1}$, where $\hat{x}_j$ is the maximum absolute value of that coordinate in the joint space bounds. The `check_params.py` script computes the matrix of these bounds and checks that its 1-norm or its infinity-norm is below one, which is sufficient for the condition to hold.

### Bounds Test

The coordinate transformation must respect the physical limits of the robot, i.e., the desired axes positions $(x', y', z')$ must be within the robot's axes limits, and the corresponding joint positions $(x, y, z)$ computed by the inverse kinematics must be within the robot's joint limits.

This condition is checked in the `check_params.py` script by finding the minimum and maximum values that each joint can reach when the axes positions are constrained to their limits. These values must fall within the specified joint limits of the robot for the parameters to be valid.
