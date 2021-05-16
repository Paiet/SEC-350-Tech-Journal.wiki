# Summary

-   Set up and network all the boxes

## Network Editor in VMware Workstation
Right-Click Edit 
-   Create 3 networks (LAN, DMZ, MGMT)
-   Make sure you turn off local DHCP service

**LAN**

-   10.0.0.0/24

**DMZ**

-   10.0.10.0/24

**MGMT**

-   10.0.5.0/24

**Configuring Endpoints**

**log01**

-   Centos 7
-   4 GB main hard drive
-   20 GB secondary hard drive
-   Attached to MGMT network

**web01**

-   Centos 7
-   4 GB main hard drive
-   Attached to DMZ network

## Configuring Routers

**fw-edge**

* VyOS 5.10
* 20 GB hard drive
* Add 3 network adapters
  * One is bridged
  * One is connected to DMZ
  * One is connected to LAN

**fw-mgmt**

* VyOS 5.10
* 20 GB hard drive
* Add 2 network adapters
  * One is connected to LAN
  * One is connected to MGMT