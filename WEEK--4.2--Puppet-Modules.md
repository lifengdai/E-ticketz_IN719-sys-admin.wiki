### # Puppet Modules 
A puppet module is a collection of related resources that can be applied to a node as a single unit.

### Creating the Module
**On the Mgmt Machine**

1) cd /etc/puppet/modules (Created a sub Directory under Modules called Sudo)

2) cd /etc/puppet/modules/sudo (Create 3 sub directories under sudo called files, templates,manifests).

3) cd /etc/puppet/modules/sudo/manifests ( Create a file called init.pp // This includes all the package information and installing the package using the module.

4) cd /etc/puppet/manifests/nodes.pp (include sudo within the node resource declaration for the db machine in the the nodes.pp file 

5)Copied the sudoers file from ____ to ______
cd /etc/puppet/modules/sudo/files/etc/sudoers scp to --> ____________

_-->Repeated the same steps for the other Linux machines (app,storage,management)_
_
Management was also configured as an agent. _


Cd /etc/hosts -> Files includes the machine and its details 

hostnames file ? 



