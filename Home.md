Welcome to the techjournal-pub wiki!

#This is tom claflins tech journal It will be continuously updated with various tasks done during class lectures, homework, labs, and exams.                 

09/06 Lab 1: In this lab, we set up the pfsense firewall. I assigned the interfaces, made sure to configure the network correctly in vsphere (I did not and this caused me hassle). We also went ahead and configured the firewall further in the web GUI for pfsense, where we set up some general info, including hostname, domain, and primary DNS. I made sure to rename all of my machines appriotetly.  

09/13 Lab 2: In this lab, we started setting up the active directory. I started but doing the basic config for the Ad, such as setting the ipv4 address, DNS, and renaming the computer. I also reset the password for the domain user. I had an issue with connectivity, where I couldn't even ping the firewall, so that must have meant something in the VM, wasn't configured right. Sure enough, there was an issue with the network interfaces. After figuring this out, I configured the primary domain controller for the ad. I ran into an issue later in the lab where the server name for the AD was showing as UnKnown in one of the commands, and I will talk to the professor in class about it. It did not affect the completion of the lab, so it must not be a huge error. I joined the workstation 1 computer to the AD, which automatically added it into the computers part in the AD. After this, I was able to ping and perform all the NSLOOKUPs for the deliverables.

