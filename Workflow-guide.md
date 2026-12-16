Use this guide when moving from the [two-target example](Getting-started#first-grasshopper-program) to a definition for your cell. The example below follows a tool from a known starting pose, along a workpiece, and back out.

## Organize the definition

Keep the robot setup, workpiece geometry, target lists, program checks, and output in separate groups on the canvas. Put panels on **Warnings** and **Errors**. Disable **Save Program** while editing. Use a **Button** for each of **Upload**, **Play**, and **Pause** on **Remote Connection**. Leaving a toggle on can repeat the action when an upstream input changes.

## 1. Load the robot system

Use [Load Robot System](Components#load-robot-system) to choose the entire cell. A standalone arm and the same arm on a track have different target requirements. Check the selected library, controller variant, base location, and [units](Core-concepts#units).

Find the exact [library and system name](Robot-models). Use **Base** to place the whole installation. Correct errors in reusable dimensions and joint directions in the [library](Robot-libraries).

## 2. Define the tool

Use **Create Tool** or **Load Tool**. Check that the tool center point (TCP) is measured from the flange, with the intended orientation. Add the tool mass, center of mass, and geometry. Use **Deconstruct Tool** to inspect both display and collision meshes.

If the controller stores the tool, verify its [name or number](Manufacturer-support#tools-and-frames) and compare the modeled TCP with the controller data.

## 3. Build the target sequence

Each target describes the move **into** it. To follow a straight line from A to B, set **Linear** on B. Changing the motion on A affects how the robot approaches A.

| Stage | Target choice | What to inspect |
| --- | --- | --- |
| Start | Joint target with known joint values | Arm posture, external axes, and starting tool. |
| Approach | Joint or Cartesian target | Clearance along the entire approach, especially for joint motion. |
| Work path | Ordered Cartesian targets | TCP orientation, intermediate reach, speed, and blending. |
| Retreat | Linear motion where the TCP must follow a straight exit | Clearance from the part and fixtures. |
| End | Known joint pose | Final posture and the next operation's starting conditions. |

Join the stages in order with **Merge**. Check the result as a list. Separate Grasshopper branches can create separate programs. Flatten only where the branches belong to the same sequence.

## 4. Set speeds, zones, and commands

Share one [speed](Parameters#speed-parameter) among targets that use the same settings. Use a separate speed for the work path if needed. A translation setting alone cannot determine the duration of a move with significant rotation.

Use a zero [zone](Parameters#zone-parameter) where the robot must reach the point. A nonzero zone can round a corner. Adding a command does not force a stop. For example, if a gripper action must occur at the pickup pose, review both the pickup zone and the posted command timing.

## 5. Check frames and external axes

If the workpiece geometry is already in world coordinates, keep the default frame unless you first convert the target planes to local coordinates. For a fixture on a positioner, define a [coupled frame](Parameters#coupled-frames) and inspect its movement.

Supply a numeric value for each external axis at every target, even when the axis stays still. Check the order and direction in the [library](Robot-libraries#robot-system). A track normally uses millimeters and a rotary positioner uses radians. Test a pose with [Kinematics](Components#kinematics) before combining the complete sequence.

## 6. Create the program

Connect **Robot System** to [Create Program](Components#create-program) first. The number of **Targets** inputs follows the number of mechanical groups. For one arm with a track or a positioner, use a single list and set the external axes on its targets.

Fix the first issue in **Errors** and recompute. Review **Warnings** about the starting pose, configuration, payload, timing, and controller names. See [Troubleshooting](Troubleshooting#create-program-has-errors).

### Coordinate two robots

For example, install **AA** and select `AA-KR60_KR30`. The first arm has a positioner. The second has no external mechanism. Feed each arm its own list, with corresponding targets at the same index.

| Step | Targets 1 · group 0 | Targets 2 · group 1 |
| --- | --- | --- |
| 0 | KR60 start and positioner angle | KR30 start |
| 1 | KR60 approach and positioner angle | KR30 approach |
| 2 | KR60 work pose and positioner angle | KR30 work pose |

**Create Program** expands toolpaths into targets before comparing counts. A toolpath with three targets on one input can pair with three individual targets on the other. Two branches on one input won’t assign targets to different robots. Check the [controller’s coordination support](Manufacturer-support#external-axes-and-multi-robot-programs) before choosing a system.

## 7. Simulate and inspect

Move a slider from 0 to 1 on **Time** with **Normalized** on. Watch the wrist, elbow, tool, and any moving mechanisms. Connect **Simple Trail** to the simulation's **Program** output to see the TCP trace.

Use **Deconstruct Program Targets** to inspect the solved joints, planes, configurations, and step times. If a section takes longer than expected, look at rotation and joint travel as well as the distance between points.

## 8. Choose collision pairs

Use [Check Collisions](Simulation#collision-checking) with explicit sets. Test the tool against the arm, the arm and tool against fixtures, and any moving positioner or track against the relevant geometry. Each check compares one set against the other. Include **Environment** in a set when testing stock or fixtures.

## 9. Save or upload

Check the [controller-specific restrictions](Manufacturer-support). Use [Program Files](Components#program-files) to preview paths and contents, including auxiliary files. Save to a dedicated folder with **Save Program** and review the full export.

Read [Saving and uploading](Uploading-programs) before enabling remote actions. On a UR connection to a plain host, **Upload can start motion immediately**.

## Pre-controller checklist

- [ ] The robot, base, tool, frame, and axis conventions match the cell.
- [ ] The target order, start and end poses, and recovery procedure have been reviewed.
- [ ] Errors are resolved and each warning is understood.
- [ ] The simulated path and collision checks cover the intended geometry.
- [ ] Controller names, I/O, speeds, zones, commands, and files have been checked.
- [ ] The program will be validated under the cell's commissioning procedure.
