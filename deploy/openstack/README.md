# Openstack provisioning

We create 2 deployments: a Debian 13 set of VMs and a RockyLinux 9 set of VMs.  
We also create a separate build VM for each deployment, on a separate network.

Therefore, we 3 networks: a build network, a debian network and a rocky network, where VMs have fixed IPs.  
The external router and floating IP are pre-created.

![networks](img/networks.png)

![machines](img/machines.png)


## build VMs

Provision the build environment with the [Heat template](build.yaml). The stack is named `build`, boots a Debian 13 VM and a RockyLinux 9 VM. They are both on the same `build-net` network.

	# Source your openstack credentials
	source ~/.openstack-lega.rc
	
	openstack stack create -t build.yaml build

![build stack](img/build-stack.png)

## Final VMs

Provision the Debian 13 / RockyLinux 9 VMs with a shared [Heat template](lega.yaml).  
The difference are passed as variables. We name the stacks debian and rocky.

	openstack stack create -t lega.yml -e env-debian.yml debian
	openstack stack create -t lega.yml -e env-rocky.yml  rocky

# Next step

Setup the VMs with [ansible](ansible).  
We build in the build network, and push the compiled code to the debian/rocky VMs respectively.
