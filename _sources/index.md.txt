# {{project}}

A large high-precision 3-axis gantry robot system using [LinuxCNC](https://www.linuxcnc.org), integrated with [Mesa Electronics](https://store.mesanet.com/) interface cards and [igus® dryve D1](https://www.igus.eu/product/D1) motor controllers.

The system was developed from our [LinuxCNC motor control testbed](https://github.com/GTEC-UDC/linuxcnc_testbed), which ensured the main components of the system were able to work reliably.

The system includes a custom calibration solution that leverages an existing [OptiTrack](https://optitrack.com/) motion capture system in the installation room to measure and compensate for errors in the gantry movement. Using this solution the gantry robot can achieve sub-centimeter precision across the entire work envelope.

---

Copyright (C) 2000-2022 LinuxCNC.org\
Copyright (C) 2026 Tomás Domínguez Bolaño, Valentín Barral Vales, Carlos José Escudero Cascón, and José Antonio García Naya (CITIC Research Center, University of A Coruña, Spain).

Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3
or any later version published by the Free Software Foundation;
with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
A copy of the license is included in the section entitled "GNU Free Documentation License".

---

This work was funded in part by the Xunta de Galicia under Grant ED431C 2024/18; and in part by MICIU/AEI/10.13039/501100011033 under grants PID2022-137099NB-C42 (MADDIE) and PID2025-169068NB-C31 (GEMMA); and by ERDF/EU.

:::{ext-image} images/logos/ack_logos.*
:width-html: 700px
:name: fig:ack_logos
:::

:::{raw} html
<hr class="docutils" />
:::

:::{toctree}
:maxdepth: 2
:numbered:
:caption: Table of Contents

doc/01_introduction/introduction.md
doc/02_igus_dryve_d1/00_index.md
doc/03_linuxcnc/00_index.md
doc/04_error_analysis_calibration/00_index.md
doc/05_calibxyzkins_module/00_index.md
:::

:::{raw} latex
% Do not show section numbers for the following sections in latex
\setcounter{secnumdepth}{-1}
:::

:::{toctree}
:maxdepth: 1

fdl-1.3.md
bibliography.md
:::
