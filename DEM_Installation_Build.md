## Build and Install

### Repository
	$ git clone https://github.com/linux-nvme/nvme-dem.git 

### Pulled as part of make (if not copied to mongoose/.git and jansson/.git)
	https://github.com/cesanta/mongoose.git
	https://github.com/akheron/jansson.git
	
	If target system is behind a ‘head’ node and does not have access to the internet, clone 
	on a system with access, then build without installing. Tar build directory and copy resulting tar file to 
	remote system.

### Libraries Required
		libcurl-devel
		librdmacm-devel
		libpthread-devel
		libuuid-devel
		libibverbs-devel

### Build and install

<br>For a list of configuration options use "./configure --help". <br/>
<br>Specific options to dem are: <br/>
	--enable-debug                  Turn on debugging
	--enable-nvmeof-tracing         Turn on tracing nvme-of commands
	--enable-extra-security-cflags  Turn on extra_security_cflags

	Optional Packages:
	--with-spdk             enable endpoint manager to support spdk target
	--with-configfs         enable endpoint manager to support in-kernel target

	$ ./autoconf.sh
	$ ./configure
	$ make
	
	As root, run the following
	# make install


**Man pages for dem-hac, dem-sc, dem-dc, and dem are available after installation**
