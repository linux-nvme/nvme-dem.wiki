## Interpretation of Redfish Zones

DEM defines groups as an interpretation of Redfish Zones to add policies in addition to NVMe-oF Target Configurations regarding Hosts

### Simple Grouping

The left example is a NVMe-oF Target Configuration allowing all Hosts access to Subsystem _'Subsys1'_

The center example restricts access to _'Host2'_ and enables access for _'Host1'_

The right example defines a Group restricting access to _'Host2'_ even though the NVMe-oF Target configuration allows all Hosts access to the Subsystem.

![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/picture7.png)

### Complex Grouping

This example shows NVMe-oF Targets can exist in multiple Groups.

![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/picture8.png)

### Misconfigured Group

The following scenario shows it is possible to misconfigure groups such that no Host has access to a given resource.

![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/picture9.png)


