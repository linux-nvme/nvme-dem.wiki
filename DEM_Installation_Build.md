## Build and Install

### Repository
	$ git clone https://gitlab.com/nvme-over-fabrics/nvme-dem.git 

### Pulled as part of make (if not copied to mongoose/.git and jansson/.git)
	https://github.com/cesanta/mongoose.git
	https://github.com/akheron/jansson.git
	
	If target system is behind a ‘head’ node and does not have access to the internet clone 
	on a system with access, then build without installing then tar and copy tar file to 
	remote system

### Libraries Required
		libcurl-devel
		librdmacm-devel
		libpthread-devel
		libuuid-devel
		libibverbs-devel

### Build and install
	$ ./autoconf.sh
	$ ./configure (optional flag: --enable-debug)
	$ make
	
	As root, run the following
	# make install

**Man pages for dem-hac, dem-sc, dem-dc, and dem are available after installation**
