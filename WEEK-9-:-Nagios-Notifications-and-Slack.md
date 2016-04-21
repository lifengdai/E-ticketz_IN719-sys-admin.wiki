1. Create Account on Slack team2@rt.micro-agents.net   
2. Go to Team 2 on Slack -> Add an app or custom integration -> Search for Nagios
3. Setup instructions   

**On Mgmt Machine**      
1. Edit the `/etc/nagios3/command.cfg`   
2. Add the define `commands` from the setup instructions after Process-service-perfdata   
3. In the `define commands` -> change the `slack_channel= team2` (put the teams name)     

     1. Go to `/etc/puppet/modules/nagios3/manifests/config.pp` 
     2. Add contact for `slack`  
     3. Add slack to the `sysadmin group`   
     4. Add emails for `users`

* First Run the puppet update sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose  
* `sudo service nagios3 restart`   


**E-mail communication for your Nagios setup**    
1. Copy the attached config file to `/etc/exim4/update-exim4.conf.conf`     
2. Override the existing file with the above configuration.   
3. Restart service exim4

