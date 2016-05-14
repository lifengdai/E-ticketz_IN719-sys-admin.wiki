Creating Puppet Modules to manage BACULA installation across our systems.     

On the MGMT Machine    
1) Create 3 puppet modules    
`bacula-director` - Install and manages the Bacula Director service. Applied onto the `MGMT Machine`   
`bacula-file` - Installed and manages the Bacula File Daemon(client)service. Applied to every `Linux server( Db,App)`   
`bacula-storage` -Installed and manages the BaculaStorage Daemon. Applied to the Storage server(`Storage`).