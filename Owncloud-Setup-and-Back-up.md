1. Set up OwnCloud on App machine using this instructions on this file. [Owncloud setup instructions](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/owncloud.pdf)     
2. Setup a module for own cloud. [Owncloud manifest ](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/tree/master/PuppetModules/FinalConfig2/puppet/modules/owncloud/manifests)    
3. Copy the files from app machine "config.php and release.key" into the management machine under the owncloud module. [Owncloud Files](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/tree/master/PuppetModules/FinalConfig2/puppet/modules/owncloud/files)     
4.Include the package "owncloud" on `nodes.pp`             
5.Run the puppet agent command.    

**For Nagios**     
1.Add a check for "http" on nagios( cd /etc/puppet/modules/nagios3/manifests/config.pp) [nagios3(config.pp)](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/FinalConfig2/puppet/modules/nagios3/manifests/config.pp)          
2.`service Nagios3 restart` 


**For Bacula**     
1.Under the bacula-directory module add a new file set for the App backup for Own Cloud.    
2.Run bacula-directory service (sudo service bacula-directory restart)

Check `10.25.1.165/nagios3` -> has the new check and it is OK. 

