**Creating Puppet Modules to manage BACULA installation across our systems.**

**On the MGMT Machine**       
1)Create 3 puppet modules    
`bacula-director` - Install and manages the Bacula Director service. Applied onto the `MGMT Machine`   
`bacula-file` - Installed and manages the Bacula File Daemon(client)service. Applied to every `Linux server( Db,App)`   
`bacula-storage` -Installed and manages the BaculaStorage Daemon. Applied to the Storage server(`Storage`).        

2)Create sub-directories for each module `/files`, `/manifests`, `/templates`       

3)Creates files `init.pp, install.pp, config.pp, service.pp`  in the `/manifests `sub-directory for each Bacula module   

**Module Structure & Installation**      
`init.pp and install.pp `   
1) `bacula-director `//includes `bacula-server and bacula console`  
Link to the Bacula director files.      
2) `bacula-file` //includes the `bacula-fd` package (this is for all the `Linux servers`).   
3)`bacula-storage` //includes the `bacula-sd` package
4)Configure the `init.pp` and `install.pp` file first and left the `config.pp` and `service.pp` empty at this stage.  
Nb: Left the `install::service`   and `notify=> service` commented out at this stage.   
5) Include the appropriate Module services in the `nodes.pp` 

Run this command and test the modules have been applied   
`sudo puppet agent server=mgmt.micro-agents.net --no-daemonize --verbose`
  

**Modules Configuration**   
(`Config.pp`)       
**Storage Machine**   
1) Previously from the Lab earlier Storage has the configuration files for the Bacula modules   
2)Copy the required files from storage to the Mgmt Machine (Used Winscp) (4 files requires: bacula-dir.conf, bconsole.conf, bacula-fd.conf, bacula-sd.conf under => Storage machine in /etc/bacula/ )    
`/etc/bacula/bacula-dir.conf`   
`/etc/bacula/bconsole.conf`    
`/etc/bacula/bacula-fd.conf`    
`/etc/bacula/bacula-sd.conf`     
3) In the `Config.pp` file add the appropriate configuration and in the `init.pp` file add the `bacula-director::config` (in case of bacula-director) `bacula-file::config` (incase of init.pp for bacula-file Module).     
4)`sudo puppet agent server=mgmt.micro-agents.net --no-daemonize --verbose`     


**Services for the Modules**   
(`service.pp`)    
1)  Configure the service.pp , and the notify directive, and the required class. 
2) Run the command `sudo puppet agent server=mgmt.micro-agents.net --no-daemonize --verbose`     
 
Run the command on `Storage, app, db` just to ensure that bacula is installed.        
`sudo puppet agent server=mgmt.micro-agents.net --no-daemonize --verbose`     
      

To check that Bacula is installed.         
1) `cd /etc/`     
2) `ls` (//Lists all the services within that machine)









   
  




 