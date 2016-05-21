1)Configuring a Bacula Job   
On Mgmt (`/etc/puppet/modules/bacula-directory/files/bacula-dir.conf`)      
a)Define `Director` (mgmt in this case)     
b)Add a `Jobdefs` for mgmt     
c)Add a `job{}` for each machine(`storage, app,ad,db`)      
d)Alter the `FileSet` for Full set backup     
e)Describe a `Schedule` for the Backup        
f)Describe all the `clients` required for the Backup (`storage, app,ad,db`)     
g)As we also have a `Console` we need to declare the `Bacula Console` on the Director (`Console{}`)    
For Configuration  [Bacula-dir.conf](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/newConfig/bacula-directory/files/bacula-dir.conf)   




