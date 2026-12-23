Code for the goBILDA Strafer® Chassis Kit (104mm GripForce™ Mecanum Wheels).

 1. Official goBILDA Code (Recommended)

GitHub: goBILDA Ri3D 2024-2025

Direct Java file: GoBildaRi3D2425.java

This is official goBILDA code for a robot built using:

Strafer Chassis Kit (104mm GripForce Mecanum Wheels)
FTC Starter Kit
Viper Slide Kit

The repository includes instructions for using the Java file in Android Studio or OnBot Java.

Important: This code controls the complete Ri3D robot, not just the Strafer drivetrain.

 2. Basic Mecanum Drive Code

If you only want to control the four mecanum wheels, start here:

MecanumDrive.java on GitHub

It demonstrates:

Forward and backward movement
Left and right strafing
Clockwise and counterclockwise rotation
Motor power normalization

This is a community example, not official goBILDA code.

3. Official FTC SDK

FIRST Tech Challenge Robot Controller

Use this repository if you're programming your robot through Android Studio.

My recommendation

Since you're using the Strafer Chassis with a REV Control Hub, I recommend starting with a simple four-motor mecanum TeleOp program rather than the complete Ri3D robot code.

You can then add:

Field-centric driving
IMU orientation
Encoder-based movement
Autonomous navigation

Are you programming the robot using Android Studio (Java) or OnBot Java? I can help you set up the correct starter code specifically for your Strafer chassis.

BioBuzz

