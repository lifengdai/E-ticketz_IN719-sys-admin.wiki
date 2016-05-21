**Using mysqldump**          
**In the Bacula-directory**      
(`etc/puppet/modules/bacula-directory/bacula-dir.conf`)     
a)Describe a `Job{}` for the database for backup i.e. db backup)(`name = " dbMySqlBackup` ")        
b)Describe a `Schedule{}` for the back up, `WeeklyMySqlCycle`       
c)Describe a `FileSet` for the `MySql`              

**In the Bacula-file**   
(`etc/puppet/modules/bacula-file/manifests/config.pp`)      
    
=>Add a `cron {}` block to the `elsif $hostname =='db'{}`      

`cron {'mysqldump' :`         
`command =>'mysqldump --all-databases --add-drop-table > /home/db-backup.sql',`       
`user => 'root',`        
`hour => 1,`      
`minute => 20,`       
`}`    

**To test** if the Backup has been configured     
On db -> `sudo killall puppet` (if puppet is still running)         
Run `sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose`     

Under the `/home` a `db-backup.sql` back up file will be added.(File that you have defined in the `cron` job on `config.pp`)     
