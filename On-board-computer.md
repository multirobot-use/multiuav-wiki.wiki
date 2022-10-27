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
As we plan to run a *Ground Control Station* (GCS) and a multi-UAV team, all computers should *see* each other in the network. For that, it is recommended using a **static IP address for each machine** and **DO NOT** use the one obtained by DHCP protocol, in order to facilitate interconnection.

**BEFORE GOING ON WITH THIS**, you should have configured the network interface for each computer, having a common netmask and gateway, as all computers **MUST** be in the same network.

To setup a static IP address, you should follow the next steps:

Use *ifconfig* on the terminal and search for the *inet* field to discover the exact prefix of the network.

![](images/ifconfig_example.png)

Then choose the static IP that you want for the network, you only need to change the last field of the IPv4: XXX.XXX.XXX.**XXX** (the other three fields could be the same as before). The netmask would be 255.255.255.0 and the gateway XXX.XXX.XXX.**1** (same other three fields of the IPv4). Moreover, we suggest you adding as DNS 1.1.1.1 and 8.8.8.8.

![](images/static_ip_config.png)

**NOTE**: in this example, the IPs do not coincide because the *ifconfig* plot shown before was just an example of what you have to look for.

**Tip**: DO NOT set static IP addresses randomly. For instance, for UAVs the XXX.XXX.XXX.**10** onwards; for UGVs the XXX.XXX.XXX.**100** onwards; for GCS the XXX.XXX.XXX.**200** onwards, etc. This is just a good practice in order to identify later the machines in a confortable manner. 

Once you have configured the network with static IPs for each computer, verify everything is working fine by pinging each other. For instance, to ping a machine whose IP is 192.168.0.20:

```
ping 192.168.0.20
```

The recommendation is adding IPs of all computers in the */etc/hosts* files. This way, there is a correspondence between the IP and the name that you give to the IP. For instance, in the example we show below the machine's name is *machine1*:

```
192.168.0.20 machine1
```

And you can ping or refer to this machine by using the corresponding name in the */etc/hosts* file, instead of the IP:

```
ping machine1
```

You can also use the host name to connect to that machine via SSH:

```
ssh username_of_machine@machine1
```

### Setting the same timezone, date and time in each machine
It is **VERY** important to have all machines with the same timezone, date and time, otherwise there could be problems with inter-robot communication in ROS. In order to configure the timezone, we leave you here a [webpage][website-timezone] where it is explained in detail how to do it through a terminal.

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Next section: [**Preparing your own ROS project**](Preparing-your-own-ROS-project)

[releases-ubuntu]: https://releases.ubuntu.com/
[website-ros]: https://www.ros.org/
[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-timezone]: https://phoenixnap.com/kb/how-to-set-or-change-timezone-date-time-ubuntu