**Log In to nagios Web Console**    
`10.25.1.165/nagios3`   
Allows logging in to the nagios3 console:     
`User:` nagiosadmin    
`Password:` P@ssw0rd2

**Configuring Nagios using Puppet**
**On the TRAINING Machine**

1)Installed nagios3 module manually using (sudo apt-get install nagios3) //Must be done as a super user.     
2) This created the configurations files that we need to setup nagios on our Management Server

**On the Management Machine**   
1)Create a nagios module ( /etc/puppet/modules/nagios3)   
2) Create Sub directory under the nagios3 module. (manifests and files)   
3) Copied the "cgi.cfg,  commands.cfg,  nagios.cfg, and the resource.cfg " files from the Training machine to the files folder on the nagios machine( /etc/puppet/modules/nagios3/files).   
4) In the /etc/puppet/module/nagios3/manifests   
Create 4 files `init.pp, config.pp, service.pp and install.pp`    
5)  **In the _"config.pp_" file, Edit the file**
* Create a class nagios3::config    
* This includes the 4 file entries for files that we copied from the training machine to the` /files` folder under the nagios3 module.    
* Created a `nagios_contact`{ includes our own contact information}    
* Created a `nagios_contactgroup` //shows the relevant contact group     
* Created a `nagios_host `
      * // defined a nagios host for the db server which will enable nagios to perform checks to see that our server is up and running.    
* Created a `nagios_service{ MySQL }`// tells nagios how we want MySQL servers to be monitored     
* Created a `nagios_hostgroup {db-server`}// used to identify mysql server to nagios.

**In the `init.pp file`(` /etc/puppet/modules/nagios3/manifests/init.pp`)**
* Add nagios Class (class nagios3 {include nagios3::install, nagios3::config, nagios3::service}

**`install.pp`( `/etc/puppet/modules/nagios3/manifests/install.pp`)**
* Add a new Class (class nagios3::install { include the user and the group) 
* **--see attached code file.**

**`service.pp` (( `/etc/puppet/modules/nagios3/manifests/service.pp`)**
* Add a new Class( class nagios3::service, telling the service to be notified when there are any configuration changes).
* --see attached code file.

**After Adding all the entries on the `Config.pp file`:**    
*`sudo puppet agent -server=mgmt.micro-agents.net --no-daemonise --verbose `    
* `sudo service nagios3 restart  `  


**Change the permissions for the files**   
`sudo chown root:puppet /etc/nagios3/conf.d`    
`sudo chmod 775 /etc/nagios3/conf.d `    
`sudo cmod 644 /etc/nagios3/conf.d/*`   

Go to the `nagios 3 console` ( `10.25.1.165/nagios3`) and logging in as nagiosadmin the `db server `will now appear under the "`Hosts`" tab.