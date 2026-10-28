A robot library is a pair of files with matching names:

- `LibraryName.xml`: robot systems, tools, frames, IO names, controller settings, and kinematic data.
- `LibraryName.3dm`: display meshes and optional collision meshes.

See [Robot models](Robot-models) for the available robot arms and their libraries.

## Install an online library

1. Place a `Load Robot System` component in Grasshopper.
1. Click `Libraries`.
1. Select a library.
1. Click `Install`.

Online libraries are cached in the plugin data folder.

## Install a local library

Place the XML and 3DM files in the local Robots library folder:

- Windows: `C:\Users\userName\Documents\Robots`
- macOS: `/Users/userName/Robots`

Local libraries override downloaded libraries with the same file name. The library manager shows `Local override` when the local pair is being used.

If a library does not appear or meshes are missing, see [Troubleshooting](Troubleshooting#robot-library-does-not-appear).

## Edit or publish a library

To edit an installed library, copy the XML and 3DM pair into the local library folder and edit that copy.

Submit new libraries and updates as pull requests to the [`libraries` branch](https://github.com/visose/Robots/tree/libraries). Include both files, and use vendor or public mesh sources where available.

## XML structure

The XML contains `RobotSystem`, `Tool`, and `Frame` elements inside a `RobotSystems` root. Their names appear in the Grasshopper value lists.

Describe the robot's kinematics and controller data in the XML. Place the loaded system in your Rhino model with the `Base` input on `Load Robot System`; keep project-specific placement out of the library.

### Robot system

Abbreviated example:

```xml
<RobotSystems>
  <RobotSystem name="ExampleCell" manufacturer="ABB" controller="IRC5">
    <Mechanisms group="0">
      <RobotArm manufacturer="ABB" model="IRB120" payload="3">
        <Base x="0" y="0" z="0" q1="1" q2="0" q3="0" q4="0" />
        <Joints>
          <Revolute number="1" a="0" d="290" minrange="-165" maxrange="165" maxspeed="250" />
          <!-- Add the remaining joints. -->
        </Joints>
      </RobotArm>
    </Mechanisms>
  </RobotSystem>
</RobotSystems>
```

Supported mechanisms are `RobotArm`, `Positioner`, `Track`, and `Custom`.

System and mechanism fields:

- `name`: name shown in Grasshopper.
- `manufacturer`: `ABB`, `KUKA`, `UR`, `Staubli`, `FrankaEmika`, `Doosan`, `Fanuc`, `Igus`, or `Jaka`.
- `controller`: optional controller family, such as `omnicore` for ABB OmniCore.
- `group`: mechanical group index, starting at `0`.
- `model`: model name, matching the 3DM parent layer.
- `payload`: maximum payload in kilograms.
- `movesRobot`: set to `true` when an external mechanism moves the robot base.
- `Base`: origin in millimeters and orientation as a quaternion.

Joint fields:

- `number`: controller joint number, starting at `1`.
- `a`, `d`: DH distances in millimeters.
- `α`, `θ`: optional DH angles in degrees. Omit them to use the robot class defaults.
- `sign`: optional joint direction override.
- `minrange`, `maxrange`: revolute ranges in degrees; prismatic ranges in millimeters.
- `maxspeed`: revolute speed in degrees per second; prismatic speed in millimeters per second.

### IO names

Optional IO declarations let commands refer to named signals:

```xml
<IO useControllerNumbering="false">
  <DO names="GripperOpen,GripperClose" />
  <DI names="PartPresent" />
  <AO names="ExtrusionSpeed" />
  <AI names="Pressure" />
</IO>
```

### Tools

```xml
<Tool name="Gripper" useController="true" number="1">
  <Tcp x="0" y="0" z="120" q1="1" q2="0" q3="0" q4="0" />
  <Mass weight="3.5" x="0" y="0" z="60" />
</Tool>
```

`Tcp` uses millimeters and a quaternion. Mass is in kilograms; the centroid coordinates are in millimeters and are optional.

### Frames

```xml
<Frame name="Fixture" useController="true" number="1">
  <Base x="0" y="0" z="0" q1="1" q2="0" q3="0" q4="0" />
  <Coupling group="0" mechanism="0" />
</Frame>
```

Include `Coupling` only for a frame that moves with an external mechanism or coordinated robot.

For both tools and frames, `useController="true"` makes generated code reference data already defined on the controller; XML values are used for simulation. It defaults to `false`. The optional `number` selects a controller tool or frame index where supported. See [Manufacturer support](Manufacturer-support#tools-and-frames).

## 3DM mesh layers

### Mechanism display meshes

Use a parent layer named `Mechanism.Manufacturer.Model`, for example `RobotArm.ABB.IRB120`. The manufacturer and model must match the XML.

Under it, use one mesh per child layer: `0` for the base, `1` for the first joint, and so on through all joints.

### Mechanism collision meshes

Optional collision meshes use a sibling parent layer with `.Collision` appended, such as `RobotArm.ABB.IRB120.Collision`. Use the same numbered child layers, adding only those that need different geometry.

Missing or empty collision layers fall back to the corresponding display meshes.

### Tool meshes

For a tool named `Gripper`, use:

- `Tool.Gripper` for its display mesh.
- `Tool.Gripper.Collision` for its optional collision mesh.

If the collision layer is missing or empty, Robots uses the display mesh.

## Mesh hygiene

- Keep only meshes used by the library and their required layers.
- Remove blocks, materials, textures, render assets, and construction geometry.
- Use simple, conservative collision meshes that stay aligned with the display meshes.

### Mesh density and file size

For each robot arm model, aim for:

- **Under 50,000 triangles** across the base and all link display meshes. Count each quad as two triangles.
- **Under 2 MB** of saved 3DM file size, including any collision meshes. File size is a rough check because compression and stored mesh data vary.

Count a stored model once if several XML systems reuse it. Assess added tracks, positioners, and tools separately.

Use `ReduceMesh` conservatively, preserving the robot's shape and necessary wrist, flange, and joint detail. Run `CheckMesh` after reduction and again after mesh cleanup, and fix any defects introduced by reduction.

## Validation checklist

- Load each robot system in Grasshopper and check the base and joint meshes in several poses.
- Check any tools, frames, and collision meshes.
- Confirm that joint geometry, ranges, speeds, and payload agree with vendor or controller data.
