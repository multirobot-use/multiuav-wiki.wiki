[**HOME**](Home) » On-board computer

In this section, we describe how to prepare your on-board computer for each UAV.

## OS
First, you should have installed in the on-board computer a suitable version of [Ubuntu][releases-ubuntu] and [ROS][website-ros] according to the project that will be launched.

**NOTE**: In case that you plan to use [*UAL*][website-ual], it is important to check the compatible Ubuntu and ROS versions. Currently, UAL only works on Ubuntu 16 and Ubuntu 18.

It is important to have the name of each machine well defined and differentiable from the other machines. For instance, if we have 3 UAVs in our team, you could name them “NUC1”, “NUC2”, “NUC3”; "UAV1", "UAV2", "UAV3", etc. We also suggest using simple passwords for the machines, as you will have to access many times.

The name of the machine is what is typed behind the “@” when we open a terminal. In order to set configure the name of a machine in Linux, you should modify two files:

- */etc/hostname*: where the machine name appears
- */etc/hosts*: where the IPs and hostnames of other machines in the network are located, including the localhost

It is advisable to configure those files with IPs and names of all our computers involved in the experiments, on each of the computers. Afterwards, it is advisable to reboot your computer to get your machine name applied.

### Setting a static IP
As we plan to execute a *Ground Control Station* (GCS) and a UAV team in which the whole machines have connection between them, it is very important to have a **static IP address for each machine** and **DO NOT** use the one obtained from DHCP protocol in order to facilitate the communications afterwards.

**BEFORE GOING ON WITH THIS**, it is very important that you have already done the setup of the network that you plan to use for the real experiments because each machine **MUST** be in the same network.

To have a static IP address, we have to follow the next steps:

Use *ifconfig* on the terminal, look out for the *inet* field to know the exact prefix of the network.

![](images/ifconfig_example.png)

Then, choose the static IP that you desire for the network and you **ONLY** have to change the last field of the IPv4: XXX.XXX.XXX.**XXX** (the other three fields must be the same as before). The netmask must be 255.255.255.0 and the gateway must be XXX.XXX.XXX.**1** (same other three fields of the IPv4). In addition, we suggest you to add as DNS 1.1.1.1 and 8.8.8.8.

![](images/static_ip_config.png)

**NOTE**: in this example, the IPs do not coincide because the *ifconfig* plot shown before was just an example of what you have to look for.

**Tip**: we DO suggest you to not set static IP addresses randomly. For instance, for UAVs the XXX.XXX.XXX.**10** onwards; for UGVs the XXX.XXX.XXX.**100** onwards; for GCS you can use the XXX.XXX.XXX.**200** onwards, etc. This is just an example in order to make you understand that there are good practises at the time of doing it, the choice of how you do it is yours.

Once you have the static IPs prepared in each PC, try to ping to each other. For instance, to ping a machine whose IP is 192.168.0.20:

```
ping 192.168.0.20
```

An easier way to do it when you work with several systems is to add the IPs of the machines in the */etc/hosts* file. This way, there is a correspondence between the IP and the name that you give to the IP. For instance, in the example we show below the machine's name is *machine1*:

```
192.168.0.20 machine1
```

And you can ping or refer to this machine by using the ID that you have given to it in the */etc/hosts* file instead of the IP:

```
ping machine1
```

You can also use it to connect to this system via SSH:

```
ssh username_of_machine@machine1
```

### Setting the same timezone, date and time in each machine
It is **VERY** important to have the whole machines with the same timezone, date and time in each machine because, if we do not manage this, we will have many problems with the communications by the time you are trying to communicate your robots in ROS. To adjust it, we leave you here a [webpage][website-timezone] where is explained in detail how to change everything by terminal.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Preparing your own ROS project**](Preparing-your-own-ROS-project)

[releases-ubuntu]: https://releases.ubuntu.com/
[website-ros]: https://www.ros.org/
[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-timezone]: https://phoenixnap.com/kb/how-to-set-or-change-timezone-date-time-ubuntu