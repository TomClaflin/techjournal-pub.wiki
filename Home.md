Welcome to the techjournal-pub wiki!

#This is tom claflins tech journal It will be continuously updated with various tasks done during class lectures, homework, labs, and exams.                 

09/06 Lab 1: In this lab, we set up the pfsense firewall. I assigned the interfaces, made sure to configure the network correctly in vsphere (I did not and this caused me hassle). We also went ahead and configured the firewall further in the web GUI for pfsense, where we set up some general info, including hostname, domain, and primary DNS. I made sure to rename all of my machines appriotetly.  

09/13 Lab 2: In this lab, we started setting up the active directory. I started but doing the basic config for the Ad, such as setting the ipv4 address, DNS, and renaming the computer. I also reset the password for the domain user. I had an issue with connectivity, where I couldn't even ping the firewall, so that must have meant something in the VM, wasn't configured right. Sure enough, there was an issue with the network interfaces. After figuring this out, I configured the primary domain controller for the ad. I ran into an issue later in the lab where the server name for the AD was showing as UnKnown in one of the commands, and I will talk to the professor in class about it. It did not affect the completion of the lab, so it must not be a huge error. I joined the workstation 1 computer to the AD, which automatically added it into the computers part in the AD. After this, I was able to ping and perform all the NSLOOKUPs for the deliverables.

09/14 Lab 3: This lab was fairly easy for me as it had to do with linux, something I am strong in. We had to set up a dhcp, and the way I did this was I first cabled it forrectly, for the WAN and the LAN, and then I powered it on, i configured its network settings using nmtui (which I am familiar with) and then i set the host name. After this, i went to wks01 to ssh into the linux environment (because who needs terminal), and I played around with some basic linux commands as instructed by the Lab.

Three commands I used today:
ls -la to view hiddne files
cd to change directory
'|' character in a command to chain two commands together
