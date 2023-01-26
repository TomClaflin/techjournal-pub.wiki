# **Lab 1.1**  
## Part 1: Vyos FW Configuration: 
VyOS is an open-source OS based on Debian. It provides a free routing and firewall platform, that is even capable of being used in cloud  
environments. We will be using VyOS in this course, and below are the commands needed in order to configure a VyOS router/FW, in VMWare.
### 1. Plugging in virtual cables.  
As this is in VMWare, this will be virtual. To do this, you must first  
  
**a.** Go to the VM settings  
**b.** Set the following network adapters
> _Network adapter 1_ = _SEC350-WAN_  
> _Network adapter 2_ = _SEC350-DMZ_     
> _Network adapter 3_ = _SEC350-LAN_
Save!  
  
### 2. Assign Interfaces  
**a.** To configure settings in VyOS,`$configure` must be typed  
**b.** To configure the interfaces, type the commands below  
> `$set interfaces ethernet eth# description XXX`  
> `$set interfaces ethernet eth# address #.#.#.#/##`  
> `$set system name-server #.#.#.#`  
> `$set protocols static route #.#.#.#/## next-hop #.#.#.#`  
  
### 3. NAT and DNS Forwarding  
**a.** Configuring a NAT forwarding rule  
> `$set nat source rule ## description "XXXX"`  
> `$set nat source rule ## outbound-interface eth#`  
> `$set nat source rule ## source address #.#.#.#/##`  
> `$set nat source rule ## translation address XXXXXXX`  
   
  
  
## Part 2: Configuring a Syslog Server  
To configure this, we will be using a Rocky Linux distro. We will be making this log server so that it can log various systems on our network  

### 1. Install SysLog  
**a.** First, run `$sudo yum install rsyslog -y` to install rsyslog  
### 2. Then, enable port 514, tcp, and udp.  
> `$sudo firewall-cmd --zone=public --add-port 514/[TCP or UDP] --permanent`      
    
### 3. Edit conf file, located at **/etc/rsyslog.conf**  
> We need to uncomment the lines relating to port 512, and the module `umudp` and `imtcp`  
  
### 4. Configuring Clients  
**a.** First, install rsyslog, as done above.  
**b.** Then, create and edit the a conf file in the directory `/etc/rsyslog.d/`  
> `$sudo vi /etc/rsyslog.d/SEC350.conf`  
> The line `user.notice @X.X.X.X` must be added here
 