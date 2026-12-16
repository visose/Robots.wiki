A target describes where the robot should go and how it should get there. A robot system describes the machine that will make the move. **Create Program** combines the two, checks the motion, and generates text for the selected controller.

## Program flow

1. Choose a [robot system](Parameters#robot-system-parameter) and place it in the model.
2. Define the tool and work frame. Build the [targets](Parameters#target-parameter) in motion order.
3. Give **Create Program** the system and one ordered target list per mechanical group.
4. Resolve errors, review warnings, and inspect the [simulation](Simulation). Run collision checks separately.
5. Review the [controller files](Manufacturer-support) before [saving or transferring](Uploading-programs) them.

Try the same UR10 path in [Grasshopper](Getting-started#first-grasshopper-program) or [C#](Scripting#run-the-example).

## Units

Robots interprets Grasshopper geometry and API values in fixed units. Changing the Rhino document units does not convert values at the Robots inputs. A point with X = 2 represents 2 mm. Scale geometry in meters by 1,000 before supplying it to Robots.

| Quantity | Grasshopper and .NET | Library XML |
| --- | --- | --- |
| Length and linear axis position | mm | mm |
| Rotation and rotary joint position | radians | degrees |
| Linear speed | mm/s | mm/s |
| Angular speed | rad/s | degrees/s |
| Mass | kg | kg |

Times are in seconds. Linear and angular accelerations use mm/s² and rad/s². Library base and TCP orientations use quaternions. A [custom external mechanism](Robot-libraries#robot-system) can use its own units.

**Controller data has its own conventions.** Use [Degrees To Radians](Components#degrees-to-radians) for joint readings and [Get Plane](Components#get-plane) for a Cartesian pose. For example, the XYZ values of a UR or Franka pose are in meters. The resulting Grasshopper plane is in millimeters.

## Coordinate systems

![Robot base, flange, tool and work frame in a cell](https://raw.githubusercontent.com/visose/Robots/master/docs/Images/coordinate-system.png)

| Coordinate system | What it locates |
| --- | --- |
| World | The common space of the Rhino model or standalone scene. |
| Robot base | The robot relative to the system. **Base** on **Load Robot System** places the entire library setup in world space. |
| Flange and tool | The flange is the attachment point on the arm. The tool center point (TCP) is a plane defined relative to the flange. Its orientation depends on the tool. |
| Work frame | The coordinate system used to express a Cartesian target. It can be fixed or follow a modeled mechanism. |

For example, take a frame translated 100 mm along world X with no rotation. A target at local X = 20 mm places the TCP at world X = 120 mm. The solver accounts for the tool offset when calculating where the flange must go. Supplying the world-space target as local coordinates would apply the frame translation twice.

## Object model

A **mechanical group** contains one arm and any external mechanisms assigned to it. Each group follows one ordered **toolpath**. In [coordinated programs](Workflow-guide#coordinate-two-robots), targets at the same index form one step.

Two choices determine how a robot reaches a target.

| Target | What you supply | How the robot approaches it |
| --- | --- | --- |
| Joint | Arm joint values | Each joint moves toward its specified value. |
| Cartesian with **Joint** motion | TCP plane and optional configuration | Robots solves the endpoint and interpolates joints. The TCP can follow a curved path. |
| Cartesian with **Linear** motion | TCP plane | The TCP follows a straight segment, subject to blending at the ends. |

The **motion** and **speed** on a target apply to the move *into* it. The **zone** controls how closely the robot approaches the point. A **command** can act before or after the move. See [Parameters](Parameters) for defaults and conversions.

A **postprocessor** converts the checked program into controller code. **Code** contains editable sections. A single file can combine several sections, and an export can include supporting files. [Program Files](Components#program-files) shows the complete export.

## Validation boundaries

| Question | Use |
| --- | --- |
| Can the arm reach this pose? | [Kinematics](Components#kinematics) solves one pose. |
| Can it follow the sequence? | [Create Program](Components#create-program) checks motion samples and controller restrictions. A pair of reachable endpoints can still have an unreachable point between them. |
| Do these parts collide? | [Check Collisions](Simulation#collision-checking) tests the selected mesh pairs at sampled poses. Run it separately. |

These checks use the model you supply. They cannot confirm the physical cell’s calibration or wiring.

## Simulation scope

[Simulation](Simulation) estimates poses and time from the model. It cannot predict every detail of controller motion, blending, or external equipment. Replacing the generated text with **Custom Code** removes the link between that text and the simulated targets.

## Related pages

Use the [workflow guide](Workflow-guide) to organize a definition, the [component reference](Components) to find an operation, or [troubleshooting](Troubleshooting) to diagnose a problem.
