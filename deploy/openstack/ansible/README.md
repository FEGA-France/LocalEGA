# Ansible playbooks


## Prerequisites

[Provision the VMs in openstack](../README.md).

Set up your `.ssh/config` file.  
You can use the [sample](ssh_config.sample) and adjust accordingly.

## Deployments

Run the playbooks per respective environment:

	ansible-playbook -i hosts.debian.ini debian.yml
	ansible-playbook -i hosts.rocky.ini  rocky.yml
