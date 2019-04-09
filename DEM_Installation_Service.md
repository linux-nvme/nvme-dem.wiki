## Service Configuration

**Edit /etc/nvme/nvmeof.conf to enable appropriate component.**

**Following is an example for system that serves as both an RDMA Host and an RDMA Target, uses nullb0 for device and manually starts DEM**

	PCI_HOST_LOAD=no
	NVMEOF_HOST_LOAD=yes
	  RDMA_HOST_LOAD=yes
	  FC_HOST_LOAD=no
	  TCP_HOST_LOAD=no
	NVMEOF_TARGET_LOAD=yes
	  RDMA_TARGET_LOAD=yes
	  FC_TARGET_LOAD=no
	  TCP_TARGET_LOAD=no
	  NULL_BLK_TARGET_LOAD=yes
	START_DEM_AC=no
	#DEM_AC_OPTS="-t rdma -f ipv4 -a 192.168.1.1 -s 4422"
	START_DEM_DM=no
	#Choose 'no' below to manually start the endpoint manager.
	START_DEM_EM=no
	#Else, chose 'yes' and uncomment one of the DEM_EM_OPTS lines below to automatially start DEM_EM
	# 1: to start DEM_EM in in-band mode on an RDMA fabric
	#    select "NVMEOF_TARGET_LOAD=yes" and "RDMA_TARGET_LOAD=yes" and uncomment the line below:
	#DEM_EM_OPTS="-t rdma -f ipv4 -a 192.168.1.1 -s 22334" 
	# 2: to start the endpoint manager in out-of-band mode uncomment the line below:
	#DEM_EM_OPTS="-p 22345"
 
