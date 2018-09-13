## Iconography used for the DEM web interface
![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/tutorial1.png)

### Logging into the DEM web interface

Enter the IP Address of the node running 'dem-dc'.

Enter the Port ID as specified in arguments when starting 'dem-dc'.  Default Port ID is '22345'

Default login user: 'dem'

Default login password: 'nvmeof'

![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/tutorial2.png)

Interfaces displayed after login are based on files stored in '/etc/nvme/nvmeof-dem'.

	# cat /etc/nvme/nvmeof-dem/cfg1
		# This is a comment
		TRTYPE=rdma
		ADRFAM=ipv4
		TRADDR=192.168.22.2/24
		TRSVCID=4422

![](https://github.com/linux-nvme/nvme-dem/blob/master/files/wiki/tutorial3.png)
