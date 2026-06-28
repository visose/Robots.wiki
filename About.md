Robots started at [B-made](https://www.ucl.ac.uk/bartlett/about-us/our-resources/b-made-bartlett-workshops), the workshop of The Bartlett School of Architecture, as a free and open source tool for students, researchers, and practitioners working with industrial robots.

VISOSE maintains Robots as an open source project. Community questions are welcome in [GitHub Discussions](https://github.com/visose/Robots/discussions). Organizations that need implementation help, robot library work, or ongoing support can use [commercial support](https://visose.com/robots).

## Safety

Industrial robots are dangerous. Robots provides offline programming, checking, simulation, and code generation tools, but it cannot guarantee that a real robot cell is safe.

Always review generated code, validate it on the controller, run first tests at reduced speed, and follow the safety procedures for the specific robot cell.

The software is provided without responsibility for damage, injury, or production loss caused by its use.

## Additional credits

- Robot logo and original v1 icon set by Vincent Huyghe.
- Additional v1 icon work by Ryan Luke Johns.

## Open source references

Robots contains code or algorithms based on these open source and public references:

- [UR kinematics](https://github.com/ros-industrial/universal_robot/blob/indigo-devel/ur_kinematics/src/ur_kin.cpp)
- [Spherical wrist kinematics](https://github.com/whitegreen/KinematikJava)
- [Matrix to axis angles](http://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToAngle)
- [Sphere from 4 surface points](http://stackoverflow.com/questions/13600739/calculate-centre-of-sphere-whose-surface-contains-4-points-c)
- [Proper lerp between 3D rotations](http://www.grasshopper3d.com/group/lobster/forum/topics/lobster-reloaded)

## License

Robots is released under the [MIT License](https://github.com/visose/Robots/blob/master/LICENSE).
