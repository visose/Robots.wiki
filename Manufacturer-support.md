Use [Robot models](Robot-models) to find the arm and library. Use this page to check what its built-in postprocessor can generate. A custom **Post Processor** can change these capabilities.

[Output files](#summary) · [Motions](#motion-support) · [Commands and I/O](#commands-and-io) · [Tools and frames](#tools-and-frames) · [External axes](#external-axes-and-multi-robot-programs)

## Summary

| Manufacturer | Saved output | File splitting | [Remote Connection](Uploading-programs) |
| --- | --- | --- | --- |
| [ABB](#abb) | RAPID `.pgf` and `.mod` or `.modx` | Yes | Windows helper, one task. [2.4.6 warning](Uploading-programs#remote-connection-in-246) |
| [KUKA](#kuka) | KRL `.SRC` and `.DAT` | Yes | No |
| [Universal Robots](#ur) | URScript in a `.urp` file | No | [Immediate execution or SFTP](Uploading-programs#ur) |
| [Stäubli](#staubli) | VAL3 `.pjx`, `.dtx`, `.pgx` | Yes | No |
| [Franka Emika](#franka-emika) | Python `.py` | No | SSH to a host running the Python environment |
| [Doosan](#doosan) | DRL `.drl` | Yes | No |
| [FANUC](#fanuc) | `.LS` | Yes | No |
| [igus](#igus) | XML | Yes | No |
| [JAKA](#jaka) | `.jks` | Sections in one file | No |

**File splitting** means the postprocessor accepts **Multi-File Indices**. Even without splits, one program can produce several files, such as a source file and a data file. Keep the full set together. [Program Files](Components#program-files) previews the actual output.

## Motion support

A joint target specifies the arm posture. For a [Cartesian target](Parameters#motion-types), **Joint** moves in joint space and **Linear** interpolates the TCP path. Two postprocessors also accept **Process**.

- **URScript** posts `movep`. A Process target cannot use a timed speed.
- **Franky** groups consecutive Process targets into one continuous motion. Keep the same tool and place commands outside the sequence. The default Franka postprocessor, **Frankx**, rejects Process.

## Commands and IO

The table covers [built-in commands](Components#commands). A **Message** that becomes a comment appears only in the generated code. **Group Command** combines actions, each of which still needs controller support.

| Manufacturer | Message | Set DO | Pulse DO | Set AO | Wait DI | Wait | Stop Program |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ABB | Yes | Yes | Yes | Yes | Yes | Yes | Stop |
| KUKA | Comment | Yes | Yes | Yes | Yes | Yes | Halt |
| UR | Log | Yes | Yes | Yes | Yes | Yes | Pause |
| Stäubli | Yes | Yes | No | Yes | Yes | Yes | No |
| Franka Emika | Print | No | No | No | No | Yes | No |
| Doosan | Log | Yes | Yes | Yes | Yes | Yes | Wait for nudge |
| FANUC | Yes | Yes | Yes | Yes | Yes | Yes | Abort |
| igus | Comment | Yes | Yes | No | No | Yes | Stop |
| JAKA | Print | Yes | No | Yes | Yes | Yes | Pause |

An I/O input normally selects a zero-based entry in the corresponding [XML list](Robot-libraries#io-names). For example, `DO = 0` selects the first digital output. Empty entries are unavailable. KUKA also supports `useControllerNumbering="true"`, where the first channel is `1`. Verify the generated channel against the controller, especially when the postprocessor uses positions in a list.

## Tools and frames

Model the TCP and work plane even when the controller stores the actual data. A controller reference does not update the simulation with the controller's calibration.

| Controller | How to reference stored data |
| --- | --- |
| ABB | Set `useController="true"` and supply the tool or work object name. |
| KUKA | Use a name or a positive tool or base number. Numbered references use `TOOL_DATA` and `BASE_DATA`. |
| Doosan | Reference the TCP by name. Frames can use a name or a number. |
| FANUC | Supply a positive number for each controller tool (UT) or frame (UF). A name alone is insufficient. |

See [library tools](Robot-libraries#tools) and [frames](Robot-libraries#frames) for the XML attributes. Check the posted references when using a different controller or custom postprocessor.

## External axes and multi-robot programs

ABB and KUKA can generate programs with external axes and multiple mechanical groups. Provide [one target list per group](Workflow-guide#coordinate-two-robots), with matching target counts. Supply one numeric value per external axis at every target. Controller-specific text from a script cannot replace these numbers in the simulation.

The other built-in postprocessors reject external mechanisms. A redundant joint in an arm is a different case. See [Joints Parameter](Parameters#joints-parameter).

## ABB

RAPID supports six arm joints and up to six external axes per group. Set `controller="OmniCore"` in the system XML for `.modx` modules. Other controllers use `.mod`. [Remote upload](Uploading-programs#abb) targets only `T_ROB1`, even when file generation supports more groups.

The scripting command `SpeedProportionalAO` applies to Cartesian linear targets. A group can use one such command. Keep its sequence inside one file.

## KUKA

Keep each group's `.SRC` and `.DAT` files together. Review tool, base, and I/O indexes before transferring them. A **Message** becomes a KRL comment and won’t prompt an operator.

## UR

**Save Program** creates a `.urp` file containing the script. In **Remote Connection**, **Upload** to a plain host sends the script for immediate execution. An SFTP address selects the file transfer and load workflow. Read [UR remote behavior](Uploading-programs#ur) before using either.

<a id="staubli"></a>
## Stäubli

VAL3 requires a combined program and mechanical group name shorter than 16 characters. Attribute names have additional length limits. Coordinated robots, external axes, and coupled frames are unsupported.

## Franka Emika

The default Python output uses **Frankx**. To select **Franky**, set `postProcessor="FrankyPostProcessor"` on the robot system in a local library. Use the matching Python environment. Franky rejects nonzero zones, time-based speeds, nonzero tool weight, and controller-managed tools and frames.

## Doosan

DRL supports timed moves. Check the chosen TCP, work coordinate references, and I/O settings in the generated `.drl` files.

## FANUC

The postprocessor supports one robot without external axes. **Stop Program** emits `ABORT`. Check the user tool and user frame numbers against the controller.

## igus

The XML output supports one robot and at most one custom tool. Controller frames and command declarations are unsupported. A **Message** is a comment.

## JAKA

The JKS postprocessor supports one robot. Split indices create submodules inside the same generated file. It rejects controller frames and command declarations. I/O indexes `0` and `1` use the first bank. Index `2` selects channel `0` of the second bank.

## Before running code

Resolve **Errors**, review **Warnings**, and inspect the generated files. Check the names, frames, tools, axis conventions, and I/O against the cell. Follow the controller's validation and commissioning procedure.
