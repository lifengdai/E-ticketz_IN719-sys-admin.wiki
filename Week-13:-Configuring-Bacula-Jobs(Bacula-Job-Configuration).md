**Configuring a Bacula Job**   
**On Mgmt**    
**bacula-directory**    
(`/etc/puppet/modules/bacula-directory/files/bacula-dir.conf`)      
a)Define `Director` (mgmt in this case)     
b)Add a `Jobdefs` for mgmt     
c)Add a `job{}` for each machine(`storage, app,ad,db`)      
d)Alter the `FileSet` for Full set backup     
e)Describe a `Schedule` for the Backup        
f)Describe all the `clients` required for the Backup (`storage, app,ad,db`)     
g)As we also have a `Console` we need to declare the `Bacula Console` on the Director (`Console{}`)    
For Configuration  [Bacula-dir.conf](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/newConfig/bacula-directory/files/bacula-dir.conf)       

For `BConsole` on the same file (`/etc/puppet/modules/bacula-directory/files/bacula-dir.conf`)     
Change the name to " `mgmt.micro-agents.net-mon` "       

**bacula-file**   
(`/etc/puppet/modules/bacula-file/files/`)      
a)Create in total 5 bacula-fd files( `app-bacula-fd.conf, db-bacula-fd.conf, mgmt-bacula-fd.conf, storage-bacula-fd.conf,bacula-fd.conf`)      
b)For each file `bacula-fd.conf` files as mentioned in (a) change the passwords and names to match the password to the one on `bacula-dir.conf` for mgmt client passwords and the names to the fully qualified names declared on the Clients.
Refer to the configuration [bacula-file(bacula-fd.conf)](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/newConfig/bacula-file/files/app-bacula-fd.conf)      
   




   






   

