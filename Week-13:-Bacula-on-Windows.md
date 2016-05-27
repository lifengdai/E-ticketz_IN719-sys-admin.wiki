**Install Bacula File Daemon** 
* Install it to your local machine and copy it across to the AD machine.    
* Bacula Diroctor: mgmt.micro-agents.net-dir      
* Password: Password for the Ad Client{} defined on the `bacula-dir.conf`    
* Directors Address: mgmt.micro-agents.net     

**On the Bacula-dir.conf file**      
[bacula-dir.conf](https://github.com/lifengdai/E-ticketz_IN719-sys-admin/blob/master/PuppetModules/FinalConfig/bacula-directory/files/bacula-dir.conf)      
Configure The Bacula Director    
Define a FileSet{}    
Define a Job{} for the backup     
 
`Job {`      
`Name = "adBackup"`     
`Type = Backup`       
`Level = Incremental`      
`Client = ad.micro-agents.net-fd`     
`FileSet = "Windows Full Set"`      
`Schedule = "WeeklyCycle"`     
`Storage = File`     
`Messages = Standard`      
`Pool = File`    
`Priority = 10`    
`Write Bootstrap = "/var/lib/bacula/%c.bsr"`
`}`      

`FileSet {`      
`Name = "Windows Full Set"`    
  `Include {`      
    `Options {`      
      `signature = MD5`     
   `}`    
     `File = "C:/Users"`     
`}` 
`}`    

* Testing for ad Same as the others      
* Run Bconsole