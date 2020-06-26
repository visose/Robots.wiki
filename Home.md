![Home](https://github.com/visose/Robots/blob/master/Documentation/Images/title.png)

Grasshopper plugin for programming ABB, KUKA and UR robots for custom applications. Special care is taken to have feature parity between all manufacturers and have them behave as similar as possible. The plugin can also be used as a .NET library to create robot programs through scripting inside Rhino (using Python, C# or VB.NET). Advanced functionality is only exposed through scripting.

#### Navigate this page:
1. [Download](#download)
1. [Prerequisites](#prerequisites)
1. [Installation](#installation)
1. [Adding a custom robot](#adding-a-custom-robot)
1. [Coordinate systems](#coordinate-systems)
1. [Units](#units)
1. [Uploading to a robot](#uploading-the-program-to-a-robot)



## Download
* Get the _robots.gha_ file from the [latest release](https://github.com/visose/Robots/releases).
* Get one or more [robot libraries](https://github.com/visose/Robots/tree/master/Libraries) (they work with the Bartlett robot library).
* Get the [example files](https://github.com/visose/Robots/tree/master/Documentation/Examples).


## Prerequisites
* Rhinoceros 3D version 6.11.18344.20091 or above (both Win and Mac)
* .NET Framework 4.7 in Windows

## Installation
1. Download the _robots.gha_ and _robots.dll_ files from the [latest release](https://github.com/visose/Robots/releases).
* Open the folder that contains the downloaded files, right click on them individually, select properties and click on Unblock.
* Place the files on the Grasshopper components folder. You can find this folder through the Grasshopper menu by clicking on _File, Special Folders, Components Folder_.
* In your Windows _Documents_ folder, create a subfolder named _Robots_ and place the XML and 3DM files that correspond to one ore more [robot libraries](https://github.com/visose/Robots/tree/master/Libraries).
* Open Rhino, run the Rhino command _GrasshopperDeveloperSettings_ and disable _"Memory load *.GHA assemblies using COFF byte arrays"_.
* Restart Rhino and open Grasshopper. There should be a new tab in Grasshopper named _Robots_.


## Adding a custom robot
Visit the [robot libraries](https://github.com/visose/Robots/wiki/Robot-libraries) section for instructions on how to add your own robot cells.


## Coordinate systems
As with Rhino, the plugin uses a right-handed coordinate system. The main coordinate systems are:
* **World coordinate system:** It's the Rhino document's coordinate system. Cartesian robot targets are defined in this system. They're transformed to the robot coordinate system during post-processing.
* **Robot coordinate system:** Used to position the robot in reference to the world coordinate system. By default robots are place in the world XY plane. The X axis points away from the front of the robot, the Z axis points vertically.
* **Tool coordinate system:** Used to define the position and orientation of the TCP relative to the flange. The Z axis points away from the flange (normal to the flange), the X axis points downwards.

![Coordinate systems](https://github.com/visose/Robots/blob/master/Documentation/Images/coordinate%20system.png)


## Units
The plugin always uses the same units irrespective of the robot type or document settings.
* **Length:** Millimeters
* **Angle:** Radians
* **Weight:** Kilograms
* **Time:** Seconds
* **Linear speed:** Millimeters per second
* **Angular speed:** Radians per second


## Uploading the program to a robot
Most robot controllers from ABB, KUKA and UR support uploading a program through a USB port. Use the "Save program" component to create a file of the program and copy it to a USB drive. Use this method if your controller doesn't have network support.

The fastest way is upload the program through a network connection. If you use a LAN cable to connect directly your PC to a KUKA or UR controller, you'll need to know the IP of the controller and assign an IP manually to your PC in your network adapter settings. ABB controllers (IRC5) include a DHCP server, so you don't need to set an IP address. If you use a router with DHCP server to connect to KUKA or UR controllers you can set both the IP of your PC and controller to automatic. The following is the currently preferred upload method for each robot manufacturer (more integration of the upload process within Grasshopper is planned):

#### KUKA
1. KUKA controllers run on top of Windows. Create a shared folder in the controller as you would in a Windows PC. You'll need to know the a username and password to access the shared folders (the default username and password depend on the controller version).
1. In Grasshopper, use the "Save program" component and set the folder path to point to the shared folder.
1. Use the pendant to copy the program from the shared folder to the program folder to be able to select it.

#### UR
1. If the program is not very long, use the "Remote UR" component to establish an TCP connection to the controller. You can then stream the program to the controller directly from Grasshopper.
1. If the program is long, or you want to upload multiple files, you can use an FTP client (that supports a secure connection) to upload the program.

#### ABB
* In the latest version you can use the *Remote* component directly from Grasshopper to upload, load and optionally run the program on the controller. You'll need to install the [Robot Communication Runtime](https://forums.robotstudio.com/discussion/10677/robot-communication-runtime-6-06-01-sp1-is-available-for-download) if you don't have RobotStudio installed.

##### Instructions for uploading with Robot Studio
1. In Grasshopper, use the save program component to create a folder containing the ABB RAPID program.
1. Install [RobotStudio](http://new.abb.com/products/robotics/robotstudio/downloads) (you can use the free version).
1. Open RobotStudio and click on "Online" and then "One click connect". 
1. Switch to the controller tab and click on file transfer.
1. Copy the folder generated by the robots plugin to the HOME folder of the controller (do not rename the folder or files).
1. If the controller is in manual mode, click on "Request Write Access" button in the ribbon. You'll need to acknowledge in the pendant. 
1. On the left hand side, expand the RAPID tab, delete any modules loaded on the current robot (T_ROB1).
1. Right click on T_ROB1, select load module from controller and load the first module inside the program folder.

