### **DEBIAN SETUP**

su -s

sudo nano /etc/apt/sources.list

deb \[trusted=1] http://192.168.1.251/sw/repo/deb12/ bookworm main

apt-get update

echo $?

which sudo

apt-get install sudo

which sudo

apt-get install openssh-server

ip a

\#LOGIN TO PUTTY VIA. SUHARI USER (NON-ROOT USER)

sudo usermod shuhari -aG sudo



### **INSTALLATION OF TCPDUMP**

which tcpdump

sudo apt-get install tcpdump

sudo tcpdump

sudo tcpdump -D								*(to list the interfaces)*

sudo tcpdump -i ens33							*(to display packets from a particular interface)*

sudo tcpdump -i ens33 tcp/udp/icmp 					*(to apply filters like tcp/udp)*

sudo tcpdump -i ens33 -c 2						*(captures only 2 packets and then exits)*

sudo tcpdump -i ens33 -n 						*(avoids name resolution and gives 22 instead of ssh)*

sudo tcpdump -i ens33 -c 2 -w pria.ssh					*(writes the tcpdump output in that file)*

sudo tcpdump -r pria.ssh						*(reads the tcpdump data stored in that file)*



tcpdump host 192.168.68.1						*(captures packets whose source or destination is that particular ip)*

tcpdump dst host 192.168.68.99						*(captures packets whose destination is that ip)*

tcpdump src host 192.168.68.98						*(captures packets whose src is that ip)*

tcpdump net 192.168.68.0/24						*(captures packets coming or going to that specific network)*

tcpdump port 22								*(captures packet whose source or destination port is 22)*

tcpdump dst port 22

tcpdump src port 22

tcpdump portrange 20-23							*(captures packets whose source or destination is 20,21,22,23)*

tcpdump host 192.168.68.1 or host 192.168.68.5



tcpdump -i eth1 '((tcp) and (port 80) and ((dst host 192.168.1.254) or (dst host 192.168.1.200)))'

*(captures packets form eth1 interface and they must be tcp and their src or dst port must be 80 and dst ip must be 1.254 or 1.200)*



sudo tcpdump -c 1 -xxe							*(captures a packet and displays detailed packet information)*

sudo tcpdump -c 1 -xxe -s 2						*(captures a packet and displays only first 2 bytes of the packet)*



### **FIREWALL**

Blocks unauthorized access while permitting authorized communications.

Classification of Firewall based on their architecture:

1. ###### **Single-tier Architecture**

A setup where one firewall device protects the entire network between the internal network and the internet.



###### **2. Two-tier Architecture**

A setup where one firewall device protects two zones (LAN \& DMZ).



#### **DMZ (Demilitarized Zone)**

DMZ is a seperate network area used to safely host public-facing servers while protecting the private network.



Classification of Firewall based on their H/W or S/W firewall:

Hardware: a hardware that has base os and some firewall softwares installed

Software:



Classification of Firewall based on their packet filtering and application proxies:

&#x09;When there is a firewall that uses packet filtering then it checks only first 4 layers of OSI. (2, ,3 ,4, 7).

&#x09;When there is a firewall that uses application proxy then it checks all the 7 layers of OSI.



#### **Firewall Implementation Methodology:**

1. Permit all (by default) and explicitly denying
2. Deny all (by default) and explicitly permitting



### **iptables/netfilter**

* iptables is the built-in Linux Firewall.
* It operates in two spaces:

  1. iptables: User-space module.
  2. netfilter: Kernel-space module.



##### **Structure of iptables**

* iptables is a collection of tables.
* Each table contains chains, and each chain holds a set of rules.
* Rules define actions to take, and these actions are referred to as targets (e.g., allow, drop).



###### **Tables in iptables**

There are five tables in iptables:

1. Filter Table (Default Table)

   * Used to implement firewall features.
   * Primarily used for writing traffic filtering rules.
2. RAW Table

   * Used for configuring packets before connection tracking.
3. NAT Table

   * Handles Network Address Translation (NAT) for packets.
4. Mangle Table

   * Used for packet alteration, such as changing the headers.
5. Security Table

   * Adds security policies using SELinux or similar frameworks.



###### **Chains in the Filter Table**

The Filter Table (default) has three pre-defined chains:

1. Input Chain

   * Rules for incoming traffic (packets destined for your machine).
2. Output Chain

   * Rules for outgoing traffic (packets originating from your machine).
3. Forward Chain

   * Rules for traffic passing through your machine.
   * This applies when your machine acts as a router.



###### **Rules and Targets**

* Rules define conditions for packet filtering (e.g., protocol, port number).
* Each rule specifies a target:

  * A (Allow): Accept the packet.
  * D (Drop): Block the packet.



### **(LAB: 1) iptables**



Setup a Statefull Packet Inspection (SPI) firewall that:

1. Allow all outgoing connections.
2. Block all unwanted incoming connections.



sudo apt install iptables

sudo iptables -P INPUT DROP						*(close input door)*

sudo iptables -P FORWARD DROP						*(close forward door)*

sudo iptables -P OUTPUT ACCEPT						*(open output door)*

sudo iptables -A INPUT -i lo -j ACCEPT					*(accept loopback packets)*
sudo iptables -A INPUT -m state --state ESTABLISHED -j ACCEPT		*(accept only packets whose state is established)*
sudo iptables -A INPUT -s -p tcp --dport 22 -j ACCEPT			*(accept packets whose destination port is 22)*

sudo iptables -L -v --line-numbers					*(list default and explicitly defined rules)*

sudo iptables -F 							*(flush the explicitly defined rules)*

sudo iptables -A INPUT -s 192.168.80.130 -j ACCEPT			*(accept packets whose source ip is this)*

sudo iptables -A INPUT -s 192.168.80.129

&#x09;-m mac --mac-source 00:50:8D:FD:E6:32 -j ACCEPT			*(accept packets whose source ip and mac address is this)*

sudo iptables -A INPUT -p tcp --dport 6881 -j ACCEPT			*(accept packets whose destination port is 6881)*

sudo iptables -A INPUT -p tcp --sport 6881 -j ACCEPT			*(accept packets whose source port is 6881)*

sudo iptables-save							*(shoes the iptables in readable format)*

sudo mkdir -p /etc/iptables						*(make a directory)*

sudo sh -c "iptables-save > /etc/iptables/rules.v4"			*(save iptables in this file)*

sudo apt install iptables-persistent					*(s/w for applying rules after reboot)*

sudo reboot								*(reboot for checking the rules)*

sudo iptables -D INPUT <line-number> 					*(delete particular rule at that line number)*



### **Intrusion Detection System (IDS)**

* An **Intrusion Detection System (IDS)** monitors network traffic and allows only authorized packets into the system.
* The definition of intrusion varies across organizations and is determined by their respective policies.
* **Authorized** and **unauthorized** traffic is also defined by the organization's specific rules.
* Originally developed by Martin Roesch
* Maintained by Cisco



### **SNORT**

* SNORT is an **Open Source Intrusion Detection System**.
* It can operate in multiple modes:

  * **Packet Capturing or Sniffing Mode**: Used to verify SNORT's installation and functionality.
  * **NIDS (Network Intrusion Detection System) Mode**: For detecting intrusions and analyzing network traffic.
  * **Packet Logging Mode**: Logs network packets to a disk for later analysis.



### **(LAB: 2) snort 2.9.2.2**



open CMD and Run as Admin

cd C:/Snort/bin

snort.exe

snort -W								*(list available network interfaces)*

getmac /fo csv /v							*(cli version of ncpa.cpl)*

snort -i 1 -c C:\\Snort\\etc\\snort.conf -l C:\\Snort\\log -T		*(to test)*

snort -i 1 -c C:\\Snort\\etc\\snort.conf -l C:\\Snort\\log -A console	*(to see the alert on console)*

snort -i 1 -c C:\\Snort\\etc\\snort.conf -l C:\\Snort\\log -s		*(to redirect the alerts to kiwi syslog)*



### **NAGIOS (NAGIOS CORE)**

open debian and change the host name and give it static ip

sudo nano /etc/network/interfaces

*-------------------------------------------------------------------------------------------------------------------------------------------------*

*allow-hotplug ens33*

*iface ens33 inet static*

&#x09;*address 192.168.80.126*

&#x09;*netmask 255.255.255.0*

&#x09;*gateway 192.168.80.2*

&#x09;*dns-servers 8.8.8.8 4.4.4.4*

*-------------------------------------------------------------------------------------------------------------------------------------------------*

sudo dpkg-reconfigure tzdata

sudo apt-get update

sudo apt-get install -y apache2 apache2-utils autoconf gcc libc6 libgd-dev make php python3 tree unzip wget libkrb5-dev openssl libssl-dev

*#extract nagios-plugins-2.4.8.tar.gz file in tmp folder*

tar -zxf nagios-4.5.0.tar.gz

cd /tmp/nagios-4.5.0

sudo ./configure --with-httpd-conf=/etc/apache2/sites-enabled

sudo make all 								*(converts source code to binary format)*

sudo make install-groups-users						*(create seperate group and user)*

sudo passwd nagios							*(setup password for the user)*

ps -ef | grep

sudo usermod www-data -aG nagios	or	sudo usermod -a -G nagios www-data

ls -l /usr/local							*(check for folder named nagios)*

sudo make install 							*(puts data in /usr/local/nagios)*

ls -l /usr/local							*(there will be a nagios folder)*

ls /usr/local/nagios/bin 						*(there will be two files)*

sudo make install-daemoninit						*(install nagios as a service)*

sudo make install-commandmode						*(external programs and web interfaces can send commands to nagios)*

sudo make install-config						*(install source code files for nagios)*

ls -l /usr/local/nagios							*(check if etc folder and its sub-folders are there)*

ls -l /etc/apache2/sites-enabled					*(check if there is nagios.conf)*

sudo make install-webconf						*(installs configuration files for apache2 and nagios interconnectivity)*

ls -l /etc/apache2/sites-enabled					*(there will be nagios.conf file in sites-available)*

sudo a2enmod rewrite							*(enable apache2's rewrite module)*

sudo a2enmod cgi							*(enable apache2's cgi module)*

sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin	*(only nagiosadmin user will be able to access info)*

sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg	*(tells nagios to verify the config file)*

sudo systemctl **restart** nagios						*(restart nagios service)*

sudo systemctl restart apache2						*(restart apache2 service)*

ip a									*(check ip address of the NAT adapter)*

*#on base machine browser 192.168.80.128/nagios id: nagiosadmin pwd: <nagiosadmin user password>*

##### 

##### **INSTALLING NAGIOS PLUGINS ON LINUX**

sudo apt-get install -y automake autotools-dev bc build-essential dc gawk gettext libmcrypt-dev libnet-snmp-perl libssl-dev snmp

wget <file\_path>

tar -zxf nagios-plugins-2.4.8.tar.gz

cd nagios-plugins-2.4.8.tar.gz

ls /usr/local/nagios/libexec

sudo ./configure

sudo make

sudo make install

ls /usr/local/nagios/libexec

*#on base machine browser 192.168.80.128/nagios id: nagiosadmin pwd: <nagiosadmin user password>*

go to Hosts

localhost -> re-Schedule -> commit -> Done



##### **INSTALLING NAGIOS PLUGINS (NCPA) ON WINDOWS 10 (8 GB)**

NCPA (NAGIOS CROSS-PLATFORM AGENT)

NCPA = 5693

*#openbrowser and https://<win10ip>:5693 and allow even if not protected*

on debian

tar -zxf check\_ncpa.tar.gz						*(unzip the file)*

sudo mv check\_ncpa.py /usr/local/nagios/libexec				*(move it to the folder where nagios plugins are there)*

ls -l /usr/local/nagios/libexec | grep 'check\_ncpa.py'			*(check owner and group)*

sudo chown root:root /usr/local/nagios/libexec/check\_ncpa.py		*(change owner and group)*

ls -l /usr/local/nagios/libexec | grep 'check\_ncpa.py'			*(cross-check group and owner)*

sudo nano -l /usr/local/nagios/libexec/check\_ncpa.py			*(edit the python program file)*

*#python -> python3							(line no. 1)*

cd /usr/local/nagios/libexec						*(go to that directory where nagios plugins are stored)*

sudo ./check\_ncpa.py -V							*(cross check the python file's python version)*

sudo ./check\_ncpa.py -t iacsd@123 -H <Win10ip> -M memory/virtual	*(to manually check health of the Win10 client on debian server)*

cd /usr/local/nagios/etc/objects					*(check for commands.cfg)*

sudo nano commands.cfg							*(go to file end and add explicit command)*

*-------------------------------------------------------------------------------------------------------------------------------------------------define command {							(function name and function start)*

&#x09;*command\_name	check\_ncpa					(command name)*

&#x09;*command\_line	$USER1$/check\_ncpa.py -H $HOSTADDRESS$ $ARG1$	(real command with macros)*

*}									(function end)*

*-------------------------------------------------------------------------------------------------------------------------------------------------*

sudo nano -l /usr/local/nagios/etc/nagios.cfg				*(main nagios configuration file)*

*cfg\_dir=/usr/local/nagios/etc.servers					(uncomment this line)*

cd /usr/local/nagios/etc/

ls -l 									*(check for server folder its not there)*

sudo mkdir servers							*(so create a directory named servers)*

cd servers

sudo nano Windows-10.cfg						*(write custom configuration file for our client)*

*-------------------------------------------------------------------------------------------------------------------------------------------------*

*#define host {*

*#	use		windows-server*

*#	host\_name	Windows-10*

*#	alias		Windows-10*

*#	address		<win10ip>*

*#}*

*#define service {*

*#	use			generic-service*

*#	host\_name		Windows-10*

*#	service\_description	NCPA Agent Version*

*#	check\_command		check\_ncpa!-t iacsd@123 -p -P 5693 -M system/agent\_version*

*#}*

*#define service {*

*#	use			generic-service*

*#	host\_name		Windows-10*

*#	service\_description	CPU Average*

*#	check\_command		check\_ncpa!-t iacsd@123 -p -P 5693 -M cpu/percent -w 20 -c 40 -q 'aggregate=avg'*

*#}*

*-------------------------------------------------------------------------------------------------------------------------------------------------*

sudo nano /usr/local/nagios/etc/objects/templates.cfg			*(in this file we are using the windows-server template)*

*#comment hostgroups windows-servers line 				(line 103 there is a developer erros so comment that error)*

sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg	*(tells nagios to verify the config file)*

sudo systemctl restart nagios

*#on base machine browser 192.168.80.128/nagios id: nagiosadmin pwd: <nagiosadmin user password> in hosts there must be Windows-10*

*#localhost -> re-Schedule -> commit -> Done*

*#check cpu average and service must be = "NCPA Agent Version" and all must be green*



### **IPTABLES - FAIL2BAN**

sudo apt-get update 							*(update the package list)*

sudo apt-get install iptables python3-systemd fail2ban 			*(install these packages)*

sudo nano /etc/fail2ban/jail.local					*(create a new file)*

\-------------------------------------------------------------------------------------------------------------------------------------------------

*\[sshd]*			

*backend = systemd*

*enabled = true*

*port = 22*

*filter = sshd*

*maxretry = 3*

*bantime = 3600*

*findtime = 600*

\-------------------------------------------------------------------------------------------------------------------------------------------------

sudo systemctl restart fail2ban.service					*(restart the service)*

sudo systemctl status fail2ban.service					*(check status of service)*

sudo fail2ban-client status						*(show number of jails and who is in it)*

sudo fail2ban-client status sshd					*(check who is inside sshd jail)*

sudo iptables -L							*(check chains for default iptable)*

watch sudo fail2ban-client statussshd					*(continous execution of the command)*



##### **GO TO DEBIAN 2**

ssh shuhari@<deb1ip>							*(ssh from deb2 to deb1)*

insert password wrong for 3 times  					*(intensionally putting wrong password)*



### **IPTABLES**



