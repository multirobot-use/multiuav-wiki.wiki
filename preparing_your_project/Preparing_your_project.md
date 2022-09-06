
## Essential things to launch the project
Once you have your on-board PCs prepared, now you are able to install in each of them the project in ROS you plan to execute in real life **in simulation**. For that, the essential things that are necessary to have if you plan to use the *UAL* system:

- Having [ROS][website-ros] installed
- Having [grvc-ual][website-ual] installed
    - Execute install.py as indicated in the README’s repository. Only MAVROS and MAVLINK are needed, install dependencies too. Check the README file if another installation is necessary, as the autopilot configuration
- Having [grvc-utils][website-utils] installed
    - Install the dependencies indicated in the README file
- Having your project duly adapted to *UAL* in case you use it
- Basic knowledge about networks and how IP routing works
    - Being able to check connection status making pings
    - Being able to diagnose a network if something is not working fine

Compile all the packages of the workspace. Verify that your project is working as usual in each on-board PC, even also in the GCS.

**NOTE**: what we DO suggest you is to prepare a shell file that installs everything (ROS, dependencies, necessary packages, the project itself, etc) and adapts everything to make it work with one single shot. In addition, it is interesting to add some environmental variable created by you and add it to the shell installation file so that **you have a unique identification for that drone for distributed execution purposes, for instance, UAV_ID="1"**. :construction: add example with shell. There are other ways to do it, for instance, it could be done as well with [*Docker*][website-docker], which is a tool that lets you put only the necessary stuff inside a container, even with the specific OS and even compiled and the only thing that you have to do is to run that *docker* to make everything work. Unfortunately, it is a bit harder to explain and to make it work, so it will not be explained in this wiki.

### TIP: Spread the launch files
It is a good practice to have unique launch files instead of one with all the project to launch, not only because if one part misses you have to relaunch everything, but also for having the functionality correctly segmented and organized. It is recommended to have parameters easily callable when the processes to run in the UAV team are the same, except for minor details, as it could be the identificator (ID) of the drone. In the case that one node fails, it can be easily reconnected by launching that node again. Examples will be shown at the end of the wiki.

## Communications

### Multi-master
To communicate with the ROS master, the group uses [*multimaster*][website-multimaster], which is a package we have to install: multimaster_fkie. Its proposal is to have a master on each machine and the masters will communicate with each other.

:construction: put our own multimaster example, including the shell file that executes the previous the environmental variables and set them up to the correct values to allow broadcast and the forwarding; and making reference to [MBZIRC2020][website-mbzirc].

### Communicate machines with ROS
To do that, it is very important to recap what we have done in the previous section :construction: hyperlink the section. We have to remind that we have put a static IP for each machine (and in the SAME NETWORK) and, now, it is **essential** to make the other machines know with whom each machine is going to be connected. This process is twofold:

1. Add the IPs of the whole formation in the file */etc/hosts* file (it is very important to open it with *sudo*).

:construction: add image to clarify

2. Add the macros *ROS_IP*, *ROS_MASTER_URI* and *ROS_HOSTNAME* into the ~/.bashrc or ~/.zshrc, depending on the shell that you are using in each machine. We suggest you to use the same shell, no matter which of them, just to avoid future problems with the shell installation scripts and so. As it was said before, with *multimaster* each machine is independent and they have their own roscore, so the IP that will appear in each machine is their corresponding one (and we suggest you to put it explicitly).

:construction: add image to clarify

**NOTE**: we suggest you to launch each multimaster with a namespace in order to avoid nodes with the same name that may interfere in the correct functioning of the system, even having node failures. In order to do so, just pust __ns:="*prefix*" at the end of the launch file :construction: put everything of this on the launch files and the shell file to prepare the environmental variables to launch the multimaster fine.

Now, to test if everything is working fine, just run in each machine:
- *roscore* and verify that the macros set are correctly defined.
- Launch the *multimaster* with the shell file we facilitate :construction:

You can try to do either *rosnode list* or *rostopic list* to verify if each machine see the others' nodes, even try to publish on a topic with one machine and try to listen to it in another.

Once you have verified that this is working, you can try to launch your project *in simulation* running in the GCS for instance the Gazebo world (the simulation environment itself); and simulate the drones with each on-board machine. If you accomplish this, the communication stuff is ready.

As a debug tool of your project executed in a distributed way and for the communications, what you have done here is a good point. We suggest you to prepare the launch files that can execute the whole system with one click by using *tmuxinator* and shell files, so that you can almost recycle the whole thing for the experimental side. :construction: put example


[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-utils]: https://github.com/grvcTeam/grvc-utils/
[website-ros]: https://www.ros.org/
[website-docker]: https://www.docker.com/
[website-multimaster]: http://wiki.ros.org/multimaster_fkie
[website-mbzirc]: https://github.com/grvcTeam/mbzirc2020