# Ansible playbooks


## Prerequisites

[Provision the VMs in openstack](../README.md).

Connect the debian/rocky build VMs using SSH. It's ok to use `ssh-add` and forward your agent with `-A`.

Create these definitions in your host-machine `~/.ssh/config` file:

```
Host lega-*
     Port 22
     IdentityFile ~/.ssh/<your-openstack-lega-key>
     UserKnownHostsFile /dev/null
     StrictHostKeyChecking no

Host lega-bastion
     hostname 134.158.248.93
     User debian

Host lega-* !lega-bastion
     ProxyJump lega-bastion

Host lega-build-debian
     hostname 10.181.39.100
     User debian

Host lega-build-rocky
     hostname 10.181.39.101
     User rocky
```

That way, you can connect to the debian/rocky build VMs, without sharing your openstack key, using:

	ssh lega-build-<debian|rocky> -A


Then, do a (shallow) clone of the repo, including submodules, in the `debian/rocky` home directory.

	git clone --depth 1 --recurse-submodules https://github.com/FEGA-France/LocalEGA.git ~/LocalEGA
	
	cd ~/LocalEGA/deploy/openstack/ansible

If you prefer a different directory, update the `vars` section in `debial.yml/rocky.yml`.

## Deployments

Create the `<debian|rocky>-vars.yml` files, with your FEGA settings, by updating the sample file `vars.yml.sample`:

	mq_password: ...
	fega_connection: ...
	inbox_url: ...
	...

Run the playbooks per respective environment:

	ansible-playbook debian.yml # uses debian-vars.yml
	ansible-playbook  rocky.yml # uses rocky-vars.yml

They use a local connection to build code and create configuration files.  
The configuration files are in `~/LocalEGA-assets`, the compiled code in `/opt/fega`.

It then ships compiled code and setups to the target VMs over ssh.

The playbooks install a specific `~/.ssh/config` file on the build VM, to use aliases in the inventory.
