Simulate a straight move between two points on a UR10 and check its midpoint. Once Robots and the **UniversalRobot** library are installed, you can work offline without a controller.

You need Rhino 8 (8.21 or later) or Rhino 9 with **Grasshopper 1** on Windows or macOS.

## Install Robots

1. Run `_PackageManager` in the Rhino version you want to use. Search for **Robots** and install it.
2. Restart Rhino and run `_Grasshopper`. Look for the **Robots** tab in Grasshopper 1.

If you use both Rhino 8 and Rhino 9, install Robots in each version. In Rhino 9, choose Grasshopper 1 for these components and samples.

If the tab is missing, see [Troubleshooting](Troubleshooting#robots-tab-is-missing).

## Install a robot library

1. Place **Load Robot System** on the canvas and click **Libraries**.
2. Choose **UniversalRobot** and click **Install**. Skip this step if it’s already installed.
3. Close **Libraries** and select **UR10** in the connected list. Leave **Base** at World XY and **Post Processor** empty.

For another arm, [look up both names](Robot-models). If a system is missing, check whether a [local library](Robot-libraries#install-a-local-library) overrides the download.

## First Grasshopper program

Enter positions in [millimeters](Core-concepts#units), regardless of the Rhino document units.

1. Make two points with **Construct Point** using the coordinates below. Connect each to the origin of a **Construct Plane** component. On both planes, wire **Unit Z** to the X axis and **Unit X** to the Y axis. This gives the ZX orientation used by the [C# example](Scripting#run-the-example).
2. Add two **Create Target** components and connect one plane to each. Right-click each component to show the optional inputs listed below.

   | Target | Plane origin (mm) | Inputs |
   | --- | --- | --- |
   | First | `(200, 100, 600)` | Enable **Configuration Input** and select only **Wrist**. Keep the default **Joint** motion. |
   | Second | `(700, 250, 600)` | Enable **Motion Input** and choose **Linear**. Leave configuration unset. |

3. Set **Translation** on **Create Speed** to `300` mm/s. Enable **Speed Input** on both targets and connect the same speed to each.
4. Connect the first and second targets to **Merge**, in that order. Connect its single list to **Targets** on **Create Program** and the system from **Load Robot System** to **Robot System**. If you get two programs, check that both targets are in the same branch.
5. Connect panels to **Errors** and **Warnings**. Expect no errors and two warnings. Robots uses a default tool with the tool center point (TCP) at the flange and converts the first plane to joint values for the starting pose.
6. Connect the **Program** output to **Program Simulation**. Leave **Normalized** on and move a slider from `0` to `1` on **Time**.

### Check your result

**Create Program** should report a duration of about **1.74 seconds**. Take the last item from the **Plane** output of **Program Simulation** and inspect its origin. This is the TCP for the UR10.

| Time (normalized) | Expected TCP position (mm) |
| --- | --- |
| `0` | `(200, 100, 600)` |
| `0.5` | `(450, 175, 600)` |
| `1` | `(700, 250, 600)` |

If the endpoints are reversed, check the order in **Merge**. If only the midpoint differs, check that the **second** target uses **Linear** motion. If the first target is unreachable, check the plane axes and the selected robot system.

This example checks the software setup. For a real cell, use the actual starting joints, calibrated tool, frame, and controller settings. Follow the [workflow guide](Workflow-guide) before [saving or transferring code](Uploading-programs).

## Samples

Try [simple-example.gh](https://github.com/visose/Robots/blob/master/samples/Robots.Samples.Grasshopper/simple-example.gh) or browse the [other samples](https://github.com/visose/Robots/tree/master/samples/Robots.Samples.Grasshopper) for pick and place, extrusion, metal forming, a positioner, and a Python script. If Rhino reports a missing assembly, see [sample troubleshooting](Troubleshooting#sample-opens-with-an-assembly-dialog).

For the same UR10 example in C#, see [Scripting](Scripting).

## Upgrading from older versions

Back up your definitions and local libraries. If you installed Robots manually, close Rhino and move old copies of `Robots.gha` and `Robots.dll` out of Grasshopper’s Components folder before installing through Package Manager. Open a copy of the definition with the controller disconnected. Follow any obsolete component’s replacement instructions and check its wiring.

### Moving to 2.5.0

| If you use… | What to check |
| --- | --- |
| Remote Connection | **A plain UR hostname or IP makes Upload run the script immediately.** For file transfers use `sftp://` on UR or `ssh://` on Franka, both on port 22. Review [controller behavior](Uploading-programs) before reconnecting. |
| Custom Code with multiple groups | Preserve the [group and section paths](Components#custom-code) from **Create Program**, including empty branches. |
| Plane conversions | Recheck tool, frame, and target orientations in regenerated code near ±90° for KUKA, FANUC, Stäubli, igus, and JAKA, and near 0° or 180° for Doosan. |
| Custom UR libraries | If the arm specifies `NumericalKinematics`, recheck joint 6 after the 90° flange correction. The default UR solver is unchanged. |
| CITA, Create, or ETH | Check for [separate library updates](Robot-models#updating-older-libraries). A local XML file can override a download. |
| Collision checks | [Review the mesh sets](Simulation). All meshes on each link layer now count. A set with no geometry or a step size requiring too many samples causes an error. |
| Scripts or plug-ins | [Migrate the affected APIs and rebuild](Scripting#migrating-scripts-and-plug-ins-to-250). |

### Read the release notes

**What's New** opens the first time you click a Robots component or parameter after installation or a major or minor update. Patch updates in the same series don’t reopen it automatically. Right-click a Robots component or parameter and choose **What's New in Robots** to read the installed version’s changes offline. See [GitHub Releases](https://github.com/visose/Robots/releases) for published versions.

## Getting help

Right-click a Robots component or parameter and choose **Help** to open its entry in [Components](Components) or [Parameters](Parameters). For a problem with this example, see [Troubleshooting](Troubleshooting) or [ask in GitHub Discussions](https://github.com/visose/Robots/discussions).
