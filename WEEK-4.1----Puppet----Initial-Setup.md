### Puppet:
* Allows Centralisation and automation of configurations.
* Allows us to keep a correct and consistent network configuration which includes the correct assignments of (Full Qualified) hostnames and a complete specification of network names in the hosts file.

### Procedures:

1. Create the hosts and hostnames files

2. Correctly configure the 2 files( see attached files for the correct configuration).

3. As the app machine is operated by Ubuntu - the hostnames and hostfiles entry for this machine varies slightly compared to the rest of the debian machines. 


### Management Server:

1. Sudo apt-get update 

2. Sudo apt-get install puppetmaster 

3.  cd /etc/puppet/puppet.conf, declared the management server as a master. 

4. Created new directory /etc/puppet/manifests.

5. /manifests/ site.pp (//created a text file that was initially left empty).

6. Restarted puppet master 

