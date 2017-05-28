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
https://blog.arrington.me/2016/updating-the-bios-on-gigabyte-brix-gb-bsi5h-6200/

Fatal Error: 10

## 28/5/2017
Three things today...

1. Luis' video on API Gateways a la Oracle
2. alternative to ESXi for the BRIX - Hyper-v 2012
3. Mule: anypoint studio
    http://blogs.perficient.com/integrate/2016/09/27/download-earlier-versions-of-mule-studio-or-servers/
    https://mule-studio.s3.amazonaws.com/6.1.1-U1/AnypointStudio-for-win-32bit-6.1.1-201609131828.zip
    (works well for 64bit too!)
