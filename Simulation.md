Connect **Program** from **Create Program** to **Program Simulation**. Use a slider to inspect one instant or **Playback** to play and pause.

| To inspect… | Normalized | Time input |
| --- | --- | --- |
| Start, midpoint, or end | On | `0`, `0.5`, or `1` |
| A particular time | Off | Seconds from the start |
| The [first sampled clash](#inspect-a-clash) | Off | **Collision Time** from **Check Collisions** |

The **Time** output always gives seconds. Changing the input time or supplying a new program returns playback to the input time. Connect the **Program** output of **Program Simulation** to [Simple Trail](Components#simple-trail) to trace the tool center point (TCP).

For a single arm, the last item in **Plane** is the TCP. The **System Meshes** list gives the mesh order for [collision checking](#collision-checking).

## Simulation model

Robots calculates joint and TCP poses along the path. It accounts for the arm, modeled external mechanisms, joint and Cartesian moves, geometric blends, and timed waits at targets. Velocity limits on translation, rotation, joints, and external axes can slow a move. A requested duration can also set the timing.

The estimate omits acceleration profiles, jerk, controller lookahead, and servo dynamics. Short moves can take longer than shown. The simulator cannot predict the duration of **Wait DI**, operator intervention, or custom controller code. Review **Errors** from both **Create Program** and **Program Simulation**.

## Fly-by zones

A target with a zone distance above `0.001` mm can round a corner. Rotation tolerance alone does not enable a fly-by. If the requested blend extends beyond half of an adjacent segment, Robots limits the simulated blend and warns. The controller applies its own blending rules.

A command on a fly-by target can execute before or after the nominal point. Robots leaves the zone in place. A timed wait after the current move or before the next move interrupts the simulated blend. Use a zero zone where exact positioning matters.

## Collision checking

**Check Collisions** runs separately from playback. It tests each mesh in **First Set** against the meshes in **Second Set**. It skips pairs within the same set. With both inputs empty, it checks **only the first group’s tool against its fourth arm link**.

### Check the UR10 against a table

The [first program](Getting-started#first-grasshopper-program) uses a default tool without a mesh. To test the arm against a table, supply both sets explicitly.

1. Connect **Program** from **Create Program** to **Check Collisions**. Connect a table mesh in world coordinates to **Environment**.
2. Supply the integers `0` through `6` as one list to **First Set**. On this UR10, `0` is the base and `1` through `6` are the arm links.
3. Set **Second Set** to `-1` to select the table. Leave **Environment Plane** at `-1` to keep it fixed in world coordinates.
4. Read **Collision Found**. If true, inspect **Collided Meshes** and **Target Index**. A clash can occur during the move into that target.

With a modeled tool, add `7` to **First Set** to check it against the table too. To check the tool against links 3 and 4 instead, use `7` in **First Set** and the list `3, 4` in **Second Set**.

**Check indexes whenever you change the system.** External axes and additional arms change the order. Inspect **System Meshes** from **Program Simulation**. Negative indexes count from the end. `-1` selects the environment only when one is connected.

<a id="inspect-a-clash-in-robots-250"></a>
### Inspect a clash

With preview enabled, a yellow ring marks the approximate location when Rhino returns a valid **Collision Point**. To view the robot at the first sampled clash, follow these steps.

1. Branch the original **Program** wire from **Create Program** to both **Check Collisions** and **Program Simulation**.
2. Set **Normalized** on **Program Simulation** to `False`.
3. Connect **Collision Time** to **Time** on **Program Simulation**.

**Collision Time** is in seconds. A value of `0` means the clash was present at the start. If no clash was found, **Collision Time** and **Collision Point** are empty. Reconnect a slider to resume manual inspection.

Contact can begin between samples. If a tool changes at the same instant, use **Collided Meshes** to see which tool was checked.

### Collision geometry

Robots asks Rhino to find mesh clashes within 1 mm at the sampled poses. A separate [collision mesh](Robot-libraries#mechanism-collision-meshes) replaces the display mesh for a part when available, without changing its index. Check that each part you intend to test has geometry. An empty tool mesh cannot represent the end effector.

The error **Both collision sets need geometry** means at least one set contains no usable meshes. A selected environment mesh with no faces also raises an error. A [missing part](Robot-models#known-mesh-issues) in an otherwise valid set can still go unnoticed.

## Environment mesh

The **Environment Plane** input is a plane index, separate from the collision sets. Its Grasshopper default of `-1` keeps the environment in world coordinates. To move a fixture with a mechanism, model it in the local coordinates of the attachment plane and specify that plane's index from the simulation **Plane** output.

In RhinoCommon, `Program.CheckCollisions` also defaults to world coordinates. When [rebuilding an older plug-in](Scripting#migrating-scripts-and-plug-ins-to-250), check the placement explicitly. C# compiles optional arguments into the caller, so earlier builds can still use plane `0`. Collision checking requires RhinoCommon.

## Step sizes

| Setting | Default | What it changes |
| --- | --- | --- |
| **Step Size** on **Create Program** | 1 mm | Sampling of Cartesian moves during program creation. |
| **Linear Step Size** on **Check Collisions** | 100 mm | Sampling based on TCP travel and linear axis changes. |
| **Angular Step Size** on **Check Collisions** | π/4 rad (45°) | Sampling based on orientation and rotary joint changes, including rotation in place. |

## Practical guidance

Smaller steps add samples and increase calculation time. If Robots reports too many samples, check the units and step sizes first. A very small **Step Size** on **Create Program** won’t refine the separate collision check. Try smaller steps near narrow gaps, rapid changes of orientation, and long tools whose tips move far during a small rotation. Inspect the [collision geometry](Robot-libraries#mesh-hygiene) as well. A clear result only covers the supplied meshes, selected pairs, and sampled poses. It cannot establish that every intermediate pose is clear.
