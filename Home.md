# Introduction to DEM

Existing NVMe-oF Linux Implementation only supports local configuration
Host and Target drivers must be manually (un)loaded through modprobe commands
Hosts can either configure through /dev/fabrics or nvme-cli
Targets can either configure through configfs or nvmet-cli

## DEM Project provides
  * Service scripts to automatically (un)load Hosts and Target drivers
  * Remote configuration of NVMe-oF resources
  * Resource enumeration for provisioning remote NVMe resources
  * Asynchronous Event Notification of changes to provisioned remote subsystems

## DEM Project enables
  * Support for NVMe-oF RDMA Transport
  * Support for NVMe-oF TCP Transport
  * Support for NVMe-oF In-kernel Target driver
  * Support for NVMe-oF SPDK Target driver

## More Detail
  * [Usage Models](DEM_Usage)
  * [Project Components](DEM_Components)
  * [Management Modes](DEM_Modes)
  * [Architectural Flow](DEM_Flow)
  * [How to Install DEM](DEM_Installation)
  * [Interpretation of Redfish Zones](DEM_Groups)
  * [DEM Usage Tutorial](DEM_Tutorial)







