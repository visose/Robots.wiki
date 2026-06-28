This page explains the user-facing Robots Grasshopper components. Grasshopper already shows each component's exact input and output names, nicknames, access type, and short descriptions. This reference focuses on workflow role, non-obvious behavior, and links to the typed Robots [parameters](Parameters) used by the components.

For the recommended order of components in a real definition, see [Workflow guide](Workflow-guide). For failures and error messages, see [Troubleshooting](Troubleshooting).

## Main workflow

Most definitions follow this chain:

`Load Robot System` -> `Create Tool` or `Load Tool` -> `Create Target` -> `Create Program` -> `Program Simulation` -> `Save Program`

Add frames, commands, collision checks, remote upload, or scripting-only objects only when the cell needs them. See [Core concepts](Core-concepts) for the robot programming model behind these components.

## Robot systems and library data

<a id="load-robot-system"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/LoadRobotSystem.png" width="32" height="32" alt=""> Load Robot System

Loads a [Robot System](Parameters#robot-system-parameter) from the installed robot libraries.

Use this once per robot cell. The `Base` input places the loaded system in the Rhino model; it is not library calibration data and should not be used to compensate for a wrong XML definition.

The `Libraries` button opens the library manager. The generated library value list is kept beside the component and removed with it. See [Robot libraries](Robot-libraries) for local override behavior and library file conventions.

<a id="load-tool"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/LoadTool.png" width="32" height="32" alt=""> Load Tool

Loads a [Tool](Parameters#tool-parameter) from the robot libraries.

Use this when the tool should be shared across files or maintained in XML/3DM. Library tools can include TCP, weight, centroid, display mesh, and optional collision mesh data.

Use `Create Tool` instead when the tool is local to one Grasshopper definition or depends on geometry in the Rhino file.

<a id="load-frame"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/LoadFrame.png" width="32" height="32" alt=""> Load Frame

Loads a [Frame](Parameters#frame-parameter) from the robot libraries.

Use this for named work planes that are shared across definitions or controller-managed frames. Use `Create Frame` when the frame is part of the current definition.

## Targets, tools, speeds, and frames

<a id="create-target"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateTarget.png" width="32" height="32" alt=""> Create Target

Creates or modifies a [Target](Parameters#target-parameter).

Right-click the component to switch between Cartesian and joint targets and to add optional inputs. A connected reference target can provide fallback values: if an optional input is absent, the new target can keep the corresponding tool, speed, zone, frame, command, external axes, or motion data from the reference target.

The most common pattern is to connect a plane list, then add `Tool`, `Speed`, and `Zone` inputs only when those attributes need to vary. Use joint targets for unambiguous home, start, and recovery poses.

<a id="deconstruct-target"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructTarget.png" width="32" height="32" alt=""> Deconstruct Target

Extracts selected values from a [Target](Parameters#target-parameter).

Right-click the component to choose outputs. Outputs that do not apply to the target type may remain empty; for example, a joint target has joints but no Cartesian plane.

<a id="create-tool"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateTool.png" width="32" height="32" alt=""> Create Tool

Creates a [Tool](Parameters#tool-parameter) in the Grasshopper definition.

The optional four-plane calibration computes a TCP from four flange orientations around the same physical point. The mesh input is preview geometry stored in the Grasshopper file; library-defined tools can also provide separate collision meshes through the 3DM layer convention.

<a id="create-speed"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateSpeedAccel.png" width="32" height="32" alt=""> Create Speed

Creates a [Speed](Parameters#speed-parameter).

Use one shared speed object when many targets should refer to the same controller speed. Translation and rotation speeds affect checking, duration estimates, and generated code. Acceleration values are posted only by manufacturers that support them and are otherwise used for warnings about optimistic velocity-only timing.

<a id="create-frame"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateFrame.png" width="32" height="32" alt=""> Create Frame

Creates a [Frame](Parameters#frame-parameter) or work plane.

For static frames, leave coupling at `-1`. Use coupling when the frame moves with an external mechanism or coordinated robot. The mechanical group selects the group that owns the moving object; the mechanism index selects the coupled mechanism inside that group.

<a id="deconstruct-toolpath"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructToolpath.png" width="32" height="32" alt=""> Deconstruct Toolpath

Extracts targets from a [Toolpath](Parameters#toolpath-parameter).

Use this to inspect or reuse targets after combining lists, passing toolpaths through parameters, or splitting a multi-step definition.

## Programs, simulation, and checking

<a id="create-program"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateProgramVariable.png" width="32" height="32" alt=""> Create Program

Creates, checks, and generates code for a [Program](Parameters#program-parameter).

This is the main validation boundary in Grasshopper. See [Program Parameter](Parameters#program-parameter) for the checked inputs, outputs, and warning/error behavior.

For multi-robot systems, the component adds one target/toolpath input per mechanical group. `Step Size` controls how finely linear motion is sampled for checking and simulation; smaller values are more accurate and slower.

<a id="program-simulation"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Simulation.png" width="32" height="32" alt=""> Program Simulation

Animates a checked [Program](Parameters#program-parameter).

When `Normalized` is true, `Time` runs from `0` to `1` across the program duration. The output `Program` is a pass-through carrying the current simulation state, which visualization components such as `Simple Trail` can use.

For what simulation includes and excludes, see [Simulation](Simulation).

<a id="check-collisions"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CheckCollisions.png" width="32" height="32" alt=""> Check Collisions

Checks two sets of posed meshes from a [Program](Parameters#program-parameter).

Collision groups use the same mesh order as `Program Simulation`; an optional environment mesh is appended at the end. Library collision meshes are used internally when present, while preserving the display mesh index order.

Use the environment plane when the environment mesh is attached to a moving mechanism. Use `-1` for static world geometry. See [Simulation](Simulation).

<a id="save-program"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SaveProgram.png" width="32" height="32" alt=""> Save Program

Writes generated controller code from a [Program](Parameters#program-parameter) to a folder.

Save only after `Create Program` has generated code and the warnings and errors have been reviewed. If you manually edit saved code, Robots can no longer check or simulate those edits.

<a id="remote-connection"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Remote.png" width="32" height="32" alt=""> Remote Connection

Uploads, starts, or pauses supported controller programs over the network.

Remote support is manufacturer-specific. ABB, UR, and Franka Emika have remote workflows; other manufacturers should use `Save Program` and the controller's normal transfer workflow.

For UR, a plain IP streams through the secondary client interface, while an `sftp://` URL uses SFTP upload and dashboard loading. See [Uploading programs](Uploading-programs) and [Manufacturer support](Manufacturer-support).

<a id="custom-code"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CustomCode.png" width="32" height="32" alt=""> Custom Code

Replaces generated program code with custom manufacturer-specific text.

Use this only when you need Robots to carry a program object through Grasshopper after replacing the generated code. Programs with custom code cannot be simulated because Robots no longer has a target-level model of the motion.

<a id="deconstruct-program-targets"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructProgramTargets.png" width="32" height="32" alt=""> Deconstruct Program Targets

Exposes calculated simulation data from a checked [Program](Parameters#program-parameter).

Use it for diagnostics, custom visualization, and comparing solved planes or joints against source targets. It is not a code-generation component.

<a id="simple-trail"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DrawSimpleTrail.png" width="32" height="32" alt=""> Simple Trail

Draws a TCP trail from the current simulation state.

Connect the pass-through `Program` output from `Program Simulation`, not the original `Create Program` output. Select the mechanical group when simulating multi-group systems.

## Kinematics and conversion utilities

<a id="kinematics"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Kinematics.png" width="32" height="32" alt=""> Kinematics

Solves one [Target](Parameters#target-parameter) per robot for a [Robot System](Parameters#robot-system-parameter).

Use this when you need immediate kinematic feedback without creating a full program. Previous joints help choose among multiple inverse-kinematic solutions. Enable `Display Geometry` only when posed meshes are needed, because mesh posing is heavier than solving joints and planes.

<a id="get-plane"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/GetPlane.png" width="32" height="32" alt=""> Get Plane

Converts robot position and orientation numbers to a plane.

Supplying a robot system selects the manufacturer-specific orientation convention. Without one, the orientation is interpreted as a quaternion.

<a id="from-plane"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/FromPlane.png" width="32" height="32" alt=""> From Plane

Converts a plane to robot position and orientation numbers.

Supplying a robot system selects the manufacturer-specific orientation convention, such as ABB quaternions, KUKA Euler angles in degrees, or UR axis angles in radians.

<a id="degrees-to-radians"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DegreesToRadians.png" width="32" height="32" alt=""> Degrees To Radians

Converts manufacturer-specific joint degrees to Robots joint radians.

This is not always the same as applying a plain degree-to-radian conversion, because the selected robot system can define axis sign and external-axis conventions.

## Commands

Command components output typed [Command](Parameters#command-parameter) values. Connect commands to `Create Target` when they should run at a target, or to `Create Program` initialization commands when they should run before motion starts.

<a id="custom-command"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CustomCommand.png" width="32" height="32" alt=""> Custom Command

Creates a command from manufacturer-specific code and optional declaration/setup text.

Use `Manufacturer` to limit where the command applies, or `All` for code that should be emitted by every postprocessor. A custom command must contain code, declaration text, or both.

<a id="group-command"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Group.png" width="32" height="32" alt=""> Group Command

Combines several commands into one command value.

Use this when one target or one program initializer should carry multiple command actions.

<a id="message"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Message.png" width="32" height="32" alt=""> Message

Creates a pendant message command.

Message behavior is controller-specific. Treat it as an operator-facing hint, not as a synchronization or safety mechanism.

<a id="pulse-do"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/PulseDO.png" width="32" height="32" alt=""> Pulse DO

Pulses a digital output for a fixed duration in seconds.

Use this for simple gripper or fixture actions only when the output mapping and pulse duration are known for the cell.

<a id="set-ao"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SetAO.png" width="32" height="32" alt=""> Set AO

Sets an analog output.

The valid value range and physical meaning are controller and cell dependent.

<a id="set-do"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SetDO.png" width="32" height="32" alt=""> Set DO

Sets a digital output to true or false.

Confirm the controller output mapping before running on hardware.

<a id="stop-program"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Stop.png" width="32" height="32" alt=""> Stop Program

Creates a stop/pause command that waits for operator action before continuing.

Controller behavior and pendant prompts vary by manufacturer.

<a id="wait"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Wait.png" width="32" height="32" alt=""> Wait

Waits for a fixed duration in seconds.

Use explicit waits sparingly. If the robot is waiting for equipment, a digital input or controller-side handshake is usually clearer than a fixed delay.

<a id="wait-di"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/WaitDI.png" width="32" height="32" alt=""> Wait DI

Waits until a digital input is on.

Confirm the input number against the controller IO map before running on hardware.
