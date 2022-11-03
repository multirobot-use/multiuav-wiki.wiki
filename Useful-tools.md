[**HOME**](Home) » Useful tools

In this section, we describe some useful tools for the setup and operation of the multi-UAV system, together with their basic configuration. 

## tmux
*tmux* is a *Terminal MUltipleXer*, which means that in the same window (shell session) you can have as many terminals as you want.

This is very useful to manage multi-robot systems, as we need a tool to access all computers involved in a safe and comfortable way. If tmux is used properly with macros and the launch files of our system are correctly organized, the whole system could be easily launched with one click with the assistance of *tmuxinator*.

Here, we leave an [installation tutorial][tmux-installation] with some tips on how to use tmux. We also leave here a complete [cheatsheet][tmux-cheatsheet].

Another advantage of the usage of *tmux* to work in a remote computer (via SSH) is that the session is actually being executed on the remote computer, being the screen image the only thing shared. Therefore, when the connection to a remote computer is lost, the tmux session does not die as well and it can be restored without any loss.

## tmuxinator
*tmuxinator* is a tool that lets you create a preconfigured tmux session using .yml files. This way, you can prepare the whole system that you plan to launch without the need to type every time the same prompts.

Here, we leave the [*tmuxinator* github][tmuxinator-github], where you can see an installation guide and some configuration examples. We also leave here another [tutorial][tmuxinator-simple] to learn the basics about tmuxinator. Anyway, you will see some examples along this wiki which you could use as a template for your multi-UAV system.

## SSH
SSH (*Secure Shell*/*Secure Socket Shell*), in few words, is a protocol used to log in on remote computers in a safe way.

This tool is **essential** here as you will be able to connect to the on-board PCs without the necessity to have it close to you, only being turned on and in the same network as your Ground Control Station. We leave you an [SSH tutorial][ssh-tutorial] so that you can get the basic concepts and notions and develop simple tests by yourself.

## NTP
The purpose of using an NTP (*Network Time Protocol*) server is to synchronize time stamps for all computers during the test. Even if your project does not need to share time marks between machines, this synchronization is useful to be able to replay ROS bagfiles later with time stamp consistency.

A typical NTP configuration is using one of the computers on the Ground Station as an NTP server. This is a very simple process that can be looked up on [Google][ntp-server]. You need to configure the NTP server and then configure the NTP client on the rest of computers to connect to the IP of that server. 

**Possible issue**: check the NTP port is available in your network. For instance, the University of Seville has blocked the port that uses the NTP protocol. For simulation tests on the University network you may have problems, for field experiments it should be fine.

**NOTE**: Raspberry Pis do not have an internal clock to synchronize their time, so NTP is mandatory to use them in multi-robot settings. Intel NUCs do have an internal clock and their time gets synchronized, so NTP would not be mandatory but recommended in order to make sure that timestamps do not derive eventually and are always coherent between machines.

## Ubiquiti
Ubiquiti is an american company which manufactures products related to wireless data communication, such as routers.

In the case of our lab, we are using an Ubiquiti wireless device in order to have a more robust and stable connection, as well as having more range in the connection. This is advisable, as native wireless antennas on Intel NUCs provide quite limited range.

From the side of the *router*, a Ubiquiti transmitter is connected to the router through an Ethernet cable. We recommend you having wired network connections on the ground and deactivating the WiFi of the router on the ground, to minimize possible interferences. From the side of the UAVs, each one needs an Ubiquiti receiver which is connected to the on-board PC through another Ethernet cable. Each Ubiquiti devices needs a configuration file to setup the main parameters of the connection. We configure them in *bridge* mode, so that they use the same IP subnetwork than the rest of the system.
 
**NOTE**: in our setup, the router on the Ground Station is connected to a preconfigured RaspberryPi, in which you have some stickers attached to it which gives you the information to configure a mobile as an access point to spread Internet to the systems that are connected to the Ubiquiti.


&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Preparing the on-board computer**](On-board-computer)


[tmux-installation]: https://computingforgeeks.com/linux-tmux-cheat-sheet/
[tmux-cheatsheet]: https://tmuxcheatsheet.com/
[tmuxinator-github]: https://github.com/tmuxinator/tmuxinator
[tmuxinator-simple]: https://ryan.himmelwright.net/post/setting-up-tmuxinator/
[ssh-tutorial]: https://ryan.himmelwright.net/post/setting-up-tmuxinator/
[ntp-server]: https://linuxconfig.org/ntp-server-configuration-on-ubuntu-18-04-bionic-beaver-linux