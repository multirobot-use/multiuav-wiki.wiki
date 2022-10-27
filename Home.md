Welcome to the **Multi-UAV wiki**. In this wiki, we explain in detail how to prepare your multi-UAV team to run field experiments. This documentation has been written by the **Multi-Robot Lab** at the University of Seville (Spain), and the setup is done using our ROS-based system for multi-UAV purposes.

We recommend you **following this wiki** step-by-step taking into account the **order in the sidebar**:

1. [Introduction](Introduction), in which we make a brief introduction about the content of the wiki
2. [Required material](Required-material), in which we talk about the essential stuff you need to run the experiments
3. [Useful tools](Useful-tools), in which we detail useful software that you should be familiar with
4. [Preparing the on-board computer](On-board-computer), in which we guide you to set up the PC on board each UAV and give some tips to avoid unforeseen issues
5. [Preparing your own ROS project](Preparing-your-own-ROS-project), in which we give you details and tips to launch your ROS-based project
6. [Configuring the autopilot](Configuring-the-autopilot), in which we tell you how to configure the whole autopilot system
7. [Communicating machines with ROS](Communicating-machines-with-ROS), in which we describe how to configure the system for communication between machines using ROS
8. [Launch files for experiments](Launch-files-for-experiments), in which we give you some examples of the necessary launch files to manage all the hardware/software required for the experiment 

## Start working with our system!

It is important to mention that our system configuration is based on our library [*grvc-ual*][website-ual], which is a software abstraction layer to interface with the UAV autopilot. We also use our repository [*grvc-utils*][website-utils] to get additional packages.

[*grvc-ual*][website-ual] is prepared to work with Ubuntu 16.04 and 18.04.
:construction: We are currently working to make [*grvc-ual*][website-ual] work on Ubuntu 20.04.

[*grvc-utils*][website-utils] should be working on any version of Ubuntu greater than 16.04.

## Questions or need help?

If you need any help, please contact us.

Main author and maintainer: Damián Pérez. Contact info: 

:e-mail: damperez@us.es || damianperez8@gmail.com

[![Linkedin](https://i.stack.imgur.com/gVE0j.png) LinkedIn](https://www.linkedin.com/in/damianjesusperezmorales/) &nbsp;

[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-utils]: https://github.com/grvcTeam/grvc-utils/