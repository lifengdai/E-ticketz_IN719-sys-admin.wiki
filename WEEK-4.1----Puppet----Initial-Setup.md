### Puppet:
* Allows Centralisation and automation of configurations.
* Allows us to keep a correct and consistent network configuration which includes the correct assignments of (Full Qualified) hostnames and a complete specification of network names in the hosts file.

### Procedures:

1. Create the `hosts` and `hostnames files   `
2. Correctly configure the 2 files( see attached files for the correct configuration).   
3. As the app machine is operated by Ubuntu - the hostnames and hostfiles entry for this machine varies slightly compared to the rest of the debian machines. 


### Management Server: Setup Puppet master and declare Mgmt machine as a Master


1. `Sudo apt-get update`     
2. `Sudo apt-get install puppetmaster    ` 
3.  `cd /etc/puppet/puppet.conf`, declared the management server as a master.     
4. Created new directory `/etc/puppet/manifests.   `
5. `/manifests/ site.pp` (Created a text file that was initially left empty).    
6. Restarted puppet master (`sudo /etc/init.d/puppetmaster restart`)

### Installing and connecting the Agent
**on the Db Machine**   
1) `sudo apt-get install puppet` (//inorder to install puppet).   
2) We had to make sure all the present certificates are cleared out before creating any new certificates   
`/var/lib/puppet/ssl/certs (//showed a list of the present certificates)`

**Deleted all the unwanted certificates before proceeding any further. **   
-> `rm -Rf ssl`
( ssl - is the name of the folder that contained all the unwanted certificates that was deleted).   

-> `sudo killall puppet` (//to kill any puppet services that are running).    
3) Once all the present certificates are removed from the Db Machine.    
4) Ran the below command   
`sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose`
(no daemonize will run it once manually, and verbose prints out the details)
This will create a certificate that will be signed of by the` "MGMT" machine.`    
5) `sudo puppet cert --list --all`     
(shows the list of all the certificates that are present on the "Mgmt" machine, the signed certificates have the "+" at the front and the unsigned one is the one without the "+").    
6) Sign the Certificate for the `db.micro-agents.net` (sudo puppet cert --sign db.micro-agents.net).


### Agent Configuration

**On the Management Machine**    
1)`cd /etc/puppet/manifest/` -> Created a new file called "nodes.pp" (Edited the node file- file attached).      
2) `cd /etc/puppet/manifest/sites.pp `-> (`import nodes.pp` on this file).













