Robots supports several robot manufacturers, but support does not mean every controller feature is available for every brand. The common workflow is shared, while generated code, motion types, commands, external axes, controller-managed tools, frames, and remote upload vary by manufacturer.

`Create Program` should report unsupported combinations as errors before code is saved or uploaded.

See [Robot models](Robot-models) for the robot arms available in the public libraries.

## Summary

| Manufacturer | Code output | Remote Connection | Notes |
| --- | --- | --- | --- |
| ABB | RAPID | Yes | ABB remote uses a helper process and ABB communication runtime. OmniCore uses `.modx` output. |
| KUKA | KRL | No | Controller-managed tool support. |
| UR | URScript / UR program upload | Yes | UR-only Process motion posts as `movep`. Remote supports secondary client and SFTP/dashboard workflows. |
| Staubli | VAL3 | No | Some coordinated, external-axis, and frame-coupling workflows are unsupported. |
| Franka Emika | Python/frankx workflow | Yes | Remote upload is available. Multi-file programs are not supported. |
| Doosan | DRL | No | Uses Doosan program output; transfer through controller workflow. |
| Fanuc | LS-style output | No | Controller-managed tool/frame support. Multi-robot and external axes are unsupported. |
| Igus | Igus program output | No | Multi-robot, external axes, declarations, and multiple custom tools are limited. |
| Jaka | Jaka script output | No | Multi-robot, external axes, and command declarations are unsupported. |

This table is a practical guide, not a substitute for checking the generated code on the real controller.

## Motion Support

Robots has three Cartesian motion types:

- `Joint`
- `Linear`
- `Process`

`Process` is currently UR-only and posts as `movep`. Other manufacturers reject it during program creation. UR Process motion also rejects time-based speed.

Joint targets and Cartesian `Joint`/`Linear` motions are the normal cross-manufacturer path, subject to each postprocessor's limitations.

## Commands and IO

Built-in command components cover messages, waits, stop, digital outputs, analog outputs, digital-input waits, command grouping, and custom code.

Command support is manufacturer-specific. Some manufacturers support command code but not declarations. Some commands are unavailable for some brands. `Create Program` reports an unsupported command instead of silently dropping it.

Named IO can be defined in robot library XML. Controller IO numbering is supported only where Robots knows the manufacturer's numbering convention.

## Tools and Frames

Tools and frames can be defined directly in Grasshopper or loaded from libraries.

Some manufacturers can refer to controller-managed tool or frame data:

- KUKA controller tools can read from `TOOL_DATA`.
- Fanuc controller tools are posted as user tools (`UT`) and require a tool number.
- Fanuc controller frames are posted as user frames (`UF`) and require a frame number.

Library XML can store controller-managed flags and numbers. See [Robot libraries](Robot-libraries).

## External Axes and Multi-Robot Programs

External axes and coordinated robot systems are among the most manufacturer-dependent features.

The program check rejects unsupported combinations. For example, Fanuc, Igus, and Jaka reject external axes in the current postprocessors; Staubli rejects external axes and coordinated robots; some manufacturers also reject multi-file or multi-robot output.

When working with external axes, keep numeric external values available for simulation even if a script supplies custom controller-specific output strings.

## ABB

ABB programs are generated as RAPID.

ABB remote upload is available on Windows through a helper process and ABB communication runtime. If no IP address is supplied, Robots asks the helper to use the first discovered controller. Supplying an IP is clearer when more than one controller is visible.

ABB remote upload currently targets one RAPID task, `T_ROB1`.

## KUKA

KUKA programs are generated as KRL.

KUKA controllers commonly use Windows file shares or vendor workflows for transfer. Robots does not currently provide KUKA remote upload through `Remote Connection`.

## UR

UR programs are generated as URScript or uploaded through the UR remote workflow.

UR has two remote modes:

- A plain IP streams through the secondary client interface and supports play/pause.
- An `sftp://` URL uploads a `.urp` file through SFTP and loads it through the dashboard interface.

UR is the only manufacturer currently supporting `Process` motion in Robots.

## Staubli

Staubli programs are generated as VAL3.

Some VAL3 names are length-constrained, and the postprocessor reports naming errors when generated identifiers are too long. Coordinated robots, external axes, and frame coupling are not supported in the current Staubli output.

## Franka Emika

Franka Emika output uses the Python/frankx workflow.

Remote upload is supported. Multi-file programs are not supported.

## Doosan

Doosan programs are generated as DRL.

Use `Save Program` and transfer through the controller or vendor workflow expected for the robot.

## Fanuc

Fanuc output uses controller-style user tools and frames when requested. See [Tools and Frames](#tools-and-frames) for controller-managed numbering.

The current Fanuc postprocessor rejects multi-robot programs and external axes.

## Igus

Igus output supports the basic target and command workflow, but has stricter limitations than the larger industrial-controller postprocessors.

The current Igus postprocessor rejects multi-robot programs, external axes, and command declarations. It also supports only one custom tool.

## Jaka

Jaka output supports the basic target and command workflow.

The current Jaka postprocessor rejects multi-robot programs, external axes, and command declarations.

## Before Running Code

Regardless of manufacturer:

- Review `Create Program` warnings and errors.
- Review the generated code in the controller language.
- Confirm tools, frames, IO, program names, and file locations.
- Run first tests at reduced speed.
- Use the controller's normal safety and validation process.
