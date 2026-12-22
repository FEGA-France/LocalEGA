# Ansible playbooks


Prerequisite: [provision the VMs in openstack](../README.md)

Run the playbooks per respective environment:

	ansible-playbook -i hosts.debian.ini debian.yml
	ansible-playbook -i hosts.rocky.ini  rocky.yml
