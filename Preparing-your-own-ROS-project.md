[**HOME**](Home) » Preparing your own ROS project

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

**NOTE**: what we DO suggest you is to prepare a shell file that installs everything (ROS, dependencies, necessary packages, the project itself, etc) and adapts everything to make it work with one single shot. In addition, it is interesting to add some environmental variable created by you and add it to the shell installation file on the files *~/.bashrc or ~/.zshrc* so that **you have a unique identification for that drone for distributed execution purposes, for instance, UAV_ID="1"**. We leave here down below how to add this environmental variable to either *~/.bashrc or ~/.zshrc* (and it is quite important to be **sourced**):

```(Necessary-tools)
export UAV_ID="1"
```

Here, we leave an [example][shell-installation-file] for a shell file to install a whole project. There are other ways to do it, for instance, it could be done as well with [*Docker*][website-docker], which is a tool that lets you put only the necessary stuff inside a container, even with the specific OS and even compiled and the only thing that you have to do is to run that *docker* to make everything work. Unfortunately, it is a bit harder to explain and to make it work, so it will not be explained in this wiki.


### TIP: Spread the launch files
It is a good practice to have unique launch files instead of one with all the project to launch, not only because if one part misses you have to relaunch everything, but also for having the functionality correctly segmented and organized. It is recommended to have parameters easily callable when the processes to run in the UAV team are the same, except for minor details, as it could be the identificator (ID) of the drone. In the case that one node fails, it can be easily reconnected by launching that node again. Examples will be shown at the end of the wiki.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Configuring the autopilot**](Autopilot)


[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-utils]: https://github.com/grvcTeam/grvc-utils/
[website-ros]: https://www.ros.org/
[website-docker]: https://www.docker.com/
[website-mbzirc]: https://github.com/grvcTeam/mbzirc2020
[shell-installation-file]: https://github.com/grvcTeam/multiuav_wiki/blob/main/preparing_your_project/installation_file_example.sh