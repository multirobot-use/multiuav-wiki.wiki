[**HOME**](Home) » Introduction

In this wiki, we are introducing a way to launch multi robot systems in which we try to not have a unique roscore, but having a roscore for each system, so that, if the communication between robot fails anytime, each robot has its own autonomy. This is possible due to [*multimaster*][website-multimaster], which allows us to manage a multimaster network, go into the link to more details about *multimaster*.

To launch the robots, we are going to use the **GRVC** Lab developed system as an abstraction layer: [*grvc-ual*][website-ual]; and the additional packages coming from [*grvc-utils*][website-utils].

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Next section: [**Required materials**](Required-materials)

[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-utils]: https://github.com/grvcTeam/grvc-utils/
[website-multimaster]: https://wiki.ros.org/multimaster_fkie/