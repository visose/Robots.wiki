Right-click a Robots component and choose **Help** to jump to its entry. See [Parameters](Parameters) for the types of data you can connect and [Troubleshooting](Troubleshooting) for common errors.

## Main workflow

[Load Robot System](#load-robot-system) + [Create Target](#create-target) → [Create Program](#create-program) → [Program Simulation](#program-simulation)

Try the [two-target example](Getting-started#first-grasshopper-program) or follow the [workflow guide](Workflow-guide) for a complete cell.

| Task | Components |
| --- | --- |
| Set up the cell | [Load Tool](#load-tool) · [Create Tool](#create-tool) · [Load Frame](#load-frame) · [Create Frame](#create-frame) |
| Define a move | [Create Target](#create-target) · [Create Speed](#create-speed) · [Commands](#commands) |
| Inspect a pose or path | [Kinematics](#kinematics) · [Deconstruct Program Targets](#deconstruct-program-targets) · [Simple Trail](#simple-trail) · [Check Collisions](#check-collisions) |
| Convert controller data | [Get Plane](#get-plane) · [From Plane](#from-plane) · [Degrees To Radians](#degrees-to-radians) |
| Edit or export | [Custom Code](#custom-code) · [Program Files](#program-files) · [Save Program](#save-program) · [Remote Connection](#remote-connection) |

## Robot systems and library data

<a id="load-robot-system"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/LoadRobotSystem.png" width="32" height="32" alt=""> Load Robot System

Click **Libraries** to install a [robot library](Robot-libraries), then select the system in the connected list. [Look up the names](Robot-models) if the system and arm have different names. **Base** places the entire system in the Rhino model.

Leave **Post Processor** empty to use the system's default. Removing the component also removes its generated list if no other component uses it.

<a id="load-tool"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/LoadTool.png" width="32" height="32" alt=""> Load Tool

Loads a shared [tool](Parameters#tool-parameter) from a library. Use [Deconstruct Tool](#deconstruct-tool) to inspect its tool center point (TCP), payload, meshes, and controller settings.

<a id="load-frame"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/LoadFrame.png" width="32" height="32" alt=""> Load Frame

Loads a named [frame](Parameters#frame-parameter) from a library. Use this for work planes shared between definitions or referenced by name or number on the controller.

## Targets, tools, speeds, and frames

<a id="create-target"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateTarget.png" width="32" height="32" alt=""> Create Target

Right-click to choose **Cartesian Target** for a plane or **Joint Target** for [joint values](Parameters#joints-parameter). Show only the inputs you need. A Cartesian target defaults to **Joint** motion. For a straight move from A to B, enable **Motion Input** on B and select **Linear**.

To edit an existing [target](Parameters#target-parameter), enable **Target Input** and connect it there. Hide the inputs whose values you want to keep. For example, a hidden **Speed** inherits the reference speed. Showing **Speed** and leaving it empty resets it to the default. Hide **Plane** or **Joints** if the reference already supplies the desired pose.

<a id="deconstruct-target"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructTarget.png" width="32" height="32" alt=""> Deconstruct Target

Right-click to select which properties of a [target](Parameters#target-parameter) to extract. A joint target has no input plane. To see its solved pose, use [Kinematics](#kinematics) or [Deconstruct Program Targets](#deconstruct-program-targets).

<a id="create-tool"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateTool.png" width="32" height="32" alt=""> Create Tool

Supply the [tool](Parameters#tool-parameter) **TCP** plane relative to the flange, **Weight** in kg, **Centroid** for the center of mass, and an optional **Mesh**. For **Calibration**, supply four flange planes recorded with the tip at the same fixed point and the flange in different orientations.

The preview mesh also serves as the collision mesh. Use a [library tool](Robot-libraries#tool-meshes) to supply separate collision geometry.

<a id="deconstruct-tool"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructTool.png" width="32" height="32" alt=""> Deconstruct Tool

Extracts **Name**, **TCP**, **Weight**, **Centroid**, **Mesh**, **Collision Mesh**, **Use Controller**, and **Number** from a [tool](Parameters#tool-parameter). **Number** is empty if no controller number was specified. If the two mesh outputs are identical, check whether a separate collision mesh was supplied.

<a id="create-speed"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateSpeedAccel.png" width="32" height="32" alt=""> Create Speed

Set TCP translation in mm/s and rotation in rad/s. External axes have separate limits. Connect the same [speed](Parameters#speed-parameter) to targets that share settings. Controller support for acceleration varies. The simulation estimates motion time from velocity limits.

<a id="create-frame"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateFrame.png" width="32" height="32" alt=""> Create Frame

Defines a [work plane](Parameters#frame-parameter). For a fixed frame, leave both coupling inputs at `-1`. For a moving frame, set **Coupled Mechanical Group** and **Coupled Mechanism** to the zero-based indexes of the external mechanism. To follow another robot in a coordinated system, set its group and leave the mechanism at `-1`.

<a id="deconstruct-toolpath"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructToolpath.png" width="32" height="32" alt=""> Deconstruct Toolpath

Returns the ordered [targets](Parameters#target-parameter) in a [toolpath](Parameters#toolpath-parameter). Use this to check the order after combining several paths.

## Programs, simulation, and checking

<a id="create-program"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CreateProgramVariable.png" width="32" height="32" alt=""> Create Program

Connect **Robot System** first, then supply the ordered targets or toolpaths. For [multiple groups](Workflow-guide#coordinate-two-robots), use **Targets 1**, **Targets 2**, and so on. Once toolpaths expand, the groups need equal target counts. Matching indexes form one coordinated step.

Read **Errors** and **Warnings** first. **Step Size** sets the sampling distance for Cartesian motion in mm. It is independent of the [collision step sizes](Simulation#step-sizes).

- Connect **Program** to simulation, collision checks, or export components.
- Use **Code** to [edit sections](#custom-code). Each branch holds lines of text for one section.
- Use [Program Files](#program-files) to preview the complete export.

See [Program Parameter](Parameters#program-parameter) for naming, initialization commands, and file splits.

<a id="program-simulation"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Simulation.png" width="32" height="32" alt=""> Program Simulation

With **Normalized** on, move **Time** from `0` to `1`. Turn it off to specify seconds. The **Time** output always reports seconds. Use **Index** to find the current target, **Plane** and **Joint Rotations** to inspect the pose, and **System Meshes** to identify collision pairs. Pass the **Program** output to [Simple Trail](#simple-trail). See [Simulation](Simulation) for timing assumptions.

<a id="check-collisions"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CheckCollisions.png" width="32" height="32" alt=""> Check Collisions

Compares **First Set** against **Second Set** at sampled poses. With both inputs empty, only the first group’s tool and fourth arm link are compared. A tool needs a mesh for this check. Use indexes from **System Meshes** on **Program Simulation**. Connecting **Environment** adds a final mesh (`-1`). Include it in a set to test it.

**Environment Plane** is a separate input. Its default `-1` fixes the mesh in world space.

**Collision Point** marks the approximate clash location and **Collision Time** reports the first sampled clash in seconds. See [Simulation](Simulation#collision-checking) for examples, playback instructions, and sampling limits.

<a id="-program-files"></a>
### Program Files

Connect **Program** from **Create Program** or **Custom Code** to preview what [Save Program](#save-program) will write. Connect a panel to each output. **Names** lists paths relative to the save folder. **Contents** lists the full text at each matching index. No files are written.

For example, an ABB program with no file splits combines two **Code** branches in one module and adds a `.pgf` file. A UR program wraps the script in a `.urp` file. To edit the script, change the **Code** tree before passing it to [Custom Code](#custom-code).

<a id="save-program"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SaveProgram.png" width="32" height="32" alt=""> Save Program

Writes controller files to **Folder** each time the component runs with a valid program and folder. Files with the same names can be overwritten. Keep manual edits in a separate folder. See [Saving and uploading](Uploading-programs#save-program).

<a id="remote-connection"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Remote.png" width="32" height="32" alt=""> Remote Connection

Sends **Upload**, **Play**, and **Pause** requests to supported ABB, UR, and Franka systems. **Uploading to a plain UR host can start motion immediately.** Check [what each action does](Uploading-programs) before connecting any triggers.

<a id="custom-code"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CustomCode.png" width="32" height="32" alt=""> Custom Code

1. Connect the original **Program** from **Create Program**. It must have generated code.
2. Edit the **Code** tree and connect it to **Code** on **Custom Code**. Keep one branch per section, in order.
3. Send the resulting **Program** to [Program Files](#program-files) or [Save Program](#save-program).

For multiple groups, preserve the original group and section paths, **including empty branches**. The last two indexes are the group and section, both starting at zero. For example, `{0;0;1}` is the second section of the first group. `{0;1;0}` starts the second group. Keep the shared prefix and avoid flattening the tree.

Make all edits before this component. A program with custom code cannot be passed through **Custom Code** again, simulated, or checked for collisions. The original simulation only describes the original targets.

<a id="deconstruct-program-targets"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DeconstructProgramTargets.png" width="32" height="32" alt=""> Deconstruct Program Targets

Returns solved values, which can differ from the inputs. **Planes** and **Joints** have one branch per group and target. **Configuration** and **Delta Time** have one branch per group, with one item per target. Use **Delta Time** to find the slowest step in seconds.

<a id="simple-trail"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DrawSimpleTrail.png" width="32" height="32" alt=""> Simple Trail

Draws a TCP trail as the simulation advances. Connect the **Program** output of **Program Simulation** and select the zero-based **Mechanical Group** to trace.

## Kinematics and conversion utilities

<a id="kinematics"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Kinematics.png" width="32" height="32" alt=""> Kinematics

Solves one target per robot without creating a program. Supply **Previous Joints** as one set per robot or a single combined set to guide solution selection. Enable **Display Geometry** to see the posed meshes. Leave it off when you only need joints, planes, and errors.

If a target fails, the component withholds all poses for that solution. Read the solver message on the affected branch of **Errors**.

<a id="get-plane"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/GetPlane.png" width="32" height="32" alt=""> Get Plane

Converts controller pose numbers to a plane in millimeters. The first three values are X, Y, Z. **Robot System** determines their units and the remaining values.

| System | XYZ | Orientation after XYZ |
| --- | --- | --- |
| No system or ABB | mm | Quaternion `qw, qx, qy, qz` |
| Franka Emika | m | Quaternion `qw, qx, qy, qz` |
| Universal Robots | m | Rotation vector `rx, ry, rz` in radians |
| Doosan, FANUC, igus, JAKA, KUKA, Stäubli | mm | Three Euler angles in degrees, in the selected system's order |

For example, the UR pose `0.5, 0, 0, 0, 0, 0` places the origin at X = 500 mm. Supply the six values as a list of numbers.

<a id="from-plane"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/FromPlane.png" width="32" height="32" alt=""> From Plane

Uses the [same pose formats as Get Plane](#get-plane) in reverse. Connect the same robot system to both components. Several sets of angles can describe the same orientation, so compare the planes and their axes after a round trip.

<a id="degrees-to-radians"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/DegreesToRadians.png" width="32" height="32" alt=""> Degrees To Radians

Converts controller joint readings in axis order to the selected robot system's internal conventions. This accounts for manufacturer-specific signs and offsets. Supply rotary angles in degrees. Track positions stay in millimeters. Choose the correct mechanical group for multi-robot cells.

## Commands

Connect a [command](Parameters#command-parameter) to **Create Target** to run it at that target, or to **Init Commands** on **Create Program** to run it before motion. Check [command support and I/O numbering](Manufacturer-support#commands-and-io) for your controller.

<a id="custom-command"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/CustomCommand.png" width="32" height="32" alt=""> Custom Command

Provide **Code**, **Declaration**, or both. Select a **Manufacturer** or leave `All` to use the text across manufacturers. Robots inserts your controller-specific text without translating it.

<a id="group-command"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Group.png" width="32" height="32" alt=""> Group Command

Combines a list of commands into one value. For example, attach a digital output change followed by a wait to one target.

<a id="message"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Message.png" width="32" height="32" alt=""> Message

Requests a message for the operator. Where and how it appears depends on the controller.

<a id="pulse-do"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/PulseDO.png" width="32" height="32" alt=""> Pulse DO

Pulses the selected digital output for **Time** seconds. The default is `0.2` seconds.

<a id="set-ao"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SetAO.png" width="32" height="32" alt=""> Set AO

Sets the selected analog output. Check the range and units configured on the controller.

<a id="set-do"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/SetDO.png" width="32" height="32" alt=""> Set DO

Sets the selected digital output to true or false. Verify the output mapping in the library.

<a id="stop-program"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Stop.png" width="32" height="32" alt=""> Stop Program

Inserts the controller's stop or pause instruction where supported. The behavior and the action needed to resume depend on the controller.

<a id="wait"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/Wait.png" width="32" height="32" alt=""> Wait

Adds a delay in seconds. For equipment with a completion signal, consider [Wait DI](#wait-di).

<a id="wait-di"></a>
### <img align="absmiddle" src="https://raw.githubusercontent.com/visose/Robots/master/src/Robots.Grasshopper/Resources/Icons/WaitDI.png" width="32" height="32" alt=""> Wait DI

Waits for the selected digital input to turn on. Simulation cannot predict how long the signal will take.
