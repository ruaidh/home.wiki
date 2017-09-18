# Rory's Work Log

## 15/4/2017

Finally got round to taking the Brix out of the box. RECIPE 3.  Unfortunately, unit is DOA.  Logged support call with Gigabyte and requested RMA from Nexus-t.

Instead, installed gogs (which requires git and mysql) .

Git options:
 - Use unix tools
 - Open SSH (not plink)
 - OpenSSL (not Win native)
 - checkout windows, commit unix 
 - MinTTY (launch console progs via 'winpty' to work in MinTTY)
 - file system caching
 - git credential manager

Installed PostgreSQL 9.6 on port 5432
and also psqlODBC drivers
and also psqlJDBC drivers

gogs configuration:
db:localhost:5432
dbuser: postgres/postgres
appname: gogs
C:/Users/roryg/gogs-repositories
runuser: roryg


## 14/5/2017 

Started GitHub account (@ruaidh) and apiary

1. create repository
2. create api library
3. link 1 to 2 

## 27/5/2017
More BRIX trouble shooting:

Error loading /tools.t00
Compressed MD5: *checksum
Decompressed MD5: *checksum
Fatal error: 10 (Out of resources)

could this be the answer?
https://blog.arrington.me/2016/updating-the-bios-on-gigabyte-brix-gb-bsi5h-6200/

## 28/5/2017
Three things today...

1. Luis' video on [API Gateways a la Oracle](https://www.youtube.com/watch?v=N1s0JesUj3U&index=13&list=PLTwx5YGQHdjlLm8BP5l0Zig6BL6YUn2-6&spfreload=1)
2. alternative to ESXi for the BRIX - Hyper-v 2012
3. [Mule: anypoint studio](http://blogs.perficient.com/integrate/2016/09/27/download-earlier-versions-of-mule-studio-or-servers/) ([download](https://mule-studio.s3.amazonaws.com/6.1.1-U1/AnypointStudio-for-win-32bit-6.1.1-201609131828.zip)    - works well for 64bit too!)

## 11/6/2017
More links:
 - Good [definition of cloud services](http://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)
 - [microservices introduction in four parts](https://auth0.com/blog/introduction-to-microservices-part-4-dependencies/) (including recommendation to use systemd for running services)

## 18/08/2017
long absence away.  returned to the "Fatal Error: 10" issue... Solved! By upgrading BIOS to v F5, as per:  
https://blog.arrington.me/2016/updating-the-bios-on-gigabyte-brix-gb-bsi5h-6200/  
(but with this image: http://download.gigabyte.eu/FileList/BIOS/brix_bios_tb3_i5_f5.zip)

Unfortunately getting "Chipset initialization failed." when the ESXi tries to run.  Seems to happens at VMKApci load.  Asked for [help on virten.net](http://www.virten.net/2016/05/esxi-installation-on-nuc6i7kyk-fails-with-fatal-error-10-out-of-resources/), but no-one seems interested, so am going to give up and try Hyper-V.

## 22/08/2017
Failed Hyper-v 2008 :-(  ([[Process I followed|HyperV-2008-USB-Install]]).  Out of time with the Brix for now.

28/08/2017
Installed VM workstation (to access VMPlayer). Created new VM for to Install ubuntu, 16.04 desktop  
* 2GB, 1 cpu/2 cores, 25GB  
* bridged networking (and replicate network state to renew IP)
* USB 2.0

Initial Setup and useful commands:  
- download lilyterm
- sudo su - 
- passwd
- apt-get install openssh-server (from pc, cygwin) ssh <ip address>
- ALT+CTRL+[1-4], ALT+7 - term/gui switching
- sudo service lightdm stop|start

bugs:  
[VMWare-Tools not installing](https://askubuntu.com/questions/720756/cannot-install-vmware-tools-in-15-10-vm-due-to-easy-install-being-in-progress)
 

## 05/09/2017
Laid up with feet - [bilateral (5th) metatarsal osteotomy](http://www.aofas.org/footcaremd/treatments/Pages/Bunionette-Deformity-Correction.aspx).

## 07/09/2017
More VMWare player fun.  Installed Centos 7 workstation... Stark!

### Top tip: Turning off GUI startup ###
`[root@stark ~]# systemctl get-default`  
`graphical.target`  
`[root@stark ~]# systemctl set-default multi-user.target`  
`Removed symlink /etc/systemd/system/default.target.`  
`Created symlink from /etc/systemd/system/default.target to /user/lib/systemd/system/multi-user.target.`  
`[root@stark ~]# `  

### vmware-tools install failure
`unity only available if vm player not in full screen`  
`the guest operating system does not have vmware tools`  
`to reinstall:`  
`as root:`  
`1. mount the vmware cd in the guest`  
`2. copy gz to local and unzip, unpack`  
`3. run`  
`[root@stark vmware-tools-distrib]# ./vmware-install.pl `  
`The installer found the following conflicting packages installed on the system and will now remove them:`  
`open-vm-tools`  
`error: Failed dependencies:`  
	`libhgfs.so.0()(64bit) is needed by (installed) open-vm-tools-desktop-10.0.5-2.el7.x86_64`  
	`libvmtools.so.0()(64bit) is needed by (installed) open-vm-tools-desktop-10.0.5-2.el7.x86_64`  
	`open-vm-tools(x86-64) = 10.0.5-2.el7 is needed by (installed) open-vm-tools-desktop-10.0.5-2.el7.x86_64`  
`Failed to remove the following packages:`  
`open-vm-tools`  
`Please manually remove them before installing VMware Tools.`  
`Execution aborted.`  
`Found VMware Tools CDROM mounted at /run/media/roryg/VMware Tools. Ejecting `  
`device /dev/sr0 ...`  
`umount: /run/media/roryg/VMware Tools: target is busy.`  
`(In some cases useful info about processes that use`  
`the device is found by lsof(8) or fuser(1))`  
`eject: unmount of '/run/media/roryg/VMware Tools' failed`  
`Eject Failed:  If possible manually eject the Tools installer from the guest `  
`cdrom mounted at /run/media/roryg/VMware Tools before canceling tools install `  
`on the host.`  
`[root@stark vmware-tools-distrib]# `  

## 10/09/17 ##
Some progress finally on development..

### Top tip: paths for maven
Environment properties (windows): JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131  
`C:\_dev\liveHome>set PATH=%PATH%;C:\_dev\tools\apache-maven`  

### RECIPE: first java application running under springboot ###

Environments:  
	Windows 32-bit  
Dependencies:  
	RECIPE: Git client (https://git-scm.com/download/win)  
Knowledge:  
	GUIDE: Building Java Projects with Maven (https://spring.io/guides/gs/maven/)  
References:  
	https://spring.io/guides/gs/spring-boot/  

1. From the directory where you want springboot src to go:  
`C:\_dev\tools\springboot> git clone https://github.com/spring-guides/gs-spring-boot.git`  
`cd gs-spring-boot/initial`  

then (roughly)...

`C:\_dev\liveHome\gs-spring-boot\initial>mkdir spring-boot-demo`  
`C:\_dev\liveHome\gs-spring-boot\initial>cd spring-boot-demo`  
`C:\_dev\liveHome\gs-spring-boot\initial>git clone https://github.com/spring-guides/gs-spring-boot.git`  
`C:\_dev\liveHome\gs-spring-boot\initial>mvn install`  
`C:\_dev\liveHome\gs-spring-boot\initial>cd ..\gs-spring-boot`  
`C:\_dev\liveHome\gs-spring-boot\initial>java -jar target\gs-spring-boot-0.1.0.jar`  

and then (from another window):  
`c:\_dev>curl localhost:8080`  
`Greetings from Spring Boot!`  

### RECIPE: Fast TTD of a Simple Microservice with Springboot ###
TBD

## 12/09/2017 ##
At last, Brix is running!  

brix (mem/sdd) + hdmi compatible monitor + usb keyboard (no mouse!) + ethernet connection to your internet connected router   (Note: Mouse required to operate hyper-v cos the key-operated UI design is arse)

### RECIPE - create windows 10 (with hyper-v) iso ###
Environment:
	Windows 32-bit
	(Optional)
Prerequisites:
	RECIPE: Git client (https://git-scm.com/download/win)
Dependencies:
	(Optional) Windows 10 licence key
Knowledge:
References:
	http://wccftech.com/download-windows-10-iso/
	http://www.microsoft.com/en-us/software-download/windows10ISO

1. get download/install tool from the above link  
This is very cool.  you just select the version of windows (10n pro 64-bit for the brix, 'N' for europe => no media player)  
2. plug in and choose boot override - USB (not the EFI)  
3. restart  
(hung on restart for me so, ctrl+alt+del)  
4. register with new microsoft username  
5. enable hyper-v  

Thank you and good night :)