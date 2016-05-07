### NRPE SERVER CONFIGURATION 

**On the Management Machine**
* Create a NRPE modules under <code> /etc/puppet/modules/nrpe </code>
* Under the <code> nrpe </code> Created 3 folders <code> files, manifest, templates </code>
* Under <code> manifests </code> created 3 files /init.pp ,/install.pp, /service.pp

"""Check Attached files for the Module"""

**DB Machine**
* Run <code> df </code> command to get the devide if for the Hard drive.
* Under <code> /etc/nagios/nrpe.cfg </code> Changed the Allowed hosts: added `mgmt.micro-agents.net`
* Changed the command definition to match the Hard drive ID 
        `command[check_hd]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /dev/disk/by-uuid/131e1a98-f76a-44d3-88c6-b95e9abef9b4`
   
<code>sudo service nagios-nrpe-server restart</code>

**On the Management Machine**
* Add the service the Node.pp file under` /etc/puppet/manifests/nodes.pp`
* Add the service to the config.pp file under `/etc/puppet/modules/nagios3/manifests/config.pp`
* Add a host_group for the service under the same file
* Restart the service after making changes to the configuration.   
     <code>sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose</code>  
    

**Change permissions if required**  
     <code> sudo chown root:puppet /etc/nagios3/conf.d </code>  
     <code> sudo chmod 775 /etc/nagios3/conf.d/ </code>  


**Same for all other Debian Machines**

**On the APP machine (Ubuntu)**
* Find the device ID by running the `df` command, and add that to the `check_hd` command, Also edit the `allowed_hosts` and add mgmt.micro-agents.net).
* Same Steps as above 


NRPE ON THE WINDOWS MACHINE
* Create a module for nrpe_windows machine (`nrpe_win`) and the folders associated with it (`/files ,/manifests, /templates`). 
* Create Only need the `cd /etc/puppet/modules/nrpe_win/manifests/init.pp `( for the configuration).
* Install the NSCP-0.4.2.114-x64.msi ( google and download :+1: )
* Remotely copy the config file to the Windows Machine under `C:/Programfiles/`

**-> the Mgmt Machine**  
<code> sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose </code>
    
**Change permissions if required**  
<code> sudo chown root:puppet /etc/nagios3/conf.d </code>  
<code> sudo chmod 775 /etc/nagios3/conf.d/ </code>   

**CHECK COMMANDS**
* Create ALIAS for the various Check Commands and declared them on the Ad Machine(remotely connect)
`C: /ProgramFiles/NSClient/nsclient.ini`  
`check_hd, check_service, check_load`  
* Declared each of the command services and the host_group on the `/etc/puppet/modules/nagios3/manifests/config.pp`
* Restart the NSCLient Service on the AD machine, 
* Add the Node to the nodes.pp file on the management machine
* On the Management Machine `sudo service nagios3 restart`
* Check the Nagios Page to see the services. 





 























