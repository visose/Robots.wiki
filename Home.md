<div align="center">

<img src="https://raw.githubusercontent.com/visose/Robots/master/docs/Images/robots-icon.svg" alt="Robots" width="80">

</div>

Use Robots to create, simulate, and export industrial robot programs in Grasshopper 1 for Rhino 8 and 9. You can also use the .NET library without Rhino.

**[Build your first program in Grasshopper](Getting-started)** or **[run the C# example](Scripting#run-the-example)**. Both move a UR10 between the same two points. You can check your result without a physical robot.

**Upgrading an existing definition?** Check the [upgrade guide](Getting-started#upgrading-from-older-versions) before regenerating code or connecting to a controller. For scripts and plug-ins, see the [.NET migration guide](Scripting#migrating-scripts-and-plug-ins-to-250).

## Plan a program

| Task | Guide |
| --- | --- |
| Find the library and system name for a robot or external axis | [Robot models](Robot-models) |
| Check supported motions, commands, and output files | [Manufacturer support](Manufacturer-support) |
| Install, customize, or share a library | [Robot libraries](Robot-libraries) |
| Understand units, tools, frames, and motion types | [Core concepts](Core-concepts) |
| Organize targets and coordinate several robots | [Workflow guide](Workflow-guide) |
| Look up an input, output, or data type | [Components](Components) · [Parameters](Parameters) |

## Check the result

1. Read **Errors** and **Warnings** on **Create Program**. Use [Troubleshooting](Troubleshooting) to diagnose the first error.
2. [Simulate the motion and check for collisions](Simulation). Results depend on the geometry and sampling interval you supply.
3. [Review the files and transfer options](Uploading-programs) for your controller. Validate the program on the controller before running the physical robot.

[Ask a question](https://github.com/visose/Robots/discussions) · [Source code](https://github.com/visose/Robots) · [Examples and support](https://visose.com/robots) · [About and license](About)
