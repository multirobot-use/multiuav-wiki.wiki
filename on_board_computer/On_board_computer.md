[**HOME**](Home) » On board computer

In this section, we are going to tell you step-by-step how to prepare your on-board computer for each UAV.

## OS
It is important to have installed in the on-board systems the suitable version of [Ubuntu][releases-ubuntu] and [ROS][website-ros] according to the project that will be launched.

**NOTE**: In case that you plan to use [*UAL*][website-ual], it is important to say that it will work only on Ubuntu 16 and Ubuntu 18.

As advice, it is important to have the machine name well defined and differentiable from the other machines. For instance, if we have 3 UAVs in our team, you could name them “NUC1”, “NUC2”, “NUC3”; "UAV1", "UAV2", "UAV3"... We also suggest to use simple passwords to the machines.

The name of the machine is what is typed behind the “@” when we open the terminal. We also can figure out the name of our machine and change it by modifying both files in case you plan to do so:

- */etc/hostname*: where the machine name appears
- */etc/hosts*: where the hosts IP are located, even of the machine itself

:construction: Add screenshots to clarify this.

Afterwards, it is advisable to reboot your computer to get your machine name applied.

### Setting a static IP
As we plan to execute a Ground Control Station (GCS) and a UAV team in which the whole machines have connection between them, it is very important to have a **static IP address for each machine** and **DO NOT** use the one obtained from DHCP protocol in order to facilitate the communications afterwards.

**BEFORE GOING ON WITH THIS**, it is very important that you have already done the setup of the network that you plan to use for the real experiments because each machine **MUST** be in the same network. :construction: Redirect to the section of *network* or whatever is called, where Router/Ubiquiti setup is explained.

To have a static IP address, we have to follow the next steps:

Use *ifconfig* on the terminal, look out for the Ubiquiti's network and check the *inet* field to know the exact prefix of the network.

:construction: Add screenshots to clarify this

Then, choose the static IP that you desire for the network and you **ONLY** have to change the last field of the IPv4: XXX.XXX.XXX.**XXX** (the other three fields must be the same as before). The netmask must be 255.255.255.0 and the gateway must be XXX.XXX.XXX.**1** (same other three fields of the IPv4).

:construction: Add screenshots to clarify this

### Setting the same timezone, date and time in each machine
It is **VERY** important to have the whole machines with the same timezone, date and time in each machine because, if we do not manage this, we will have many problems with the communications by the time you are trying to communicate your robots in ROS. To adjust it, we leave you here a [webpage][website-timezone] where is explained in detail how to change everything by terminal.


[releases-ubuntu]: https://releases.ubuntu.com/
[website-ros]: https://www.ros.org/
[website-ual]: https://github.com/grvcTeam/grvc-ual/
[website-timezone]: https://phoenixnap.com/kb/how-to-set-or-change-timezone-date-time-ubuntu