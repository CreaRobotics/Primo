# PRIMO Digital Twin

[Read in Italian](README.md)

This folder contains the digital twin of PRIMO, a virtual replica of the manipulator that can be used with **RoboDK**. It lets you test the robot's movements and study its behavior before connecting it to real hardware.

## Try Primo-1.2 online

No installation is required: you can open the simulation directly in your browser with **RoboDK for Web**:

**[Open the PRIMO simulation (Pick and Place)](https://web.robodk.com/lnk/3132343231233832)**

The simulation is a *pick and place* example, in which the manipulator picks up and moves an object. You can use it to:

- see how PRIMO moves through a complete work cycle;
- understand how the joints and the spherical wrist work together;
- experiment with motion changes before applying them to the real robot.

## Folder contents

The digital twin is designed to be opened with RoboDK locally, where you can modify the scene, the paths, and the robot parameters. For assembly and configuration instructions for the real robot, see the [official PRIMO manual](https://crearobotics.github.io/PRIMO-Docs/cos_e_la_robotica/).

## RoboDK post processor and robot connector (beta)

To bridge the gap between simulation and the real robot, we are developing two components:

- **Post processor**: converts programs created in RoboDK (paths, movements, waits) into a program that PRIMO's controller can run. This way you can prepare your work in simulation and then load it onto the robot.
- **Robot connector (driver)**: links RoboDK directly to PRIMO. It lets you move the real robot from the simulation, run programs in real time, and keep the digital twin and the physical robot in sync.

They're still in **beta**, so you won't find them in this folder just yet. But if you think they could be useful, don't hesitate to get in touch! Message us on [Discord](https://discord.com/invite/ezhwUz77eK) or write to [info@crearobotics.com](mailto:info@crearobotics.com): we'll gladly send you everything you need, and we'd love to make them better together with you.

## Need help?

If you have questions about the simulation or want to share your experiments, reach out on our [Discord server](https://discord.com/invite/ezhwUz77eK).

[← Back to the main page](../README-EN.md)
