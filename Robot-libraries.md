A library is a pair of files. For example, `UniversalRobot.xml` defines several systems, including `UR10`. `UniversalRobot.3dm` supplies their meshes. The XML can also define tools and frames.

[Install online](#install-an-online-library) · [Use a local copy](#install-a-local-library) · [Write XML](#xml-structure) · [Organize mesh layers](#3dm-mesh-layers) · [Validate a library](#validation-checklist)

## Install an online library

1. Look up the [library and system name](Robot-models) for your robot.
2. In Grasshopper, place **Load Robot System** and click **Libraries**. Select the library and click **Install**.
3. Close the window and pick the system from the list connected to **Load Robot System**. Use **Load Tool** and **Load Frame** for tools and frames in installed libraries.

Rhino 8 and Rhino 9 have separate download folders. Install the library in each version you use. Installed libraries stay visible and work offline.

| Status in Libraries | What to do |
| --- | --- |
| **Installed** | Select the system. **Remove** uninstalls the download. |
| **Installed, update available** | Click **Update** to get the current pair. Library updates are independent of plug-in updates. |
| **Installed, local override** | Check your local files first. Updating the download leaves your copy in use. |
| **Local, available online** | A local library shares a name with an online one. Installing it will still leave the local copy in use. |

Click **Refresh** to check online again. If a system loads without its geometry, see [Missing meshes](Troubleshooting#robot-loads-but-meshes-are-missing).

## Install a local library

Copy the XML and 3DM files into the local library folder. By default, Robots uses a folder named `Robots` under the system's Documents folder. To choose another directory, click **Set local folder** in **Libraries**.

A local XML file overrides the **entire** downloaded library with the same file name. Both files must be in the local folder to load meshes. For example, a local `UniversalRobot.xml` will hide all downloaded UniversalRobot systems, even if the local XML defines only one. The library manager shows **Installed, local override** when both versions are present.

After editing a file, right-click the connected list and choose **Refresh**. If an entry is still missing, see [Troubleshooting](Troubleshooting#robot-library-does-not-appear).

## Edit or publish a library

Edit a local copy of the pair so an update cannot replace your changes. To contribute a library, submit both files in a pull request to the [`libraries` branch](https://github.com/visose/Robots/tree/libraries). Include the source of the kinematic data and use meshes you can redistribute.

## XML structure

Put `RobotSystem`, `Tool`, and `Frame` elements directly inside `RobotSystems`. Their `name` attributes appear in Grasshopper. Older libraries may use `RobotCell` for a system. Use `RobotSystem` for new entries.

Keep reusable kinematic data in the XML. Use the **Base** input of **Load Robot System** to place the system in a particular Rhino model.

### Robot system

This complete example uses the six joints from `Bartlett-IRB120` in [Bartlett.xml](https://github.com/visose/Robots/blob/libraries/Bartlett.xml). It uses the current `RobotSystem` element and a distinct system name. For a local example, save it as `Example.xml` and pair it with a copy of `Bartlett.3dm` named `Example.3dm`. The arm’s layer names stay the same.

```xml
<RobotSystems>
  <RobotSystem name="ExampleCell" manufacturer="ABB" controller="IRC5">
    <Mechanisms group="0">
      <RobotArm manufacturer="ABB" model="IRB120" payload="3">
        <Base x="0" y="0" z="0" q1="1" q2="0" q3="0" q4="0" />
        <Joints>
          <Revolute number="1" a="0" d="290" minrange="-165" maxrange="165" maxspeed="250" />
          <Revolute number="2" a="270" d="0" minrange="-110" maxrange="110" maxspeed="250" />
          <Revolute number="3" a="70" d="0" minrange="-110" maxrange="70" maxspeed="250" />
          <Revolute number="4" a="0" d="302" minrange="-160" maxrange="160" maxspeed="320" />
          <Revolute number="5" a="0" d="0" minrange="-120" maxrange="120" maxspeed="320" />
          <Revolute number="6" a="0" d="72" minrange="-400" maxrange="400" maxspeed="420" />
        </Joints>
      </RobotArm>
    </Mechanisms>
  </RobotSystem>
</RobotSystems>
```

Use the exact manufacturer identifier on the system and the arm. Available identifiers are `ABB`, `KUKA`, `UR`, `Staubli`, `FrankaEmika`, `Doosan`, `Fanuc`, `Igus`, and `Jaka`. The optional `controller` selects a variant such as `OmniCore` for ABB.

Each `Mechanisms` group contains exactly one `RobotArm` and any external mechanisms. Number groups from `0` in document order. For [two robots](Workflow-guide#coordinate-two-robots), create two sibling `Mechanisms` elements and restart arm joint numbering at `1` in each. A `Track` takes one to three prismatic joints. A `Positioner` takes one or two revolute joints. Set `movesRobot="true"` on at most one external mechanism per group when it carries the robot base.

| Field | Convention |
| --- | --- |
| `model` | Match the model part of the 3DM parent layer name. |
| `payload` | Rated payload in kg. |
| `Base` | Origin in mm and quaternion in scalar-first order, `q1` through `q4`. |
| Joint `number` | Start at 1 for the first arm joint. Use unique, consecutive numbers across the group. Number external axes after the arm. |
| `a`, `d` | Denavit–Hartenberg (DH) distances in mm. |
| `α`, `θ` | Optional DH angles in degrees. Omit for the mechanism defaults. |
| `sign` | Optional direction override, either `-1` or `1`. |
| `minrange`, `maxrange` | Lower and upper limits in degrees for revolute joints or mm for prismatic joints. Only external revolute joints can have infinite limits. |
| `maxspeed` | A finite positive value in degrees/s or mm/s. |

A `Custom` mechanism keeps its joint planes at their starting poses. The preview and collision check cannot show its axis motion. Robots passes its position values and limits through without converting degrees to radians. Check the units expected by the library and postprocessor.

### IO names

Add `IO` inside the robot system, alongside `Mechanisms`. A command normally selects a zero-based position in the appropriate list.

```xml
<IO useControllerNumbering="false">
  <DO names="GripperOpen,GripperClose" />
  <DI names="PartPresent" />
  <AO names="ExtrusionSpeed" />
  <AI names="Pressure" />
</IO>
```

Here, **Set DO** with `DO = 0` selects `GripperOpen` and `1` selects `GripperClose`. A blank slot is unavailable and preserves the positions of later entries. For direct KUKA channel numbers, see [Commands and IO](Manufacturer-support#commands-and-io).

### Tools

Add the tool directly under `RobotSystems` and create its [matching 3DM layer](#tool-meshes). For this example, **Load Tool** looks for `Tool.Gripper`. Define the TCP relative to the flange using mm and a quaternion. Supply mass in kg and, if known, all three center-of-mass coordinates in mm.

```xml
<Tool name="Gripper" useController="true" number="1">
  <Tcp x="0" y="0" z="120" q1="1" q2="0" q3="0" q4="0" />
  <Mass weight="3.5" x="0" y="0" z="60" />
</Tool>
```

### Frames

Add the frame directly under `RobotSystems`. The example follows external mechanism `0` of group `0`. **Omit the `Coupling` line for a fixed fixture**, including one used with the standalone IRB120 above.

```xml
<Frame name="Fixture" useController="true" number="1">
  <Base x="0" y="0" z="0" q1="1" q2="0" q3="0" q4="0" />
  <Coupling group="0" mechanism="0" />
</Frame>
```

For tools and frames, `useController="true"` requests an existing controller definition. A positive `number` also sets this flag. The XML geometry still drives the simulation. Use names or numbers that the [postprocessor supports](Manufacturer-support#tools-and-frames).

## 3DM mesh layers

### Mechanism display meshes

Name the parent layer `Mechanism.Manufacturer.Model`, for example `RobotArm.ABB.IRB120`. Use numbered child layers, with `0` for the base, `1` for the first joint, and so on. Number the layers within each mechanism, even if its controller joint numbers start above 1.

For example, these are the first three layers of the IRB120 and a simplified mesh for the second link. In Rhino, `::` separates a parent layer from its child.

```text
RobotArm.ABB.IRB120::0
RobotArm.ABB.IRB120::1
RobotArm.ABB.IRB120::2
RobotArm.ABB.IRB120.Collision::2
```

Continue through `::6` for this arm. A separate one-axis track has its own `::0` and `::1`, even when the XML calls its joint `7`.

Robots combines all meshes on each child layer into one part. Curves, surfaces, and blocks do not supply mesh geometry.

### Mechanism collision meshes

For simpler collision geometry, create a sibling parent layer with `.Collision` appended, such as `RobotArm.ABB.IRB120.Collision`. Use the same numbered child layers. Supply only the parts that need a different mesh. Each missing or empty collision layer falls back to that part's display mesh.

### Tool meshes

For a tool named `Gripper`, create `Tool.Gripper` for its display mesh. The optional `Tool.Gripper.Collision` layer supplies a separate collision mesh. Model both in flange coordinates. If the collision layer is missing or empty, Robots uses the display mesh.

## Mesh hygiene

- Keep only meshes used by the library and their required layers.
- Remove blocks, materials, textures, render assets, and construction geometry.
- Use simple, conservative collision meshes that stay aligned with the display meshes.

### Mesh density and file size

Use these guidelines per arm model. They help keep downloads and previews manageable.

- **Under 50,000 triangles** across the base and all link display meshes. Count each quad as two triangles.
- **Under 2 MB** of saved 3DM file size, including any collision meshes. File size is a rough check because compression and stored mesh data vary.

Count a stored model once if several XML systems reuse it. Assess added tracks, positioners, and tools separately.

Use `ReduceMesh` conservatively, preserving the robot's shape and necessary wrist, flange, and joint detail. Run `CheckMesh` after reduction and again after mesh cleanup, and fix any defects introduced by reduction.

## Validation checklist

- Confirm that each system appears under its XML name. Check the library in use, especially if a download and local copy share a name.
- Load every system. Compare the base, joint directions, limits, speeds, and payload with the controller or manufacturer data.
- Move each axis separately in the model. Check that the links, tools, and any coupled frames follow the intended motion.
- Inspect the [collision sets](Simulation#collision-checking) with any simplified meshes in place. Verify that the layer numbers still identify the intended parts.
