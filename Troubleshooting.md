Start with the first component that reports a problem. Disable **Save Program** and **Remote Connection** while you investigate. Try the [two-target example](Getting-started#first-grasshopper-program) to separate an installation issue from a problem in your definition.

| Symptom | Where to start |
| --- | --- |
| Plug-in or component missing | [Missing tab](#robots-tab-is-missing) · [Missing features](#missing-features-after-an-update) · [Component ID conflict](#component-id-conflict) · [Assembly dialog](#sample-opens-with-an-assembly-dialog) |
| Unknown system or missing geometry | [Libraries](#robot-library-does-not-appear) · [Meshes](#robot-loads-but-meshes-are-missing) |
| Unexpected program or pose | [Errors](#create-program-has-errors) · [Warnings](#create-program-has-warnings) · [Wrong pose](#cartesian-target-solves-to-the-wrong-pose) |
| Playback or collisions | [Animation](#program-simulation-does-not-animate) · [Collision results](#collision-results-look-wrong) |
| Export or transfer problem | [Missing code or files](#generated-code-is-missing) · [Custom Code paths](#custom-code-rejects-the-tree) · [Controller setup](#generated-code-does-not-match-the-controller-setup) · [Remote upload](#remote-upload-does-not-work) |

## Robots tab is missing

Run `_PackageManager` in the Rhino version you’re using. Check that Robots is installed there. Restart Rhino and run `_Grasshopper` to open Grasshopper 1. For supported Rhino versions, see [Getting started](Getting-started).

## Missing features after an update

**Program Files**, **Collision Point**, **Collision Time**, and **What's New in Robots** require Robots 2.5.0. Check the installed version in Package Manager. If you use both Rhino 8 and Rhino 9, check each installation separately. Restart Rhino after an update.

If the version is correct but an older component still loads, check for duplicate installations below. If a script or plug-in stopped working, see the [.NET migration guide](Scripting#migrating-scripts-and-plug-ins-to-250).

## Component ID conflict

Grasshopper found the same component twice. Compare the full assembly paths before moving any files. Two shortened paths in the dialog can look identical even when the folders differ.

- If the paths **differ**, check Grasshopper’s Components folder for a manual copy alongside the Package Manager installation. Keep one installation. See [Upgrading from older versions](Getting-started#upgrading-from-older-versions).
- If both paths **match**, check how the assembly is loaded. For a local build, point `RHINO_PACKAGE_DIRS` at one build output folder. Grasshopper discovers `Robots.gha` there automatically. Remove any extra launch step that loads it again.

Restart Rhino and check the Robots tab before reopening your definition.

## Sample opens with an assembly dialog

Check which assembly Rhino reports. Let the file finish loading and look for missing components or wires. If Robots components are missing, check the installation, restart Rhino, and reopen a fresh copy of the sample. If a component is marked obsolete, read its replacement message and verify the connections. Keep the original file until the copy works.

## Robot library does not appear

1. Check [Robot models](Robot-models) for both names. **Libraries** lists libraries, while the connected list shows systems. For example, install **UniversalRobot** and select **UR10**.
2. Click **Libraries** on **Load Robot System**, then **Refresh**. Confirm the library is installed for this Rhino version. Right-click the connected list and choose **Refresh** to update the names.
3. For a local copy, check the selected folder, matching file names, and XML syntax. A local XML overrides the complete downloaded library of the same name.
4. Check the system's `name` and see [updates for older libraries](Robot-models#updating-older-libraries). If a single system fails, check joint numbers, limits, and mechanism groups in its XML.

## Robot loads but meshes are missing

Locate the XML that actually loaded. A local override also needs its own matching 3DM. If a downloaded 3DM is missing, refresh **Libraries** and install the pair again.

Open the matching 3DM and compare the [layer names](Robot-libraries#3dm-mesh-layers) with the XML. For example, `RobotArm.ABB.IRB120` has child layers `0` for the base, then `1` through `6` for the links. Check that the objects are meshes. A library tool called `Gripper` needs a `Tool.Gripper` layer.

Check the [known mesh issues](Robot-models#known-mesh-issues) for EHU-UPV and JakaMiniCobo. In **Kinematics**, enable **Display Geometry**. In C#, check whether the model was loaded with `loadMeshes: false` or parsed without a 3DM document.

## Create Program has errors

Read **Errors** from the top. Note the target index and robot group, then inspect that target and the move from the previous one.

| Error concerns | What to check |
| --- | --- |
| Target counts | Use [one input per group](Workflow-guide#coordinate-two-robots). Compare counts after expanding toolpaths. Separate branches can produce separate programs. |
| Joint count | Put each complete set of [joint values](Parameters#joints-parameter) on one line, separated by commas. Supply external axes separately. |
| First target | Supply a joint target if the solver needs a known starting posture. |
| Unreachable target or joint limit | Check [units](Core-concepts#units), full plane orientation, TCP, base, and frame. Test the pose in **Kinematics** with the previous joints. |
| Singularity or configuration change | Inspect the approach and intermediate poses. Two reachable endpoints can have an unreachable linear move between them. |
| External axes or coupling | Verify count, order, units, and [frame indexes](Parameters#coupled-frames). |
| Too many samples | Check geometry scale and [step sizes](Simulation#step-sizes). A step given in meters where mm are expected can require 1,000 times as many samples. |
| Unsupported motion, command, or file split | Check the [selected postprocessor](Manufacturer-support), including any override. |
| Name or I/O error | Check the [identifier rules](Parameters#shared-conventions), controller references, and [channel mapping](Robot-libraries#io-names). |

## Create Program has warnings

A warning can accompany valid code. Read it before using the program.

- **First target changed to a joint target** means the solver converted a Cartesian starting plane into a joint pose. Check the resulting posture or provide the intended joints explicitly.
- **Default tool or speed** means the program is using the built-in settings. Check the target inputs and any reference targets.
- **Fly-by or command timing** means the path may miss the nominal point or a command may execute away from it. Check the zone and [blend behavior](Simulation#fly-by-zones).
- **Payload, speed, or acceleration** warnings call for checking the tool data, axis limits, and expected duration against the cell.

## Cartesian target solves to the wrong pose

Compare the desired and solved TCP planes, including their axes. Check whether the work frame or tool offset was applied twice. If the TCP is correct but the elbow or wrist is unexpected, inspect **Previous Joints** and **Configuration**. An unset configuration and an explicit zero select different behaviors. See [Cartesian configuration](Parameters#cartesian-configuration).

- If the position is **off by a factor of 1,000**, check the [controller pose units](Components#get-plane). UR and Franka use meters for XYZ in controller poses.
- If **angles differ after conversion**, compare the reconstructed axes. Several angle sets can describe the same plane.
- If the **pose changed after upgrading**, review the [2.5.0 orientation and UR flange corrections](Getting-started#moving-to-250) before regenerating files.

## Program Simulation does not animate

Use the **Program** from **Create Program**. Check the duration, move **Time** between 0 and 1 with **Normalized** on, and look at the output **Time**. A stationary program with zero duration has no motion to play. Changing the program or the input time resets playback.

If **Collision Time** supplies **Time**, it will be empty when no clash was found. Reconnect the slider. For a trail, connect **Simple Trail** to the simulation’s **Program** output. **Custom Code** cannot be animated.

## Collision results look wrong

| Symptom | What to check |
| --- | --- |
| **Both collision sets need geometry** | The default pair includes the tool. The default tool has no mesh. Supply a modeled tool or [choose sets with geometry](Simulation#check-the-ur10-against-a-table). |
| A fixture seems to be ignored | Connecting **Environment** adds a mesh. Include its index, `-1`, in one set. The separate **Environment Plane** input controls [where it sits](Simulation#environment-mesh). |
| A visible clash is missed | Compare the sets with **System Meshes**. Confirm the collision meshes have faces and align with the display meshes. Try smaller [linear and angular steps](Simulation#step-sizes). |
| The simulated pose differs from the clash | **Collision Time** is in seconds. Turn **Normalized** off and use the [same original program](Simulation#inspect-a-clash) for both components. |

## Generated code is missing

1. If **Code** is empty, generation may have failed even if you have a **Program**. Read [Errors](#create-program-has-errors) and check the component’s runtime messages.
2. If the **file count differs from the branch count**, remember that each branch is an editable section. Some sections share a file, and some files are generated separately. Preview the export with [Program Files](Components#program-files).
3. If the **files are missing on disk**, give [Save Program](Uploading-programs#save-program) a writable folder and check for a subfolder named after the program. **Program Files** only previews the export.

## Custom Code rejects the tree

Start with the original **Program** and **Code** outputs of **Create Program**. Pass them directly to [Custom Code](Components#custom-code) before adding edits. If that works, compare the tree paths and branch count before and after each edit.

For multiple groups, preserve the group and section indexes, including any empty branches. Flattening, simplifying paths, or removing empty branches can lose required sections. If the input program already contains custom code, make all edits upstream of a single **Custom Code** component.

## Remote upload does not work

Check the [address format and action](Uploading-programs) before retrying. **Upload to a plain UR host can execute a program immediately.** Review the component's runtime message and **Log** to distinguish connection, transfer, loading, and execution failures.

- **ABB** · Check the [Windows helper and PC SDK](Uploading-programs#abb), controller IP, and task name. Confirm whether the log reports a copy or a load.
- **UR** · For file transfer use [an SFTP address](Uploading-programs#ur). Check that the remote directory exists and the dashboard confirmed the intended file.
- **Franka Emika** · Check the [SSH address](Uploading-programs#franka-emika) of the Python host. Upload again if the destination changed or an earlier upload failed.

For other manufacturers, save the files and transfer them through the controller's normal workflow.

## Generated code does not match the controller setup

Check the system and controller variant, tool and frame names or numbers, I/O mapping, and any postprocessor override. Compare the generated files with [manufacturer support](Manufacturer-support). If you changed text after generation, the simulation still describes the original targets.

## Asking for help

Use [GitHub Discussions](https://github.com/visose/Robots/discussions) for questions or [GitHub Issues](https://github.com/visose/Robots/issues) for a reproducible bug. Follow the [support guide](https://github.com/visose/Robots/blob/master/.github/SUPPORT.md) and include the following details.

- Robots version, operating system, and Rhino or .NET version.
- Library, system name, controller variant, and any local overrides.
- Exact error or warning, the affected target index, and what you expected.
- The smallest definition or script that reproduces the issue.

Disable all remote actions and saving before sharing a definition. Remove credentials, private addresses, client data, and production code.
