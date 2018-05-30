### xrdp on Raspberry Pi 3 (and zero?)  

$ sudo apt-get update  
$ sudo apt-get upgrade  
$ sudo apt-get install xrdp  
<Gives the following error>  
E: Unable to locate package xrdp  
<But update again, then it installs OK>  
$ sudo apt-get update  
$ sudo apt-get install xrdp  
<OK : Remote Desktop just works with no other installs or settings>  


#### xrdp
Japanese Keyboard settings - https://xrdp.vmeta.jp/%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6    
On Github from here ... https://github.com/neutrinolabs/xrdp/commit/e7c144ef3364d01f090c3d840bb36351b38ff67e    
xxxx    
yyyy    

#### Dual Boot
This worked for me    
http://linuxbsdos.com/2011/02/17/how-to-dual-boot-debian-6-and-windows-7/   
The main trick is creating the /boot partition.    

#### OpenVPN (IPV6) to try
https://www.zagbot.com/openvpn_ipv6_tunnel.html    
