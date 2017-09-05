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
* bridged networking (which Replicate physical network connection state.)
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