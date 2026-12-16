Run the same UR10 motion as [Getting started](Getting-started#first-grasshopper-program) in a C# console app. It reads one XML file, checks two targets, and prints the simulated midpoint without writing controller files or connecting to a robot.

## Packages

| Where the code runs | What to use |
| --- | --- |
| Standalone application on .NET 8 or later | [`Robots`](https://www.nuget.org/packages/Robots) with Rhino3dm. You can load a system, solve kinematics, animate a program, and generate code without Rhino. Mesh collision checking requires RhinoCommon. |
| Rhino or Grasshopper plug-in | Use [`Robots.Rhino`](https://www.nuget.org/packages/Robots.Rhino) for compile-time references and install the matching Robots version in Rhino for the runtime assemblies. |
| Script inside Rhino or Grasshopper | Reference the installed Robots assembly and use RhinoCommon geometry. Avoid loading a second copy from the standalone package. |

[Run the example](#run-the-example) · [Preview files](#preview-the-exported-files) · [Migrate to 2.5.0](#migrating-scripts-and-plug-ins-to-250) · [Write a postprocessor](#custom-postprocessors)

## Run the example

With the .NET 8 SDK or later, create a console project and add the standalone package.

```sh
dotnet new console -n RobotsExample
cd RobotsExample
dotnet add package Robots
```

Download [UniversalRobot.xml](https://raw.githubusercontent.com/visose/Robots/libraries/UniversalRobot.xml) and save it next to `RobotsExample.csproj`. You only need the XML for this example. Replace `Program.cs` with the following code.

```csharp
using System;
using System.Linq;
using System.Xml.Linq;
using Rhino.Geometry;
using Robots;

var library = XElement.Load("UniversalRobot.xml");
var cell = library.Elements().Single(e => (string?)e.Attribute("name") == "UR10");
var robot = FileIO.ParseRobotSystem(cell.ToString(), Plane.WorldXY);

var start = Plane.WorldZX;
start.Origin = new(200, 100, 600);
var end = Plane.WorldZX;
end.Origin = new(700, 250, 600);

Speed speed = new(300);
CartesianTarget first = new(start, RobotConfigurations.Wrist, speed: speed);
CartesianTarget last = new(end, motion: Motions.Linear, speed: speed);
SimpleToolpath path = new(first, last);
Robots.Program program = new("Example", robot, [path]);

foreach (string warning in program.Warnings)
    Console.WriteLine(warning);

if (program.Errors.Count != 0)
{
    foreach (string error in program.Errors)
        Console.Error.WriteLine(error);

    return 1;
}

Console.WriteLine($"{program.Targets.Count} targets, {program.Duration:F2} seconds");
program.Animate(0.5);
var tcp = program.CurrentSimulationPose.GetLastPlane(0).Origin;
Console.WriteLine($"TCP at 50%: ({tcp.X:F0}, {tcp.Y:F0}, {tcp.Z:F0}) mm");
return 0;
```

Run `dotnet run` from the project directory. Expect two warnings, one about the default tool and one about converting the first target to joint values. The last two lines should look like this.

```text
2 targets, 1.74 seconds
TCP at 50%: (450, 175, 600) mm
```

If the XML cannot be found, check the working directory and the file extension. If you use a different system, pass its `<RobotSystem>` or `<RobotCell>` element to `ParseRobotSystem`. The outer library can contain several systems.

## Adapt the example

| Goal | Change |
| --- | --- |
| Use an installed system | Replace the first three lines after the imports with `var robot = FileIO.LoadRobotSystem("UR10", Plane.WorldXY, loadMeshes: false);`. |
| Find installed systems | Call `FileIO.List(ElementType.RobotSystem)`. Check `FileIO.LocalLibraryPath` and `FileIO.OnlineLibraryPath` in the process that runs the script. Standalone apps and Rhino use different download folders. |
| Load geometry | Use `LoadRobotSystem` with the matching 3DM next to the XML and omit `loadMeshes: false`. The XML-only example has no display meshes. |
| Add targets or robots | Pass ordered targets to `SimpleToolpath`. Supply one toolpath per mechanical group to `Robots.Program`. Coordinated groups need equal target counts. |
| Inspect a specific time | `Animate(0.5)` selects the midpoint. `Animate(0.5, isNormalized: false)` selects half a second. Check `HasSimulation` before animating and reading `CurrentSimulationPose`. |

### Preview the exported files

Insert this loop before `return 0;` in the example. It previews the same files as [Program Files](Components#program-files) in Grasshopper.

```csharp
foreach (var file in program.GetFiles())
{
    Console.WriteLine(file.RelativePath);
    Console.WriteLine(file.GetText());
}
```

For the UR10, expect one `Example.urp` file. To edit the underlying script, work with `program.Code` and `WithCode`. A postprocessor can combine editable sections into one file or add auxiliary files. Call `program.Save(folder)` to write the complete export. Matching filenames can be overwritten.

## Working with shared objects

Grasshopper can pass one object to several components. Robots also shares arrays and lists between targets, kinematic solutions, and programs. **Treat a collection as read-only after passing it to Robots.** When building a series of joint targets, use a separate array for each pose.

- Read a joint target's `Joints` and any target's `External`. To change a pose, use `new JointTarget(joints, target)` or `target.WithExternal(axes)` with the new values.
- Read `solution.Joints` and `solution.Planes` after solving kinematics. For a complete group, the last plane is the TCP.
- Use `var placed = robot.WithBasePlane(plane);` and build a new program with `placed`. It has its own preview and remote connection.

## Migrating scripts and plug-ins to 2.5.0

If you use standard Grasshopper components, follow the [upgrade checklist](Getting-started#moving-to-250). For multiple mechanical groups, [Custom Code](Components#custom-code) requires the group and section paths from **Create Program**, including empty branches.

**Update affected scripts and rebuild plug-ins.** `RobotSystem.BasePlane` and `Mechanism.BasePlane` now return a plane by value. Rebuild even if your plug-in only reads these properties.

| Previous API | How to migrate |
| --- | --- |
| `robot.BasePlane = plane` | Use `var placed = robot.WithBasePlane(plane);` and create the program with `placed`. |
| `mechanism.BasePlane = plane` | Change the mechanism's base in the library definition and reload the system. |
| `program.Code[0][0]` | Read `program.Code.Groups[0].Sections[0].Lines`. Check `program.Code` first. It is null if generation failed. |
| `program.CustomCode(lists)` | Use `program.WithCode(editedCode)`. For a single group with one section, use `program.WithCode(ProgramCode.SingleSection(lines))`. |
| `RapidProgramFile.Save(program, folder)` and the other manufacturer-specific helpers | Use `program.Save(folder)` to write the files or `program.GetFiles()` to preview them. |
| `program.CheckCollisions` with no `environmentPlane` argument | After recompiling, the [environment mesh](Simulation#environment-mesh) stays fixed in world coordinates. Pass `environmentPlane: 0` to keep it attached to the first plane. |

`WithCode` returns a separate `CustomProgram`. Both `WithCode` and the `CustomProgram` constructor take a `ProgramCode`. Preserve the mechanical group order and the postprocessor’s section order, even when several sections share a file. Robots cannot simulate edited controller code.

### Implementing the interfaces

If you implement `IProgram`, change `Code` to `ProgramCode?` and add `IReadOnlyList<CodeFile> GetFiles()`. Return the files that `Save` would write, including auxiliary files, without writing to disk.

For a [custom postprocessor](#custom-postprocessors), return `ProgramCode` from `IPostProcessor.GetCode` and replace `Save` with `IReadOnlyList<CodeFile> GetFiles(IProgram program)` to support exports.

If you also support [2.4.6](https://github.com/visose/Robots/blob/2.4.6/src/Robots/Program/Program.cs#L95-L126), read the `targets` argument in `Validate`. That version populates `program.Targets` and `program.MultiFileIndices` only after validation.

## Custom postprocessors

Pass an `IPostProcessor` to `FileIO.ParseRobotSystem` or `FileIO.LoadRobotSystem`. In Grasshopper, connect it to **Post Processor** on **Load Robot System**.

Implement `GetCode` to generate editable sections. Return `ProgramCode.SingleSection(lines)` for a single section, `ProgramCode.SingleGroup(sections)` for several sections in one group, or `new ProgramCode(groups)` for several groups. Each `CodeSection` splits multiline entries and preserves blank lines.

Implement `GetFiles` to describe every output file, including auxiliary files. Use the current `program.Code` so edits made through **Custom Code** appear in the output. Each `CodeFile` needs a unique relative path and a repeatable sequence of lines. The defaults are UTF-8 without a byte order mark, CRLF line endings, and no extra newline at the end.

[Program Files](Components#program-files) and **Save Program** both use this list. `file.GetText()` gives the text preview. `file.WriteTo(stream)` writes the encoded bytes, including any byte order mark, and leaves the stream open.

Use `Validate` to reject unsupported combinations and `Commands` to provide a command formatter. The default validation rejects **Process** motion. A postprocessor that overrides validation must apply its own motion restrictions.

`Validate` runs before kinematics and timing. Read the input targets and normalized file splits from the program during validation. Inspect the final targets in `GetCode`.

For external axes, keep the numeric positions needed for kinematics separate from controller-specific text. `ExternalAxes.Custom(...)` supplies custom output fields and `ExternalAxes.AbbUnspecifiedAxes(count)` supplies ABB's `9E9` markers. Check [manufacturer support](Manufacturer-support) before relying on an override.

See the [WPF sample](https://github.com/visose/Robots/tree/master/samples/Robots.Samples.Wpf) for a standalone application that loads a library and animates meshes.
