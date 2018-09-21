## Manually Starting Daemons and Tools

### DEM Supervisory Controller

**Optional mechanism for In-band or out-of-band configuration of each Target.**  

_Only needed if a systems administrator will be remotely managing remote NVMe resources._

**Configure fabric interface(s) the Supervisory Controller will report to the Discovery Controller.**

_This is the fabric interface the Discovery Controller will use for NVMe-oF._

_This is done via files ifcfg-like files under /etc/nvme/nvmeof-dem (file ‘config’ and ‘signature’ are reserved)._

**Example RDMA interface on IP-Address “192.168.22.1”.  Note: TRSVCID “4420” is the assigned NVMe-oF ID**

	#This is a comment
	TRTYPE=rdma
	ADRFAM=ipv4
	TRADDR=192.168.22.1
	TRSVCID=4420

**Start Target Supervisory Controller specifying ‘management mode’**

_This is the mechanism the DEM-DC will use to communicate to the DEM-SC_

_This is only used for configuration purposes._

**Out-of-Band** management mode specifying RESTful interfaces on port 22334

	# dem-sc -p 22334

**In-Band** management mode on rdma ipv4 address “192.168.22.1” The Service ID is definable, but cannot be “4420”

	# dem-sc -t rdma -f ipv4 -a 192.168.22.1 -s 4423

_Starting either in-band or out-of-band DEM-SC reports enumerated devices and interfaces_

_If run in debug-mode the DEM-SC will not start as a daemon, and all output will be sent to stdout rather than to /var/log/…_

### DEM Discovery Controller

**Configure fabric interface(s) for Host communication to Discovery Controller.**

_This is the fabric interface DEM-DC listens on for Hosts to connect and request Discovery Log Pages._

_This is done via ifcfg-like files under /etc/nvme/nvmeof-dem (file ‘config’ and ‘signature’ are reserved)._

**Example RDMA interface on IP-Address “192.168.22.2”.  Note: TRSVCID “4420” is the pre-assigned NVMe-oF ID:**

	#This is a comment
	TRTYPE=rdma
	ADRFAM=ipv4
	TRADDR=192.168.22.2
	TRSVCID=4422

**Starting DEM Discovery Controller specifying RESTful interfaces on a port.**

_Default HTTP port is 22345_

	# dem-dc –p <HTTP port id>

_Starting either in-band or out-of-band DEM-DC reports enumerated devices and interfaces_

_If run in debug-mode the DEM-DC will not start as a daemon, and all output will be sent to stdout rather than to /var/log/…_


### DEM Host Auto Connect

**Optional component to enable Hosts to connect to DEM-DC and automatically connect to provisioned NVMe resources as defined by Discovery Log Pages**

**Starting Host Auto Connect to address of the Discovery Controller**

	# dem-hac -t rdma -f ipv4 -a 192.168.22.2 -s 4422

_Starting either in-band or out-of-band DEM-HAC reports enumerated devices and interfaces_

_If run in debug-mode the DEM-HAC will not start as a daemon, and all output will be sent to stdout rather than to /var/log/…_

### DEM Monitor Utility

**Optional component to enable Hosts to monitor DEM-DC and report provisioned NVMe resources as defined by Discovery Log Pages**

**Starting Monitor to address of the Discovery Controller**

	# dem-mon -t rdma -f ipv4 -a 192.168.22.2 -s 4422