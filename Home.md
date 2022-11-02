Welcome to the techjournal-pub wiki!

#This is tom claflins tech journal It will be continuously updated with various tasks done during class lectures, homework, labs, and exams.                 

09/06 Lab 1: In this lab, we set up the pfsense firewall. I assigned the interfaces, made sure to configure the network correctly in vsphere (I did not and this caused me hassle). We also went ahead and configured the firewall further in the web GUI for pfsense, where we set up some general info, including hostname, domain, and primary DNS. I made sure to rename all of my machines appriotetly.  

09/13 Lab 2: In this lab, we started setting up the active directory. I started but doing the basic config for the Ad, such as setting the ipv4 address, DNS, and renaming the computer. I also reset the password for the domain user. I had an issue with connectivity, where I couldn't even ping the firewall, so that must have meant something in the VM, wasn't configured right. Sure enough, there was an issue with the network interfaces. After figuring this out, I configured the primary domain controller for the ad. I ran into an issue later in the lab where the server name for the AD was showing as UnKnown in one of the commands, and I will talk to the professor in class about it. It did not affect the completion of the lab, so it must not be a huge error. I joined the workstation 1 computer to the AD, which automatically added it into the computers part in the AD. After this, I was able to ping and perform all the NSLOOKUPs for the deliverables.

09/14 Lab 3: This lab was fairly easy for me as it had to do with linux, something I am strong in. We had to set up a dhcp, and the way I did this was I first cabled it forrectly, for the WAN and the LAN, and then I powered it on, i configured its network settings using nmtui (which I am familiar with) and then i set the host name. After this, i went to wks01 to ssh into the linux environment (because who needs terminal), and I played around with some basic linux commands as instructed by the Lab.

Three commands I used today:
ls -la to view hiddne files
cd to change directory
'|' character in a command to chain two commands together

09/14 Lab 4: This lab was about setting up dhcp. I started by sshingg into the dhcp server, and configuring the conf file. If you do not configure it properly, dhcp will fail to start. After starting dhcp, i had to enable it at boot, so that it always starts up. Then, we had to configure the firewall to allow for incoming requests, bneing dhcp. After this, the last thing to do was assign out boxes to the new dhcp server. As an added bonus, we did an ip release and looked at the dhcp packets in wireshark, really cool.

Securing SSH: For this lab, we had to secure SSH protocol. We cant have root sshing back and forth all the time, and so to secure it, we need to navigate to the /etc/ssh/sshd_conf file, and uncomment the allowrootssh part. After this, we attempted to ssh back into the dhcp as root, and it failed. We looked at the log files to see that the attempt was made, and denied.

Linux File Permissions: This was the most difficult assignment so far, I watched a video regarding creating and manageing users, directories, and files in linux. We set up 2 folders, being management and marketing, and created two correlating groups. Then, we created users, added them to those groups, and set the permissions of the directories so that only those groups can interact with the files in them.

11/1 DHCP is down: I had a lot of trouble with this lab regarding knowing how exactly everything worked. I was getting confused trying to figure out what I needed to do in AD and what I need to do in FS. Turns out nothing in FS. I had another bug that took me a long time to figure out. and I figured out it was because I was installing dhcp manager to fs01, not ad02. After installing it on ad02 as well (by adding roles and features), I was able to set the scope and everything else. I set the scope to be 10.0.5.125-10.0.5.150, and made the lease time 1 hour.
