[**HOME**](Home) » Preparing your own ROS project

## Required things to launch the project
Once you have all on-board computers configured, you can install on each of them your specific ROS project. If you are using the *UAL* system, you should:

- Have [ROS][website-ros] installed.
- Have [grvc-ual][website-ual] installed.
    - Execute the *install.py* script as indicated in the README’s repository. Install the backend (MAVROS / DJI) that you plan to use, as well as its dependencies. Follow the README file for other additional configuration for the autopilot and so on.
- Have [grvc-utils][website-utils] installed.
    - Install the dependencies indicated in the README file.
- Have your project adapted to *UAL* in case you use it.

Compile all the packages of your workspace and verify that your project is working as usual on each on-board computer, and even on the GCS.

**NOTE**: we DO suggest you preparing a shell file that installs and configures everything (ROS, dependencies, necessary packages, your project itself, etc) to make it work with one single step, as you will need to install the same stuff in several machines. Moreover, it is interesting to create environmental variables on the files *~/.bashrc or ~/.zshrc* and add them to the shell installation file, so that **you have a unique identifier for each UAV for distributed execution purposes, for instance, UAV_ID="1"**. An environmental variable can be created by adding the following command on either *~/.bashrc or ~/.zshrc* (remember that the bash file needs to be **sourced** afterwards):

```
export UAV_ID="1"
```
Check here for a detailed [example][shell-installation-file] of a shell file to install a whole project. 

## Tip: Spread the launch files
It is a good practice to have distributed launch files instead of one with all the project to launch, not only because if one part fails you have to relaunch everything, but also to have all functionalities correctly separated and organized. It is also recommended having parameters easily callable when the processes to run on the UAV team are the same, except for minor details, as it could be the identifier (ID) of the UAV. In the case that a node fails, it could be easily reconnected by launching that node again. Some examples will be shown at the end of the wiki.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Configuring the autopilot**](Configuring-the-autopilot)


[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-utils]: https://github.com/grvcTeam/grvc-utils/
[website-ros]: https://www.ros.org/
[website-mbzirc]: https://github.com/grvcTeam/mbzirc2020
[shell-installation-file]: https://github.com/multirobot-use/multirobot-wiki/blob/master/preparing_your_project/installation_file_example.sh