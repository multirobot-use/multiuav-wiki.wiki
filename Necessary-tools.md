[**HOME**](Home) » Necessary tools

In this section, we plan to show you a little introduction about the necessary knowledge about the technologies that we are going to use to carry out the experiments in real life.

## tmux
*tmux* is, in few words, a *Terminal MUltipleXer*; which means that in the same window (shell session) you can have as many terminals as you desire.

This is very useful for our purpose here as we plan to develop experiments in real life with a multi UAV team, which means that we need a tool that can arrange this in a safe and comfortable way. Thus, if used properly with macros and the launch files are correctly organized, it can launch the whole system with one click with the assistance of *tmuxinator*.

Here, we leave an [installation tutorial][tmux-installation] with some tips on how to move through this tool. In some cases, the basic knowledge is not enough, so we leave also here the whole [cheatsheet][tmux-cheatsheet] of this tool.

An advantage of the usage of *tmux* to work in a remote computer (via SSH) is that the session is actually being executed on the remote computer, being the screen image just the only thing shared. So when the connection to a remote computer is lost, the tmux session does not die as well and can be recovered without any loss.

## tmuxinator
*tmuxinator* is a tool that lets to create a preconfigured tmux session using .yml files. This way, you can prepare the whole system that you plan to launch with no necessity of type everytime the same prompts.

Here, we leave the [*tmuxinator* github][tmuxinator-github] where you can see the installation guide and some examples which may be more than the necessary, so we leave also here another [tutorial][tmuxinator-simple] which is quite simple to know the basic about this tool. Anyway, you will see some examples along this wiki focused on what you are looking for, so you can use it as a template.

## SSH
SSH (*Secure Shell*/*Secure Socket Shell*), in few words, is a protocol used to log in on remote computers in a safe way.

This tool is **essential** here as you are able to connect to the on-board PCs without the necessity to have it close to you, only being turned on and in the same network as your GCS. It is important to get the knowledge (at least the basic) about how this works, so I leave you an [SSH tutorial][ssh-tutorial] so that you can get the basic concepts and notions and to develop simple tests by yourself in case you have not already worked with this tool.

## NTP
The proposal of using NTP (*Network Time Protocol*) server function is to synchronize time stamps in all the computers during the test. Even if your project does not need to share time marks between nodes, this is useful to be able to replay ROS bagfiles having time stamp consistency.

The typical configuration of an NTP is to take one of the computers you have on the Ground Station and configure it as an NTP server. This is a very simple process that can be looked up on [Google][ntp-server]. Afterwards, you configure the rest of the computers to connect to the IP of that computer and read the time on that computer. 

**Problem**: the University of Seville has blocked the port that uses the NTP protocol. If you use another external network there should not be any problems. Working for external experiments would not have any problems.

**NOTE**: RaspPis do not keep time because they do not have a clock to calculate the time when they are off. Since NUCs do have a clock and the time will be synchronized, NTP is not mandatory, but ideally it should be done to make sure the timestamps make sense.

## Ubiquiti antenna
Ubiquiti is an American company which manufactures products related to wireless data communication, such as routers.

In the case of the GRVC Lab, we are using a Ubiquiti antenna in order to have a more robust and stable connection, as well as having more range in the connection. Nevertheless, this is not mandatory, but advisable.

From the side of the *router*, the Ubiquiti antenna (transmitter) is connected to a router through an Ethernet cable and this router is connected to a preconfigured RaspberryPi, in which you have some stickers attached to it which gives you the information to configure a mobile as an access point to spread Internet to the systems that are connected to the Ubiquiti.

From the side of the systems, each one needs a Ubiquiti antenna (receiver) which is connected to the on-board PC through an Ethernet cable.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Preparing the on-board computer**](On-board-computer)


[tmux-installation]: https://computingforgeeks.com/linux-tmux-cheat-sheet/
[tmux-cheatsheet]: https://tmuxcheatsheet.com/
[tmuxinator-github]: https://github.com/tmuxinator/tmuxinator
[tmuxinator-simple]: https://ryan.himmelwright.net/post/setting-up-tmuxinator/
[ssh-tutorial]: https://ryan.himmelwright.net/post/setting-up-tmuxinator/
[ntp-server]: https://linuxconfig.org/ntp-server-configuration-on-ubuntu-18-04-bionic-beaver-linux