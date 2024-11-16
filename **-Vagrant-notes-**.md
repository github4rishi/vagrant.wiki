Welcome to the vagrant wiki!

** Vagrant notes **

1. Install VirtualBox and Vagrant 
	https://www.virtualbox.org/wiki/Downloads
	https://www.vagrantup.com/
	
2. Vagrant Features:
			a. connect to a Vagrant VM
			b. Folder sync
			c. Networking
			d. provides - provide support for particular hypervisor
			e. Provisioners: run first time when the vagrant machine is started
			f. Multi-machine vagrant files
			
 
3. Run your first box:
    mkdir directory and cd <directory> and then execute:
		vagrant box add generic/rocky8
		vagrant init generic/rocky8
		vagrant up
	
	Boxes on Vagrant Cloud are named by organization/version.
	generic: is the organization name 
	rocky8:linux distro and version
	
	
	
	
4. The 'vagrant init <org/box_name>' command creates a Vagrantfile in the current directory.

5. run the box:
		vagrant up

The first thing the Vagrant program does when starting a box is check that it is downloaded and present in the local box cache.

6. Vagrant keeps a local caches of the box that have been run in your computer 
   If the box is been previously and is not removed, it will be in the cache,
   if not found in the cache, then vagrant must find the box and download it
   vagrant boxes are stored in the compressed file, which contains files specific to the provider for which they were built.
   
   Vagrant will download the box file from the vagrant cloud and unzip it to the local cache.
   Once the download file process is complete, you can view the contents of the box by going to the local cache.
   home dir\.vagrant.d\boxes\<base box we downloaded>
   
   For instances:
      C:\Users\dell\.vagrant.d\boxes\bento-VAGRANTSLASH-ubuntu-16.04\202112.19.0\virtualbox
   
   Vagrant will import the box into the environment after the download is complete 
   Vagrant merges the vagrant files included into the box and the one in your environment
   the local vagrant file in the environment directory will override with the one included in the box.
   This allows you to override default setting witth your own.
   
   vagrant file sets common configurations
		number of CPUs
		amount of mem
		
   

6. vagrant commands:
   
    vagrant status: check the status of the box   
    vagrant up = command to start a box.
    vagrant global-status: list all vagrant VMs on your computer
	vagrant halt: shuts down the box gracefully.
				  The 'vagrant halt' command sends a shutdown signal to a running Vagrant box, causing it to attempt a normal shutdown.
				  
	vagrant reload: Will halt and reload the box.
	                After every change in the VagrantFile, we can execute the #vagrant reload command to reload the configuration
					
	
	Let suppose you want to start over in your environment, you have made cbanges to the box that you want to discard and start from the initial
	state of the box as if was the first time you booted it.
	
	vagrant destroy -> this command will delete all the resources associated with your box in this environment however it will leave the vagrant file intact.
					   
	vagrant up -> the box will be reimported and start with ths initial state.
	
	All boxes in in the vagrant are referred to as base boxes.
	They are initended to starting points including nothing more than a pain vanilla operating system.
	Most vagrant use-cases involve you as a user starting with the base box and then adding software and configuration to create a box particular for certain purpose.
	
	
7. Vagrant cloud:
   Public boxes are in the vagrant cloud.
   You can browse boxes on Vagrant cloud , go to -> find boxes
   

8. sync folders between host and guest.
   By default, /vagrant folder inside the box is in sync with directory from which vagrant machine is made up.
   that is, vagrant file in the host and guest /vagrant/VagrantFile are in sync.
   
   line 46 of the default VagrantFile (uncomment it) config.vm.synced_folder "../data", "/vagrant_data"
	
	../data is the folder in the host which will be in sync with /vagrant_data dir in the box.
	
9. Vagrant Networking:
    Vagrant support 3 primary network configurations in the VM
	
	a.Port forwarding 
	b.Private networks 
	c.Public networks
	
	vagrant box is insecure by default, with known username and password combinations and insecure cryptographic keys.
	
	a. Port forwarding: set of known ports 
	   	
	  Port mapping:- host:8080 mapped to guest:80 
	  host: 8080
	  guest: 80
	
	We will install web server to demo port forwarding. 
	Nginx is one of the most popular web servers in the world and is responsible for hosting some of the largest and highest-traffic sites on the internet,
	  
	   vagrant ssh 
	   sudo apt-get update
       sudo apt-get install nginx
	   curl localhost
	   
	   Open browser on the host and access : http://localhost:8080 - it should be inaccessible.
	   
	   in the vagrant file go to line # 26
	   # config.vm.network "forwarded_port", guest: 80, host: 8080
	   
	   more secure, line # 31
	   # config.vm.network "forwarded_port", guest: 80, host: 8080
	   this config forwarded requests  sent to host port 8080 to box 80 port.
	   restrict traffic from the host only, to the box is not explosed to outside network
	   
	   Request sent to the port 8080 on the host will be forwarded to port 80 on the guest.
	   
	   host:8080 ----> forwarded to ---> guest:80
	   
	   	      
	   b. Private network:
	   uncomment line # 35
	   
	   config.vm.network "private_network", type: "dhcp"
	   config.vm.network "private_network", ip: "192.168.33.10"
	   
	   vagrant uses, host-only adapter to configure this network.
	   
	 
	   
10. Vagrant Providers:

	  # Customize the amount of memory on the VM:
      vb.memory = "512"
      vb.cpus = 2
      vb.customize ["modifyvm", :id, "--vram", "16"]
	  
	  lspci -v -s 00:02.0 : to know the video ram installed.
	  
	  
	  
	  provisioners
	  nginx-install.sh
	  
11. TO set hostname of the vagrant machine. 
	config.vm.hostname ="control.example.com"




