[**HOME**](Home) » Introduction

In this wiki, we describe the setup to launch a multi-UAV team with a ROS-based system for field experiments. Instead of having a single ROS master as a centralized resource, we use [*multimaster*][website-multimaster], which allows us to manage a communication network with multiple masters, so that the team can keep its autonomy after a communication failure. Go to the corresponding link to learn more details about *multimaster*. 

Besides, to launch our multi-UAV system, we use *UAL*, a ROS library developed by the **GRVC** Lab at the University of Seville that acts as an abstraction layer for autopilot interfacing: [*grvc-ual*][website-ual]; and the additional auxiliar packages coming from [*grvc-utils*][website-utils].

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Required materials**](Required-materials)

[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-utils]: https://github.com/grvcTeam/grvc-utils/
[website-multimaster]: https://wiki.ros.org/multimaster_fkie/