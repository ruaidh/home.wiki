ref: https://technet.microsoft.com/library/ee731893(ws.10).aspx

1. Prepare Vdisk:  
run cmd as administrator  
cd "\Program Files\Windows Kits\8.1\Assessment and Deployment Kit\Deployment Tools\x86\DISM"  
diskpart  
create vdisk file=c:\hvvhd\hyperV2008.vhd maximum=12288 type=fixed  
select vdisk file=c:\hvvhd\hyperV2008.vhd   
attach vdisk   
create partition primary  
assign letter=r   
format quick fs=ntfs label=hyperV2008  
exit  

2. Get and apply the image file to the Vdisk:  
mount the iso (probably to the e:)  
imagex /apply e:\SOURCES\INSTALL.WIM 1 r:\  
diskpart   
select vdisk file=c:\hvvhd\hyperV.vhd   
detach vdisk   
exit  

3.  Prep the new disk:  
select disk <UFD disk number>  
clean  
create partition primary  
select partition 1  
active  
format quick fs=ntfs  
assign letter=z  
exit 

4.  Copy binaries to the USB stick:  
copy c:\hvvhd\hyperV2008.vhd z:  
cd ..\BCDBoot  
bootsect /nt60 z: /force /mbr  
diskpart  
select vdisk file=z:\HyperV.vhd  
attach vdisk  
exit  
