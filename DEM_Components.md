# DEM Project Components (DC/SC/HAC)

![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/picture5.png)
----

**Discovery Controller (DEM-DC)**
  * Primary component of DEM.  
  * May be used standalone or in concert with other DEM components. 
  * Purposes:
       - Ordered List ItemCollect and distribute discovery log pages
       - Configure remote NVMe resources via in-band or out-of-band interfaces 
 
**Supervisory Controller (DEM-SC)**
  * Optional mechanism for In-band or out-of-band configuration of each Target
  * Used in concert with DEM-DC

**Host Auto Connect (DEM-HAC)**
  * Optional component to enable Hosts to connect to DEM-DC and automatically connect to provisioned NVMe resources as defined by Discovery Log Pages

**Host Monitor (DEM-MON)**
  * Optional component to enable Hosts to monitor changes to the DEM-DC Discovery Change Events and display Discovery Log Pages

**Command Line Interface (DEM)**
  * Mechanism to interface the DEM-DC via console command line

**Web interface**
  * Mechanism to interface the DEM-DC via web interface
