If one of the machines fails to load modules   
1) `sudo service puppet status `      
2) If puppet is running `sudo service puppet stop`      
3) If required  `killall puppet`     
4) Run puppet command again   
`sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose`

Apt-get not working    
1) `sudo apt-get update`      
2) `sudo apt-get upgrade`       
Check for all files for NTP ( if the service is configured)    
`cd /var/lib/dpkg/info/ntp.postinst` (//Where `ntp.postinst` is the NTP configuration file).