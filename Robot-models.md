Find your arm model, [install the library](Robot-libraries#install-an-online-library) in the same row, then pick the **system name** from the list connected to **Load Robot System**. If several systems use the same arm, check the base, controller, and external axes before choosing one.

For example, to follow [Getting started](Getting-started), install **UniversalRobot** and select `UR10`. For a KR60-HA on a track, install **Bartlett** and select `Bartlett-KR60 on track`.

## Robot models

[ABB](#abb) · [KUKA](#kuka) · [Universal Robots](#universal-robots) · [Other manufacturers](#other-manufacturers) · [External mechanisms](#external-mechanisms) · [Mesh issues](#known-mesh-issues) · [Library corrections](#updating-older-libraries)

### ABB

| Arm model | Library | System name in Load Robot System |
| --- | --- | --- |
| CRB1910-10/1.52 | WASP | `WASP ABB PoWa 10` |
| CRB1920-16/1.96 | RWTH | `RWTH-ABB-PoWa16` |
| CRB1920-16/1.96 | WASP | `WASP ABB PoWa 16` |
| CRB15000-5 | Swoosh | `Swoosh ABB CRB15000-5` |
| CRB15000-5-95 | Spitzer | `Spitzer-CRB15000-5-95` |
| CRB15000-10 | FRA-UAS | `FRA-UAS ABB CRB15000-10` |
| CRB15000-10/1.52 | RWTH | `RWTH-ABB-GoFa10` |
| CRB15000-12-127 | Spitzer | `Spitzer-CRB15000-12-127` |
| IRB120 | Aarhus | `AARCH IRB120` |
| IRB120 | Bartlett | `Bartlett-IRB120` |
| IRB120 | Grymsdyke | `Grymsdyke-IRB120` |
| IRB120 | IAAC | `iaac-IRB120` |
| IRB120 | KU Leuven | `KULeuven-IRB120` |
| IRB120 | Penn | `Penn-IRB120` |
| IRB120 | Penn State | `Penn State IRB120` |
| IRB120 | UEM | `uem-IRB120` |
| IRB120 | UNIMELB | `UniMelb-IRB120` |
| IRB140 | CRR | `CRR-IRB140` |
| IRB140 | IAAC | `iaac-IRB140` |
| IRB140-Pedestal | CITA | `CITA-IRB1600-145 + IRB140`, `CITA-IRB140` |
| IRB1200 | UNIMELB | `UniMelb-IRB1200` |
| IRB1300-1150 | Swoosh | `Swoosh ABB IRB1300-1150` |
| IRB1600-145 | Bartlett | `Bartlett-IRB1600` |
| IRB1600-145 | CITA | `CITA-IRB1600-145 + Turntable`, `CITA-IRB1600-145 + IRB140`, `CITA-IRB1600-145` |
| IRB1600-145 | CRR | `CRR-IRB1600` |
| IRB1600-145 | Taiwan | `Taiwan-IRB1600` |
| IRB1600-145 | UEM | `uem-IRB1600`, `uem-IRB1600_IRB2600` |
| IRB2400 | Penn State | `Penn State IRB2400-16` |
| IRB2600-165 | Innsbruck | `Innsbruck-3xIRB2600` |
| IRB2600-165 | Stuttgart | `Stuttgart-3xIRB2600` |
| IRB2600-165 | UC | `UC-IRB2600` |
| IRB2600-165 | UEM | `uem-IRB2600`, `uem-IRB1600_IRB2600` |
| IRB4400-60 | Carnegie | `CMU dFab IRB4400-60` |
| IRB4600-60 | Penn | `Penn-IRB4600-60`, `Penn-IRB4600-60 + Track` |
| IRB4600-205 | Seville | `Seville IRB4600`, `Seville IRB4600 IRBT2005` |
| IRB4600-205N | Nagami | `Nagami Multimove`, `Nagami IRB4600` |
| IRB4600-255 | ETH | `ETH-Gantry` |
| IRB4600-255 | Innsbruck | `Innsbruck-IRB4600` |
| IRB4600-255 | Stuttgart | `Stuttgart-IRB4600` |
| IRB6620-220 | Aarhus | `AARCH IRB6620` |
| IRB6620-220 | UEL | `UEL IRB6620` |
| IRB6640-235 | Carnegie | `CMU dFab IRB6640-235` |
| IRB6640-235 | Nagami | `Nagami IRB6640` |
| IRB6640-280 | MIT Sim | `MIT-ABB-IRB6640_sim` |
| IRB6650S-125 | Create | `CREATE IRB6650S` |
| IRB6700-150 | Nagami | `Nagami Multimove`, `Nagami IRB6700` |
| IRB6700-155 | EX Architects | `EXArchitects-IRB6700` |
| IRB6700MH6-220 | CRR | `CRR-IRB6700 MH6 + Track`, `CRR-IRB6700 no Track` |

### KUKA

| Arm model | Library | System name in Load Robot System |
| --- | --- | --- |
| KR6_R900 | MTRL | `MTRL-KR6_R900` |
| KR6-R700 | Taiwan | `Taiwan-KR6` |
| KR6-R700 | Taiwan Tech | `TTDA-KR6` |
| KR6-R900 | Bartlett | `Bartlett-KR6` |
| KR10-R1100 | RWTH | `RWTH-KR10-R1100` |
| KR10-R1100 | Taiwan | `Taiwan-KR10` |
| KR15-2 | VUB | `VUB-KR15-c` |
| KR20-3 | Bigli | `Bigli-KR20` |
| KR20-R1810-CR | EHU-UPV | `EHU-UPV KR20` · [Check layer name](#known-mesh-issues) |
| KR30-3 | AA | `AA-KR30`, `AA-KR60_KR30` |
| KR60-3 | AA | `AA-KR60`, `AA-KR60_KR30` |
| KR60-HA | Bartlett | `Bartlett-KR60-A`, `Bartlett-KR60-B`, `Bartlett-KR60 on track`, `Bartlett-KR60` |
| KR60-HA | Taiwan Tech | `TTDA-KR60` |
| KR60-L30-3 | NeuesMuseum | `Neues Museum KR60` |
| KR120_R2700_2 | FH Muenster MSA | `KR120_R2700_2` |
| KR120-2900-ultra | WASP | `WASP-KR120-2900-ultra` |
| KR150-2_110 | IAAC | `iaac-KR150-2_110` |
| KR210-2 | Grymsdyke | `Grymsdyke-KR210` |
| KR210-R3100-ultra | RWTH | `RWTH-KR210-R3100-ultra-extrusion`, `RWTH-KR210-R3100-ultra` |
| KR210R3300ultraKF | KIT-DDF | `KR210+KL4000` |
| KR240-R3330 | Create | `CREATE-KR240 R3330 Full` |
| KR270-R2700-ultra | RWTH | `RWTH-KR270-R2700-ultra` |
| KR500-2 | Bartlett | `Bartlett-KR500` |
| LBR14-R820 | Taiwan Tech | `TTDA-IIWA14` |

### Universal Robots

| Arm model | Library | System name in Load Robot System |
| --- | --- | --- |
| UR3 | UniversalRobot | `UR3` |
| UR3e | UniversalRobot | `UR3e` |
| UR5 | KU Leuven | `KULeuven-UR5` |
| UR5 | TUDelft | `TUDelft-LAMA-UR5` |
| UR5 | UniversalRobot | `UR5` |
| UR5e | CITA | `CITA-UR5e` |
| UR5e | UniversalRobot | `UR5e` |
| UR10 | AAU | `AAU-Utzon-UR10` |
| UR10 | Bartlett | `Bartlett-UR10` |
| UR10 | KU Leuven | `KULeuven-UR10` |
| UR10 | RMIT | `RMIT UR10` |
| UR10 | UniversalRobot | `UR10` |
| UR10e | UniversalRobot | `UR10e` |
| UR16e | UniversalRobot | `UR16e` |
| UR20 | UniversalRobot | `UR20` |
| UR30 | UniversalRobot | `UR30` |

### Other manufacturers

| Arm model | Library | System name in Load Robot System |
| --- | --- | --- |
| Doosan M1013 | RWTH | `RWTH-Doosan-M1013` |
| FANUC M20iB/25S | Fanuc | `Fanuc-M20iB/25S` |
| FANUC M20iB/35S | Fanuc | `Fanuc-M20iB/35S` |
| Franka Emika Panda | Bartlett | `Franka Emika Panda` |
| igus REBEL-6DOF-01 | KIT-DDF | `REBEL-6DOF-01` |
| JAKA Jakamini | JakaMiniCobo | `JakaMiniCobo` · [Check base mesh](#known-mesh-issues) |
| Stäubli Eva | Automata | `Automata` |
| Stäubli RX160 | Bartlett | `Bartlett-RX160` |
| Stäubli RX160L | Bartlett | `Bartlett-RX160L` |
| Stäubli TX200 | Bartlett | `Bartlett-TX200` |
| Stäubli TX200L | Bartlett | `Bartlett-TX200L` |

The manufacturer in the [library XML](https://github.com/visose/Robots/tree/libraries) selects the kinematics and controller implementation. For example, the Automata library uses the Stäubli implementation for Eva. Check [controller support](Manufacturer-support) separately.

## External mechanisms

Choose a **system** that includes the mechanism. Installing a second library won’t add axes to a system you already selected. See [how to supply external axis positions](Workflow-guide#5-check-frames-and-external-axes) and [controller support for external axes](Manufacturer-support#external-axes-and-multi-robot-programs).

| Mechanism | Type | Library | System name in Load Robot System |
| --- | --- | --- | --- |
| ABB ABB-PENN | Track | Penn | `Penn-IRB4600-60 + Track` |
| ABB Gudel | Track | ETH | `ETH-Gantry` |
| ABB IRBT2005 | Track | Seville | `Seville IRB4600 IRBT2005` |
| ABB IRBT6004 | Track | CRR | `CRR-IRB6700 MH6 + Track` |
| ABB MTD-250 | Positioner | CITA | `CITA-IRB1600-145 + Turntable` |
| ABB MTD-250 | Positioner | Innsbruck | `Innsbruck-IRB4600` |
| ABB MU100 | Custom | Nagami | `Nagami Multimove`, `Nagami IRB6700`, `Nagami IRB4600`, `Nagami IRB6640` |
| KUKA DKP-400 | Positioner | Bartlett | `Bartlett-KR60-A`, `Bartlett-KR60-B`, `Bartlett-KR60` |
| KUKA DKP-400 | Positioner | Taiwan Tech | `TTDA-KR60` |
| KUKA Extrusion-Factor | Custom | RWTH | `RWTH-KR210-R3100-ultra-extrusion` |
| KUKA KL1000-2 | Track | Bartlett | `Bartlett-KR60 on track` |
| KUKA KL4000 | Track | Create | `CREATE-KR240 R3330 Full` |
| KUKA KL40001CA | Track | KIT-DDF | `KR210+KL4000` |
| KUKA KP1-V500 | Positioner | AA | `AA-KR60`, `AA-KR60_KR30` |
| KUKA KPF1-V500-V1 | Positioner | Create | `CREATE-KR240 R3330 Full` |
| KUKA KUKA-UCLA | Track | MIT Sim | `MIT-ABB-IRB6640_sim` |

## Known mesh issues

A system can load and solve motion even when a mesh is missing. Check your copy before relying on the preview or [collision results](Simulation#collision-geometry).

| Library | What to look for |
| --- | --- |
| EHU-UPV | If the KR20 is invisible, check the 3DM parent layer. In a [local copy](Robot-libraries#install-a-local-library), rename `RobotArm.KUKA.KR20-R1810 CR` to `RobotArm.KUKA.KR20-R1810-CR`. The hyphen before `CR` matches the XML and restores the base and six links. |
| JakaMiniCobo | Some copies have layers `1` through `6` only. Without geometry on `RobotArm.Jaka.Jakamini::0`, the base is absent from the preview and collision checks. |
| Nagami and RWTH | The `MU100` and `Extrusion-Factor` axes are [custom mechanisms](Robot-libraries#robot-system). They supply numeric values without moving mesh geometry. |

## Updating older libraries

Library updates are separate from plug-in updates. In **Load Robot System** > **Libraries**, select each affected library and click **Update** if available. If a system still fails to load, compare the active XML with the corrections below. A [local copy](Robot-libraries#install-a-local-library) takes priority over the download.

| Library | Affected system | Correction to check |
| --- | --- | --- |
| CITA | `CITA-IRB1600-145 + IRB140` | The two arms used to share one group. The IRB1600 belongs in group 0 and the IRB140 in group 1, each with joints 1 through 6. The second arm uses `IRB140-Pedestal` to match its meshes. |
| Create | `CREATE-KR240 R3330 Full` | The KL4000 track limits were reversed. Joint 7 runs from −5000 to 0 mm. |
| ETH | `ETH-Gantry` | The Gudel track limits were reversed. Joint 9 runs from −1227 to 0 mm. |

After reloading, check the axis directions, limits, base, tool, and calibration against your cell. See [Edit or publish a library](Robot-libraries#edit-or-publish-a-library) to correct a local definition.
