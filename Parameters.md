A parameter carries a value between components. Right-click a Robots parameter and choose **Help** to jump to its entry. For wiring instructions see [Components](Components). For plain numbers, text, points, and planes see [Casting from standard Grasshopper data](#casting-from-standard-grasshopper-data).

## Shared conventions

Robots uses [fixed units](Core-concepts#units). Supply a 90° angle as `1.5707963` radians unless the input explicitly takes controller degrees.

Program and attribute names start with an ASCII letter and can contain up to 32 ASCII letters, digits, or underscores. Leave room for generated suffixes such as `_T_ROB1_000`. Some [controllers](Manufacturer-support) impose shorter limits. **Create Program** names unnamed attributes, for example `Speed000`. If distinct attributes share a name, it warns and adds suffixes where needed. It preserves references to controller data. Reuse the same tool, speed, or frame for a single declaration.

**Persistent** parameters can store values in the Grasshopper document. Supply other values through wires or scripts.

| Parameter | Value | Persistent | Typical source |
| --- | --- | --- | --- |
| [Target](#target-parameter) | A destination and move | No | [Create Target](Components#create-target) |
| [Tool](#tool-parameter) | End effector | No | [Create Tool](Components#create-tool) or [Load Tool](Components#load-tool) |
| [Frame](#frame-parameter) | Work coordinate system | Yes | [Create Frame](Components#create-frame) or [Load Frame](Components#load-frame) |
| [Speed](#speed-parameter) | Motion limits | Yes | [Create Speed](Components#create-speed) or a number |
| [Zone](#zone-parameter) | Stop or blend tolerance | Yes | A number in mm |
| [Command](#command-parameter) | Controller action | No | [Command components](Components#commands) |
| [Joints](#joints-parameter) | One set of axis values | Yes | [Kinematics](Components#kinematics), [Degrees To Radians](Components#degrees-to-radians), or text |
| [Toolpath](#toolpath-parameter) | Ordered targets | No | A target or a scripted sequence |
| [Robot System](#robot-system-parameter) | A complete cell | No | [Load Robot System](Components#load-robot-system) |
| [Program](#program-parameter) | Generated or edited program | No | [Create Program](Components#create-program), [Program Simulation](Components#program-simulation), or [Custom Code](Components#custom-code) |
| [Post Processor](#post-processor-parameter) | Controller-specific code generator | No | A script or plug-in |

## Casting from standard Grasshopper data

A cast converts standard Grasshopper data into a Robots value. For example, wiring a plane to a **Target** parameter creates a Cartesian target with the default **Joint** motion. Use [Create Target](Components#create-target) to choose **Linear** or add a tool. For a group of numbers, enter one line of text with commas between values and a period as the decimal separator.

| Parameter | Connect | Result |
| --- | --- | --- |
| Target | Point or plane | Cartesian target. A point uses World XY orientation. |
| Target | Text with six or seven comma-separated numbers | Joint target in radians. |
| Frame | Point or plane | Fixed frame. A point uses World XY orientation. |
| Speed | Number or text such as `300` or `300,1.5` | Translation in mm/s and optional rotation in rad/s. |
| Zone | Number or text such as `5` or `5,0.1` | Distance in mm and optional rotation in radians. |
| Joints | Number or comma-separated text | One value or a set of axis values. Empty text creates an empty set. |
| Toolpath | Target | A toolpath with one target. |

## Parameter reference

<a id="target-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/TargetParameter.png" width="32" height="32" alt=""> Target Parameter

A target describes the destination and the motion into it. Use [Create Target](Components#create-target) to make or modify one. Use [Deconstruct Target](Components#deconstruct-target) to inspect the inputs.

#### Target types

- A **joint target** specifies the arm joint values directly. Supply one value per arm axis, in radians. Put external axes in **External**. A joint target fixes the starting posture even when several postures could reach the same plane.
- A **Cartesian target** specifies the desired TCP plane relative to a frame. Inverse kinematics finds the corresponding joints. A plane can be unreachable or require a posture outside the joint limits.

#### Common target properties

Both types carry a [tool](#tool-parameter), [frame](#frame-parameter), [speed](#speed-parameter), [zone](#zone-parameter), optional [commands](#command-parameter), and [external values](#joints-parameter). Without overrides, the TCP is at the flange, the frame is World XY, translation speed is 100 mm/s, and the zone is zero. There are no commands or external values by default.

In scripts, `ExternalCustom` can supply controller-specific text for external axes where supported. Kinematics still needs the numeric values.

#### Cartesian configuration

On robots with discrete inverse solutions, **Configuration** selects a combination of shoulder, elbow, and wrist positions for a joint move. Enable **Configuration Input** to show the checklist.

| Selection | Value |
| --- | --- |
| No flags selected | 0 |
| Shoulder | 1 |
| Elbow | 2 |
| Wrist | 4 |

Add the flag values to combine them. For example, **Elbow** and **Wrist** give `6`.

- **Unset** lets the solver use the previous joints to choose a solution when available.
- **Zero** explicitly selects the configuration with all three flags off.
- `Undefined` is a solver result. You cannot supply it as an input.

Forced configurations are ignored on non-joint moves.

#### Motion types

| Motion | Path to a Cartesian target |
| --- | --- |
| Joint (default) | Solves the plane and moves in joint space. The TCP can follow a curve. |
| Linear | Interpolates the TCP position and orientation between targets. Blends can round the corners. |
| Process | Uses UR `movep` or the Franky continuous motion implementation for Franka. Check the [postprocessor limits](Manufacturer-support#motion-support). |

#### Frames and target coordinates

Supply a Cartesian plane in [frame coordinates](Core-concepts#coordinate-systems). If you already placed the target in world space, applying the same frame again doubles the offset.

#### Grasshopper creation notes

When editing a [reference target](Components#create-target), hide inputs for the attributes you want to inherit. To replace the pose, show **Plane Input** for a Cartesian target or **Joint Input** for a joint target. To inspect the pose after solving, use [Kinematics](Components#kinematics) or [Deconstruct Program Targets](Components#deconstruct-program-targets).

<a id="tool-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/ToolParameter.png" width="32" height="32" alt=""> Tool Parameter

A tool describes the end effector relative to the robot flange. Use [Create Tool](Components#create-tool) for a tool in the definition or [Load Tool](Components#load-tool) for a shared library tool.

#### Tool properties

| Property | Meaning |
| --- | --- |
| `Tcp` | Tool center point plane relative to the flange. |
| `Weight` | Payload in kg. The program warns if it exceeds the library rating. |
| `Centroid` | Center of mass in flange coordinates. Defaults to the origin of the supplied TCP plane. |
| `Mesh` | Display geometry. Without it the tool has no preview geometry. |
| `CollisionMesh` | Geometry used in collision checks. Defaults to the display mesh. |

#### TCP and calibration

For four-point calibration, hold the tip at one physical point and record four distinct flange poses. Calibration computes the TCP origin. The supplied TCP plane still sets the orientation. Supply the actual centroid separately.

#### Meshes

Use [Deconstruct Tool](Components#deconstruct-tool) to inspect both meshes. A tool with a valid TCP can still have no geometry for collision checking. See [tool mesh layers](Robot-libraries#tool-meshes).

#### Controller-managed tools

`UseController` tells a supporting postprocessor to reference an existing tool. A positive `Number` implies `UseController`. Use the name or number expected by that controller and keep the modeled TCP consistent with it. Robots does not read back the calibration.

<a id="frame-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/FrameParameter.png" width="32" height="32" alt=""> Frame Parameter

A frame defines the work coordinate system. [Create Frame](Components#create-frame) supplies a plane and optional coupling. [Load Frame](Components#load-frame) reads a library definition.

#### Frame properties

| Coupled Mechanical Group | Coupled Mechanism | What the frame follows |
| --- | --- | --- |
| `-1` | `-1` | Fixed in world space (default). |
| Group index | Mechanism index | An external mechanism in that group. |
| Another group index | `-1` | The flange of the other robot. |

#### Coordinate semantics

The frame places Cartesian target planes in the cell. Joint targets already specify the axes directly. A point cast to a frame changes the origin and keeps World XY orientation.

#### Coupled frames

Both indexes start at zero. To follow the first positioner in a group with just one external mechanism, use that group’s index and mechanism `0`. This is independent of the joint number in the XML. A robot cannot follow its own flange, and groups cannot follow one another in a cycle. Coupling requires a system and postprocessor that support the intended coordination.

#### Controller-managed frames

As with tools, a positive `Number` implies `UseController`. Verify the modeled plane against the work frame stored on the controller. [Manufacturer support](Manufacturer-support#tools-and-frames) describes the available references.

<a id="speed-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SpeedParameter.png" width="32" height="32" alt=""> Speed Parameter

A speed of 300 mm/s limits TCP translation into the target. Rotation, arm joints, or external axes can still limit the move. Use [Create Speed](Components#create-speed) to set these limits once and share the result among targets.

#### Speed properties

| Create Speed input | API property | Default | Controls |
| --- | --- | --- | --- |
| Translation | `TranslationSpeed` | 100 mm/s | TCP translation |
| Rotation | `RotationSpeed` | π rad/s | TCP rotation |
| External Translation | `TranslationExternal` | 5000 mm/s | Linear external axes |
| External Rotation | `RotationExternal` | 6π rad/s | Rotary external axes |
| Accel Translation | `TranslationAccel` | 2500 mm/s² | Linear acceleration |
| Accel Axis | `AxisAccel` | 4π rad/s² | Axis acceleration |
| API only | `Time` | 0 s | Requested duration where supported |

#### Acceleration and time

Speeds and accelerations must be finite and positive. A positive `Time` requests a duration in the API. It can affect simulated time even when the controller code has no equivalent setting. UR and Doosan can post timed moves. UR Process and Franky reject time-based speeds.

[Simulation](Simulation#simulation-model) estimates duration without modeling full acceleration and braking. A controller can take longer, especially over short moves.

#### Reuse and casts

To set just the translation, connect a single number. For translation and rotation, use text such as `300,1.5`.

<a id="zone-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/ZoneParameter.png" width="32" height="32" alt=""> Zone Parameter

A zone controls how closely the path approaches a target. Connect a number in mm to **Zone** on **Create Target**. Use `0` for a stop or, for example, `5` to allow a 5 mm blend.

#### Zone properties

- `Distance` sets the TCP distance in mm. The default is zero.
- `Rotation` sets the orientation tolerance in radians. If omitted, Robots converts `Distance / 10` degrees to radians.
- `RotationExternal` sets the external rotation tolerance in radians and defaults to `Rotation`.

#### Stop points and fly-by points

A distance above `0.001` mm sets `IsFlyBy`. This allows the path to round a corner without reaching the exact target. Use zero when the robot must reach a position. Actual blending depends on the controller and adjacent moves.

#### Commands at fly-by points

Attaching a command can produce a warning and **does not change the zone to zero**. The command may execute before or after the nominal point. A timed wait can interrupt the simulated blend. See [fly-by zones](Simulation#fly-by-zones) for the difference between simulation and controller behavior.

#### Reuse and casts

Use text such as `5,0.1` to specify 5 mm and 0.1 rad together. Set external rotation separately through the API.

<a id="command-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CommandParameter.png" width="32" height="32" alt=""> Command Parameter

Commands add controller actions to a program. See [command components](Components#commands) and [manufacturer support](Manufacturer-support#commands-and-io).

#### Common command behavior

- **Init Commands** run before motion. A target command normally follows the motion to that target.
- In scripts, `RunBefore` requests a command before the move. Set it on the individual commands inside a group.
- **Custom Command** can provide both setup text and code inserted at each use. Choose the intended manufacturer or `All`.

#### Built-in commands

**Set DO**, **Pulse DO**, **Set AO**, and **Wait DI** use the robot system's I/O mapping. **Wait DI** waits for true in Grasshopper. The API also accepts false. **Wait** adds a fixed delay in seconds. **Message** and **Stop Program** depend on controller support. **Group Command** combines actions into one input.

A valid channel index does not establish the physical wiring or analog range. Check both against the cell configuration.

<a id="joints-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/JointsParameter.png" width="32" height="32" alt=""> Joints Parameter

One **Joints** item holds a set of axis readings. For six joints, put `0,1.5707963,0,0,0,0` on a **single line** in a panel. Six separate numeric items create six one-value sets.

#### Uses

| Input | Expected values |
| --- | --- |
| **Joints** on **Create Target** | One radian value per arm joint. Use [Degrees To Radians](Components#degrees-to-radians) for controller readings. |
| **Previous Joints** on **Kinematics** | A set per group or one combined set in group order, including external joints. |
| **External** | One value per external axis. Use radians for rotary axes and mm for linear axes. |
| **External** on a supported redundant arm | An optional single value to constrain the redundant joint. Combining redundancy and external mechanisms is unsupported. |

<a id="toolpath-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/ToolpathParameter.png" width="32" height="32" alt=""> Toolpath Parameter

A toolpath is an ordered collection of targets. A single target also works as a one-item toolpath. **Create Program** joins toolpaths within a group’s input list. [Corresponding groups](Workflow-guide#coordinate-two-robots) must have matching target counts after that step. Use [Deconstruct Toolpath](Components#deconstruct-toolpath) to inspect the order.

<a id="robot-system-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/RobotSystemParameter.png" width="32" height="32" alt=""> Robot System Parameter

Choose a complete system in [Load Robot System](Components#load-robot-system). The [model index](Robot-models) lists system names for each arm and external mechanism.

#### Robot system data

It includes the manufacturer and controller, the base plane, mechanical groups and their joint limits, the I/O map, geometry, and a postprocessor. Some systems also have a [remote connection](Uploading-programs).

#### Kinematics and orientation conversion

The system selects the kinematic solver and the controller's angle and orientation conventions. Connect it to **Get Plane**, **From Plane**, and **Degrees To Radians** when working with controller values.

#### Preview

The system preview shows the library pose. Use **Kinematics** with **Display Geometry** on to see a specific target, or **Program Simulation** for the path.

<a id="program-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/ProgramParameter.png" width="32" height="32" alt=""> Program Parameter

A program combines a robot system with the target lists, checks the motion, and generates controller code when the checks pass.

#### Program inputs

Connect a robot system and one ordered target or toolpath list per group. All groups need the same number of targets after combining toolpaths.

- **Name** defaults to `DefaultProgram`. Choose a distinct name before saving to avoid overwriting an earlier export.
- **Init Commands** run before the first move.
- **Multi-File Indices** mark the first target of each file for postprocessors that support splitting. Index `0` is included automatically. For example, `10` starts the next part at the eleventh target. Indices are sorted and deduplicated. Out-of-range values produce warnings.
- **Step Size** controls Cartesian sampling in mm. The default is `1`.

#### Program outputs and properties

| Output | What to check |
| --- | --- |
| **Program** | Pass it to simulation, collision checking, saving, or transfer. Its presence alone does not mean the checks passed. |
| **Code** | One branch per editable section, grouped by mechanical group. [Program Files](Components#program-files) shows the final files, including auxiliary files. |
| **Duration** | Estimated seconds, including timed waits at targets. |
| **Warnings** | Conditions to review even if code is available. |
| **Errors** | Problems that prevent code generation. Resolve the first error and check again. |

#### What `Create Program` checks

Checks include names, axis counts, kinematics, frame coupling, and postprocessor restrictions. The program may resolve the first Cartesian pose into a joint target or require explicit starting joints. The default tool, default speed, excess payload, and commands at fly-by points can produce warnings. [Collision checking](Simulation#collision-checking) is a separate step.

#### Simulation and custom code

Use a checked program with simulation data for playback, collision checks, and calculated targets. [Custom Code](Components#custom-code) replaces the text for saving or transfer. The resulting program has no simulation data.

<a id="post-processor-parameter"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/PostProcessorParameter.png" width="32" height="32" alt=""> Post Processor Parameter

Connect a custom `IPostProcessor` to **Load Robot System** to change controller-specific checks, generated code, and file saving. The robot model and kinematic solver still come from the system. See [Scripting](Scripting#custom-postprocessors) for the interface and code structure.

## Generated library value lists

**Load Robot System**, **Load Tool**, and **Load Frame** can add a list of installed names beside the component. The list supplies a name. Connect the loader’s output when you need the system, tool, or frame itself. Right-click the list and choose **Refresh** after a library change. See [Robot libraries](Robot-libraries) if a name is missing.
