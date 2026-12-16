Robots began at [B-made](https://www.ucl.ac.uk/bartlett/about-us/our-resources/b-made-bartlett-workshops), the workshops of The Bartlett School of Architecture. [visose](https://visose.com/robots) maintains the [open source project](https://github.com/visose/Robots).

- Ask a question or share a project in [GitHub Discussions](https://github.com/visose/Robots/discussions).
- [Report a bug](https://github.com/visose/Robots/issues) with the [details needed to reproduce it](Troubleshooting#asking-for-help).
- Explore [research papers, videos, and projects](https://visose.com/robots#references) that use Robots.
- Contact visose for [commercial support and custom development](https://visose.com/robots#support-and-development).

## Safety

Industrial robots can cause serious injury. Robots can check a model and generate code, but the software cannot verify that the physical cell is safe. Review the program, validate it on the controller, and follow the safety procedures for the cell. See the [license](#license) for the terms covering warranty and liability.

## Additional credits

- Vincent Huyghe designed the robot logo and original v1 icon set.
- Ryan Luke Johns contributed additional v1 icons.

## Open source references

The project draws on the following implementations and explanations.

- [Universal Robots kinematics](https://github.com/ros-industrial/universal_robot/blob/indigo-devel/ur_kinematics/src/ur_kin.cpp) for offset wrists.
- [OPW Kinematics](https://github.com/Jmeyer1292/opw_kinematics) for spherical wrists. An earlier implementation drew on whitegreen's KinematikJava.
- The EISPACK routines [QZHES](https://www.netlib.org/eispack/qzhes.f), [QZIT](https://www.netlib.org/eispack/qzit.f), and [QZVAL](https://www.netlib.org/eispack/qzval.f) for generalized eigenvalues.
- [Converting a rotation matrix to axis-angle form](https://www.euclideanspace.com/maths/geometry/rotations/conversions/matrixToAngle).
- [Finding the center of a sphere from four points](https://stackoverflow.com/questions/13600739/calculate-centre-of-sphere-whose-surface-contains-4-points-c).
- [Lobster reloaded](https://www.grasshopper3d.com/group/lobster/forum/topics/lobster-reloaded) for rotation interpolation.

## License

Robots is released under the [MIT License](https://github.com/visose/Robots/blob/master/LICENSE).
