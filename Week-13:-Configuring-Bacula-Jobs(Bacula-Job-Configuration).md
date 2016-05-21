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

**bconsole**  
(`/etc/puppet/modules/bacula-directory/files/bconsole.conf`)   
Only changed the name to the full qualified name " `mgmt.micro-agents.net-dir` "      
[Bacula-director(bconsole.conf)](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/newConfig/bacula-directory/files/bconsole.conf)   

   
**bacula-file**   
(`/etc/puppet/modules/bacula-file/files/`)      
a)Create in total 5 bacula-fd files( `app-bacula-fd.conf, db-bacula-fd.conf, mgmt-bacula-fd.conf, storage-bacula-fd.conf,bacula-fd.conf`)      
b)For each file `bacula-fd.conf` files as mentioned in (a) change the `passwords and names` to match the password to the one on `bacula-dir.conf` for mgmt client passwords and the names to the fully qualified names declared on the Clients.   
Director {`Name = mgmt.micro-agents.net-dir`}     
c)For the Restricted Director section change the name to the fully qualified name for monitoring => `mgmt.micro-agents.net-mon`      
d)Change the `FileDaemon` to the fully qualified name as the name of the `Clients` on `bacula-dir.conf`    
e) Comment out the "FDADDRESS" for all the files except the one for mgmt-bacula-fd.conf       
Refer to the configuration [bacula-file(bacula-fd.conf)](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/newConfig/bacula-file/files/app-bacula-fd.conf)        

 
**bacula-storage**    
(`/etc/puppet/modules/bacula-storage/files/bacula-ds.conf`)     
a)Definition Storage{Name = storage.micro-agents.net-sd }  same as the one on bacula-dir.conf Client definition {}    
b) Comment out the "SDADDRESS"       
c) List directors      
* Password for the Director matches the one on in the Storage{}         
* name = mgmt.micro-agents.net-dir          

d)Restricted Directors         
* name = mgmt.micro-agents.net-mon           
* Password = Didn't change password                  

e)In the `Device{}` section change     
* Archive Device = /home/bacula/backups     
* Automatic Mount = no;     
* Always Open = yes;        

f) In the `Messages{}` section change the director name to " `director=mgmt.micro-agents.net-dir` "       
[Bacula-storage(bacula-sd.conf)](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/newConfig/bacula-storage/files/bacula-sd.conf)       


**TO APPLY THE CONFIGURATION**       
a) On each machine (`sudo killall puppet`)     
b)Run `sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose`      
c) On mgmg go to bconsole (type the bconsole command)    
`bconsole `       
`show filesets` //Shows the files Bacula is configured to Backup         
`status dir`,status client and status storage,db,mgmt,app //see status of the services          
`run` //to run and see the available jobs         
`1` //to Backup the first one on list       
`yes`      
`messages` // shows the status messages          
`label` // Prepare the device and if a menu pops-up select File option          
`VolumeNAME` //Name your backup here          
`File` //Choose FIle to put the backup that Volume in a pool            
`restoreall`  //Menu option 5         
`done`    







   




   






   